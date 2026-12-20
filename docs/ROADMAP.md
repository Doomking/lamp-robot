# lamp-robot 实施路线图

> 本文件属于 fork（Doomking/lamp-robot），不是上游 lampOS 的文档。故意用中文写。
> 基线：`main` = `upstream/main` = `f46332d7b8`（2026-12-19）；`codex/lamp-robot` = `main` = 上游 + 3 个补丁 + `docs/`（只有补丁 1/2 的哈希写在 `docs/fork-notes.md`，rebase 后会变）。
> 目标：以 lampOS v2 为唯一上游基线，做一台"台灯形态"的机器人——机械/电气/运动控制用上游，语音人格与自主行为自己写。

## 0. 总原则（全程遵守）

1. **上游是主干**：`main` 精确跟踪 `autonomous-ai/lampOS`。我们的改动只有两种形态——**env 开关**（不设 = 上游逐字节原样）或**独立小模块 / 配置**。与上游冲突一律以上游为主。
2. **能不改就不改**：32 颗灯环、UVC 摄像头、5 舵机、供电树都是上游原配，不另做"替代件"。
3. **先软件后硬件、先单件后整机、先安全后智能**：每个阶段有验收门槛，过了才进下一阶段。
4. **不逐日跟上游**：按里程碑（每阶段收尾）merge 一次 `upstream/main`，平时不动。

## 1. 现状快照

| 项 | 状态 |
|---|---|
| fork 仓库 | `/Users/gustaf/code/lamp-robot`；3 个补丁 + 文档已 fast-forward 合入 `main` 并推到 `origin`（`main` = `codex/lamp-robot` @ 阶段 0 收尾提交） |
| 补丁 1（voice） | `c7ec0502ed` `LAMP_LOOK_PHRASES`：`\|` 分隔的中文"我看看"类开场短语，触发"看"动作；不设 = 上游原样 |
| 补丁 2（body） | `2f60fcfe2b` `LAMP_CLIP_MM` / `LAMP_LOOK_MM`：替换上游写死的 22 / 16 mm 防倾倒边界 |
| 补丁 3（body） | 同提交 `LAMP_FOLD_BOUND_MM`：折叠边界改为绝对值（上游是"找到的位置与折叠位取远者+余量"，灯是歪的时会拒绝安全折叠）；另加 `LAMP_LEAN_JSON` 载入本灯自己的重心几何 |
| 上游测试基线 | `pai-body` 871 通过 / 0 失败 / 1 忽略（`f46332d7b8` 上）；`pai-voice` 全量有 **261 条上游自带失败**（时序敏感，纯净上游复现，非 fork 引入）。门槛只看 `speak_up::tests`、`look_at_once::tests` |
| 构建注意 | 磁盘只剩 ~4 GB；`TMPDIR=/tmp CARGO_INCREMENTAL=0`；`os/target/debug/incremental` 曾删 9.4 GB |
| 已购工具 | 690.34 元（万用表 102.37、电烙铁套装 109.8、压线钳 67.75、剥线钳 22.8、数显卡尺 45.8、电动螺丝刀 88、直流稳压电源 253.82） |
| 还缺 | 斜口钳、助焊剂、吸锡带、热缩管；杜邦线/端子线可按需自制；URT-2 舵机调试板（可暂缓）。已有：焊锡丝、松香、吸锡器 |
| 硬件 | 全部未采购 |
| 硬件方向（已定） | 台灯形态，非行走；**市电优先 + 12V 电池 UPS 保活 → 断电兜底折叠归位**；电池兼底座配重；主控倾向 OrangePi（上游镜像即 OrangePi 4 Pro） |
| 已作废 | 78 / 72 / 78 三个倾倒数值（对应旧 LeLamp 几何 + 500 g 配重）；上游 22 / 16 mm 也只是 V1 估计，不是实测 |

## 2. 阶段总览

