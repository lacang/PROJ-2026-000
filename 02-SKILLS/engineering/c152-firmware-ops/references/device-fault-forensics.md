# C152 设备故障只读协查配方（模式 / 麦克风 / 黑屏 / 断网 / 充电）

用途：用户给出启动编号、会话编号、时间窗、固件 SHA，要求「只读协查」并按六类回报。全程不改配置、不重启、不放宽权限、不发付费调用。

## 0. 权限与安全边界（硬性）

- `ag` 账号读不到 Bridge 源码目录和服务日志；用**已有权限的服务账号**只读导出到 scratch，不 chmod、不放宽文件权限。
- 原文只落 `/opt/data/cache/scratch/`，不进对话。`msg` / `text` / `content` / `token` 类字段一律打码或不回传；`ev=dev` 的 `msg=` 是遥测事件名（`C152_BOOT` / `BUTTON_A` / `FACE_PERF` …）而非 ASR 正文，但先抽样 3–5 条确认再保留事件名。
- 不重启服务、不改配置、不改权限、不发起新的付费模型调用。

## 1. 三个日志源，别找错（关键）

1. `/var/log/xiaozhi-server/bridge.log` —— hermes-mcp 噪声，且含 token 行，**不是 C152 事件源，别回传原文**。
2. `journalctl -u c152-bridge.service -o short-iso` —— 结构化 key=value；bridge 侧会话生命周期（`session.ready` / `asr.final` / `tts.start` / `tts.end` / `turn.completed`）+ `mode.set` / `mode.updated` 回显。
3. **`/var/lib/c152-bridge/logs/bridge-events.log` —— 真正的设备遥测 obs 流（轮转 max_mb=5）**，模式切换、麦克风、黑屏、断网、启动编号全在这里。窗口内 journal 常看不到这些协议事件，别据此判「无事件」。导出：`ssh <priv> 'cat /var/lib/c152-bridge/logs/bridge-events.log' > scratch/c152_events.txt`，再本地 Python 解析。

## 2. 事件词汇表（key=value）

- 关联键：`ts=`（服务器毫秒）、`dts=`（设备）、`sid=`（会话）、`stm=`、`boot=`（启动编号）、`e2e_switch`。
- 方向：`ev=up` 设备发、`ev=down` bridge 回。`type=mode.set` ↔ `mode.updated`（成对、毫秒级确认）；`listen.mode.set` → `listen.accepted` → `listen.ready` → `listen.stopped`；`listen.error code=55000000`；`turn.completed`。
- 路由：`route=e2e|pipeline`，`e2e_switch from_mode= to_mode= e2e=0/1`。日志**没有 provider 字段**，实际路由到的 provider 名称无从回报，如实写「无此字段」。
- 设备遥测 `ev=dev msg=`：
  - `C152_BOOT fw=<编译时间串>`（是 `Dec_5_2026_00:11:02` 这类串，**不是 SHA**）
  - `C152_RESET reason=<n>_prev_up_s=<n>`（reason 11 = 冷启动/up_s=0，4 = 某类复位）
  - `FACE_INIT_ok=0/1`（0 = 屏幕初始化失败 = 黑屏直接证据）
  - `FACE_PERF_fps=<n>`（持续 2fps/8fps 且半帧渲染几十 ms = 掉帧）
  - `HB_rssi=.._ws=0/1_rdy=0/1_up_s=<n>`（`ws=0 rdy=0` 且紧跟新 `C152_BOOT` = 重启带重连，不是普通 WiFi 掉线；RSSI −45~−73 属正常）
  - `BUTTON_A_event=pressed_page=N_mic=0/1_bridge=1`、`DUPLEX_LISTEN_START/STOP`、`MIC_on/off`（与 bridge 侧 listen 事件毫秒对齐即本地采音一致）

## 3. 按启动编号 / 会话编号串联

- 启动编号命中数远大于会话编号时，说明该启动跨多会话；窗口内 `C152_BOOT` 条数 = 重启次数。
- 目标固件 SHA 通常 **0 命中**：bridge 只记 `fw=` 编译时间串，不记 SHA → 写「日志未记录，无法核对」，不要硬凑。
- `git -C /opt/c152-bridge rev-parse HEAD` 可能为空（非 git 仓库）；版本信息改用**入口文件 sha256sum** + `systemctl show ... -p ExecMainStartTimestamp -p NRestarts -p ActiveState`。
- 先确认之后有没有新启动 / 新会话 / Bridge 重启：日志末尾的 boot、sid、服务启动时间就是答案。

