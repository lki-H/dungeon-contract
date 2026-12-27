# 项目演示

本页展示游戏界面与 Web 控制流程。源码启动见[后端快速开始](backend-quickstart.md)与[完整Demo](full-demo.md)。

## 画面索引

| 画面 | 来源与用途 |
| --- | --- |
| [游侠战斗与HUD](media/gameplay-ranger.png) | 2026-11-09源码／二进制绑定UI探针场景，展示镜头、武器与HUD；不是联机通关截图 |
| [工匠战斗与HUD](media/gameplay-runesmith.png) | 同批UI探针，展示工匠状态与技能布局；不是多人验收记录 |
| [Web控制页](media/web-control.png) | 本次临时库浏览器验证，展示业务操作与回执 |
| [Web管理页](media/web-admin.png) | 本次临时库浏览器验证，展示管理权限与状态查询 |

公开图片遮蔽凭据、token和真实玩家信息。自动场景、临时测试账号与真人操作分别标明，不用模型画面替代真人联机证据。

## 实际Web控制过程录屏

[观看／下载2分29秒录屏](media/backend-control-demo.webm)。录屏来自本轮真实浏览器与独立临时Go／MySQL／Redis环境，展示登录、任务选择、房间准备／退出及状态查询，无解说，保留操作等待。它不是Unity战斗、整局通关或多人联机录像。没有将静态截图拼接成假战斗过程；测试身份在临时环境清理后失效。具体检查见[Web验证](browser-validation.md)。

## 操作与源码入口

1. 按[启动指南](backend-quickstart.md)启动服务，使用本机测试账号登录控制页。
2. 在作战预览选择任务，进入小队页创建房间、准备或退出，并在作战页查询状态。
3. 要体验 Unity 战斗，先按[完整游戏构建](full-demo.md)准备同版本客户端，再依照[玩家指南](../game-demo/v8-player-guide.md)开始练习或正式作战。

服务端流程见[匹配与入局](../../backend/internal/pve/matchmaking/service.go)、[权威事实与回执](../../backend/internal/pve/gameplay/frame.go)和[奖励结算](../../backend/internal/pve/settlement/service.go)。
