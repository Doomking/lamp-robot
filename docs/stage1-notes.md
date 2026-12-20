# 阶段 1 笔记：电脑上跑虚拟灯（pai-sim）

> fork 文档，中文。日期：2026-12-20。基线：`main` = `codex/lamp-robot` = `82e846d99a`（`upstream/main` `f46332d7b8` + 3 个补丁 + `docs/`）。
> 环境：macOS（arm64），不接任何硬件；`pai-body` 是真身，只有舵机总线是模拟的。

## 0. 一句话结论

虚拟灯整栈在 macOS 上跑起来了：`hello` / `say` / 手势（`nod`、`curious`）/ 折叠 / 取消站起 都实测通过；
`prepare_to_unplug` 的**最后一句确认**在 sim 里永远等不到（缺 `ring/unplug_state`，上游 sim 不启 voice 的 ring worker，见第 3 节）；
补丁 1（`LAMP_LOOK_PHRASES`）有集成测试实跑，补丁 2 的 `LAMP_CLIP_MM` 有运行期日志，`LAMP_LOOK_MM` / `LAMP_LEAN_JSON` / `LAMP_FOLD_BOUND_MM` 要等阶段 3 本灯几何。

## 1. 怎么跑（复现命令）

```sh
cd /Users/gustaf/code/lamp-robot/os
TMPDIR=/tmp CARGO_INCREMENTAL=0 cargo build --locked \
  -p pai-sim -p pai-body -p pai-control -p pai-skills -p pai-actions -p pai-expression -p lamp-bridge

# 终端 A：起虚拟灯（PAI_UNPLUG=on 打开"拔电"流程的开关）
PAI_UNPLUG=on ./target/debug/pai-sim run ~/.lampsim/b --kit

# 终端 B：SDK（Python kit 在 ~/.lampsim/venv）
export PATH="$HOME/.lampsim/venv/bin:$PATH"
export ROBOT=127.0.0.1:8765
pai hello
pai say '你好，我是你的台灯。'
pai call body/mood '{"gesture":"nod"}'
pai call body/mood '{"gesture":"curious"}'
pai call skills/tools
pai call skills/call '{"name":"prepare_to_unplug","args":{}}'
pai call skills/call '{"name":"stay_plugged_in","args":{}}'
```

日志：`~/.lampsim/b/body.log`（body 的运行记录）、`~/.lampsim/b/skills.log`（skill 的说话/结果）、`~/.lampsim/b/expression.log`（表情）。

## 2. 实测通过的结果

| 项 | 实测证据 |
|---|---|
| 起得来 | `pai-sim: up on 127.0.0.1:7731`、`pai-bridge … serving ws:// on 127.0.0.1:8765`；`pai-body` 站在 `home [1817, 2085, 2028]`，臂在 `[2621, 2558]` |
| 连接 | `pai hello` → `Saying hello to your virtual lamp... done` |
| 说话 | `pai say '你好，我是你的台灯。'` → `outcome: spoken`（sim 的 voice 是替身，固定台词） |
| 手势 `nod` | 折叠态收到：`gesture nod taken: it was folded and stood up for it` → `nod plays variant 3` → `gesture over`；头/臂有真实响应 |
| 手势 `curious` | `curious plays variant 0` → `gesture curious taken: it plays` → `gesture over` |
| 折叠 | `prepare_to_unplug` 后 body 自己折：`folded in 6.7 s; arm goals [2048, 1946] ended at [2048, 1946]`；随后日志每步 `unplug step …: folded evidence` |
| 表情回执 | 折叠后 `expression/unplug_state` 见过 `{"asleep": true, …}`（上一轮观测；该 topic 500 ms 过期，`pai echo` 抓不到属正常） |
| 取消 | `stay_plugged_in` → `cancel published for <request>`，灯自己站起来，`stand 1.00` |
| skills | 31 个内置 skill 已拷到 `~/.lampsim/b/skills`（本次 sim 加载 26 个；其余要空气质量/温度等 sim 没有的硬件）；`pai call skills/tools` 里能看到 `prepare_to_unplug`、`stay_plugged_in`、`dance`、`move_lamp`、`set_pose` 等 |

## 3. `prepare_to_unplug` 为什么在 sim 里超时（重要，不是故障）

- 这个 skill 的"可以拔电了"要**三份 500 ms 内的新鲜回执**同时成立：body 的 `Ready`、expression 的 `asleep`、以及**灯环**的 `ring/unplug_state`（`os/crates/skills/src/unplug.rs`）。
- `ring/unplug_state` 是 **pai-voice 的 ring worker** 发的（`os/crates/voice/src/ring_unplug.rs`）；`os/docs/simulator-lamp.md` 写明 voice 的 ring eye 不在 sim 里，**`pai-sim` 从不启动它**。真机装了 `pai-voice` 才会发。
- 实跑结果：body 6.7 s 折叠到位、expression 也睡了，但 30 多秒后 `~/.lampsim/b/skills.log` 收尾：
  `prepare-unplug Done: unplug preparation failed: the body and asleep presentation were not confirmed in time; … spoken`。
- 对照验证：`cargo test --locked -p pai-voice --lib ring_unplug::tests` → **4 passed**（发 `ring/unplug_state` 的逻辑本身是好的）。
- 结论：**这是上游 sim 的边界**（sim 只装了一部分部件），不是补丁或环境问题；这一条挪到阶段 5 真机复验。

