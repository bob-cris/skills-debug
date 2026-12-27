# 离线路由与离线导出

`ga export` 会用离线 Chromium 在 desktop / phone 视口、逐 locale 跑通 **开始 → 终局 → 重来**，通过后才把脚本、样式、JSON、音频内联成单文件。路由写在 `qa/offline-route.json`（version 1）。纯点击模板若没把终局打穿，会在 ending 阶段超时。

## 路由字段

```json
{
  "version": 1,
  "start": [],
  "first": [
    { "click": "[data-ga-ui=start]" },
    { "gesture": { "kind": "swipe", "direction": "right" } }
  ],
  "firstState": { "source": "state", "path": ["turn"], "atLeast": 1 },
  "finish": [
    { "gesture": { "kind": "swipe", "direction": "up" } },
    { "click": "[data-ga-ui=again]" }
  ],
  "result": { "target": "#end h2", "text": "游戏结束" },
  "restart": [ { "click": "[data-ga-ui=again]" } ],
  "afterRestart": [],
  "restartFirst": [
    { "click": "[data-ga-ui=start]" },
    { "gesture": { "kind": "swipe", "direction": "right" } }
  ],
  "locales": {
    "en": { "result": { "target": "#end h2", "text": "Game Over" } }
  }
}
```

| 字段 | 含义 |
| --- | --- |
| `start` | 前置准备手势（可选，通常留空） |
| `first` | 起手：点开始按钮 + 第一个移动手势，进入 `playing` |
| `firstState` | 进入游戏后的状态断言：`source:"state"` 读规则层状态，`path` 为字段路径，`equals` / `atLeast` 给阈值 |
| `finish` | 打到终局的手势/点击序列；步数要足够长，确保真的撞到墙/自己进入 `ended` |
| `result` | 终局断言：`target` 选择器 + `text` 当前 locale 下可见的终局文案 |
| `restart` | 终局后点“再来一局”的手势 |
| `afterRestart` | 重启后、`restartFirst` 之前的附加手势（见下方坑位） |
| `restartFirst` | 回到开局遮罩后：点开始 + 第一个移动 |
| `locales` | 按语言覆盖 `result.text` 等文案，避免中英文文案串断言 |
| `seed` | 可选，固定随机种子便于复现终局 |

## restart 手势分工（必踩坑）

现象：离线导出在 restart 阶段超时（约 8s 定位不到元素）。根因：`afterRestart` 已经点过开始按钮进入游戏，`restartFirst` 又点了一次**已隐藏**的开始按钮，定位器等不到元素。

实测可用分工：
- `afterRestart: []`（留空数组）。
- `restartFirst` 负责「点开始按钮 + 第一个移动手势」。
- 不要在 `afterRestart` 和 `restartFirst` 里重复点开始按钮。

若游戏重启后**不回**开始遮罩（直接再来一局），则 `restartFirst` 只放首个移动手势，不要再点开始按钮。

## 其它坑位

- 每个 `click.target` 必须是页面上真实存在的选择器；按钮常驻全量动作表（见 `acceptance-contract.md` 第 4 条），避免规则变化后按钮被移除。
- `result.text` 必须是当前 locale 终局可见文案；多语言用 `locales` 覆盖，不要指望一套文案通吃。
- 长轮次游戏纯点击难以稳定打到终局：`finish` 序列要按真实可赢路径写足，必要时固定 `seed` 缩小随机性。
- ZIP 格式依赖系统 `zip` 命令；Windows 缺命令时报 `spawnSync zip ENOENT`。改用 `--format html` 单文件即可。

## 导出命令

```powershell
node node_modules\game-anything\harness\cli\ga.mjs export snake --format html `
  --out snake-snake.html --evidence-dir snake/qa/shots
```

- `--out`：产物单文件路径；`--evidence-dir`：截图与 receipt 目录。
- 导出通过后，产物为内联单文件：CSS/JS 全部打包进文件，数据与音频内联，无外部 `http(s)://` 依赖，可 `file://` 离线打开。
- receipt（`qa/shots/<产物名>.receipt.json`）含 buildDigest 与产物 sha256，交付核对时对照；产物可再用文件上传工具取下载链接。

## 交付前自检

- 离线单文件里搜不到 `http://` / `https://` 外链（CDN 域名除外）。
- 单文件能在手机浏览器直接打开：开始 → 操作 → 终局 → 重来闭环走通。
- 若还要装成安卓 APK，走 `html-game-apk` 技能套壳；本技能只交付 HTML。
