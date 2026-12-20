# lamp-robot fork notes

Fork: `Doomking/lamp-robot`（自用）。上游：`autonomous-ai/lampOS`。
baseline: `main` = `upstream/main` + 本 fork 的补丁（线性历史，无合并提交）。

## 分支与标签

| 名字 | 说明 |
|---|---|
| `main` | 上游 + 本 fork 的补丁。默认分支。 |
| `codex/lamp-robot` | 工作分支，与 `main` 同一提交（合入 `main` 后由它 fast-forward）。 |
| `archive/origin-main-40fce18cd9`、`archive/lelamp-integration-2ad64d908a` | 旧的 LeLamp 路线存档（历史）。 |
| `codex/lelamp-integration` | 旧 LeLamp 补丁（中文人格、battery_daemon 等）的存档分支，不再维护。 |

## 三个补丁（都在 env 开关后面；不设 = 上游逐字节原样）

| # | 提交 | crate / 文件 | env | 不设时（= 上游） |
|---|---|---|---|---|
| 1 | `c7ec0502ed` voice: LAMP_LOOK_PHRASES | `pai-voice`：`speak_up.rs`、`look_at_once.rs` | `LAMP_LOOK_PHRASES="我看看\|让我看看\|我看一下"` | 上游英文 look-opening 表 |
| 2 | `2f60fcfe2b` body: …CLIP_MM / LOOK_MM… | `pai-body`：`cog.rs`、`body.rs` | `LAMP_CLIP_MM`、`LAMP_LOOK_MM` | 写死的 `22.0` / `16.0` mm（V1 估计值） |
| 3 | `2f60fcfe2b` body: …FOLD_BOUND_MM / LEAN_JSON | `pai-body`：`cog.rs`、`body.rs` | `LAMP_FOLD_BOUND_MM`、`LAMP_LEAN_JSON` | 相对折叠边界；内置的 V1 几何 `deploy/lamp-4ace/lean-first-software.json` |

**补丁 1 — `LAMP_LOOK_PHRASES`**：`|` 分隔的中文"将要看"开场短语。是回答开头的**前缀**、且紧跟着闭合标点（英文标点 + `。！，；：、`）才算；后面还有别的字不算（守上游 #1712）。`look_at_once` 丢掉这些中文标点而不是念出来。

**补丁 2 — `LAMP_CLIP_MM` / `LAMP_LOOK_MM`**：倾倒上限（录制的动作与被命令的动作）与后仰上限（灯自己发起的看人/情绪动作），单位 mm。

**补丁 3 — `LAMP_FOLD_BOUND_MM` / `LAMP_LEAN_JSON`**：
- 折叠边界改为绝对值（上游是相对值："找到的位置与折叠位取更远者 + 余量"，灯被发现是歪的时会拒绝一次物理上安全的直折）。
- `LAMP_LEAN_JSON` 用本灯自己的 `lamp-lean` 几何 JSON 取代 V1 内置模型。

**约定**：`LAMP_CLIP_MM` / `LAMP_LOOK_MM` / `LAMP_FOLD_BOUND_MM` / `LAMP_LEAN_JSON` 设了但值非法（非正有限数、文件读不了或解析失败）→ 首次使用时 **panic**，绝不静默回退到 V1。

这些 env 写在 `/etc/pai/body/lamp.env`（`pai-body.service` 的 `EnvironmentFile`），和上游的 `BODY_POSES` 在同一文件里。`LAMP_LOOK_PHRASES` 属于 voice，放在 voice 的 unit 环境里。

## 测试基线（macOS，2026-12-19，`f46332d7b8` + 3 个补丁 + 文档提交）

（提交哈希是 rebase 到 `f46332d7b8` 之后的；每次 rebase 都会变，看提交标题为准。）

构建环境：`TMPDIR=/tmp CARGO_INCREMENTAL=0`（macOS 默认 TMPDIR 让 Unix socket 路径超长；incremental 曾吃满磁盘）。

| 命令 | 结果 |
|---|---|
| `cargo test -p pai-body` | lib **871 passed / 0 failed / 1 ignored**；另有 57、2、10、3、1、1、125 各集成测试二进制全绿 |
| `cargo test -p pai-voice speak_up` | **8 passed** |
| `cargo test -p pai-voice look_at_once` | **6 passed** |
| `cargo test -p pai-voice`（全量） | 在 `9be43a19e9` 上 9329 条中 **261 条失败**，集中在 `second_provider` / `services` / `tools`，时序敏感；**纯净上游上同样失败**，不是 fork 引入的回归，别当门槛（`f46332d7b8` 上未重跑全量） |
| `cargo fmt --all --check` | 通过 |

## 同步上游

```sh
git fetch upstream
git checkout codex/lamp-robot
git rebase upstream/main
# 冲突时以上游为主：git checkout --ours <file>; git add <file>; git rebase --continue
cd os
TMPDIR=/tmp CARGO_INCREMENTAL=0 cargo test -p pai-body
TMPDIR=/tmp CARGO_INCREMENTAL=0 cargo test -p pai-voice speak_up
TMPDIR=/tmp CARGO_INCREMENTAL=0 cargo test -p pai-voice look_at_once
cd ..
git checkout main && git merge --ff-only codex/lamp-robot
git push origin main codex/lamp-robot
```

- 节奏：按里程碑（每阶段收尾）同步一次，不逐日跟。
- 同步后复核：env 不设时仍等于上游；3 个补丁仍能编译、测试仍绿。
- 需要挪数值 / 新加开关时，也照这个样式：env 门控、默认走上游、设了非法值就 panic。

## 相关文件

- `docs/ROADMAP.md` — 分阶段实施路线图（阶段 0–7）。
- `docs/stage1-notes.md` — 阶段 1：虚拟灯实测记录、patch 验证矩阵、`prepare-unplug` 在 sim 里缺 ring 回执的原因。
- `docs/robot/ROBOT.zh.md` — 中文人格草稿（阶段 5 装成 `/etc/pai/ROBOT.md`）。
- `os/docs/lean.md`、`os/docs/body.md`「Not tipping over」— 防倾倒模型与要测的量。
- `os/docs/unplug.md` — 上游的"准备拔电"折叠流程（阶段 4 要复用的落点）。
- `os/docs/simulator-lamp.md` — 虚拟灯 `pai-sim`（阶段 1）。
