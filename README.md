# 素序 · SuSuite

**开源永久免费的本地个人效率生态（1 个中枢 + 4 款轻助手）。**

🌐 **官网**：[https://wanglinwuying.github.io/SuSuite/](https://wanglinwuying.github.io/SuSuite/) · 🎨 **设计规范**：[DESIGN.md](DESIGN.md) · 📐 **联动协议**：[PROTOCOL.md](PROTOCOL.md)

素序面向每天在电脑前处理多件事、写长文、理资料的普通用户。全系数据只保存在你自己的电脑里，不要求登录账号，不设订阅付费，单装任意一款都轻盈顺手，装在一起后通过本机协议自动配合。

---

## 「1 + 4」产品家族

### 生态中枢

| 应用 | 矿物釉色 | 核心用途 | 下载 |
| --- | --- | --- | --- |
| **[素序工作台（Personal Workbench）](https://github.com/wangLinWuYing/personal-workbench)** | 靛青 `#2B5B78` | 把散落在电脑各处的文件夹、资料、应用和网页收拢成项目，点一次「继续工作」恢复现场；内置大众建项预设、跨天「下一站」车票、七日作品集（支持离线素瓷 HTML 汇报单与群聊纯文本周报）、25 分钟专注仪式与桌面窗口布局记忆 | [v0.16.0](https://github.com/wangLinWuYing/personal-workbench/releases/latest) |

### 四款 macOS 原生轻助手

| 应用 | 矿物釉色 | 核心用途 | 下载 |
| --- | --- | --- | --- |
| **[ClipStack](https://github.com/wangLinWuYing/ClipStack)** | 青金蓝 `#1D6FE2` | 剪贴板列表/卡片流双视图、截图离线提字（OCR）、**自动识别隐私一键打码**、箭头/批注/编号步骤圈、**3:4 & 2.35:1 社媒套壳与多图拼长图**、常用信息卡模板与 Touch ID 加密保险箱 | [v2.5.0](https://github.com/wangLinWuYing/ClipStack/releases/latest) |
| **[CalendarTodo](https://github.com/wangLinWuYing/CalendarTodo)** | 琥珀柿 `#DF6B27` | 屏幕边缘滑出的日程与待办侧边栏，内置农历/24节气/法定「休/班」、**近 3 工作日一键发约会空档**、**护盾入会防社死**、**群聊直贴纯文本日报**、剪贴板纪要拆清单与「素瓷日签」小组件 | [v3.5.0](https://github.com/wangLinWuYing/CalendarTodo/releases/latest) |
| **[MarkWrite（墨写）](https://github.com/wangLinWuYing/MarkWrite)** | 朱砂红 `#C83C2E` | 中文长文与写书工具，素瓷纸底与宋体切换、人物/设定/灵感资料卡、零 Git 时光机、**成稿体检一键修复**、**四色公众号排版（含外链转注与图注）**、**离线听稿校对**、小红书组图/金句签/完稿藏书票与四色封面 EPUB | [v4.8.0](https://github.com/wangLinWuYing/MarkWrite/releases/latest) |
| **[ActivityLogger（素时账本）](https://github.com/wangLinWuYing/ActivityLogger)** | 松烟青 `#1E8C76` | 不联网的个人时间与专注账本，**默认免权限去极客化专注视窗**、**黄金心流 2 小时时段发现**、52 周热力图、每日专注目标细进度条、4 张素瓷叙事复盘组图与脱敏温和周复盘 | [v3.5.0](https://github.com/wangLinWuYing/ActivityLogger/releases/latest) |

---

## 设计原则

1. **单品独立好用**：五款应用互不捆绑，只装其中任何一款都不会弹广告或强迫安装全家桶。
2. **默认简单，进阶留口**：首屏只保留日常高频功能与大白话说明，极客和开发者向的高级能力统一收纳在设置里的专家选项中。
3. **本机协作，隐私不越界**：跨应用联动全部在本机完成，没有额外后台守护进程；加密保险箱、阅后即焚记录和文稿正文绝不进入跨应用快照。
4. **开源永久免费**：全系采用 MIT 开源协议，永久免费使用。

---

## 首次打开提示（开源免费软件）

由于当前未购置商业开发者签名，macOS 首次打开可能提示「无法验证开发者」。在「应用程序」文件夹中**右键点击应用图标 → 选择「打开」**确认一次，之后即可正常双击启动。

<details>
<summary>开发者通道：通过 Homebrew 安装素序 1 + 4 全套应用</summary>

```bash
brew tap wangLinWuYing/tap
brew install --cask wangLinWuYing/tap/personal-workbench
brew install --cask wangLinWuYing/tap/clipstack
brew install --cask wangLinWuYing/tap/calendartodo
brew install --cask wangLinWuYing/tap/markwrite
brew install --cask wangLinWuYing/tap/activitylogger
```

</details>

---

## 文档导航

- [设计与文案规范（DESIGN.md）](DESIGN.md)
- [跨应用本地联动协议 v2.2（PROTOCOL.md）](PROTOCOL.md)
- [隐私与权限白皮书（PRIVACY.md）](PRIVACY.md)
- [真实场景案例馆（SHOWCASE.md）](SHOWCASE.md)
