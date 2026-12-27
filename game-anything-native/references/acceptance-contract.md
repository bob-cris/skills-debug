# 验收清单契约与坑位

`ga verify <dir> --profile portfolio --level basic` 跑三套检查：**packageSafety**（提交目录不得含临时脚本/敏感路径）、**assets**（素材齐全、无外链缺失）、**player**（按 `ga.json` 的 `play.steps` 真实点击走通）。三套全绿才导出。

## `ga.json` 关键结构

```json
{
  "entry": "game/index.html",
  "genre": "arcade",
  "mode": "native",
  "i18n": { "locales": ["zh-CN", "en"] },
  "play": {
    "mode": "finite",
    "steps": [
      { "action": "click", "target": "[data-ga-ui=start]", "expect": { "text": "开始游戏" } },
      { "action": "gesture", "kind": "swipe", "direction": "right", "expect": { "text": "分数" } },
      { "action": "click", "target": "[data-ga-ui=again]", "expect": { "text": "游戏结束" } }
    ]
  }
}
```

- `play.mode`：`finite`（固定步数行程，最后一步 restart）或 `open`（由 player 按合法动作探索到终局）。
- 每步 `action`：`click`（`target` 为真实 CSS 选择器）、`press`（键盘）、`gesture`（`kind` 手势，如 `swipe`，带 `direction`）。
- `expect.text`：该步点击之后**必须可见**的文本；harness 会在点击前先记录已可见文本，点击后比对新增可见文本。
- 选择器约定：开始按钮 `[data-ga-ui="start"]`、再来一局 `[data-ga-ui="again"]`；渲染时给关键控件打 `data-ga-ui` 便于定位。

## `requirements.json`

```json
{
  "userWords": ["贪吃蛇", "分数", "步数", "最高分", "开始游戏", "游戏结束", "再来一局"],
  "frozen": true,
  "check": { "kind": "play" }
}
```

- `userWords`：界面必现关键词；`frozen: true` 表示交付内容冻结；`check.kind:"play"` 要求可玩路径通过。

## 必踩坑位（按出现频率）

### 1. `hidden` 属性被自身 CSS 的 `display` 覆盖

现象：player 首步 FAIL `Expected change already visible before input 0`。根因：开局遮罩盖住的 HUD、方向键文本仍被判可见；CSS 显式写了 `display:flex/block`，覆盖了 HTML `hidden` 属性默认的 UA `display:none`。

修复：
- 样式表加一条：`[hidden] { display: none !important; }`。
- 开局前应隐藏的 HUD、方向键栏，在 `opening` 状态下整体加 `hidden`；进入 `playing` 再去掉。
- 不要只靠遮罩层盖住来“隐藏”控件，被盖住的文本仍在可访问 DOM 里。

### 2. `expect` 文本必须是点击后新出现的

- 写进 `expect.text` 的文案，必须在该步点击前不可见、点击后可见；被遮罩盖住的 HUD 标签（如“分数”“步数”）不能当首步新文本。
- 文案语言要与验收 locale 对应；不同语言的 `expect` 可在离线路由 `locales` 里分别覆盖。
- finite 模式最后一步 restart 后，页面要恢复开局可见文本（开始按钮 + 开局遮罩标题），否则收尾判定找不到预期文本。

### 3. 临时调试脚本导致 packageSafety 失败

现象：`packageSafety` FAIL，信息含 `Process path`。根因：`.mjs/.js` 调试脚本（如 `debug.mjs`、`debug-verify.mjs`）留在被提交的游戏目录内。

修复：交付前把所有临时/调试脚本移出游戏目录；只保留 `game/` 内正式源码。

### 4. 动作按钮被规则变化重绘移除

离线/player 按固定 `target` 点击时，若按钮随当前合法动作只渲染合法项，规则一变按钮被移除，定位器找不到元素。

修复：动作按钮按**全量动作表**常驻（`allActions = kernel.def.actions()` 或规则层全量动作 id）；非法动作仅靠点击结果或 `inert` 控制，不从 DOM 移除。注意 `G.def` 不一定存在，原始动作表要从 `kernel.def` 取。

### 5. 外链/外部资源导致 assets 检查失败

离线交付要求 CSS/JS/文案/音效全部内联；`fetch` 外部 JSON、图片、音频在 `file://` 离线环境会失败。i18n 用内联文案表，音效用 WebAudio 合成。

## 验收命令

```powershell
# 基础验收（包安全 + 素材 + 可玩路径）
node node_modules\game-anything\harness\cli\ga.mjs verify snake --profile portfolio --level basic

# 本地预览试玩
node node_modules\game-anything\harness\cli\ga.mjs serve snake
```

verify 截图与 receipt 落在 `qa/shots/`；receipt 内含 buildDigest 与产物哈希，交付核对时可对照。
