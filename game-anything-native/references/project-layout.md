# 工程结构与 kernel 接入

> 本机路径是 Windows 实测位置；换机器先按 `ga start` 实际落地目录核对，CLI 用法以 `node ga.mjs --help` 为准。

## 本机环境（已实测，换机器核对）

- 工作区根：`C:\Users\Administrator\DoubaoWork\game-anything`
- harness 包：`game-anything` v0.1.4（`node_modules\game-anything`）
- CLI（PowerShell；本机 Bash 被禁用）：
  ```powershell
  node node_modules\game-anything\harness\cli\ga.mjs <command> <dir> [options]
  ```
- 实测示例工程：`snake\`（贪吃蛇，竖屏手机版）。
- 基础工具链：Node 22；本技能不依赖 JDK/Android SDK（那是 `html-game-apk` 出包才用）。

## 目录骨架（harness bridge 扁平结构）

```text
<dir>/
├── ga.json                 # 入口、类型、i18n、play.steps 验收清单
├── requirements.json       # userWords / frozen / check.play 声明
├── LICENSE
├── RUN.md                  # 如何运行、操作方式、边界
├── game/
│   ├── index.html          # 画面骨架：棋盘、HUD、开始/结束遮罩、方向键、i18n 钩子
│   ├── main.js             # 视图层：渲染、定时器、输入、挂载 __GA__
│   ├── rules.js            # 纯规则层：状态 S + 规则函数，不碰 DOM/时钟/随机
│   ├── ga-kernel.js        # 把纯规则包装成 window.__GA__ 标准 api
│   ├── i18n.js             # 中英文案表（内联，离线可用）
│   ├── audio.js           # WebAudio 音效合成（内联，无外部音频文件）
│   └── style.css
├── qa/
│   ├── offline-route.json  # 离线验收手势路由
│   └── shots/              # verify/export 截图与 receipt.json
├── production/flow.json
└── design/                 # 设计说明（可选）
```

## 规则层 `game/rules.js`（纯函数、可单测）

只描述状态 `S` 与状态转移，禁止访问 `document`、`window.setInterval`、`Math.random`。

- `init(seed, tools)`：初始状态；需要随机时用 `tools.rand / tools.int / tools.pick / tools.chance`。
- `status(S)`：`"opening" | "playing" | "ended"`（对应 harness 判定）。
- `actions(S)`：当前合法动作 id 列表。
- `apply(S, a, tools)`：返回新状态（不可变或原地改均可，但要能被 `snapshot/restore` 还原）。
- `progress(S)`：`{value, max}`，进度用于验收。
- 可选：`tags(S)`（动作标签）、`phase(S)`、`env`。

贪吃蛇实测模型（参考）：棋盘 15 列 × 20 行；蛇初始三格朝右；动作 `up/down/left/right`（禁止 180° 掉头）+ `tick`（前进一步）；`score` 分数、`steps` 走过格数、`food` 吃到数量；最高分由视图层用 `localStorage` 持久化（规则层不碰存储）。

## kernel 包装 `game/ga-kernel.js`

`GAKernel(R)` 返回 `api`，满足 harness `gameReady` 判定：`api.version === 1`。api 至少包含：

| 方法 | 作用 |
| --- | --- |
| `api.reset()` | 重置到初始状态（可带 seed） |
| `api.state()` | 当前状态快照（纯数据，可序列化） |
| `api.status()` | opening / playing / ended |
| `api.legalActions()` | 当前合法动作 |
| `api.step(id)` | 执行一个动作（转向入队，或 `tick` 推进一帧） |
| `api.progress()` | 进度 `{value, max}` |
| `api.snapshot()` / `api.restore(snap)` | 状态存档/还原（离线验收重放用） |
| `api.actionTags(id)` | 动作标签（可选） |
| `api.phase()` | 当前阶段（可选） |

视图层启动后必须把 api 挂到全局：`window.__GA__ = api`。

## 视图层 `game/main.js`

- 帧循环：`setInterval` 按难度节拍调 `api.step('tick')`；转向动作通过 `api.step(dir)` 入队，下一 tick 消费。
- 输入三选一或组合：键盘方向键、触摸滑动（记录起点/终点位移判方向）、屏幕方向键按钮。
- 渲染：读 `api.state()` 重绘画板/网格；HUD 显示分数、步数、最高分；开局遮罩、结束遮罩按 `api.status()` 切换。
- 持久化：最高分等用 `localStorage`，规则层不参与。
- 文案：从 `i18n.js` 按当前语言取；`audio.js` 用 WebAudio 合成吃豆/结束/转向音，不加载外部音频文件。

## 常见落地边界

- native 模式允许自选引擎/文件/画面/声音/操作；kernel 是可选接口，但接了 `__GA__` 才能被 harness 验收与离线重放。
- 规则层与视图层分离的好处：验收路由能直接按状态断言（`firstState` 读 state 路径），不必靠猜画面。
- 不要在 `rules.js` 里读 `navigator`、`localStorage`、`Date.now()`；这些放视图层。