| 阶段 | 内容 | 花费 | 预计 | 验收门槛（Gate） |
|---|---|---|---|---|
| 0 | 仓库定稿 | 0 | 1 晚 | `main` = 上游 + 2 提交；body 与 voice 指定测试绿 |
| 1 | 电脑上跑虚拟灯全栈 | 0 | 1–2 周晚 | 虚拟灯里"说话→看→折叠→准备拔电"全链路通 |
| 2 | 台架 bring-up 单件点亮 | 主要硬件采购 | 到货后 1–2 周 | `pai-body` 起、灯环亮、`lamp.env` 生成并被接受 |
| 3 | 整机 + 电池配重 + 重心测量 | 电池 UPS + 打印件 | 2–3 周 | 边界实测不翻；倾斜时折叠不被误拒 |
| 4 | 电池 UPS 保活 → 兜底折叠 | UPS 板 + 检测件 | ~2 周 | 拔市电 → 折叠 → 安全关机；恢复市电自动回来 |
| 5 | 中文声音、人格、技能 | 视 TTS/STT 方案 | 2–3 周（可并行） | 中文"帮我看看"→ 真的转头看；"准备拔电"→ 中文回答并折叠 |
| 6 | 自主行为（自写部分） | 0 | 后续 | 2–3 个场景在虚拟灯和真机各跑通一次 |
| 7 | 长期节奏 | 0 | 持续 | 每阶段收尾 merge 上游、补丁仍可 env 开关 |

---

## 阶段 0 · 仓库定稿（0 元，1 个晚上）

**状态：已完成（2026-12-19）**
- [x] `codex/lamp-robot` fast-forward 合入 `main`，`main` 与 `codex/lamp-robot` 同提交，已推 `origin`。
- [x] 清磁盘：`os/target/debug/incremental` 已无（0 B）；当时盘面剩余 ~25 GB。
- [x] 回归（`9be43a19e9` 上）：`pai-body` lib 780 通过 / 0 失败 / 1 忽略（另有 56、2、10、3、1、1、125 集成二进制全绿）；`pai-voice` `speak_up` 8 通过、`look_at_once` 22 通过（6 + 16）。
- [x] 收尾时 fetch 到上游又走了 146 个提交（`f46332d7b8`）→ 已 `git rebase upstream/main`（无冲突），重测：`pai-body` 871 通过 / 0 失败 / 1 忽略（+57、2、10、3、1、1、125 集成全绿）；`pai-voice` `speak_up` 8、`look_at_once` 22 通过；`main` 已指到 rebase 后提交并推 `origin`。
- [x] 本文件入库；已补 `docs/fork-notes.md`：3 个补丁 + 对应 env + 上游同步命令 + 已知 261 条上游失败。

**验收**：`main` = 上游 + 2 提交；`pai-body` 全绿；voice 两个模块测试绿。

**待定**：无（已合入 `main`）。

---

## 阶段 1 · 电脑上先把整栈跑起来（0 元，1–2 周，不用等硬件）

**状态：大部分完成，验收受限（2026-12-20）**——虚拟灯的说话 / 手势 / 折叠 / 取消站起都实测通；唯一没通的是 `prepare_to_unplug` 的**最后一句确认**：sim 里没有 voice 的灯环回执（上游 sim 不启 voice 的 ring worker）。细节见 `docs/stage1-notes.md`。

**依据**：`os/docs/simulator-lamp.md`（`pai-sim`，macOS 可跑；机身逻辑是真实 `pai-body`，只有舵机总线是假的）。

