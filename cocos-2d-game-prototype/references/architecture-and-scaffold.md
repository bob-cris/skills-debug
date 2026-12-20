# 工程骨架与代码生成节点

## 目录与职责分层

纯代码驱动的 2D 原型按职责拆成 9 类脚本，入口组件只做编排，实体与流程各自自治：

| 脚本角色 | 职责 | 关键约定 |
| --- | --- | --- |
| 入口编排（如 `GameBoot`） | 建世界/实体/UI、注册输入、状态机驱动、计分与重开 | 全部节点在 `onLoad` 代码创建；不暴露需拖拽的引用 |
| 配置（`GameConfig`） | 分辨率、跳距、蓄力时长、难度曲线、计分规则、配色 | 数值集中一处，便于仿真后回填 |
| 状态机（`GameState`） | 阶段枚举（等待/蓄力/跳跃/坠落）与事件名 | 阶段切换只改枚举，不散落布尔位 |
| 实体（`Player`/`Platform`） | 造型绘制、自身位移、落点判定 | 节点锚点与局部坐标约定写在类注释 |
| 流程（`Spawner`/`CameraFollow`） | 平台生成与回收、相机跟随 | 生成器只关心坐标/宽度/颜色，不画 UI |
| UI（`GameHUD`） | 分数、最高分、蓄力条、结束面板 | 回调由入口组件注入（`onRestart`），不反向引用入口 |
| 工具（`color`） | hex→Color、透明度处理 | 纯函数，不持有节点 |

## 代码生成节点的要点

- 一个节点上**只放一个渲染组件**（Graphics）；背景/色带复用同一 Graphics，避免双渲染组件叠加。
- 所有运行时要跑 `update`/`lateUpdate` 的节点，**必须 `setParent` 到场景里**；未挂载节点的生命周期回调不会执行（相机跟随节点漏挂是常见静默失败）。
- 输入监听 `input.on(...)` 与 `onDestroy` 里的 `input.off(...)` 成对，target 一致。
- 按钮要可命中：必须有 `UITransform` 并 `setContentSize`，再挂 `Button`；缺 UITransform 时触摸事件不会落在节点上。
- 背景坐标以设计分辨率中心为原点：`-designWidth/2, -designHeight/2` 起画。

## 手写 .scene（工程没有场景文件时）

场景是一个 JSON 数组，元素靠 `__id__` 互相引用。最小结构：

1. `cc.SceneAsset` → 指向 `cc.Scene`；
2. `cc.Scene` → `_children` 指向 Canvas 节点；
3. `Canvas` 节点：挂 `cc.UITransform`（内容尺寸 = 设计分辨率宽×高）、`cc.Canvas`（`_cameraComponent` 指向相机）、`cc.Widget`（四边对齐）；
4. `Camera` 节点：挂 `cc.Camera`；
5. 入口节点（如 `GameBoot`）：挂入口脚本组件。

### 脚本组件在场景里的类型串

场景组件 `"__type__"` 写的是**压缩后的脚本 uuid**（23 字符 base64 串），**不是**脚本 meta 里那种带横杠的原始 uuid。两者是同一 uuid 的两种编码。

- 脚本 meta：`<脚本>.ts.meta` 里的 `uuid`，形如 `3e44b60a-47a2-4f71-bfe2-cafa25f055d4`；
- 场景压缩串形如 `3e44bYKR6JPcb/iyvol8FXU`，是上面 uuid 的压缩编码；
- **易错方向**：不要把场景 `"__type__"` 改写成原始带横杠 uuid。写反方向后，引擎按原始 uuid 查不到类，预览报 `Can not find class '<原始uuid>'` / `Script "<uuid>" attached to "X" is missing or invalid` / 组件 `corrupted, removed`。

**压缩/解压算法（3.8.8 实测双向一致）**：

- 压缩：取 uuid 去横杠后的前 5 位 hex；剩余 hex 每 3 位一组，解析成 12 位数值，转两个 base64 字符（表 `A-Za-z0-9+/`）。
- 解压：反向，每 2 个 base64 字符还原 3 位 hex，再按 8-4-4-4-12 段拼回横杠 uuid。

确定性转换与 round-trip 校验用脚本，不要手算：

```bash
# 原始 uuid -> 压缩串；压缩串 -> 原始 uuid；--check 双向校验
node scripts/compress-uuid.mjs <原始uuid|压缩串>
node scripts/compress-uuid.mjs --check <原始uuid>
node scripts/compress-uuid.mjs --list <工程assets目录>   # 列出所有 .ts.meta 的 uuid->压缩串
```

拿不准是否匹配时，在编辑器层级管理器确认入口节点组件已挂上；脚本 `--check` 输出 `match: true` 即编码正确。

### 场景内首平台坐标约定

生成器生成后续平台按 `prevX + gap` 偏移；**首平台固定在原点**（`fixedWidth` 存在时不偏移），否则首平台会被随机间距推开，棋子初始站位悬空。

> 边界：这里指**工程从零没有场景文件**时手写一个最小场景。已存在且损坏的场景 JSON（`scene._load is not a function`、Error 1222/1223、`__id__` 引用断裂）不要手改修复，从备份恢复或在编辑器内重建，排障归 `cocos-creator-preview`。

## 场景文件与 meta 必备项

- 每个脚本/目录都有 `.meta`（首次打开编辑器自动生成）；脚本 uuid 被场景引用后，不要随意删 meta。
- 启动场景登记在 `settings/v2/packages/builder.json` 的 `general.startScene`（场景 uuid）。