## 4. 六类逐项回报（用户常见要求）

1. **实际部署版本**：服务 ActiveState / ExecMainStartTimestamp / NRestarts / git（可能无）/ 入口文件 sha256。
2. **模型切换链路**：`mode.set` ↔ `mode.updated` 配对表（时间、模式、间隔、route）；provider 无字段就写「无此字段」。
3. **麦克风链路**：listen 链路 + `BUTTON_A` / `DUPLEX_LISTEN` / `MIC_on|off` 时间对齐；`listen.error` 单列。
4. **黑屏与重启**：`C152_BOOT` 时间线 + `FACE_INIT_ok=0` + `FACE_PERF` fps 分布；心跳 `ws=1 rdy=1` = 在线，是「反复重启 + 掉帧」而非死机。
5. **断网恢复**：`HB ws=0/rdy=0` 与下一次 boot 对齐 → 区分重启带重连 vs 普通重连；RSSI 正常则说明不是信号问题。
6. **充电数据**：bridge 无电池电流 / 温度 / 限流遥测 → 写「当前无此遥测」。**`grep -i "mA"` 会误命中 `max_mb`（实测 144 次全是它），别当电池电流**；不用 USB 输入电流替代电池充电电流。

## 5. 坑

- 日志缺口（断网 / 设备未启动期间）= **无法判断**，不要据此认定设备死机。
- 关键词计数必须抽 3–5 条样本确认是同一现象（与 `audit-report-evidence-discipline` 规则 14 一致）；`grep -i` 子串命中尤其容易假阳性。
- `msg=` 在 `ev=dev` 是遥测事件名，抽样确认后再保留；`text` / `content` / `token` 永不回传。
- 目标会话内没有任何协议事件时，含义是设备在线挂着、没交互，不是「协议链路丢失」。

## 6. 回报

- 脱敏表格：时间精确到毫秒（日志支持时），模式名/事件名保留，ID 截短 8 位。
- 完整报告落 workspace 文件（如 `03_Research/设备/`），chat 只给结论 + 关键表；查不到的项（provider、固件 SHA、充电遥测）如实标注，不用近似量填充。

## 7. 主动插桩：先刷带打点固件，再让用户操作一次（非只读）

现有遥测不足以定性（如「没震动 / 提示不全」没有对应事件）时，走插桩闭环：擦写一次带 `DEVLOG` 的固件 → 用户操作一轮 → 按启动编号在新 boot 的日志里定性。第 0 节「不重启/不改配置/不放宽权限/不付费调用」仍适用，唯一变化是刷 app 区（只写 `0x10000`、128KB 分段校验、须用户明确授权）。

- `DEVLOG(fmt, ...)` 是**双通道**：串口打印 + WSS `device.log` 控制消息上报到 `/var/lib/c152-bridge/logs/bridge-events.log`。用户操作后直接读服务器日志即可，不用挂串口守着。
- **用 boot 编号做分界**：新固件启动生成新 `boot=` 与 `C152_BOOT fw=<编译时间串>`（fw 是编译时间、不是 SHA）。统计打点只从新 boot 起算，否则会把旧版事件混进来。
- 真机感官问题的必备新增点：`pulse_haptic()` 因 `haptic_available=false` 提前 return 处打点（节流，如 1000ms）、手势分类后打点（类型/dx/dy/页面）、`drawBrainToast()` 里打点（brain/name/文字宽/框宽/x/right/y）。分别回答「底层根本没被调用」「用户动作没到代码」「绘制了但被圆屏裁掉」。
- 定性判据：打点缺失＝代码路径没走到；打点在但底层返回失败＝驱动/硬件层；绘制 right 超出圆屏可视区＝裁切。修法据此选，不要三处一起改。
- 打点日志落 `namespace ui` 内源文件时，`#include "../devlog.h"` 必须在 namespace 外，否则链接失败。