**要做的**
- [x] 构建虚拟灯：`cd os && CARGO_INCREMENTAL=0 cargo build --locked -p pai-sim -p pai-body -p pai-control -p pai-skills -p pai-actions -p pai-expression -p lamp-bridge`。
- [x] 跑：`target/debug/pai-sim run ~/.lampsim/b --kit`；SDK 连上（`export ROBOT=127.0.0.1:8765`）；`pai hello` 通过；31 个内置 skill 已拷进 `~/.lampsim/b/skills`（本次 sim 加载 26 个，其余要 sim 没有的硬件）。
- [x] 走流程：`pai say` 说话（`outcome: spoken`）→ 手势 `nod` / `curious` 真播 → 折叠（`prepare_to_unplug` 让 body 6.7 s 折叠到位）→ "准备拔电"的最终确认**在 sim 里等不到**（见下）→ `stay_plugged_in` 取消后灯自己站起。
- [x] 用 env 验证补丁：`LAMP_LOOK_PHRASES="我看看|让我看看|我看一下"` 集成测试开/关两向通过；`LAMP_CLIP_MM=1` 有运行期日志（`over its 1 mm`）。
- [ ] `LAMP_LOOK_MM` 运行期独立证据（站姿后仰只有 −0.85 mm，sim 的姿态动不到 → 待阶段 3 本灯几何）；`LAMP_LEAN_JSON` / `LAMP_FOLD_BOUND_MM` 同。
- [x] 起草中文角色：`docs/robot/ROBOT.zh.md`（2468 字节 ≤ 4096、以 `See robot.toml for my parts.` 结尾，已用 `pai_robot_file` 读一遍通过）；**还没装**到 `/etc/pai/ROBOT.md`（阶段 5 真机做）。
- [ ] 语言设 zh（真机）：`/etc/pai/setup/language` 写 `zh`（voice 与 skills 的 unit 已把 `PAI_LANGUAGE_FILE` 指到它）。
- [x] 读并记笔记：`os/docs/unplug.md`、`shutdown.md`、`lean.md`、`body.md`（「Not tipping over」/ gaze）、`character.md`、`robot-file.md`、`second-voice.md`、`simulator-lamp.md`、`porting.md` → 结论写进 `docs/stage1-notes.md`。

**为什么"准备拔电"差最后一口气**：这个 skill 要三份 500 ms 内的新鲜回执——body `Ready`、expression `asleep`、**灯环** `ring/unplug_state`。第三份由 `pai-voice` 的 ring worker 发（`os/crates/voice/src/ring_unplug.rs`），而 `os/docs/simulator-lamp.md` 写明 voice 的 ring eye 不在 sim 里，`pai-sim` 不启动它 → 约 32 s 后 `unplug preparation failed: the body and asleep presentation were not confirmed in time`。对照：`cargo test --locked -p pai-voice --lib ring_unplug::tests` → 4 passed。**这是上游 sim 的边界，不是补丁问题**，留到阶段 5 真机复验。

**产出**：`docs/stage1-notes.md`、`docs/robot/ROBOT.zh.md`、`docs/fork-notes.md`。

**验收**：不接硬件，虚拟灯"说话→看→折叠→准备拔电"：前三步通；"准备拔电"的最终确认在 sim 不可达（原因如上），真机再验。补丁 1 通，补丁 2 的 CLIP 通、LOOK 待阶段 3。

---

## 阶段 2 · 台架 bring-up：单件逐个点亮（配件到货后 1–2 周）

**主控选型（建议）**：**OrangePi 4 Pro**——上游镜像 `robots/lamp/imager` 就是给它做的，最省事最便宜。Pi5 需自建镜像，不建议。

**采购清单（按上游 BOM 逐项核价，参考 `robots/lamp/hardware/components.md`、`power.md`）**
- [ ] OrangePi 4 Pro（4/6 GB）+ 12 GB TF 卡
- [ ] 5 × STS3215 舵机 + Waveshare Bus Servo Adapter（含 USB 转接）
- [ ] WS2812B 32 灯环（上游原配就是 32 颗）、PAM8610 功放（+ 喇叭）
- [ ] UVC USB 摄像头（上游 `01da:5875`；V2 camera 只认 V4L2 MJPG）
- [ ] 声卡/麦克风：上游 voice 用 Jieli 4c4a:4155、ears 用 C-Media 0d8c:0014
- [ ] 12V 5A 电源、12V→5V buck（上游注：现用 MP2482 有噪声，待换）
- [ ] MPR121 + TTP223（触摸）
- [ ] 小件：斜口钳、助焊剂、吸锡带、热缩管、杜邦/端子线；URT-2 可暂缓（Waveshare 板 + 厂商工具即可读 ID/零位）
- [ ] 3D 打印件：`robots/lamp/hardware/cad`（Git LFS，先 `git lfs pull`）

