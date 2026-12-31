# 素序 · SuSuite 跨应用本地联动协议规范（v2.2）

本规范定义「素序 · SuSuite（1 + 4）」旗下 **素序工作台（Personal Workbench）** 与 **ClipStack、CalendarTodo、MarkWrite、ActivityLogger** 五款本地应用之间的轻量本地通信契约。所有通道均基于系统原生本地能力实现，**零云端依赖、零隐私上传、零额外后台常驻守护进程**。

---

## 0. v2 核心升级（1 + 4 生态合体）

相较于 v1（仅覆盖四款原生 Swift 应用），v2 正式将 **素序工作台（Personal Workbench）** 接入生态中枢：
1. 新增 `suworkbench://` URL Scheme，支持从任意兄弟应用直达指定项目首页、车票或七日作品集。
2. 新增 `com.wanglinwuying.suite.project.activated` 本地广播：在工作台点击「继续工作」或切换项目时，通知已安装的兄弟应用自动同步当前项目上下文（专注归类、素材分组或写作目录）。
3. 打通工作台与四件套的双向直达：
   - 工作台「七日作品集 / 汇总与交接」导出 Markdown 后，可直接通过 `markwrite://open` 在墨写中润色与排版；
   - 工作台「下一站」车票与待办可一键发送至 `calendartodo://add` 进入系统日程/提醒与番茄钟；
   - 工作台可直接唤起 `clipstack://open` 或 `activitylogger://dashboard` 查看对应素材与时间账本。

---

## 1. URL Scheme 矩阵（点对点动作调用）

### 1.1 `suworkbench://`（入站路由 · 规划中；出站与实时广播已全量上线）
> 说明：素序工作台现已正式上线**出站联动**（`open_suite_url` 直达四款原生助手）、**只读汇总**（`read_suite_digest` 汇总素时账本与墨写脱敏摘要至七日作品集）、**脱敏快照**（`com.wanglinwuying.personal-workbench/widget-snapshot.json`）以及**实时项目切换广播**（`com.wanglinwuying.suite.project.activated` 已全量打通 ActivityLogger / ClipStack / CalendarTodo）；下方 `suworkbench://` 外部入站 URL 路由作为后续迭代能力预留。
| URL | 说明 | 参数 |
| --- | --- | --- |
| `suworkbench://home` | 打开并前置素序工作台首页 | 无 |
| `suworkbench://project?id=<id>&name=<name>` | 切换到指定项目首页（不自动启动外部应用） | `id` 或 `name`（二选一） |
| `suworkbench://resume?id=<id>` | 触发指定项目的「继续工作」流程 | `id`（必填） |
| `suworkbench://ticket?id=<id>` | 打开指定项目的「下一站」待办车票 | `id`（可选，默认当前项目） |
| `suworkbench://folio` | 打开「七日作品集」选编视图 | 无 |
| `suworkbench://note?project=<name>&text=<content>` | 打开快速笔记并预填项目与正文 | `project`、`text`（均可选） |

### 1.2 `clipstack://`
| URL | 说明 | 参数 |
| --- | --- | --- |
| `clipstack://open` | 打开双栏历史管理窗口 | 无 |
| `clipstack://quick` | 切换快速粘贴浮窗 | 无 |
| `clipstack://search?q=...` | 打开历史并搜索关键词 | `q` / `query` |
| `clipstack://copy?id=<UUID>` | 静默复制指定非加密条目 | `id` |
| `clipstack://paste-next` | 粘贴栈出栈粘贴下一条 | 无 |
| `clipstack://pause?minutes=30` | 进入隐身暂停监听模式 | `minutes`（可选，省略表示手动恢复前一直暂停） |
| `clipstack://resume` | 恢复剪贴板监听 | 无 |
| `clipstack://save-snippet?text=...&alias=...&group=...` | 保存一段文本为常用信息卡 / 短语 | `text`（必填），`alias`、`group`（可选） |
| `clipstack://insights` / `clipstack://settings` | 打开洞察 / 设置窗口 | 无 |

### 1.3 `calendartodo://`
| URL | 说明 | 参数 |
| --- | --- | --- |
| `calendartodo://today` / `upcoming` / `todos` | 打开面板并切到指定分页 | 无 |
| `calendartodo://insights` / `settings` | 打开 7 天时间洞察 / 设置 | 无 |
| `calendartodo://add?title=...` | 新增待办并运行中文/英文时间与优先级解析 | `title` 或 `text` |
| `calendartodo://toggle?id=<UUID>` | 勾选/取消完成指定待办 | `id` |
| `calendartodo://focus?id=<UUID>&minutes=25` | 对指定待办开启专注番茄钟 | `id`，`minutes`（1–120，默认 25） |

