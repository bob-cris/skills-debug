---
name: game-anything-native
description: "在本机 Game-Anything（GA, HKUDS game-anything）harness 下用 native 模式从零做一个可玩 HTML 游戏：规则层与视图层分离、接 GA kernel、写验收清单与离线路由，跑通 ga verify 基础验收并 ga export 导出离线单文件 HTML。用于：用户要求‘用 Game-Anything / GA 重做/做一个游戏’、要按 GA 契约交付可玩工程、跑 harness 验收、导出离线 HTML 或排查 verify/export 失败。与 html-game-apk（HTML 打包安卓壳）、web-2d-game（手写纯代码 2D 网页游戏）分工：本技能负责 harness 工程结构、规则/视图拆分、验收路由与离线导出，不负责 APK 套壳，也不替代通用网页游戏写法。"
---

# Game-Anything native 模式：做游戏 → 验收 → 离线导出

本机实测 harness：Game-Anything v0.1.4。工作区根与 CLI 路径见 `references/project-layout.md` 顶部（换机器先核对）。整体流程：**初始化工程 → 纯规则层 → 视图层接 kernel → 写清单与离线路由 → serve 试玩 → verify 验收 → export 离线单文件**。

## 标准流程

1. **初始化工程**：`ga start <dir> "<用户原话>" --mode native`。该命令只生成 `ga.json` / `requirements.json` / `production/flow.json` 状态清单，**不生成游戏代码**，代码由你自己写。
2. **纯规则层 `game/rules.js`**：只描述状态 `S` 与规则，不碰 DOM、时钟、`Math.random`。导出 `window.GAME_RULES`，提供 `init(seed, tools)`、`status(S)`、`actions(S)`、`apply(S,a,tools)`、`progress(S)`，可选 `tags/phase/env`。随机数一律用 kernel 传入的 `tools.rand / tools.int / tools.pick / tools.chance`。
3. **视图层 `game/main.js`**：`const K = window.GAKernel(GAME_RULES); const api = K.api;`，启动后 `window.__GA__ = api`（harness 的 `gameReady` 要求 `__GA__.version === 1`）。帧/定时器驱动 `api.step('tick')`；转向等动作 `api.step(id)`；渲染、HUD、遮罩、输入（键盘 / 触摸滑动 / 屏幕按钮）都在这一层。
4. **清单与路由**：补全 `ga.json`（entry/genre/i18n/play.steps）、`requirements.json`（`userWords`、`frozen:true`、`check.kind:"play"`）、`qa/offline-route.json`、`RUN.md`、`LICENSE`。字段与必填项见 `references/acceptance-contract.md`。
5. **本地试玩**：`ga serve <dir>`，在浏览器里走通开始 → 操作 → 终局 → 重来。
6. **基础验收**：`ga verify <dir> --profile portfolio --level basic`。包安全、素材、可玩路径三套全绿才进入导出。
7. **离线导出**：`ga export <dir> --format html --out <name>.html --evidence-dir <qa/shots>`。导出会用离线 Chromium 在 desktop/phone 视口逐 locale 跑完整路由，通过后才把脚本/样式/数据内联成单文件。

## 关键约束（实测踩坑）

- **开局前隐藏的控件必须真正移出可访问 DOM**：CSS 里显式写了 `display:flex/block` 会覆盖 UA 的 `[hidden]{display:none}`；样式里加 `[hidden]{display:none !important;}`，否则被盖住的 HUD/按钮仍被验收判为可见。详见 `references/acceptance-contract.md`。
- **`play.steps` 的 `expect` 必须是该步点击之后才新出现、点击前不可见的可见文本**；被开局遮罩盖住的 HUD 标签不算新文本。finite 模式最后一步 restart 后要恢复开局可见文本。
- **离线路由 restart 手势不要重复点开始按钮**：若重启回到开始遮罩，`afterRestart` 置空数组，`restartFirst` 负责「点开始 + 第一个移动手势」。详见 `references/offline-route.md`。
- **离线单文件不要依赖外部文件**：i18n 文案、音效在工程内联成表 / WebAudio 合成；`fetch` 外部 JSON/音频在 `file://` 离线环境会失败。
- **临时调试脚本（`.mjs/.js`）必须移出被提交的游戏目录**，否则 packageSafety 以 "Process path" 失败。
- 动作按钮建议按全量动作表常驻；非法动作只靠结果控制，不要在规则变化时把按钮从 DOM 移除，避免离线定位器找不到元素。

## 资源导航

- `references/project-layout.md`：工程目录骨架、各文件职责、kernel 接入点、规则层状态与视图层定时器模型、本机 CLI/包路径（换机器核对）。
- `references/acceptance-contract.md`：`ga.json` / `requirements.json` / `play.steps` 字段契约，`hidden` 覆盖、`expect` 可见性、包安全等验收坑位。
- `references/offline-route.md`：`qa/offline-route.json` 各段手势结构、`firstState` 断言、restart/afterRestart/restartFirst 分工、导出命令与内联打包行为。