**做什么（每步只做一件事）**
1. [ ] 稳压电源 + 万用表验收：空载 12.0 V、限流 1 A。
2. [ ] **只接舵机**：12V → 适配板 → 5 舵机 → 电脑；逐个读 ID、手扶设零位、确认方向。不接主控。
3. [ ] 接 OrangePi：12V→5V buck 供 Pi；灯环 SPI、摄像头、声卡各自单独先验。
4. [ ] 刷上游镜像（`robots/lamp/imager`，`make build-v2`，需 `golden-opi-dev.img.xz`）或手动装 `os/deploy/product/` 的 unit；按实际 USB 设备改 `robots/lamp/robot.toml`。
5. [ ] 跑 `pai-body-measure` 生成本灯 `lamp.env`（`BODY_POSES`、折叠位等）→ 装到 `/etc/pai/body/lamp.env`（`pai-body.service` 的 `EnvironmentFile`）。

**验收**：`pai-body` 启动并保持站立；32 颗灯环亮；`/etc/pai/body/lamp.env` 存在且 body 能读；单关节手测范围被接受。

---

## 阶段 3 · 整机、电池配重、重心测量（2–3 周，决定 cog 补丁的数值）

**顺序铁律：先装电池和配重，再测重心。** 电池 UPS 就在底座里，直接改变重心和倾倒边界。上游 22 / 16 mm 是估计值，`os/crates/lean` 里的几何是 "wholly synthetic stand-in"。

**要做的**
- [ ] 电池 UPS 硬件选型 + 装入底座（见"待定"）。
- [ ] 按 `os/docs/lean.md`「Measurements the first builder needs」称重：整机、底座、5 个运动部件各自质量与质心（厨房秤 + 两支撑法）；退一步可用整机反应法粗测。
- [ ] 产出本灯 `lean.json`（结构见 `os/crates/lean/src/data.rs`，生成思路见 `os/crates/lean/tools/from_first_software.py`）→ 设 `LAMP_LEAN_JSON=<路径>`。
- [ ] 按 `lean.md` 算 footprint / margin；实测站立、后仰、折叠边界 → 定 `LAMP_CLIP_MM` / `LAMP_LOOK_MM` / `LAMP_FOLD_BOUND_MM`。
- [ ] 若暂不想测：三个数值留空 = 上游 22 / 16，能跑，但**不做深前倾动作**。

**env 参考（写在 `/etc/pai/body/lamp.env`）**

```
LAMP_LEAN_JSON=/etc/pai/body/lean.json
LAMP_CLIP_MM=<实测>
LAMP_LOOK_MM=<实测>
LAMP_FOLD_BOUND_MM=<实测>
```

任一设为非法值会 panic（不静默回退），这是有意的。

**验收**：站立/后仰到边界不翻；灯在歪斜姿态下折叠不被拒；`LAMP_LEAN_JSON` 加载后换姿态预测与实测一致。

**待定**：电池化学体系/容量（12V 锂电组 / 铅酸 / 18650 串）；是否用上游可选 ~3 kg 钢盘配重；重心是精确称重还是先用整机反应法。

---

## 阶段 4 · 电池 UPS 保活 → 兜底折叠归位（自写小模块，~2 周）

上游**没有电池逻辑**（`install.md`：*a lamp has no battery clock*）；这是第一个真正的自写件。

**要做的**
- [ ] 硬件：12V 电池组 + 充电 + 理想二极管/自动切换板 + 电压/电流检测（INA219 或分压 ADC）。
- [ ] 独立小 daemon（不改 `pai-body` 核心）：
  1. 监测市电；断市电 → 切电池，保活；
  2. 走现有 `prepare-unplug` / body 折叠路径，折叠并回执；
  3. 折叠确认后安全关机；电量过低才硬兜底。
- [ ] 与上游 `PAI_UNPLUG` 开关协同，不覆盖；断电场景不依赖云端 LLM。

**验收**：运行中拔市电 → 数秒内触发折叠 → 到位 → 安全关机/待机；恢复市电 → 充电并自动恢复；连续 10 次无误。

**风险**：12V 5A 峰值（舵机堵转）要留余量；切换板压降不能影响舵机；电量显示要真实。

---

## 阶段 5 · 中文声音、人格与技能（2–3 周，可与阶段 3/4 并行）