## 4. 三个补丁的验证矩阵

| 补丁 | 状态 | 证据 |
|---|---|---|
| `LAMP_LOOK_PHRASES`（voice） | ✅ 通过 | 临时集成测试（shell 传 env，crate 是 `-D unsafe-code`）：`LAMP_LOOK_PHRASES="我看看\|让我看看\|我看一下"` 时中文开场被认成"要看"；**不设 env** 时中文不认、英文照旧（上游逐字节原样）。测试文件验完即删，工作区干净。规则：短语要**单独**出现并以句末标点收尾（`我看看。` 算，`我看看这个。` 不算）。语义单测覆盖：`speak_up` / `look_at_once` |
| `LAMP_CLIP_MM`（body） | ✅ 通过（运行期） | `LAMP_CLIP_MM=1 LAMP_LOOK_MM=100` 起 sim：`pai-body: step 126 anti-tip: cut a move short that would lean the lamp back 16.7 mm, over its 1 mm (V1's rule; 1 so far)` —— 写了 1 mm 就用 1 mm |
| `LAMP_LOOK_MM`（body） | ⚠️ 只有纯函数单测，运行期无独立证据 | 用 V1 几何模型（`os/tools/reach/body.py` 的 `Lean`，顺序 `base_yaw, shoulder, elbow, head_roll, head_pitch`）量化：站姿 `[2028, 2621, 2558, 2086, 1740]` 的 lean_back 是 **−0.85 mm**（没往后仰）；只把头俯仰压低才增大：`1740→−0.85`、`1700→−0.47`、`1650→0.02`、`1600→0.52`、`1500→1.55`、`1400→2.58`、`1200→4.60 mm`；折叠位 ~17.17–17.38 mm。`cog.rs` 里 `limit_lean_back` 以 `ceiling.max(起始 lean_back)` 为下限，而 sim 的姿势/idle 只动 ±50 counts，站姿下 `LOOK=0.5` 几乎不可能触发 → **等阶段 3 实测本灯几何后再补运行期证据** |
| `LAMP_LEAN_JSON`（body） | ⏳ 待阶段 3 | 要本灯自己的重心 JSON（`lean.json`），现在没有 |
| `LAMP_FOLD_BOUND_MM`（body） | ⏳ 待阶段 3 | 运行期未单独测；要"灯是歪的"时折叠的真实几何 |

## 5. sim 的其它行为（不是故障，别误判）

- sim 的语音是**替身**：固定台词，不经过模型。所以 `pai say` 说什么都 `outcome: spoken`，但不会把 body 带进 listening / speaking。
- 向 `body/gaze_command` 发 `{"face":{"x":0.0,"y":0.9,"size":0.2,"turned":0}}`：日志 `Resting face at 0.00 across 0.90 down, size 0.20; looking [0.0, 0.0] (not looked at: neither listening nor speaking)` —— 收到了、记下了，但因为上面那条（sim 语音不置 listening/speaking）不产生视线偏移。上游 `tools/guide-parity/programs.py` 也直接写 `pai sim has no body/gaze service`。
- `body/unplug_state` 是 500 ms 过期的 topic，`pai echo` 没输出是正常。
- 折叠态**直接**发 `nod` 可能被丢掉（`the body dropped nod: the body gave no reason`）；先站起（或先让它站）再发就播。
- `pai call skills/list` 返回空是上游定义（skill 列表由开发者 kit 推送），不是问题。

## 6. 真机上怎么打开这些开关（阶段 5 照做）

| 要开的 | 怎么开 |
|---|---|
| 中文 | `/etc/pai/setup/language` 写一行 `zh`（`pai-voice.service` 与 `pai-skills.service` 的 unit 已把 `PAI_LANGUAGE_FILE` 指到它）。zh 下：STT 中文、ElevenLabs `eleven_flash_v2_5` / Amy、固定台词有中文；称呼仍 "Lamp"，被听成「兰普 / 蓝普」并配「嘿 / 嗨」 |
| 中文"我看看"开场 | 给 voice 加 drop-in（不改上游 unit）：`/etc/systemd/system/pai-voice.service.d/lamp-robot.conf` 写 `Environment="LAMP_LOOK_PHRASES=我看看\|让我看看\|我看一下"` |
| 中文人格 | `docs/robot/ROBOT.zh.md`（≤ 4096 字节，以 `See robot.toml for my parts.` 结尾）装成 `/etc/pai/ROBOT.md`；装之前 voice 会把它当作角色词，并在末尾补 `Installed parts from robot.toml: …` |
| 本灯重心/边界（阶段 3 后） | `/etc/pai/body/lamp.env`（`pai-body.service` 的 `EnvironmentFile`）：`LAMP_LEAN_JSON=…`、`LAMP_CLIP_MM=`、`LAMP_LOOK_MM=`、`LAMP_FOLD_BOUND_MM=` |

注意：`robots/<id>/` 下的 `ROBOT.md` + `robot.toml` 是**上游的 profile 目录**，CI（`selftest`）会读所有 `robots/*/robot.toml`，还会校验 Lamp 的副本逐字节一致。所以我们的中文草稿**不放进 `robots/`**，先放 `docs/robot/ROBOT.zh.md`，阶段 5 直接装到 `/etc/pai/ROBOT.md`。