### 1.4 `markwrite://`
| URL | 说明 | 参数 |
| --- | --- | --- |
| `markwrite://open?path=<absPath>&line=<N>` | 在墨写中打开指定 Markdown 文件或目录（可选定位行号） | `path`（支持 `~` 展开），`line`（可选，1-based） |
| `markwrite://append?text=<content>&image=<absPath>&file=<absPath>&source=<app>` | 向指定文件或当前工作区 `素材收集.md` 追加带时间戳的素材块并打开；传 `image` 时自动落盘至 `assets/` | `text` 与 `image` 至少提供一个；`file`、`source` 可选 |
| `markwrite://card?kind=<类型>&title=<标题>&body=<内容>` | 直接将外部摘录存为墨写侧栏「创作者资料卡」（人物 / 设定 / 灵感），不污染正文目录（v2.2 新增） | `kind`（默认 `灵感`）、`title`、`body` |
| `markwrite://focus?enabled=1` | 切换当前活动窗口的专注模式 | `enabled`（`1`/`true` 或 `0`/`false`，省略则切换） |

### 1.5 `activitylogger://`
| URL | 说明 | 参数 |
| --- | --- | --- |
| `activitylogger://dashboard` | 打开并前置「素时账本 / 活动中心」窗口 | 无 |
| `activitylogger://log?project=<name>&minutes=<N>&note=<text>` | 向本地加密账本写入一笔项目用时记录 | `project`（1–80 字符），`minutes`（0–1440，默认 0），`note`（可选，≤ 4000 字符） |
| `activitylogger://preset?mode=writer\|office\|quiet` | 应用素序一键场景联动套餐并广播至所有运行中的兄弟应用（v2.1 新增） | `mode`：`writer`（写作者套餐）、`office`（上班族套餐）或 `quiet`（安静单品） |

---

## 2. 实时事件总线（`DistributedNotificationCenter`）

所有实时广播使用 `DistributedNotificationCenter.default()`，**严禁在 `userInfo` 中包含敏感正文、密码或加密内容**。

| 通知名称 | 发送方 | 接收方与行为（均为用户可控开关） | `userInfo` 字段 |
| --- | --- | --- | --- |
| `com.wanglinwuying.suite.project.activated` | **素序工作台**（已上线） | ActivityLogger（自动关联当前项目标签、预填「快速记一笔」并归属未命名专注段）<br/>ClipStack（顶部轻提示条，一键跳转同名信息卡分组或筛选相关素材）<br/>CalendarTodo（今日页展示活动项目轻提示条，一键新建 `[项目名]` 待办） | `projectId: String`, `projectName: String`, `rootPath: String`, `source: "PersonalWorkbench"` |
| `com.wanglinwuying.suite.focus.started` | CalendarTodo | MarkWrite（可选进入专注模式）<br/>ClipStack（可选静音暂停） | `project: String`, `minutes: Int`, `source: "CalendarTodo"` |
| `com.wanglinwuying.suite.focus.ended` | CalendarTodo | ActivityLogger（将已完成专注段记入项目时间账本）<br/>MarkWrite（可选退出联动专注） | `project: String`, `elapsedSeconds: Int`, `completed: Bool`, `source: "CalendarTodo"` |
| `com.wanglinwuying.suite.meeting.starting` | CalendarTodo（支持「护盾入会」一键触发） | ClipStack（自动开启隐身暂停，防止共享屏幕暴露剪贴板）；CalendarTodo 本身同步在会议期间临时屏蔽边缘滑出 | `title: String`, `minutesUntilStart: Int`, `durationMinutes: Int`, `source: "CalendarTodo"` |
| `com.wanglinwuying.suite.writing.milestone` | MarkWrite | ActivityLogger（记一笔脱敏写作里程碑，不含正文） | `project: String`, `wordsDelta: Int`, `totalWords: Int`, `minutes: Int`, `source: "MarkWrite"` |
| `com.wanglinwuying.suite.appearance.changed` | 任意一款应用 | 其余兄弟应用（开启「跟随生态切换浅色 / 深色」后同步明暗外观，各自保留专属矿物釉主色） | `mode: "system" \| "light" \| "dark"`, `source: String` |
| `com.wanglinwuying.suite.preset.applied` | 任意一款应用（v2.1 新增） | 其余兄弟应用（按套餐一键同步跨应用联动开关：`writer` / `office` / `quiet`） | `mode: "writer" \| "office" \| "quiet"`, `source: String` |