- [ ] `/etc/pai/ROBOT.md` 中文 + provider `instruction_file`（参考 `os/deploy/character/lamp.txt`、`os/docs/character.md`）。
- [ ] 语言 zh：`/etc/pai/setup/language`、`PAI_LANGUAGE_FILE`；中文称呼（兰普/蓝普、嘿/嗨）、固定台词本地化、STT 语言。
- [ ] `LAMP_LOOK_PHRASES="我看看|让我看看|我看一下"`（fork 已有）。
- [ ] 从 `skills/` 40+ 个里挑中文要用的；缺的按 `os/docs/skill-format.md` 自写。

**验收**：中文"帮我看看这个"→ 灯真的转头看；"准备拔电"→ 中文回答并折叠。

**待定**：TTS/STT 用哪家（ElevenLabs zh 等云服务 vs 本地）——决定成本、隐私、延迟。

---

## 阶段 6 · 自主行为（"自己写"的另一半，后续）

- 上游 `agents/`、`team/` 只有 README，Agent 层另议，**暂不做**。
- 先定 2–3 个具体场景（例：久坐提醒、入睡关灯、房间温度/空气质量）。
- 用 `skills/` + `schedule` + `tasks` 实现，每加一个都有验收。
- 验收：场景在虚拟灯和真机各跑通一次。

---

## 阶段 7 · 长期节奏

- 每阶段收尾 `git fetch upstream && git merge upstream/main`；我们的改动都是 env / 配置 / 独立 crate，冲突以上游为主。
- 同步后复核：3 个补丁是否仍编译、env 未设时是否仍等于上游。
- 预算只有真机件：5 舵机 + 适配板 + OrangePi + 灯环 + 摄像头 + 声卡 + 电池 UPS + 打印件，量级约一两千元（按上游 BOM 逐项核价，不拍脑袋）。

---

## 预算

| 项 | 金额 |
|---|---|
| 已购工具 | 690.34 元 |
| 待购小件（斜口钳、助焊剂、吸锡带、热缩管） | 待核价，~50–100 元 |
| 主控 + 舵机 + 适配板 + 灯环 + 摄像头 + 声卡 + 电源/buck + 触摸 | 按上游 BOM 核价（量级 1–2 千） |
| 电池组 + UPS 板 + 检测 | 待选型后核价 |
| 3D 打印件 | 外发或自打，待核价 |

## 风险清单

- 上游提交极快 → 只按里程碑 merge，不逐日跟。
- 261 条 `pai-voice` 失败是上游既有，别当回归。
- 上游 12V→5V buck（MP2482）有已知噪声。
- 舵机堵转峰值电流 → UPS 与 buck 要留余量。
- 防倾倒数值是估计值，实测前不做深前倾；`LAMP_FOLD_BOUND_MM` 解的是"歪着被扶正时拒绝安全折叠"。
- 磁盘仅 ~4 GB → 构建用 `CARGO_INCREMENTAL=0`、`TMPDIR=/tmp`，定期清理 target/incremental。
- macOS 上 `pai-sim` 可跑；虚拟灯 conformance 的 docker 测试需 Linux。

## 待你定的决策

1. ~~`codex/lamp-robot` 是否 FF 合入 `main`~~ → 已合入。
2. 主控：OrangePi 4 Pro（建议）vs Pi5。
3. 电池化学体系/容量；是否保留 3 kg 钢盘。
4. 重心：精确称重 vs 先用整机反应法。
5. TTS/STT provider。

## 本周就能做的 5 件事

1. ~~决定是否把 `codex/lamp-robot` 合入 `main`~~ → 已完成（阶段 0）。
2. ~~清磁盘，跑一遍 `pai-body` 回归，写 `docs/fork-notes.md`~~ → 已完成（阶段 0）。
3. ~~开始 `pai-sim`，跑通虚拟灯（阶段 1）~~ → 已完成（除 sim 等不到的 ring 回执，留到真机）。
4. 定主控 OrangePi 4 Pro，下第一单（舵机 + 适配板 + OrangePi 先买）。
5. 补买缺的小件（斜口钳、助焊剂、吸锡带、热缩管）；URT-2 暂缓。
