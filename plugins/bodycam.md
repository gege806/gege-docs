---
layout: default
title: "格格执法记录仪"
---

# 格格执法记录仪

AXON Body 4 风格执法记录仪：右上角录制 HUD、左下角工业风机身 UI，支持 ESX / QBCore / QBXCore 自动检测，对接 OX 背包物品 `bodycam`。

## 功能概览

- 背包使用 `bodycam` 物品，或管理员命令开关录制
- 右上角 HUD：REC、型号、频道、职级姓名警号、部门、实时日期时间、Axon Logo
- 左下角机身 UI：深灰工业风外观，屏幕显示 `REC` / `READY`，状态灯红/绿
- 点击音 + 录制中定时标记音（可关）
- 开枪自动开启（需持物品，可命令关闭该功能）
- 倒地自动关闭并提示上传
- HUD 与机身可分别拖拽保存位置（本地记忆）
- 录制中按 **Alt** 调出鼠标，点机身右侧电源键关闭；再按 **Alt** 或 **ESC** 收起鼠标

## 安装与依赖

1. 将资源文件夹命名为 **`bodycam`** 放入 `resources`。
2. 依赖：`ox_lib`、`ox_inventory`，以及 `qb-core` / `qbx-core` / `es_extended` 之一。
3. `server.cfg` 示例顺序：`ox_lib` → 框架 → `ox_inventory` → `bodycam`。
4. 在 `ox_inventory/data/items.lua` 增加物品 `bodycam`，图片 `bodycam.png` 放到 `ox_inventory/web/images/`。

物品需指向格格插件（**服务端** export）：

```lua
['bodycam'] = {
    label = '执法记录仪',
    weight = 300,
    stack = false,
    close = true,
    consume = 0,
    description = 'AXON Body 4 执法记录仪，使用后开启/关闭录制。',
    server = { export = 'bodycam.bodycam' },
},
```

若服务器仍配置为其他警察插件的 `bodycam` export，请改成上表，否则背包点击不会打开本插件。

## 玩家怎么用

| 操作 | 说明 |
|------|------|
| 背包点「执法记录仪」 | 开启 / 关闭录制（与切换命令相同） |
| **Alt**（可在按键绑定里改） | 录制中：第一次出现鼠标，可点机身电源键关机；再按 **Alt** 或 **ESC** 收起鼠标 |
| `/bodycamon` / `/bodycamoff` / `/bodycamtoggle` | 开、关、切换 |
| `/bodycammove` | 拖动 **HUD** 和 **机身** 到合适位置，松手保存 |
| `/bodycamresetui` | 恢复默认位置 |
| `/setbadge 警号` | 设置显示警号（字母数字，长度见配置） |
| `/bodycamgunshot` | 开关「开枪自动录」 |
| `/myinfo` | 查看职业、警号、录制与枪声检测状态 |

职级一行若出现英文带下划线（如 `senior_detective`），是框架职级内部名；要在 HUD 显示中文，请在 `config.lua` 的部门/职业翻译里改对应职业的显示名，或在框架职业配置里改职级 **label**。

## 配置说明（改 config.lua）

修改后执行 `ensure bodycam` 或重启资源。

**框架**：`Config.Core = 'auto'` 自动检测；也可写死 `QBCore` / `ESX` / `QBXCore`。

**物品**：`Config.Item.Name` 须与 OX 物品名一致（默认 `bodycam`）；`RequireItem = false` 可不背包也能用（仍受职业限制）。

**音效**：`Config.Bodycam.Sounds` 下可开关开始/结束、点击、标记音；`Marker.interval` 为标记间隔（毫秒）。关闭某项设 `enabled = false`。

**机身与 Alt**：`Config.UI.Device.Enabled` 控制是否显示机身；`Interaction.Enabled` 控制 Alt 点电源；`Interaction.Key` 默认左 Alt；`PowerButton` 为电源热区相对机身图的百分比，对不准电源键时可微调 `left` / `top` / `width` / `height`。

**位置**：`Config.UI.Drag.Default` 为 HUD 默认右上角偏移；`Config.UI.Device.Default` 为机身默认左下角偏移。

**权限**：`Config.AllowedJobs` 里为 `true` 的职业可用；部门显示用 `DepartmentLabels` 或 `JobTranslations`。

**枪声**：`Config.Gunshot.EnableAutoActivate`；`GunshotCooldown` 仅限制枪声触发频率，与开关冷却无关。

**其它**：`Config.Extras.Cooldown` 为开关冷却（**0 表示不限制**）；`AutoDisableOnDeath` 倒地关录制；`DebugMode` 控制台调试。

## 常见问题

| 现象 | 处理 |
|------|------|
| 背包点了没反应 | 检查 `items.lua` 是否为 `server.export = 'bodycam.bodycam'`，资源名是否为 `bodycam` |
| Alt 关不掉鼠标 | 使用最新版：再按 **Alt** 或 **ESC**（焦点在界面时由网页接收按键） |
| 点电源误挥拳 / 晃视角 | 使用最新版；录制中操作模式会锁定攻击与视角 |
| HUD 职级是英文代码 | 改框架职级 label 或本插件部门/职业中文配置 |
| 位置乱了 | `/bodycamresetui` |
| 没权限 / 没物品 | 改 `AllowedJobs` 或发放 `bodycam` 物品 |

## 更新日志

### v1.4.2（当前）

- 工业风机身 UI 图片与屏幕/指示灯对齐
- 点击音、录制标记音
- OX 背包服务端 `bodycam.bodycam` 对接
- Alt 切换鼠标 + 机身电源键关闭（无黄色辅助框）
- 开关冷却可设为 0；电源键关闭不再吃冷却
- 修复职级为数字时的脚本报错

### v1.4.1

- 安装用 OX 物品片段改为注释块，避免上传语法报错

### v1.4.0

- AXON Body 4 HUD 重构；拖拽 HUD；多框架与 OX 物品检测增强

## 技术支持

格格 QQ：2095857316 · 售后群：492683667
