# 绝地潜兵 2：民主帮你选择

> 安装包见 [最新发布页](https://github.com/TouristH/Helldivers2DemocracyChooses/releases/latest)。稳定版提供可编辑的配备知识库和按群启用的实验配装。

![军需部门已点头批准这次配装](assets/icon.webp)

[![Tests](https://github.com/TouristH/Helldivers2DemocracyChooses/actions/workflows/tests.yml/badge.svg)](https://github.com/TouristH/Helldivers2DemocracyChooses/actions/workflows/tests.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> **“解放你大业的！队友已经催第三遍了，我还没决定带哪把枪！”**

绝地潜兵！你能顶着炮火捡回样本，能在虫群里搓出增援，还能把“最后一把”打到凌晨三点，却总在四个战略配备格子面前陷入漫长的独立思考。

超级地球对此深表关切：你在军械库里犹豫的每一分钟，都是敌人没有挨炸的一分钟。

我是你的临时军需官，**“民主帮你选择”**。主武器、副武器、投掷物、强化资源，再加四项不重复的战略配备，我替你抽好整套行头。你负责输入命令，民主负责作出选择；至于这套东西落地以后能活多久，属于前线实践问题。

对配发结果有意见？当然可以。管理式民主充分尊重你的选择权：**接受这套装备，或者在 120 秒内申请民主再选一次。**

这是一款面向 MaiBot Plugin SDK 2.x 的 **HELLDIVERS 2（绝地潜兵2）随机配装**插件，分类为**游戏娱乐**（`game`）。英文 **Democracy Chooses** 意为“由民主作出选择”。现在，停止翻菜单，准备投放。

## 军需部门能替你办什么

- **整套配发，免去思考**：一次抽出八格装备。四项战略配备互不重复；战术价值请在着陆后自行验证。
- **有限度的民主复议**：不满意哪一格，就单独重抽哪一格，另外七格继续服役。默认 120 秒内有效，每次成功重抽都会重新计时。
- **责任落实到人**：配装会话按“聊天流 + 用户”隔离。队友可以质疑你的品味，但不能用自己的重抽命令替你换枪。
- **实验配装**按战线和任务预设抽取，补齐必需职责并限制背包和三号位占用，由管理员按群启用。
- **附带彩色军需清单**：装备图标已经装进插件，配装卡渲染时不访问外网。浏览器或图片发送出了问题，就改发文字——打印机可以罢工，配发工作不能停。
- **军需官专用检修通道**：状态查询、管理员出图诊断、全局群白名单和功能命令黑名单一并提供。权限不以军衔、嗓门或对超级地球的口头忠诚程度为准。

> 普通配装随机配发。请在出发前核对游戏内是否已解锁抽到的装备。

## 先把军需部门装进麦麦

| 项目 | 要求或声明范围 |
|---|---|
| MaiBot Host | manifest 声明 `1.0.0–1.4.99`（1.4.x 已按多实例与命令权限改动适配） |
| MaiBot Plugin SDK | 依赖 `>= 2.7.1, < 3.0.0`；manifest 声明 `2.7.1–2.22.99`（MaiBot 1.4.3 随附 2.22.1） |
| Python | 开发验证使用 3.12；部署以 MaiBot/SDK 支持的版本为准 |
| 图片渲染 | 宿主环境安装 `playwright>=1.54.0` 和 Chromium，并开放渲染能力 |

以上是兼容声明，不代表已经逐个版本实机测试。当前本地验证使用真实 SDK（2.7.1 与 2.22.1 两套测试矩阵）与模拟宿主，尚未完成真实 MaiBot 宿主的加载、图片发送和配置热更新端到端验证。兼容区间格式依据 MaiBot 的 [Manifest 文档](https://docs.maibot.chat/plugin/manifest)；后续宿主版本需重新验证后再扩大范围。

### 在 MaiBot 1.4 上要注意的两件事

- **多实例各读各的数据。** 1.4 允许一个 MAIBOT 跑多只麦麦，每个实例只有自己的 `data/plugins/<插件 ID>/` 目录。装备清单（`loadout_data.json`）和标签库（`loadout_tags.xlsx`、`loadout_knowledge.json`）优先从那里读取，第一次使用时从插件目录复制过去；改这份副本（而不是源码目录里的那份）才会生效，插件更新覆盖源码也不会再把改动删掉。`/hd status` 会显示当前实例实际使用的数据目录。1.3 及更老的宿主没有这个目录接口，仍然读插件目录里的文件，行为与升级前一致。
- **命令权限多了一层。** 1.4 的「配置 → 命令权限」可以按用户或聊天限制插件命令，宿主会在命令到达插件之前先拦一次；插件自己的 `allowed_groups`、`admin_users` 和 `command_blacklist` 照常生效，两层都要放行。命令目录（`/pm cmd`）里本插件显示为 `public`，插件负责检查出图自检和实验开关的管理员权限。

在 MaiBot 的 `plugins` 目录执行：

```bash
git clone https://github.com/TouristH/Helldivers2DemocracyChooses.git
```

在**运行 MaiBot 宿主的同一个 Python 环境**安装依赖和渲染浏览器：

```bash
python -m pip install -r plugins/Helldivers2DemocracyChooses/requirements.txt
python -m playwright install chromium
```

重启 MaiBot，Runner 会发现根目录的 `_manifest.json` 和 `plugin.py`，并生成 `config.toml`。在 MaiBot WebUI 的插件配置中填写「允许使用的群（白名单）」，也可直接编辑 `config.toml` 的 `[plugin].allowed_groups`。默认空名单拒绝全部命令。

从旧版升级时，如果现有 `config.toml` 的 `[plugin]` 段缺少 `config_version`，在该段下补一行 `config_version = "1.0.0"`，保存后重载插件或重启 MaiBot。直接修改原文件即可保留群白名单、管理员和黑名单设置。

从 v0.3.3–v0.4.2 升级至 v0.4.3 时，MaiBot 1.4 实例中由插件播种且未修改的装备目录、知识库和标签表会在首次读取时一起更新。升级后运行 `/hd status`，默认配装数据应显示 231 件。

如果改过实例装备文件，插件会继续使用该实例的副本。要加入新装备，可先备份数据目录里的装备文件，以新安装包的装备目录、知识库和标签表为底稿，按装备 ID 把本地改动合并到新版对应文件。使用 Excel 时合并到 `loadout_tags.xlsx`，使用 CSV 时合并到 `loadout_tags.csv`。标签表、`loadout_data.json` 和 `loadout_knowledge.json` 需要覆盖同一组装备 ID，再以 `/hd status` 检查行数和标签库状态。

只使用文字配装时无需安装浏览器；图片渲染或发送失败会自动回退文字。插件只声明 `send.text`、`send.image`、`render.html2png` 三项能力。

插件中心的登记与迁移进度见[相关申请](https://github.com/Mai-with-u/plugin-repo/issues?q=is%3Aissue+%22github.touristh.helldivers2-democracy-chooses%22)。审核状态以申请页面为准；在此之前可按上方步骤手动安装。

## 向军需部门递交申请

`/helldivers`、`/hd`、`/潜兵`、`/绝地潜兵` 四个前缀等价。军需官接受简写，不接受“我以为队友帮我带了”。

| 命令 | 用途 | 默认权限 |
|---|---|---|
| `/hd loadout` | 领取一整套随机配装，停止在菜单里服役 | 允许群内成员，可用黑名单限制 |
| `/hd loadout 1-8` | 在有效期内重抽指定格，重新理解民主的安排 | 允许群内成员，可用黑名单限制 |
| `/hd status` | 查看装备库、标签覆盖及修改数、重抽时间窗和出图状态 | 允许群内成员，可用黑名单限制 |
| `/hd help [主题]` | 阅读使用说明；本部门保留“早就写了”的权利 | 允许群内成员，可用黑名单限制 |
| `/hd diag` | 执行真实图片渲染及发送自检 | 允许群内的宿主操作员、管理员白名单 |
| `/hd exp on`、`/hd exp off`、`/hd exp status` | 启用、停用或查询当前群的实验配装 | 允许群内的宿主操作员、管理员白名单 |
| `/hd exp presets [战线]` | 查看指定战线的预设及 ID，默认列出通用预设 | 已开启实验配装的群内成员，可用黑名单限制 |
| `/hd exp loadout [战线或预设 ID]` | 抽取一套实验配装 | 已开启实验配装的群内成员，可用黑名单限制 |
| `/hd exp loadout 1-8` | 按原预设重抽实验配装的一格 | 已开启实验配装的群内成员，可用黑名单限制 |

可使用中文动作与简写，例如 `/潜兵 配装`、`/hd lo 3`；完整别名见 `/hd help`。所有命令仅在 `allowed_groups` 中的群可用，私聊不可用；**不需要订阅**。

八格依次为：`1 主武器 / 2 副武器 / 3 投掷物 / 4 强化资源 / 5–8 战略配备`，四项战略配备互不重复。默认在 120 秒内可重抽单格，每次成功重抽刷新有效期；会话按“聊天流 + 用户”隔离。过期后需要重新抽取整套配装，另一个人的抽签结果不归你重审。

例如，先领取配装，再让民主重新考虑一下投掷物：

```text
/hd loadout
/hd loadout 3
```

### 实验配装

实验配装默认关闭。管理员在已列入 `allowed_groups` 的群里执行 `/hd exp on`，将当前群加入实验白名单。`/hd exp status` 查询本群状态，`/hd exp off` 将本群移出实验白名单并清除本群的实验重抽会话。开关状态在重启后保留。MaiBot 1.4 各实例写入自己的 `data/plugins/<插件 ID>/experimental_groups.json`。旧宿主使用 `<插件目录>/data/experimental_groups.json`。

`/hd exp loadout` 默认从通用推进预设抽取。可指定 `any`（通用）、`terminids`（东线）、`automatons`（西线）或 `illuminate`（南线），中英文写法均可。按战线抽取使用该战线的推进预设。洞穴、守点、闪击等任务可以先查预设，再指定 ID。例如在已开启实验配装的群内，先查东线预设，再抽洞穴配装并尝试重抽投掷物。

```text
/hd exp presets terminids
/hd exp loadout bug_cave_clear
/hd exp loadout 3
```

实验配装结果会显示预设名称。单格重抽沿用原预设，固定另外七格。普通配装与实验配装各自保留会话，共用重抽时限。群内帮助见 `/hd help exp`，模板目录和数据规则见[合理配装预设](docs/loadout-templates.md)。

## 军需部的配备标签簿

“尽量合理”先从认识装备开始。当前为 **231 项配备**整理了分类与标签，推荐直接编辑根目录 [loadout_tags.xlsx](loadout_tags.xlsx) 的“装备标签”工作表。提供筛选、冻结表头与名称列、分类和占用等下拉选项，以及可查阅的标签字典；浅黄色区域为可编辑字段。保存后插件下一次读取即使用新内容，无需重建 JSON；`/hd status` 会显示实际读取的文件、覆盖数与标签修改数。

读取顺序为 **Excel 优先，Excel 不存在时才读取 [CSV](loadout_tags.csv)**，不会混用两份内容。Excel 有错误时会提示校验问题，不会静默沿用旧 CSV。仍想编辑 CSV 时，请先移走同目录 Excel，再按 UTF-8 CSV 保存；校验工具也支持 `--table loadout_tags.csv` 显式读取。

- **固定玩家标签，独立排列组合**：统一使用 25 个独立标签，覆盖实战职责、操作要求、目标范围、风险与评价。表格显示的“玩家标签集”只是阅读视图，例如 `控场；清杂；易误伤` 或 `反重；简易使用；对单`；程序分别保存和匹配每个标签 ID，组合本身不会成为新标签。
- **机制事实另存**：穿透资料、爆炸、燃烧、单手、背包供弹等独立保留。重甲穿透不会自动变成“反重方便”。
- **玩家标签优先用于实战判断**：“玩具”“评价有分歧”“需精确瞄准”等同样是独立标签，备注保留场景、争议和实用反例。没有单列的反重便利性评分，也不从“有条件”推导难用或从反重推导对单。
- **占用明确登记**：支援武器槽与背包槽分开记录，自带弹药背包也计入背包占用。

分类、独立标签与占用都可以在表格中调整；`id`、装备名称、英文名和槽位请保持不变。Excel 允许排序、筛选、调整列顺序和添加个人备注列，程序按表头映射；请保留“装备标签”工作表名称和必需表头，标签字段使用纯文本。多个标签推荐用中文分号 `；` 分隔，英文分号、竖线、顿号以及中文名称或标签 ID 也能识别。输入顺序不影响匹配，重复标签会去重。固定词表与完整字典见 [标签编辑说明](docs/loadout-tags.md)，查证记录及逐条来源保存在 [loadout_knowledge.json](loadout_knowledge.json)。表格修改不会改写原始研究证据，读取接口会识别标签、分类和占用等结构字段的修改。

维护者可运行 `python tools/check_loadout_knowledge.py --export-csv loadout_tags.csv`，将当前实际使用的 Excel 内容校验后导出为标准 CSV；读取 Excel 使用 Python 标准库，无需额外安装 Excel 库。

**实验配装使用当前标签表和战备知识库匹配预设职责。** 已按全部战略配备名与社区简称批量检索国内社区（B站、贴吧、小黑盒），记录 367 条来源，159 件装备带玩家标签；逐条结论都带日期、阵营与使用条件。国内社区证据优先于海外讨论；同一标签在时间线上出现不同结论时以较新证据为准，旧观点保留在备注并标注「历史观点」，不再作为当前标签。Wiki 正文访问受限，使用搜索索引摘录的记录仍标为“部分核实”；缺证据时玩家标签留空，具体限制保留在研究备注中。这本簿子允许补正，军需部暂不接受把“它能穿甲”当成“它打起来一定顺手”的审批依据。

### 请玩家帮军需部校对

欢迎通过 [Dev 标签反馈 Issue](https://github.com/TouristH/Helldivers2DemocracyChooses/issues/new?template=tag-feedback.yml) 提议补充、删除或纠正标签，也可以先[查看已有 Dev 标签反馈](https://github.com/TouristH/Helldivers2DemocracyChooses/issues?q=is%3Aissue+label%3ADev+label%3A%E6%A0%87%E7%AD%BE%E5%8F%8D%E9%A6%88)。请写装备名或 ID、建议增删的独立标签，以及阵营、难度、搭配和使用条件；附上 Reddit、贴吧、B站讨论链接或自己的实战例子会更方便核对。Issue 由仓库共用，表单以 `[Dev 标签反馈]` 和标签标识开发版意见，维护者复核后再更新 Dev 知识库。民主允许你提出意见，军需部负责逐条核对。

## 出勤名单与军需官权限

以下四项设置可以在 MaiBot WebUI 的插件配置中维护，也可以直接编辑 `config.toml`。请保留 Runner 使用的 `config_version`。完整注释见 [config.example.toml](config.example.toml)。

```toml
[plugin]
config_version = "1.0.0"
allowed_groups = []
admin_users = []
command_blacklist = []
loadout_reroll_seconds = 120
```

- `allowed_groups` 为全局群白名单，值为群号字符串列表。默认 `[]` 拒绝所有命令。
- `admin_users` 为管理员账号白名单。在允许群内，仅宿主操作员和这些账号能执行 `diag` 与 `exp on`、`exp off`、`exp status`。
- `command_blacklist` 按功能限制账号。每条规则填写一个 QQ 号，并选择 `loadout`、`exp`、`status`、`help` 或 `"*"`。星号涵盖全部功能命令。`exp` 限制实验预设列表、抽取和重抽，`loadout` 同时限制普通和实验配装的抽取与重抽。删除规则并保存即可解除该条限制。
- `loadout_reroll_seconds`：单格重抽有效秒数，配置模型允许 `10–3600`。

所有命令先检查全局群白名单，宿主操作员和管理员也须通过。仅在已配置的群聊内可用。通过群检查后，管理指令检查宿主操作员或 `admin_users` 身份。普通成员使用功能命令时检查黑名单，实验配装另需本群已开启。

下面给出一份已经填好的出勤表。请替换成自己的群号和账号，不要把示例号码当作超级地球统一编制：

```toml
[plugin]
config_version = "1.0.0"
allowed_groups = ["987654321"]
admin_users = ["123456789"]
loadout_reroll_seconds = 120

[[plugin.command_blacklist]]
action = "*"
user_id = "10001"

[[plugin.command_blacklist]]
action = "loadout"
user_id = "10002"
```

旧版使用的 `[plugin.command_blacklist]` 表和内联字典可继续读取。WebUI 首次保存时会转为规则列表，旧版使用的命令别名会归入对应的正式命令。

## 军械库清点与打印机检修

图卡使用仓库内的 `loadout_data.json` 和 `loadout_icons.json`，HTML 自包含，渲染时禁止访问外网；运行时不请求 Wiki。缺少单项图标时显示名称，整卡渲染或发送失败时返回文字。

截至 **2026-12-23**，目录和内嵌图卡覆盖 **231 项装备**，含 59 件主武器、27 件副武器、25 件投掷物、23 项强化资源及 97 项战略配备。本次补入「绝地司机」「沙漠军团士兵」战债及 2026 自由日的装备。三项快速侦察载具支援在强化资源槽抽取，调用载具的权限由游戏中的强化资源提供。

装备目录源自 Helldivers Wiki 中英文目录及条目；每项记录保留来源、翻译依据及可用修订号。中文、英文 Wiki 衍生文本分别遵循 CC BY-SA 4.0、CC BY-NC-SA 4.0，英文来源部分具有非商业限制。游戏图像仍归各自权利人，不因来自 Wiki 而自动适用 Wiki 文本许可；原随机配装参考项目及素材来源的完整署名见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

只有维护者手动执行 `python tools/refresh_loadout_database.py` 时才访问外部 Wiki；该工具需要 `requirements-dev.txt` 中的 Beautiful Soup。刷新后必须重新检查目录、翻译、图标来源及授权说明，独立拆分和文案更新都不代表装备数据已经刷新。

若只返回文字，由管理员执行 `/hd diag` 检查：宿主需启用 `plugin_runtime.render.enabled`，安装 Playwright 与 Chromium，并允许 `render.html2png` 和图片发送。首次启动浏览器较慢时可完成初始化后重试。请先检修打印机，暂时不要把显示器列为非法广播。

## 军需部征集下一句标语

觉得配装结果里的随机标语还不够“民主”？欢迎[提交新标语提议](https://github.com/TouristH/Helldivers2DemocracyChooses/issues/new?template=motto-suggestion.yml)。你的独立思考已获准用于宣传，请在指定表格内发挥。

填入想加入的标语即可，也可以补充梗的说明或出处。建议每条控制在 **25 字以内**，方便图卡完整展示；军需审批、增援、样本回收以及管理式民主的黑色幽默都欢迎。提议由维护者审核，采用后随后续版本加入随机标语池。

## 维护人员的战前检查

测试和装备刷新请使用完整 Git 仓库。发行 ZIP 只包含插件运行文件、配置示例及说明与许可文件；测试、刷新工具、开发依赖清单和 GitHub 配置留在仓库中，不随安装包配发。

```bash
python -m pip install -r requirements.txt -r requirements-dev.txt
python -m pytest -q
```

回归验证涵盖随机配装、重抽隔离与过期、全局群白名单及管理员权限、离线渲染与文字回退、真实 SDK 注册，以及数据与图标完整性。模拟宿主验证无法代替真实 MaiBot 的端到端测试。测试报告不接受用“反正还能增援”签字放行。

## 从哪里调来的军需部门

本项目从 [TouristH/HelldiversPatchFeed](https://github.com/TouristH/HelldiversPatchFeed/tree/555c3a5) 的配装功能独立精简而来。自 `0.1.1` 起，仓库为 `Helldivers2DemocracyChooses`，插件 ID 为 `github.touristh.helldivers2-democracy-chooses`。

本部门专职配装娱乐。原来的更新推送、运行时 Steam/Wiki 查询、后台轮询、订阅和公告数据库已经移除；需要战况、地图、公告查询及资讯订阅的潜兵，请前往 [fiatlux2333 的绝地潜兵 2 情报助手](https://github.com/fiatlux2333/maibot_plugin_Helldivers)。看战报和决定带什么枪，是两份不同的工作。

此前 `0.1.0` 使用不含游戏名的 ID `github.touristh.democracy-chooses`，该历史版本保持原样。已安装它的用户请先备份 `config.toml` 并停用旧 ID，再按新 ID 安装并恢复配置；此次 ID 修正不依赖旧插件的自动升级。

`0.3.0` 是用于承接旧插件中心登记的迁移版本，版本号高于旧项目的 `0.2.x`。登记修改使用 `Modify Plugin / 修改插件` 流程，由维护者审核旧 ID `github.touristh.helldivers2-patch-feed` 到当前 ID 与仓库的替换。旧版 Git 提交已保留以供历史核验，当前程序仍只提供配装娱乐功能；旧项目的历史 Release 继续保存在原仓库。

插件中心登记迁移不等于本地安装或配置自动迁移。旧 PatchFeed 用户请先备份配置并停用旧插件，再按当前 ID 安装；手动填写 `allowed_groups`，按需恢复管理员和黑名单配置。旧订阅与公告数据库不迁移。军需部门接受调任，不负责把旧办公室整栋空投过来。

## 地球上的许可与署名

以上军需部门口吻属于社区玩梗。本项目是非官方粉丝作品，与 Arrowhead Game Studios 或 Sony Interactive Entertainment 无关联。代码、Wiki 衍生文本和游戏图像的许可边界见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

原创代码与文档使用 [MIT License](LICENSE)，Copyright © 2026 TouristH。保留 HelldiversPatchFeed 原项目、Helldivers Wiki 贡献者、Xenfo-LC 参考项目及相关素材贡献者的署名；这些第三方内容不自动纳入 MIT。完整贡献说明见 [CONTRIBUTORS.md](CONTRIBUTORS.md)。OpenAI Codex 是 AI 辅助贡献者，不是仓库所有者、维护者或版权持有人。

发现问题请提交至 [GitHub Issues](https://github.com/TouristH/Helldivers2DemocracyChooses/issues)。配装太怪可以重抽；程序有问题请附复现步骤，军需官无法从一句“被民主了”里读出堆栈。