> `DistributedNotificationCenter` 的 `userInfo` 仅传递基础 PropertyList 类型（`String`、`Int`、`Bool`），并搭配 `deliverImmediately: true`。

---

## 3. 只读聚合快照（`0o600` JSON Snapshots）

各应用将**脱敏后的只读聚合摘要**写入各自 `~/Library/Application Support/<App>/widget-snapshot.json`（目录权限 `0o700`，文件权限 `0o600`），供桌面小组件与兄弟应用零开销读取：

| 应用 | 快照路径 | 核心脱敏字段 | 隐私红线 |
| --- | --- | --- | --- |
| **素序工作台**（已上线） | `~/Library/Application Support/com.wanglinwuying.personal-workbench/widget-snapshot.json` | `version`, `updatedAt`, `activeProjectName`, `projectCount` | 不含笔记正文、不含文件路径与未保存草稿 |
| **ActivityLogger** | `~/Library/Application Support/ActivityLogger/widget-snapshot.json` | `version`, `updatedAt`, `today`, `operations`, `activeSeconds`, `focusBlockCount`, `focusSeconds`, `topCategories`, `last7Days`, `hourlyActiveMinutes` | 不含备注正文、不含原始按键事件 |
| **ClipStack** | `~/Library/Application Support/ClipStack/widget-snapshot.json` | `items: [{ kindRaw, preview, alias }]` | 不含加密保险箱条目、不含阅后即焚条目 |
| **CalendarTodo** | `~/Library/Application Support/CalendarTodo/widget-snapshot.json` | 日程与待办摘要 | 仅本地当前账户可见 |
| **MarkWrite** | `~/Library/Application Support/墨写/widget-snapshot.json`（保留历史路径兼容） | `version`, `updatedAt`, `today`, `workspaceName`, `activeDocumentName`, `todayWordsDelta`, `activeDocumentWords`, `writingMinutes` | **绝不包含任何稿件正文** |

---

## 4. 状态检测约定

任意应用在「素序生态」设置页展示兄弟应用连接状态时，遵循轻量只读检测（不拉起对方进程）：
- **已安装检测**：通过 `NSWorkspace.shared.urlForApplication(toOpen: URL(string: "<scheme>://")!)` 或应用目录探测。
- **快照已连接检测**：检查对应 `widget-snapshot.json` 是否存在且可正常解码。
- **一键场景联动预设（v2 推荐体验）**：
  - **写作者模式**：ClipStack 素材直达墨写 + 墨写里程碑同步素时账本 + CalendarTodo 专注联动墨写专注。
  - **日常办公模式**：会前自动隐身剪贴板 + 工作台项目联动待办与周报。
  - **全量安静模式**：仅同步明暗外观，不触发自动切窗或自动记账。

---

## 5. 零服务器 iCloud 素序云盘目录约定（v2.1）

素序不设立云端账号或同步服务器。若用户希望在多台 Mac 间同步个人数据，可在各应用设置中一键指向本机 iCloud 云盘（或坚果云 / NAS 等任意同步目录）：

| 目录路径（相对于 `~/Library/Mobile Documents/com~apple~CloudDocs/`） | 用途 | 隐私边界 |
| --- | --- | --- |
| `SuSuite/Books/` | 墨写 MarkWrite 书稿工作区 | 普通本地 Markdown 文件，100% 归用户个人 |
| `SuSuite/ClipStack-Cards/` | ClipStack 常用信息卡同步 | 严禁写入加密保险箱与阅后即焚条目 |
| `SuSuite/ActivityLogger-Backups/` | 素时账本加密备份（`.albak`） | 仅写入用户口令 AES-GCM 加密后的密文文件 |
| `SuSuite/Workbench-Backups/` | 素序工作台项目备份归档 | 仅本机用户可控目录 |

---

## 6. 五款应用无冲突默认快捷键约定

| 快捷键 | 所属应用 | 作用 |
| --- | --- | --- |
| `⌥ Space` | ClipStack | 呼出 / 收起快速粘贴浮窗 |
| `⌥ C` | CalendarTodo | 滑出 / 收起屏幕边缘日程侧栏 |
| `⌥ W` | 素序工作台 | 呼出工作台快捷项目切换 |
| `⌘ ,` | 全系 5 款应用 | 打开当前应用设置（各单品均支持自定义修改快捷键） |
