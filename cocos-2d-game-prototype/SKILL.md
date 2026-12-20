---
name: cocos-2d-game-prototype
description: "从零用纯代码（无外部贴图/音效）搭建 Cocos Creator 3.8 2D 休闲小游戏原型：组件分层骨架、代码生成背景/平台/棋子/UI、蓄力/抛物线/落点判定与中心连击计分、随步数收紧的难度曲线、蒙特卡洛仿真调参、横版对战打击感（攻击三段姿态、命中粒子、伤害飘字、连击标签、震屏、背景氛围）、无场景文件时手写 .scene 并挂载脚本组件、3.8.8 实测 API 踩坑记录。用于：做跳一跳/连连看/横版跳跃/对战/推箱子等 2D 原型、拆脚本分层、建模手感与落点规则、手写场景挂组件、对照开源 Cocos/TS 参考项目判断可移植部分。与其它技能分工：TypeScript API 规范与生命周期规则见 cocos-creator，组件作者规范与代码审查见 cocos-creator-dev，编辑器 MCP 操作/Android 出包/真机闪退排查见 cocos-creator-ops，预览热更/探针生效/截图 QA/白屏排障/端口探测见 cocos-creator-preview。"
---

# Cocos 2D 小游戏原型（代码驱动 + 手感建模）

覆盖在一台已安装 Cocos Creator 3.8.8 的机器上，把一个 2D 休闲小游戏从**工程骨架 → 手感建模 → 场景挂载**搭起来的流程。图形全部用 `Graphics` 代码生成，不依赖贴图资源。预览环节的连接、截图、热更生效与画面排障不在本技能范围。

## 环境前置

- 引擎版本：Cocos Creator **3.8.8**（路径与工程根换机器先核对，不要照抄）。
- Shell：PowerShell 5.1，固定坑位见 [references/engine-3.8-pitfalls.md](references/engine-3.8-pitfalls.md) 的「PowerShell 5.1 约束」。

## 工作流总览

1. **搭骨架**：按入口编排 / 配置 / 状态机 / 实体 / 流程 / UI / 工具的分层拆脚本，背景、平台、棋子、UI 都在入口组件 `onLoad` 里代码创建。分层约定与职责见 [references/architecture-and-scaffold.md](references/architecture-and-scaffold.md)。
2. **建模手感**：蓄力值到跳距的线性映射、抛物线 `4t(1-t)`、落点判定（落点范围 / 中心容差 / 连击）、随步数收紧的难度曲线；先用 Node 蒙特卡洛仿真定参数，再写进工程。见 [references/gameplay-model.md](references/gameplay-model.md)。
3. **做打击感（对战类）**：攻击三段姿态、命中粒子、伤害飘字、连击标签、震屏与背景氛围；视觉参数与平衡参数分离，改完跑仿真回归确认平衡未漂移。见 [references/combat-gamefeel.md](references/combat-gamefeel.md)。
4. **挂场景**：工程没有 `.scene` 时手写 `Main.scene`（Scene → Canvas → Camera → 入口节点），核对脚本 meta uuid 与场景压缩串匹配。写法与边界见 [references/architecture-and-scaffold.md](references/architecture-and-scaffold.md)。
5. **预览核对**：按 [references/gameplay-model.md](references/gameplay-model.md) 的落地验收清单核对玩法状态。连预览、截图、触发重新编译、探针确认新代码生效、白屏灰屏排障、端口探测，统一走 `cocos-creator-preview` 技能，本技能不重复这套流程。

## 参考导航

| 文档 | 何时读 |
| --- | --- |
| [references/architecture-and-scaffold.md](references/architecture-and-scaffold.md) | 拆脚本分层、代码生成节点、手写场景文件与 meta uuid 匹配时 |
| [references/gameplay-model.md](references/gameplay-model.md) | 做蓄力跳跃 / 落点判定 / 难度曲线 / 仿真调参 / 玩法验收清单时 |
| [references/combat-gamefeel.md](references/combat-gamefeel.md) | 做横版对战打击感：攻击三段姿态、命中粒子、伤害飘字、连击标签、震屏、背景氛围，且不破坏平衡时 |
| [references/engine-3.8-pitfalls.md](references/engine-3.8-pitfalls.md) | 遇到 Graphics / Color / 节点挂载 / 按钮命中 / 分辨率兜底等 3.8.8 实测问题时 |
| [references/external-reference-repos.md](references/external-reference-repos.md) | 找开源 Cocos/TS 对战或 2D 游戏参考项目、分级判断可移植部分与不搬的边界时 |

## 退出标准

交付前逐项确认：

- [ ] 脚本分层清晰，入口组件 `onLoad` 完成全部代码创建，无需手动拖拽节点引用。
- [ ] 蓄力、落点判定、中心命中、连击、坠落结算、重开在预览里逐项跑通并记录结论（预览操作走 `cocos-creator-preview`）。
- [ ] 对战类：命中特效、伤害飘字、连击标签、震屏、落地扬尘按触发时机出现；改表现后仿真回归的回合时长与伤害交换与基线一致。
- [ ] 控制台无未处理异常；未在目标环境验证过的部分明确标注，不写成「已验证」。
