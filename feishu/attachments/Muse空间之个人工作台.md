# 工作间工作台 · 复刻提示词（完整版）

用途：把下面代码块里的内容发给自己的 Muse，它会按此搭建一个一样的工作间工作台（fullstack Space）。

说明：
- 不含用户数据：初始状态是空的（零条目、零收藏、零节点），不写任何种子条目、不导入任何旧数据；本文档里的示例全部用「示例标题」这类明显虚构的占位内容。
- 体例：规格文档写法，表格 + 条款；附录是参考实现的完整源码（前端三件套 + 后端 + 导入逻辑），照抄改编，不要凭印象重写样式与动效参数。
- 另附第 13 节技术栈、第 14 节配置，附录是参考实现源码原文。
- 目标运行环境：Muse Space（fullstack artifact）。附录源码是 Node.js + Express + SQLite 的独立复刻实现，不能原样跑在 Space 里；按第 5 节的映射表把 REST 端点改成 Space 的服务端动作、把 SQLite 表改成平台存储，行为、校验、口径一字不改。

```text
1. 任务
搭建一个 fullstack Space，命名为「工作间工作台」，放到侧边栏。定位：个人工作的实时总账——代办进度、过程节点、「以后可能用到」收藏、统计，四页在一个页面里，底部胶囊导航切换。初始状态是空的，不预置任何条目、收藏、节点。

2. 参考来源（复刻时按此取样式与动效依据）
- 用户提供的 4 张「小小日常」手绘小猫主题截图：主题 A 的直接来源。风格：奶油纸底、粉彩卡片、粗手绘描边、蓝色波浪标题下划线、黑色粉笔按钮、内联 SVG 猫/兔子/老鼠/盒子插画。插画按截图风格自绘为内联 SVG，不依赖外部图片、不外链图床。
- Apple iOS 26 Liquid Glass：底部胶囊导航的设计语言——半透明毛玻璃、backdrop-filter: blur(18px) saturate(1.4)、悬浮胶囊、选中高亮。
- emil-design-eng：动效参考。
- 花叔 Design skill（alchaincyf/huashu-design v3.3.0，https://github.com/alchaincyf/huashu-design）：改动时的风格参考。
- 独立复刻实现（Node.js ≥ 22.5 + Express + SQLite 内置 node:sqlite，唯一 npm 依赖 express）：本提示词附录源码的出处；它是线上工作台的独立复刻，不是平台内部文件导出；初始状态为空，一条真实数据都不带。

3. 总体结构
- 顶栏：左侧品牌（小猫 SVG + 标题「工作间工作台」+ 副标题「小小日常 · 把小事攒成喜欢的日子」），右上角主题切换按钮（猫 emoji + 文字标签）。
- 开屏（第 8 节）：标题「小小日常」+ 标语「把不起眼的小事，攒成喜欢的日子。」+ 旋转太阳 + 星星飞进盒子；点一下或 4 秒后进入。
- 主体：四页（代办 / 收藏 / 统计 / 动态），同一页面内切换，默认打开代办页；页面容器 max-width 760px，居中，底部留 110px 空位不被导航遮挡。
- 底部胶囊导航（第 7 节）：固定悬浮，四按钮：代办、收藏、统计、动态，图标 + 文字上下排列。
- 完成庆祝（第 8 节）：某条代办变为已完成时弹出，星星飞进盒子 + 文字「又攒下一颗星星」，1.9 秒后消失。
- 弹窗：收藏详情、收藏新增/编辑、补记节点；点击遮罩或右上角关闭按钮关闭。
- 字体：PingFang SC、Hiragino Sans GB、Microsoft YaHei、system-ui、sans-serif。

4. 数据模型（三张表；数据库字段 snake_case，接口字段 camelCase，按映射表一一对应）
4.1 代办条目 sync_items
| DB 字段 | 接口字段 | 类型 | 说明 |
| id | id | 整数主键 | 自增 |
| title | title | 字符串，必填 | ≤80 字；导入去重的键 |
| subtitle | subtitle | 字符串 | 一句话说明 |
| source | source | 枚举，必填 | 主对话 / 旁聊 / 手动；漏传直接报错，不静默默认 |
| progress | progress | 整数 0-100，默认 0 | 只升不降（见第 6 节） |
| status | status | 枚举，默认 进行中 | 进行中 / 等待中 / 需确认 / 已完成 / 已暂停 |
| current_step | currentStep | 字符串 | 当前步骤 |
| next_step | nextStep | 字符串 | 下一步 |
| sort_order | sortOrder | 整数 | 排序，新增取 MAX+1 |
| created_at | created_at | ISO 时间戳 | 创建时间 |
| updated_at | updated_at | ISO 时间戳 | 更新时间 |
| completed_at | completed_at | ISO 时间戳，可空 | 完成时间；状态变为已完成时写当前时间，变回其他状态时清空 |
4.2 过程节点 sync_events
| DB 字段 | 接口字段 | 类型 | 说明 |
| id | id | 整数主键 | 自增 |
| item_id | itemId | 整数 | 所属代办 id，外键，删代办时级联删除全部节点 |
| label | label | 字符串，必填 | ≤120 字 |
| detail | detail | 字符串 | ≤500 字符 |
| kind | kind | 枚举，默认 节点 | 创建 / 进度 / 状态 / 节点 / 完成 / 备注 |
| progress | progress | 整数 0-100 | 节点时刻的进度，默认取所属条目的进度 |
| created_at | created_at | ISO 时间戳 | 节点时间 |
4.3 收藏条目 future_items（「以后可能用到」）
| DB 字段 | 接口字段 | 类型 | 说明 |
| id | id | 整数主键 | 自增 |
| title | title | 字符串，必填 | 导入去重的键 |
| summary | summary | 字符串 | 一句话摘要 |
| why_useful | whyUseful | 字符串 | 为什么有用 |
| scenario | scenario | 字符串 | 使用场景 |
| source | source | 字符串 | 来源 |
| source_url | sourceUrl | 字符串，可空 | 来源链接 |
| key_points | keyPoints | 字符串 | 核实要点 |
| price_info | priceInfo | 字符串 | 价格 / 有效期 |
| tags | tags | 字符串数组（存 JSON 文本） | 标签；输入时按逗号、中文逗号、顿号切分，去空格、去空 |
| status | status | 枚举，默认 收藏中 | 收藏中 / 已用上 / 已过期 |
| created_at | created_at | ISO 时间戳 | 创建时间 |
| updated_at | updated_at | ISO 时间戳 | 更新时间 |

5. 服务端动作（核心动作；括号里是附录 Node 实现里的对应 REST 端点，供对照行为与校验）
| Space 动作 | 对应端点 | 参数 | 说明 |
| getbench | GET /api/bench | {} | 全量数据：代办（含节点，按 sort_order、id 升序）、收藏（id 降序）、统计 |
| addsyncitem | POST /api/sync-items | title（必填，1-80 字）、subtitle、source（必填，三值之一）、status、progress、currentStep、nextStep | 新增代办；自动补一条 kind=创建 的节点（label「记录创建」，detail=subtitle）；status=已完成时 completed_at=当前时间 |
| updatesyncitem | PATCH /api/sync-items/:id | id；title、subtitle、source、progress、status、currentStep、nextStep（均可选） | 改进度/状态/步骤；进度只升不降（低于当前值直接报错拒绝）；进度变化自动记节点（label「进度更新」，detail「进度 X% → Y%」，kind 进度）；状态变化自动记节点（label「状态变更」，detail「状态 A → B」，kind 状态；变到已完成时 kind 完成）；无任何字段时直接返回当前条目 |
| deletesyncitem | DELETE /api/sync-items/:id | id | 删除代办及其全部节点 |
| addsyncevent | POST /api/sync-items/:id/events | itemId；label（必填，≤120 字）、detail（≤500 字符）、kind、progress（默认取条目进度） | 补记节点 |
| deletesyncevent | DELETE /api/sync-items/:id/events/:eventId | itemId、eventId | 删除节点 |
| addfutureitem | POST /api/future-items | title（必填）、summary、whyUseful、scenario、source、sourceUrl、keyPoints、priceInfo、tags、status | 新增收藏 |
| updatefutureitem | PATCH /api/future-items/:id | id；任意字段 | 编辑收藏；title 不能为空；空更新直接返回当前条目 |
| deletefutureitem | DELETE /api/future-items/:id | id | 删除收藏 |
| importData | POST /api/import | {syncItems: [...], futureItems: [...]} | 批量导入，见第 11 节 |
| getstats | GET /api/stats | {} | 统计（与 getbench 里的 stats 同一份计算） |
线上 artifact 还发布以下动作，复刻时不做界面、不做功能，只登记在案：addproject / updateproject / deleteproject、addtool / updatetool / deletetool、addtask / toggletask / deletetask、addmaterial / adjustmaterial / updatematerial / deletematerial（旧项目/工具/任务/物料模块，已从当前四页界面移除）；另有 4 个一次性数据迁移动作（种子写入、来源修正、迁入收藏、状态同步），不是产品功能，不做；其中种子写入动作的内容是原用户的数据，复刻时不得照抄——初始状态一律为空）。

6. 业务规则（铁律，服务端与前端双重执行，不得放宽）
- 进度只升不降：任何入口（页面、导入）都不得把进度写回去。页面上改进度低于当前值，服务端直接返回 400 拒绝并提示「进度只升不降：当前 X%，不能改回 Y%」；导入时同标题条目取 MAX（库里值，导入值）。
- source 必填：新增代办漏传 source 直接报错，不静默默认成「手动」。
- 枚举写死：status 只能是 进行中 / 等待中 / 需确认 / 已完成 / 已暂停；kind 只能是 创建 / 进度 / 状态 / 节点 / 完成 / 备注；收藏 status 只能是 收藏中 / 已用上 / 已过期。
- 长度写死：title ≤80 字；label ≤120 字；detail ≤500 字符；超了整条拒绝，不截断写入。
- 节点逐条补记：过程节点一次只加一条，按顺序加；进度或状态变化自动记入时间线；完成时自动归档（completed_at 打时间戳，卡片变淡，计数排除）。
- 重复性节点简略：同一类重复节点（如保活/巡检恢复），第一次写详细，之后同类只写一句话（时间、哪几项出问题、怎么恢复、结果）。
- 时间精确到分钟：全部时间统计用真实时间戳算，显示到分钟，不估算；时间格式 YYYY-MM-DD HH:mm（本地时间），日期 YYYY-MM-DD。
- 代办页计数口径：标题「代办总账 · 进行中」后面的数字只算未完成项（status ≠ 已完成）；已完成项在动态页归档查看。
- 统计口径（第 10 节）：只有柱状图看最近 7 天，环状图、KPI、明细行全部是全部版本口径。
- 列表滚动口径：每个长列表在各自固定高度窗口内独立滚动、有自己的滚动条，整页不滚动；代办列表默认定位到最新一条（列表底部），动态列表默认定位到最新（顶部）。

7. UI 设计（两套主题，全部参数照抄附录 style.css）
7.1 主题 A「小小日常」（默认）
- 底色 #FFF6E5，纸面加点阵：radial-gradient(rgba(43,43,43,.05) 1px, transparent 1px)，22px 间距；卡片底色 #FFFFFF；粉 #FFE9F0、薄荷 #E6F4EA、浅蓝 #E8F0FE、淡黄 #FFF3C4；墨色 #2B2B2B；次要文字 #8A7F70；线条 #2B2B2B；强调蓝 #5B8DEF；强调浅底 #DCE8FF；粉笔黑 #2B2B2B、粉笔字 #FFF6E5；星星黄 #F6C453；阴影 3px 4px 0 rgba(43,43,43,.9)。
- 卡片：3px 粗墨线边框，手绘圆角 255px 18px 225px 18px / 18px 225px 18px 255px，阴影。
- 输入框：2.5px 粗墨线边框，底色 #FFFDF6，圆角 12px，内边距 9px 11px。
- 粉笔按钮：黑底、米白字、3px 边框、手绘圆角 255px 14px 225px 14px / 14px 225px 14px 255px，内边距 9px 18px，700 粗，阴影 2px 3px 0 rgba(43,43,43,.35)；按下时平移 (2px,2px)、阴影消失。
- 标题波浪线：underline wavy #5B8DEF 3px，偏移 7px。
- 胶囊导航：底色 rgba(255,253,246,.72)，3px 粗墨线边框，阴影 0 8px 24px rgba(43,43,43,.18) + 3px 4px 0；选中按钮底色 #FFF3C4。
- 计数徽章：底色 #F6C453，2.5px 粗墨线边框，圆角 999px，最小宽 26px，800 粗。
- 主题切换按钮：3px 粗墨线边框，底色 #FFF3C4，圆角 999px。
- 状态徽章底色：进行中 #DCE8FF（强调浅底）、已完成 #D9F2DF、等待中 #FFF3C4、需确认 #FFE3D6、已暂停 #ECECEC；统一 2px 边框、圆角 999px、12px 字。
7.2 主题 B「高级简约」
- 底色 #FAFAF8，卡片 #FFFFFF，墨色 #1A1A1A，次要文字 #8A8A8A，线条 #E5E5E0，强调蓝 #2563EB，强调浅底 #EFF4FF，星星 #F59E0B，阴影 0 1px 3px rgba(0,0,0,.08)。
- 卡片：1px 细线边框，圆角 14px；输入框 1px 边框；粉笔按钮黑底白字、1px 边框、圆角 10px、600 粗；标题下划线改 2px 实线、底边距 4px（无波浪）；胶囊导航底色 rgba(255,255,255,.82)、1px 边框、阴影 0 8px 24px rgba(0,0,0,.10)，选中底色 #EFF4FF；计数徽章底色 #F59E0B、白字、无边框。
7.3 主题切换
- 右上角按钮，猫 emoji + 文字标签；默认主题 A，标签「换个样子」；切到主题 B 后标签变「回小猫风」；选择存在浏览器 localStorage，键 wb-theme，刷新不丢；body 的 data-theme 属性在 cute / minimal 之间切换，全部样式走 CSS 变量。
7.4 顶栏与页面
- 顶栏 max-width 760px 居中，内边距 20px 18px 8px；品牌区：小猫 SVG 56×56 + 标题 24px（字距 1px）+ 副标题 13px 次要文字。
- 主体 max-width 760px 居中，内边距 6px 18px 0；页面默认隐藏，当前页 display block；页标题 20px，页说明 13px 次要文字。
- 底部留白：body padding-bottom 110px，内容不被悬浮导航遮挡。

8. 动效（全部参数照抄附录 style.css；只保留这些轻动画，不加别的）
- 开屏太阳旋转：24 秒匀速无限旋转。
- 星星飞进盒子（开屏 2.2 秒 ease-in 无限循环；庆祝 1.6 秒 ease-in 只播一次）：0% 时位移 (0,0)、缩放 0.4、旋转 0°、透明度 0；15% 透明度 1；70% 位移 (dx,96px)、缩放 1.15、旋转 200°；100% 位移 (dx,118px)、缩放 0.2、旋转 320°、透明度 0。每颗星的横向偏移 dx 与位置、延迟、大小见附录 index.html 与 style.css（开屏 5 颗、庆祝 5 颗，各不相同）。
- 小猫眨眼：4.5 秒循环，0%、92%、100% 睁眼（scaleY 1），95% 闭眼（scaleY .1），变换原点 (32px,34px)。
- 小猫尾巴摇摆：2.4 秒 ease-in-out 无限循环，0%、100% 旋转 0°，50% 旋转 -16°，变换原点 (52px,48px)。
- 进度条填充宽度过渡 0.4 秒；开屏淡出 0.5 秒；庆祝显隐过渡 0.3 秒；主题切换背景与文字颜色过渡 0.3 秒。
- 开屏行为：点一下或 4 秒后自动进入；淡出后 600 毫秒移除节点。
- 庆祝行为：某条代办变为已完成时弹出，1.9 秒后消失。

9. 各页详细行为
9.1 代办页
- 页头：标题「代办总账 · 进行中」+ 计数徽章（只算未完成项）；说明「计数只算未完成项 · 进度只升不降 · 完成自动归档」。
- 新增表单：标题输入（必填，maxlength 80，占位「新代办标题（必填，≤80 字）」）、一句话说明、来源下拉（主对话/旁聊/手动）、状态下拉（五值）、进度数字框（0-100，默认 0）、当前步骤、下一步；提交按钮「＋ 记下来」；成功后表单重置、进度框回 0、重新加载全部数据。
- 每条代办卡片：标题 + 来源徽章 + 状态徽章；一句话说明（有才显示）；5 颗星（亮起数 = round(进度/20)，未亮的星灰色 #D8D2C4，19px，字距 2px，悬停提示「进度 X%」）；进度条（轨道 12px 高、2.5px 边框、圆角 999px、白底；填充斜纹 repeating-linear-gradient(-45deg, #F6C453 0 8px, #FFD66B 8px 16px)，宽度 = 进度%）+ 右侧数字（14px，800 粗，最小宽 44px）；当前/下一步（「当前：」「下一步：」加粗前缀，行高 1.7）；操作行：进度数字框（最小值 = 当前进度，最大 100，宽 70px）、状态下拉、按钮「＋ 补节点」「时间线（n）」「删除」（删除先弹确认「确定删除这条代办及其全部节点吗？」）。
- 时间线：默认收起，点「时间线（n）」展开/收起；顶部 2px 虚线分隔；每条节点：左侧星星圆点（8px，星星黄底、2px 墨线边框）、类型小 pill、标题加粗、元信息（时间 · 进度%）、右上角删除按钮（先弹确认「确定删除这个节点吗？」）、详情正文（有才显示）；无节点时显示「还没有节点。」。
- 改进度/改状态后立即重新加载全部数据；改成已完成时触发庆祝动画；服务端拒绝（如进度改低）时弹提示显示服务端返回的错误，重新加载恢复原值。
- 列表容器：独立滚动窗口（高 52vh，最小 320px），渲染后默认定位到底部（最新一条）；空状态：小猫插画 + 「还没有代办，先记下第一件小事吧。」
9.2 收藏页
- 页头：标题「以后可能用到」；说明「没定日期的东西先收着 · 不计入代办统计 · 点卡片看详情」。
- 筛选栏：关键词搜索框（占位「搜关键词…」）、状态下拉（全部状态/收藏中/已用上/已过期）、标签下拉（选项从现有收藏的标签去重、排序后生成，切换筛选时保持当前选中）、按钮「＋ 收藏一个」。
- 筛选逻辑：关键词匹配标题 + 一句话摘要 + 标签（转小写包含）；状态精确匹配；标签精确包含；三者同时满足才显示。
- 每张收藏卡片：标题（16.5px）、一句话摘要（无摘要时显示「（没有一句话摘要）」）、标签行（状态标签淡黄加粗 + 各标签薄荷底 + 右侧创建日期 YYYY-MM-DD）；点卡片弹详情弹窗。
- 详情弹窗：标题、元信息行（状态 · 创建时间 · 价格/有效期）、标签行、六项字段（一句话摘要/为什么有用/使用场景/来源（含来源链接）/核实要点/价格/有效期，空值显示「—」，详情正文保留换行）；按钮「编辑」「删除」（删除先弹确认「确定删除这条收藏吗？」）。
- 新增/编辑弹窗：标题*（maxlength 80）、一句话摘要、为什么有用（2 行）、使用场景（2 行）、来源、来源链接（url 类型）、核实要点（3 行）、价格/有效期、标签（逗号分隔）、状态下拉；保存按钮「保存」。
- 空状态：收藏区为空时显示「收藏区还空着，看到有用的东西就记进来。」；筛选无结果时显示「没有符合筛选的收藏。」。
9.3 统计页
- 页头：标题「统计」；说明「柱状图只看最近 7 天 · 环状图、KPI、明细行全部是全部版本口径」。
- KPI 行：4 张卡（≤640px 宽时改 2 列）：代办总数（全部）、已完成（全部）、完成率（全部）、过程节点（全部）；数字 26px 加粗，标签 12.5px 次要文字。
- 柱状图卡片：标题「最近 7 天 · 每天的过程节点数」；7 根柱（按自然日，含今天，从左到右由旧到新）：每柱上方数字（12px，800 粗）、柱体（最大宽 44px，2.5px 边框，圆角 8px 8px 3px 3px，浅蓝底；今天那根星星黄底）、下方日期（MM-DD，今天那根加「·今」）；柱高 = max(4, 节点数/最大值×96) px；图表区高 150px。
- 环状图卡片：标题「全部版本 · 按状态」；SVG 圆环 120×120，半径 46，线宽 16，底环 #EEE；按状态分段，颜色：进行中 #5B8DEF、等待中 #F6C453、需确认 #E8833A、已完成 #58B368、已暂停 #B9B2A5；从顶部（-90°）起按枚举顺序顺时针排布；圆心文字：总数（20px，800 粗）+「条代办」（11px，次要文字）；下方图例逐行「状态：N 条」，色点 11px 圆点、2px 墨线边框。
- 明细卡片：标题「全部版本 · 每天节点明细」；全部版本口径，按天汇总节点数，倒序排列；每行左右分布（日期 / 「N 个节点」），行间 1px 虚线分隔；容器为独立小滚动窗口（高 300px，最小 200px）；无记录时显示「还没有节点记录。」。
- 统计页每次切换进入时重新渲染。
9.4 动态页
- 页头：标题「动态」；说明「全部过程节点 · 最新在最上面」。
- 全部代办的全部过程节点汇总，按创建时间倒序；每条卡片：类型小 pill + 标题加粗 + 元信息（所属代办标题 · 时间 · 进度%）+ 详情正文（有才显示）。
- 列表容器独立滚动窗口，渲染后默认定位到顶部（最新）；空状态显示「还没有任何动态。」。
- 动态页每次切换进入时重新渲染。

10. 统计计算（服务端算，全部按真实时间戳，精确到分钟，不估算）
- total：代办总数；done：状态 = 已完成的数量；doing：状态 ≠ 已完成的数量；byStatus：五种状态各自的数量；completionRate：total>0 时 round(done/total×100)，否则 0；totalEvents：过程节点总数；totalFuture：收藏总数。
- 柱状图 last7Days：最近 7 个自然日（含今天），每天的过程节点数（按 created_at 的日期部分归属）；日期格式 YYYY-MM-DD。
- 明细行 detailRows：全部版本口径，按天汇总节点数，日期倒序。

11. 数据导入（批量导入，HTTP 接口与命令行脚本共用同一份规则）
- 导入格式：{syncItems: [...], futureItems: [...]}；字段与第 4 节一一对应（接口字段 camelCase）；示例只用「示例标题」这类明显虚构的占位内容。
- 校验表（失败的记录整条跳过、不写入，原因记进返回结果的 skipped，其余合法记录继续导入）：title 必填；title 超过 80 字；source 必须是主对话/旁聊/手动；status 不在枚举内；progress 必须是 0-100 的数字（JSON 里不要加引号）；label 必填；label 超过 120 字；detail 超过 500 字符；kind 不在枚举内；导入内容必须是 JSON 对象。
- 去重与覆盖（写死，不可配置）：代办按 title 精确匹配去重——已存在则更新说明类字段与状态，progress 只取最大值，不存在则新建并自动补一条 kind=创建 的节点；节点按 (label, detail, kind, created_at) 四元组去重——已存在则跳过，不存在则追加，节点只追加、不更新、不覆盖；收藏按 title 精确匹配去重——已存在则用导入值覆盖提供的字段（created_at 保留，updated_at 刷新），不存在则新建。
- 幂等：同一份文件导两遍，第二遍只会更新已存在条目、跳过已存在节点，不会产生重复条目或重复节点。
- 两种方式：HTTP 接口 POST /api/import（对应 Space 动作 importData），返回 {ok, summary:{created:{syncItems,events,futureItems}, updated:{syncItems,futureItems}, skipped:[{type,title,reason}]}}；命令行 node scripts/import.js <文件.json> [--db 路径]，退出码 0 全部成功、1 文件读不到或 JSON 非法、2 有记录被跳过（原因打印出来）。
- 导入后核对：调全量接口看条数、进度（重复导入后进度没有变小）、时间线（label、detail、kind、时间精确到分钟、节点数对得上）、统计页（KPI 与最近 7 天柱状图随新数据变化）。

12. 验收清单（建完后逐项核对，全部打勾才算完成；有任何一项对不上就如实汇报）
- 外观：默认主题 A（奶油纸底、粉彩卡片、粗手绘描边、蓝色波浪标题下划线、黑色粉笔按钮）；顶栏小猫会眨眼、尾巴会摆；右上角按钮可切主题 B（高级简约），刷新后选择不丢。
- 开屏：标题「小小日常」+ 标语「把不起眼的小事，攒成喜欢的日子。」+ 旋转太阳 + 星星飞进盒子；点一下或 4 秒后进入。
- 四页：代办/收藏/统计/动态，底部 Liquid Glass 胶囊导航切换，默认代办页；各长列表在各自固定高度窗口内独立滚动，整页不滚动；代办列表默认定位到底部，动态列表默认定位到顶部。
- 代办：新增（source 必填，漏了报错）、进度只升不降（改低被拒并提示）、进度/状态变化自动记节点、完成时星星飞进盒子 + 卡片变淡 + 计数排除；时间线展开/收起、补节点（详情 ≤500 字符，带实时字数统计）、删节点、删条目（均先确认）。
- 收藏：简约文字卡片（标题、一句话摘要、标签、状态），点卡片弹窗看全部六项详情；关键词/标签/状态筛选；不计入代办统计。
- 统计：KPI 4 项；柱状图只看最近 7 天（今天那根黄色）；环状图、KPI、明细行全部是全部版本口径；环状图颜色与第 9.3 节一致。
- 导入：按第 11 节格式导一份示例数据，条数、进度、时间线、统计全部对得上；同一份文件导两遍不产生重复。
- 初始状态：打开是空的（零条目、零收藏、零节点），不带任何种子数据。

13. 技术栈
- 语言与运行环境：Node.js ≥ 22.5（用到内置 node:sqlite，无需编译原生模块）；CommonJS；入口 server.js；默认端口 3000（环境变量 PORT 可改）。
- 依赖：唯一 npm 依赖 express（HTTP 服务与静态文件）。
- 数据：SQLite 单文件 data/workbench.db（首次启动自动创建；WAL 模式；备份直接复制文件）。
- 前端：单页（public/index.html + style.css + app.js），无构建步骤、无框架；主题选择存在浏览器 localStorage，键 wb-theme；页面容器 max-width 760px。
- 时区：服务端日期按本地时间；统计按自然日。
- 目标运行环境对照：Muse Space（fullstack artifact）——REST 端点按第 5 节映射表改成 Space 服务端动作，SQLite 表改成平台存储，行为、校验、口径一字不改；前端单页结构与样式参数直接沿用。

14. 配置
- 本地运行：npm install && npm start，打开 http://localhost:3000；改端口：PORT=8080 npm start。
- 数据文件：data/workbench.db（首次启动自动创建）；备份：停服务后复制该文件；迁移到新机器：把项目文件夹拷过去，再把 workbench.db 放进 data/，npm install && npm start；导出全量 JSON：curl http://localhost:3000/api/bench；清空重来：停服务，删 data/workbench.db（及同名的 -wal / -shm），再启动就是全新的空工作台。
- 导入：POST /api/import（对应 Space 动作 importData）或 node scripts/import.js <文件.json> [--db 路径]，规则见第 11 节；退出码 0 全部成功、1 文件读不到或 JSON 非法、2 有记录被跳过。
- 主题：默认主题 A（小小日常）；右上角按钮切换，localStorage 键 wb-theme，刷新不丢。
- Space 复刻版的配置：初始状态为空，不预置任何条目、收藏、节点；不做旧模块（项目/工具/任务/物料）界面；不做一次性数据迁移动作。
```

附录：参考实现源码（照抄改编；行为、校验、口径以源码为准，样式与动效参数以 style.css 为准）

## 附录 A：public/index.html（前端骨架）

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<title>工作间工作台 · 小小日常</title>
<link rel="stylesheet" href="style.css">
</head>
<body data-theme="cute">

<!-- 开屏 -->
<div id="splash" class="splash" role="dialog" aria-label="开屏">
  <div class="splash-sun" aria-hidden="true">
    <svg viewBox="0 0 100 100"><circle cx="50" cy="50" r="26" fill="#FFD66B" stroke="#2B2B2B" stroke-width="3"/><g stroke="#2B2B2B" stroke-width="3" stroke-linecap="round"><line x1="50" y1="6" x2="50" y2="16"/><line x1="50" y1="84" x2="50" y2="94"/><line x1="6" y1="50" x2="16" y2="50"/><line x1="84" y1="50" x2="94" y2="50"/><line x1="19" y1="19" x2="26" y2="26"/><line x1="74" y1="74" x2="81" y2="81"/><line x1="81" y1="19" x2="74" y2="26"/><line x1="26" y1="74" x2="19" y2="81"/></g><circle cx="42" cy="46" r="3" fill="#2B2B2B"/><circle cx="58" cy="46" r="3" fill="#2B2B2B"/><path d="M42 56 Q50 62 58 56" fill="none" stroke="#2B2B2B" stroke-width="3" stroke-linecap="round"/></svg>
  </div>
  <h1 class="splash-title">小小日常</h1>
  <p class="splash-slogan">把不起眼的小事，攒成喜欢的日子。</p>
  <div class="splash-stage" aria-hidden="true">
    <div class="splash-box">
      <svg viewBox="0 0 120 100"><rect x="14" y="34" width="92" height="56" rx="6" fill="#F6C453" stroke="#2B2B2B" stroke-width="3.5"/><rect x="14" y="34" width="92" height="14" rx="6" fill="#F9D976" stroke="#2B2B2B" stroke-width="3.5"/><line x1="60" y1="48" x2="60" y2="90" stroke="#2B2B2B" stroke-width="3" stroke-dasharray="5 4"/></svg>
    </div>
    <span class="fly-star s1">★</span>
    <span class="fly-star s2">★</span>
    <span class="fly-star s3">★</span>
    <span class="fly-star s4">★</span>
    <span class="fly-star s5">★</span>
  </div>
  <p class="splash-hint">点一下进入工作台</p>
</div>

<!-- 完成庆祝 -->
<div id="celebrate" class="celebrate" aria-hidden="true">
  <div class="celebrate-box">
    <svg viewBox="0 0 120 100"><rect x="14" y="34" width="92" height="56" rx="6" fill="#F6C453" stroke="#2B2B2B" stroke-width="3.5"/><rect x="14" y="34" width="92" height="14" rx="6" fill="#F9D976" stroke="#2B2B2B" stroke-width="3.5"/></svg>
  </div>
  <span class="fly-star c1">★</span>
  <span class="fly-star c2">★</span>
  <span class="fly-star c3">★</span>
  <span class="fly-star c4">★</span>
  <span class="fly-star c5">★</span>
  <p class="celebrate-text">又攒下一颗星星</p>
</div>

<header class="topbar">
  <div class="brand">
    <span class="brand-cat" aria-hidden="true">
      <svg viewBox="0 0 64 64"><g fill="#FFF7E6" stroke="#2B2B2B" stroke-width="3" stroke-linejoin="round"><path d="M14 22 L10 6 L26 14 Z"/><path d="M50 22 L54 6 L38 14 Z"/><circle cx="32" cy="36" r="22"/></g><g class="cat-eyes"><circle cx="24" cy="34" r="2.6" fill="#2B2B2B"/><circle cx="40" cy="34" r="2.6" fill="#2B2B2B"/></g><path d="M28 42 Q32 45 36 42" fill="none" stroke="#2B2B2B" stroke-width="2.5" stroke-linecap="round"/><path class="cat-tail" d="M52 48 Q62 46 60 36" fill="none" stroke="#E8833A" stroke-width="4" stroke-linecap="round"/></svg>
    </span>
    <div>
      <h1 class="brand-title">工作间工作台</h1>
      <p class="brand-sub">小小日常 · 把小事攒成喜欢的日子</p>
    </div>
  </div>
  <button id="themeToggle" class="theme-toggle" title="切换主题" aria-label="切换主题">
    <span aria-hidden="true">🐱</span><span class="theme-label">换个样子</span>
  </button>
</header>

<main id="app">
  <!-- 代办 -->
  <section id="page-todos" class="page active" data-page="todos">
    <div class="page-head">
      <h2 class="wavy">代办总账 · 进行中 <span id="todoCount" class="count-badge">0</span></h2>
      <p class="page-note">计数只算未完成项 · 进度只升不降 · 完成自动归档</p>
    </div>

    <form id="addItemForm" class="card add-form">
      <input id="fTitle" type="text" maxlength="80" placeholder="新代办标题（必填，≤80 字）" required>
      <input id="fSubtitle" type="text" placeholder="一句话说明（可选）">
      <div class="form-row">
        <label>来源 <select id="fSource"><option>主对话</option><option>旁聊</option><option>手动</option></select></label>
        <label>状态 <select id="fStatus"><option>进行中</option><option>等待中</option><option>需确认</option><option>已完成</option><option>已暂停</option></select></label>
        <label>进度 <input id="fProgress" type="number" min="0" max="100" value="0"> %</label>
        <button type="submit" class="btn-chalk">＋ 记下来</button>
      </div>
      <div class="form-row">
        <input id="fCurrent" type="text" placeholder="当前步骤（可选）">
        <input id="fNext" type="text" placeholder="下一步（可选）">
      </div>
    </form>

    <div id="todoList" class="scroll-window" aria-live="polite"></div>
    <p id="todoEmpty" class="empty-note" hidden>
      <span class="empty-art" aria-hidden="true">
        <svg viewBox="0 0 120 80"><g fill="#FFF7E6" stroke="#2B2B2B" stroke-width="3" stroke-linejoin="round"><path d="M28 26 L24 10 L40 18 Z"/><path d="M72 26 L76 10 L60 18 Z"/><ellipse cx="50" cy="48" rx="30" ry="24"/></g><circle cx="40" cy="46" r="2.6" fill="#2B2B2B"/><circle cx="60" cy="46" r="2.6" fill="#2B2B2B"/><path d="M46 54 Q50 57 54 54" fill="none" stroke="#2B2B2B" stroke-width="2.5" stroke-linecap="round"/></svg>
      </span>
      还没有代办，先记下第一件小事吧。
    </p>
  </section>

  <!-- 收藏 -->
  <section id="page-future" class="page" data-page="future">
    <div class="page-head">
      <h2 class="wavy">以后可能用到</h2>
      <p class="page-note">没定日期的东西先收着 · 不计入代办统计 · 点卡片看详情</p>
    </div>
    <div class="filter-bar card">
      <input id="qKeyword" type="search" placeholder="搜关键词…">
      <select id="qStatus"><option value="">全部状态</option><option>收藏中</option><option>已用上</option><option>已过期</option></select>
      <select id="qTag"><option value="">全部标签</option></select>
      <button id="addFutureBtn" class="btn-chalk">＋ 收藏一个</button>
    </div>
    <div id="futureList" class="scroll-window"></div>
    <p id="futureEmpty" class="empty-note" hidden>收藏区还空着，看到有用的东西就记进来。</p>
  </section>

  <!-- 统计 -->
  <section id="page-stats" class="page" data-page="stats">
    <div class="page-head">
      <h2 class="wavy">统计</h2>
      <p class="page-note">柱状图只看最近 7 天 · 环状图、KPI、明细行全部是全部版本口径</p>
    </div>
    <div class="kpi-row" id="kpiRow"></div>
    <div class="card">
      <h3>最近 7 天 · 每天的过程节点数</h3>
      <div id="barChart" class="bar-chart"></div>
    </div>
    <div class="stats-grid">
      <div class="card">
        <h3>全部版本 · 按状态</h3>
        <div id="ringWrap" class="ring-wrap"></div>
        <ul id="statusLegend" class="legend"></ul>
      </div>
      <div class="card">
        <h3>全部版本 · 每天节点明细</h3>
        <div id="detailRows" class="scroll-window small"></div>
      </div>
    </div>
  </section>

  <!-- 动态 -->
  <section id="page-activity" class="page" data-page="activity">
    <div class="page-head">
      <h2 class="wavy">动态</h2>
      <p class="page-note">全部过程节点 · 最新在最上面</p>
    </div>
    <div id="activityList" class="scroll-window"></div>
    <p id="activityEmpty" class="empty-note" hidden>还没有任何动态。</p>
  </section>
</main>

<!-- 底部胶囊导航 -->
<nav class="dock" aria-label="页面导航">
  <button data-nav="todos" class="dock-btn active">📋<span>代办</span></button>
  <button data-nav="future" class="dock-btn">⭐<span>收藏</span></button>
  <button data-nav="stats" class="dock-btn">📊<span>统计</span></button>
  <button data-nav="activity" class="dock-btn">🕐<span>动态</span></button>
</nav>

<!-- 收藏详情弹窗 -->
<div id="futureModal" class="modal" hidden>
  <div class="modal-card">
    <button class="modal-close" data-close="futureModal">✕</button>
    <div id="futureDetail"></div>
  </div>
</div>

<!-- 收藏新增/编辑弹窗 -->
<div id="futureFormModal" class="modal" hidden>
  <div class="modal-card">
    <button class="modal-close" data-close="futureFormModal">✕</button>
    <h3 id="futureFormTitle">收藏一个</h3>
    <form id="futureForm" class="stack-form">
      <input type="hidden" id="ffId">
      <label>标题 *<input id="ffTitle" required maxlength="80"></label>
      <label>一句话摘要<input id="ffSummary"></label>
      <label>为什么有用<textarea id="ffWhy" rows="2"></textarea></label>
      <label>使用场景<textarea id="ffScenario" rows="2"></textarea></label>
      <label>来源<input id="ffSource"></label>
      <label>来源链接<input id="ffSourceUrl" type="url"></label>
      <label>核实要点<textarea id="ffKeyPoints" rows="3"></textarea></label>
      <label>价格 / 有效期<input id="ffPrice"></label>
      <label>标签（逗号分隔）<input id="ffTags"></label>
      <label>状态<select id="ffStatus"><option>收藏中</option><option>已用上</option><option>已过期</option></select></label>
      <button type="submit" class="btn-chalk">保存</button>
    </form>
  </div>
</div>

<!-- 节点新增弹窗 -->
<div id="eventModal" class="modal" hidden>
  <div class="modal-card">
    <button class="modal-close" data-close="eventModal">✕</button>
    <h3>补记一个节点</h3>
    <form id="eventForm" class="stack-form">
      <input type="hidden" id="efItemId">
      <label>标题 *<input id="efLabel" required maxlength="120" placeholder="≤120 字"></label>
      <label>详情<textarea id="efDetail" rows="4" maxlength="500" placeholder="≤500 字符"></textarea></label>
      <p class="char-count"><span id="efCount">0</span> / 500</p>
      <label>类型<select id="efKind"><option>节点</option><option>进度</option><option>状态</option><option>创建</option><option>完成</option><option>备注</option></select></label>
      <button type="submit" class="btn-chalk">记下来</button>
    </form>
  </div>
</div>

<script src="app.js"></script>
</body>
</html>
```

## 附录 B：public/style.css（两套主题 + 全部动效）

```css
/* 工作间工作台 · 样式
 * 主题 A「小小日常」（默认）：奶油纸底、粉彩卡片、粗手绘描边、蓝色波浪标题下划线、
 * 黑色粉笔按钮、内联 SVG 猫/兔子/老鼠/盒子插画、轻动画。
 * 主题 B「高级简约」：干净浅色、细线、克制留白。
 * 主题选择存在 localStorage（wb-theme），刷新不丢。
 */
* { box-sizing: border-box; }
html, body { margin: 0; padding: 0; }
body {
  font-family: "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", system-ui, sans-serif;
  min-height: 100vh;
  padding-bottom: 110px;
  transition: background .3s, color .3s;
}
button, input, select, textarea { font: inherit; }
input, select, textarea { padding: 9px 11px; border-radius: 12px; outline: none; }
button { cursor: pointer; }

/* ---------- 主题 A：小小日常 ---------- */
body[data-theme="cute"] {
  --bg: #FFF6E5;
  --bg-soft: #FFFDF6;
  --card: #FFFFFF;
  --card-pink: #FFE9F0;
  --card-mint: #E6F4EA;
  --card-blue: #E8F0FE;
  --card-yellow: #FFF3C4;
  --ink: #2B2B2B;
  --muted: #8A7F70;
  --line: #2B2B2B;
  --accent: #5B8DEF;
  --accent-soft: #DCE8FF;
  --chalk: #2B2B2B;
  --chalk-text: #FFF6E5;
  --star: #F6C453;
  --shadow: 3px 4px 0 rgba(43, 43, 43, .9);
  background: var(--bg);
  background-image: radial-gradient(rgba(43,43,43,.05) 1px, transparent 1px);
  background-size: 22px 22px;
  color: var(--ink);
}
body[data-theme="cute"] .card {
  background: var(--card);
  border: 3px solid var(--line);
  border-radius: 255px 18px 225px 18px / 18px 225px 18px 255px;
  box-shadow: var(--shadow);
}
body[data-theme="cute"] input, body[data-theme="cute"] select, body[data-theme="cute"] textarea {
  border: 2.5px solid var(--line);
  background: var(--bg-soft);
  color: var(--ink);
}
body[data-theme="cute"] .btn-chalk {
  background: var(--chalk);
  color: var(--chalk-text);
  border: 3px solid var(--chalk);
  border-radius: 255px 14px 225px 14px / 14px 225px 14px 255px;
  padding: 9px 18px;
  font-weight: 700;
  box-shadow: 2px 3px 0 rgba(43,43,43,.35);
}
body[data-theme="cute"] .btn-chalk:active { transform: translate(2px, 2px); box-shadow: none; }
body[data-theme="cute"] .wavy {
  text-decoration: underline wavy var(--accent) 3px;
  text-underline-offset: 7px;
}
body[data-theme="cute"] .dock {
  background: rgba(255, 253, 246, .72);
  border: 3px solid var(--line);
  box-shadow: 0 8px 24px rgba(43,43,43,.18), var(--shadow);
}
body[data-theme="cute"] .dock-btn.active { background: var(--card-yellow); border-color: var(--line); }
body[data-theme="cute"] .count-badge { background: var(--star); border: 2.5px solid var(--line); }
body[data-theme="cute"] .theme-toggle { border: 3px solid var(--line); background: var(--card-yellow); }

/* ---------- 主题 B：高级简约 ---------- */
body[data-theme="minimal"] {
  --bg: #FAFAF8;
  --bg-soft: #FFFFFF;
  --card: #FFFFFF;
  --ink: #1A1A1A;
  --muted: #8A8A8A;
  --line: #E5E5E0;
  --accent: #2563EB;
  --accent-soft: #EFF4FF;
  --chalk: #1A1A1A;
  --chalk-text: #FFFFFF;
  --star: #F59E0B;
  --shadow: 0 1px 3px rgba(0,0,0,.08);
  background: var(--bg);
  color: var(--ink);
}
body[data-theme="minimal"] .card {
  background: var(--card);
  border: 1px solid var(--line);
  border-radius: 14px;
  box-shadow: var(--shadow);
}
body[data-theme="minimal"] input, body[data-theme="minimal"] select, body[data-theme="minimal"] textarea {
  border: 1px solid var(--line);
  background: var(--bg-soft);
  color: var(--ink);
}
body[data-theme="minimal"] .btn-chalk {
  background: var(--chalk);
  color: var(--chalk-text);
  border: 1px solid var(--chalk);
  border-radius: 10px;
  padding: 9px 18px;
  font-weight: 600;
}
body[data-theme="minimal"] .wavy { text-decoration: none; border-bottom: 2px solid var(--accent); padding-bottom: 4px; }
body[data-theme="minimal"] .dock {
  background: rgba(255, 255, 255, .82);
  border: 1px solid var(--line);
  box-shadow: 0 8px 24px rgba(0,0,0,.10);
}
body[data-theme="minimal"] .dock-btn.active { background: var(--accent-soft); border-color: var(--accent-soft); }
body[data-theme="minimal"] .count-badge { background: var(--star); color: #fff; border: none; }
body[data-theme="minimal"] .theme-toggle { border: 1px solid var(--line); background: #fff; }

/* ---------- 顶栏 ---------- */
.topbar {
  max-width: 760px; margin: 0 auto; padding: 20px 18px 8px;
  display: flex; align-items: flex-start; justify-content: space-between; gap: 12px;
}
.brand { display: flex; gap: 12px; align-items: center; }
.brand-cat { width: 56px; height: 56px; flex: none; display: block; }
.brand-cat svg { width: 100%; height: 100%; }
.brand-title { margin: 0; font-size: 24px; letter-spacing: 1px; }
.brand-sub { margin: 4px 0 0; font-size: 13px; color: var(--muted); }
.theme-toggle {
  flex: none; display: flex; align-items: center; gap: 6px;
  padding: 8px 12px; border-radius: 999px; font-size: 14px; font-weight: 700; color: var(--ink);
}
.theme-toggle span[aria-hidden="true"] { font-size: 18px; }

/* ---------- 页面 ---------- */
#app { max-width: 760px; margin: 0 auto; padding: 6px 18px 0; }
.page { display: none; }
.page.active { display: block; }
.page-head h2 { font-size: 20px; margin: 10px 0 4px; }
.page-note { margin: 0 0 14px; font-size: 13px; color: var(--muted); }
.count-badge {
  display: inline-block; min-width: 26px; text-align: center;
  border-radius: 999px; padding: 1px 8px; font-size: 14px; font-weight: 800;
  vertical-align: 2px; margin-left: 4px;
}
.card { padding: 16px; margin-bottom: 16px; }
.card h3 { margin: 0 0 12px; font-size: 16px; }
.page-head h2 { display: inline-block; }

/* ---------- 表单 ---------- */
.add-form { display: flex; flex-direction: column; gap: 10px; }
.add-form input, .add-form select { width: 100%; }
.form-row { display: flex; gap: 10px; flex-wrap: wrap; align-items: end; }
.form-row label { flex: 1; min-width: 120px; font-size: 13px; color: var(--muted); display: flex; flex-direction: column; gap: 4px; }
.form-row input, .form-row select { width: 100%; }
.stack-form { display: flex; flex-direction: column; gap: 10px; }
.stack-form label { font-size: 13px; color: var(--muted); display: flex; flex-direction: column; gap: 4px; }
.stack-form input, .stack-form select, .stack-form textarea { width: 100%; }
.char-count { margin: -4px 0 0; font-size: 12px; color: var(--muted); text-align: right; }

/* ---------- 独立滚动窗口 ---------- */
.scroll-window {
  height: 52vh; min-height: 320px; overflow-y: auto; overscroll-behavior: contain;
  padding: 4px 4px 12px; scrollbar-width: thin; scrollbar-color: var(--accent) transparent;
}
.scroll-window.small { height: 300px; min-height: 200px; }
.scroll-window::-webkit-scrollbar { width: 8px; }
.scroll-window::-webkit-scrollbar-thumb { background: var(--accent); border-radius: 8px; }
.scroll-window::-webkit-scrollbar-track { background: transparent; }

/* ---------- 代办卡片 ---------- */
.todo-card { padding: 14px 16px; margin-bottom: 14px; }
.todo-card.done { opacity: .75; }
.todo-top { display: flex; align-items: baseline; gap: 8px; flex-wrap: wrap; }
.todo-title { margin: 0; font-size: 17px; flex: 1; min-width: 140px; }
.todo-sub { margin: 6px 0 0; font-size: 13.5px; color: var(--muted); }
.badge {
  display: inline-block; font-size: 12px; padding: 2px 9px; border-radius: 999px;
  border: 2px solid var(--line); background: var(--accent-soft); white-space: nowrap;
}
.badge.status-已完成 { background: #D9F2DF; }
.badge.status-等待中 { background: #FFF3C4; }
.badge.status-需确认 { background: #FFE3D6; }
.badge.status-已暂停 { background: #ECECEC; }
.todo-steps { font-size: 13px; color: var(--muted); margin: 8px 0 0; line-height: 1.7; }
.todo-steps b { color: var(--ink); font-weight: 600; }
.stars { font-size: 19px; letter-spacing: 2px; color: var(--star); margin: 8px 0 2px; }
.stars .off { color: #D8D2C4; }
.progress-line { display: flex; align-items: center; gap: 10px; margin-top: 6px; }
.progress-track { flex: 1; height: 12px; border: 2.5px solid var(--line); border-radius: 999px; background: #fff; overflow: hidden; }
.progress-fill { height: 100%; background: repeating-linear-gradient(-45deg, #F6C453 0 8px, #FFD66B 8px 16px); transition: width .4s; }
.progress-num { font-size: 14px; font-weight: 800; min-width: 44px; text-align: right; }
.todo-actions { display: flex; gap: 8px; flex-wrap: wrap; margin-top: 12px; }
.btn-mini {
  border: 2px solid var(--line); background: var(--bg-soft); color: var(--ink);
  border-radius: 999px; padding: 5px 12px; font-size: 13px; font-weight: 600;
}
.btn-mini.danger { border-color: #C0392B; color: #C0392B; }
.todo-actions select { padding: 5px 8px; font-size: 13px; }
.timeline { margin: 12px 0 0; padding: 10px 0 0; border-top: 2px dashed var(--line); list-style: none; }
.timeline li { position: relative; padding: 0 0 12px 18px; font-size: 13.5px; line-height: 1.6; }
.timeline li::before {
  content: ""; position: absolute; left: 2px; top: 7px; width: 8px; height: 8px;
  border-radius: 50%; background: var(--star); border: 2px solid var(--line);
}
.timeline .ev-meta { color: var(--muted); font-size: 12px; }
.timeline .ev-kind {
  display: inline-block; font-size: 11px; border: 1.5px solid var(--line); border-radius: 999px;
  padding: 0 7px; margin-right: 6px; background: var(--accent-soft);
}
.timeline .ev-del { color: var(--muted); font-size: 12px; float: right; border: none; background: none; cursor: pointer; }
.empty-note { text-align: center; color: var(--muted); padding: 28px 12px; font-size: 14px; }
.empty-art { display: block; width: 120px; margin: 0 auto 10px; }
.empty-art svg { width: 100%; }

/* ---------- 收藏 ---------- */
.filter-bar { display: flex; gap: 10px; flex-wrap: wrap; }
.filter-bar input[type="search"] { flex: 2; min-width: 160px; }
.filter-bar select { flex: 1; min-width: 110px; }
.future-card { padding: 14px 16px; margin-bottom: 14px; cursor: pointer; }
.future-card h3 { margin: 0 0 6px; font-size: 16.5px; }
.future-card p { margin: 0; font-size: 13.5px; color: var(--muted); line-height: 1.6; }
.tag-row { display: flex; gap: 6px; flex-wrap: wrap; margin-top: 10px; align-items: center; }
.tag {
  font-size: 12px; border: 1.5px solid var(--line); border-radius: 999px; padding: 1px 9px;
  background: var(--card-mint);
}
.tag.status { background: var(--card-yellow); font-weight: 700; }
.future-detail h3 { margin-top: 0; }
.future-detail dl { margin: 0; font-size: 14px; line-height: 1.7; }
.future-detail dt { font-weight: 700; margin-top: 10px; }
.future-detail dd { margin: 2px 0 0; color: var(--ink); white-space: pre-wrap; word-break: break-word; }
.future-detail .meta-line { color: var(--muted); font-size: 13px; }

/* ---------- 统计 ---------- */
.kpi-row { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; margin-bottom: 16px; }
.kpi { text-align: center; padding: 14px 6px; }
.kpi b { display: block; font-size: 26px; line-height: 1.1; }
.kpi span { font-size: 12.5px; color: var(--muted); }
.bar-chart { display: flex; align-items: flex-end; gap: 8px; height: 150px; padding-top: 8px; }
.bar-col { flex: 1; display: flex; flex-direction: column; align-items: center; gap: 6px; height: 100%; justify-content: flex-end; }
.bar-col .bar-val { font-size: 12px; font-weight: 800; }
.bar-col .bar { width: 100%; max-width: 44px; border: 2.5px solid var(--line); border-radius: 8px 8px 3px 3px; background: var(--card-blue); min-height: 4px; }
.bar-col .bar.today { background: var(--star); }
.bar-col .bar-day { font-size: 11.5px; color: var(--muted); }
.stats-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
@media (max-width: 640px) { .stats-grid { grid-template-columns: 1fr; } .kpi-row { grid-template-columns: repeat(2, 1fr); } }
.ring-wrap { display: flex; justify-content: center; }
.legend { list-style: none; margin: 10px 0 0; padding: 0; font-size: 13.5px; line-height: 1.9; }
.legend .dot { display: inline-block; width: 11px; height: 11px; border-radius: 50%; border: 2px solid var(--line); margin-right: 7px; vertical-align: -1px; }
.detail-row { display: flex; justify-content: space-between; padding: 8px 2px; border-bottom: 1px dashed var(--line); font-size: 13.5px; }
.detail-row:last-child { border-bottom: none; }

/* ---------- 动态 ---------- */
.activity-item { padding: 12px 14px; margin-bottom: 12px; font-size: 13.5px; line-height: 1.65; }
.activity-item .ev-meta { color: var(--muted); font-size: 12px; }

/* ---------- 底部胶囊导航（iOS 26 Liquid Glass） ---------- */
.dock {
  position: fixed; left: 50%; bottom: max(18px, env(safe-area-inset-bottom)); transform: translateX(-50%);
  display: flex; gap: 4px; padding: 8px; border-radius: 999px; z-index: 40;
  backdrop-filter: blur(18px) saturate(1.4); -webkit-backdrop-filter: blur(18px) saturate(1.4);
}
.dock-btn {
  border: 2px solid transparent; background: transparent; border-radius: 999px;
  padding: 8px 16px; font-size: 15px; color: var(--ink);
  display: flex; flex-direction: column; align-items: center; gap: 1px; min-width: 64px;
}
.dock-btn span { font-size: 12px; font-weight: 700; }
.dock-btn.active { font-weight: 800; }

/* ---------- 弹窗 ---------- */
.modal {
  position: fixed; inset: 0; background: rgba(43, 43, 43, .45); z-index: 60;
  display: flex; align-items: center; justify-content: center; padding: 18px;
  backdrop-filter: blur(3px);
}
.modal-card {
  background: var(--bg-soft); border: 3px solid var(--line); border-radius: 20px;
  box-shadow: 6px 8px 0 rgba(43,43,43,.35);
  max-width: 560px; width: 100%; max-height: 84vh; overflow-y: auto; padding: 20px; position: relative;
}
.modal-close {
  position: absolute; top: 10px; right: 12px; border: 2px solid var(--line); background: var(--card-yellow);
  border-radius: 50%; width: 30px; height: 30px; font-size: 14px; line-height: 1;
}

/* ---------- 开屏 ---------- */
.splash {
  position: fixed; inset: 0; z-index: 100; background: var(--bg);
  display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 6px;
  cursor: pointer; transition: opacity .5s; text-align: center; padding: 20px;
}
.splash.hide { opacity: 0; pointer-events: none; }
.splash-sun { width: 92px; height: 92px; animation: spin 24s linear infinite; }
.splash-title { font-size: 44px; margin: 8px 0 0; letter-spacing: 6px; }
.splash-slogan { font-size: 16px; color: var(--muted); margin: 0; }
.splash-stage { position: relative; width: 260px; height: 170px; margin-top: 14px; }
.splash-box { position: absolute; left: 50%; bottom: 0; transform: translateX(-50%); width: 120px; }
.splash-box svg { width: 100%; display: block; }
.splash-hint { font-size: 13px; color: var(--muted); margin-top: 10px; }
.fly-star {
  position: absolute; color: var(--star); font-size: 22px; text-shadow: 1px 1px 0 var(--line);
  animation: flyIntoBox 2.2s ease-in infinite;
}
.fly-star.s1 { left: 8%; top: 6%; animation-delay: 0s; }
.fly-star.s2 { left: 78%; top: 0%; animation-delay: .35s; }
.fly-star.s3 { left: 30%; top: -4%; animation-delay: .7s; font-size: 16px; }
.fly-star.s4 { left: 60%; top: 14%; animation-delay: 1.05s; font-size: 16px; }
.fly-star.s5 { left: 46%; top: 20%; animation-delay: 1.4s; font-size: 28px; }

/* ---------- 完成庆祝 ---------- */
.celebrate {
  position: fixed; inset: 0; z-index: 90; pointer-events: none;
  display: flex; flex-direction: column; align-items: center; justify-content: center;
  opacity: 0; transition: opacity .3s;
}
.celebrate.show { opacity: 1; }
.celebrate-box { width: 130px; position: relative; z-index: 2; }
.celebrate-box svg { width: 100%; }
.celebrate .fly-star { position: absolute; animation: flyIntoBox 1.6s ease-in forwards; }
.celebrate .c1 { left: 30%; top: 30%; }
.celebrate .c2 { left: 62%; top: 26%; animation-delay: .15s; }
.celebrate .c3 { left: 42%; top: 20%; animation-delay: .3s; font-size: 16px; }
.celebrate .c4 { left: 55%; top: 34%; animation-delay: .45s; font-size: 16px; }
.celebrate .c5 { left: 48%; top: 24%; animation-delay: .6s; font-size: 28px; }
.celebrate-text { font-size: 20px; font-weight: 800; margin-top: 18px; }

/* ---------- 轻动画 ---------- */
@keyframes spin { to { transform: rotate(360deg); } }
@keyframes flyIntoBox {
  0% { transform: translate(0, 0) scale(.4) rotate(0deg); opacity: 0; }
  15% { opacity: 1; }
  70% { transform: translate(var(--dx, 0px), 96px) scale(1.15) rotate(200deg); opacity: 1; }
  100% { transform: translate(var(--dx, 0px), 118px) scale(.2) rotate(320deg); opacity: 0; }
}
.fly-star.s1, .celebrate .c1 { --dx: 26px; }
.fly-star.s2, .celebrate .c2 { --dx: -30px; }
.fly-star.s3, .celebrate .c3 { --dx: 12px; }
.fly-star.s4, .celebrate .c4 { --dx: -12px; }
.fly-star.s5, .celebrate .c5 { --dx: 0px; }
.cat-eyes { animation: blink 4.5s infinite; transform-origin: 32px 34px; }
@keyframes blink { 0%, 92%, 100% { transform: scaleY(1); } 95% { transform: scaleY(.1); } }
.cat-tail { animation: wag 2.4s ease-in-out infinite; transform-origin: 52px 48px; }
@keyframes wag { 0%, 100% { transform: rotate(0deg); } 50% { transform: rotate(-16deg); } }
.splash-sun svg { animation: spin 24s linear infinite; }
```

## 附录 C：public/app.js（前端逻辑）

```js
/* 工作间工作台 · 前端
 * 四页：代办 / 收藏 / 统计 / 动态
 * 口径：代办计数只算未完成；进度只升不降（服务端二次校验）；
 * 柱状图只看最近 7 天，环状图、KPI、明细行全部是全部版本口径；
 * 时间全部按真实时间戳算，精确到分钟。
 */
'use strict';

const $ = (s) => document.querySelector(s);
const $$ = (s) => [...document.querySelectorAll(s)];
const STATUS_ENUM = ['进行中', '等待中', '需确认', '已完成', '已暂停'];
const KIND_ENUM = ['创建', '进度', '状态', '节点', '完成', '备注'];

let bench = { syncItems: [], futureItems: [], stats: null };

/* ---------- 主题 ---------- */
function applyTheme(t) {
  document.body.dataset.theme = t;
  localStorage.setItem('wb-theme', t);
  $('.theme-label').textContent = t === 'cute' ? '换个样子' : '回小猫风';
}
applyTheme(localStorage.getItem('wb-theme') || 'cute');
$('#themeToggle').addEventListener('click', () => {
  applyTheme(document.body.dataset.theme === 'cute' ? 'minimal' : 'cute');
});

/* ---------- 开屏 ---------- */
const splash = $('#splash');
function hideSplash() { splash.classList.add('hide'); setTimeout(() => splash.remove(), 600); }
splash.addEventListener('click', hideSplash);
setTimeout(hideSplash, 4000);

/* ---------- 工具 ---------- */
function esc(s) {
  return String(s ?? '').replace(/[&<>"']/g, (c) => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c]));
}
function fmtTime(iso) {
  if (!iso) return '';
  const d = new Date(iso);
  if (Number.isNaN(d.getTime())) return String(iso);
  const p = (n) => String(n).padStart(2, '0');
  return `${d.getFullYear()}-${p(d.getMonth() + 1)}-${p(d.getDate())} ${p(d.getHours())}:${p(d.getMinutes())}`;
}
function fmtDay(iso) { return String(iso || '').slice(0, 10); }
async function api(path, method = 'GET', body) {
  const r = await fetch(path, {
    method,
    headers: { 'Content-Type': 'application/json' },
    body: body ? JSON.stringify(body) : undefined,
  });
  const data = await r.json().catch(() => ({}));
  if (!r.ok || data.ok === false) throw new Error(data.error || `请求失败（${r.status}）`);
  return data;
}
function toast(msg) { alert(msg); }

/* ---------- 导航 ---------- */
$$('.dock-btn').forEach((b) => b.addEventListener('click', () => {
  $$('.dock-btn').forEach((x) => x.classList.toggle('active', x === b));
  $$('.page').forEach((p) => p.classList.toggle('active', p.dataset.page === b.dataset.nav));
  if (b.dataset.nav === 'stats') renderStats();
  if (b.dataset.nav === 'activity') renderActivity();
}));

/* ---------- 庆祝 ---------- */
let celebrateTimer = null;
function celebrate() {
  const el = $('#celebrate');
  el.classList.add('show');
  clearTimeout(celebrateTimer);
  celebrateTimer = setTimeout(() => el.classList.remove('show'), 1900);
}

/* ---------- 数据加载 ---------- */
async function load() {
  bench = await api('/api/bench');
  renderTodos();
  renderFuture();
  renderStats();
  renderActivity();
}

function starsHtml(progress) {
  const filled = Math.round(progress / 20);
  let s = '';
  for (let i = 0; i < 5; i++) s += `<span class="${i < filled ? '' : 'off'}">★</span>`;
  return `<div class="stars" title="进度 ${progress}%">${s}</div>`;
}

/* ---------- 代办页 ---------- */
function renderTodos() {
  const items = bench.syncItems;
  const doing = items.filter((i) => i.status !== '已完成').length;
  $('#todoCount').textContent = doing;
  const list = $('#todoList');
  $('#todoEmpty').hidden = items.length > 0;
  list.innerHTML = items.map((it) => `
    <article class="card todo-card ${it.status === '已完成' ? 'done' : ''}" data-id="${it.id}">
      <div class="todo-top">
        <h3 class="todo-title">${esc(it.title)}</h3>
        <span class="badge">${esc(it.source)}</span>
        <span class="badge status-${esc(it.status)}">${esc(it.status)}</span>
      </div>
      ${it.subtitle ? `<p class="todo-sub">${esc(it.subtitle)}</p>` : ''}
      ${starsHtml(it.progress)}
      <div class="progress-line">
        <div class="progress-track"><div class="progress-fill" style="width:${it.progress}%"></div></div>
        <span class="progress-num">${it.progress}%</span>
      </div>
      <p class="todo-steps">
        ${it.currentStep ? `<b>当前：</b>${esc(it.currentStep)}<br>` : ''}
        ${it.nextStep ? `<b>下一步：</b>${esc(it.nextStep)}` : ''}
      </p>
      <div class="todo-actions">
        <label>进度 <input type="number" min="${it.progress}" max="100" value="${it.progress}" data-progress="${it.id}" style="width:70px"> %</label>
        <select data-status="${it.id}">${STATUS_ENUM.map((s) => `<option ${s === it.status ? 'selected' : ''}>${s}</option>`).join('')}</select>
        <button class="btn-mini" data-add-event="${it.id}">＋ 补节点</button>
        <button class="btn-mini" data-toggle-tl="${it.id}">时间线（${it.events.length}）</button>
        <button class="btn-mini danger" data-del-item="${it.id}">删除</button>
      </div>
      <ul class="timeline" data-timeline="${it.id}" hidden>
        ${it.events.map((ev) => `
          <li>
            <span class="ev-kind">${esc(ev.kind)}</span><b>${esc(ev.label)}</b>
            <span class="ev-meta"> · ${fmtTime(ev.created_at)} · ${ev.progress}%</span>
            <button class="ev-del" data-del-event="${it.id}:${ev.id}" title="删除该节点">✕</button>
            ${ev.detail ? `<div>${esc(ev.detail)}</div>` : ''}
          </li>`).join('') || '<li>还没有节点。</li>'}
      </ul>
    </article>`).join('');
  // 默认定位到最新一条（列表底部）
  list.scrollTop = list.scrollHeight;
}

$('#todoList').addEventListener('change', async (e) => {
  const pid = e.target.dataset.progress;
  const sid = e.target.dataset.status;
  if (pid) {
    const v = Number(e.target.value);
    try {
      const { item } = await api(`/api/sync-items/${pid}`, 'PATCH', { progress: v });
      if (item.status === '已完成') celebrate();
      await load();
    } catch (err) { toast(err.message); await load(); }
  }
  if (sid) {
    try {
      const { item } = await api(`/api/sync-items/${sid}`, 'PATCH', { status: e.target.value });
      if (item.status === '已完成') celebrate();
      await load();
    } catch (err) { toast(err.message); await load(); }
  }
});
$('#todoList').addEventListener('click', async (e) => {
  const addEv = e.target.closest('[data-add-event]');
  const tog = e.target.closest('[data-toggle-tl]');
  const del = e.target.closest('[data-del-item]');
  const delEv = e.target.closest('[data-del-event]');
  if (tog) {
    const tl = document.querySelector(`[data-timeline="${tog.dataset.toggleTl}"]`);
    tl.hidden = !tl.hidden;
  }
  if (addEv) {
    $('#efItemId').value = addEv.dataset.addEvent;
    $('#efLabel').value = '';
    $('#efDetail').value = '';
    $('#efCount').textContent = '0';
    $('#eventModal').hidden = false;
  }
  if (del) {
    if (!confirm('确定删除这条代办及其全部节点吗？')) return;
    await api(`/api/sync-items/${del.dataset.delItem}`, 'DELETE');
    await load();
  }
  if (delEv) {
    const [itemId, eventId] = delEv.dataset.delEvent.split(':');
    if (!confirm('确定删除这个节点吗？')) return;
    await api(`/api/sync-items/${itemId}/events/${eventId}`, 'DELETE');
    await load();
  }
});

$('#addItemForm').addEventListener('submit', async (e) => {
  e.preventDefault();
  const payload = {
    title: $('#fTitle').value.trim(),
    subtitle: $('#fSubtitle').value.trim(),
    source: $('#fSource').value,
    status: $('#fStatus').value,
    progress: Number($('#fProgress').value),
    currentStep: $('#fCurrent').value.trim(),
    nextStep: $('#fNext').value.trim(),
  };
  try {
    await api('/api/sync-items', 'POST', payload);
    e.target.reset();
    $('#fProgress').value = 0;
    await load();
  } catch (err) { toast(err.message); }
});

$('#efDetail').addEventListener('input', (e) => { $('#efCount').textContent = e.target.value.length; });
$('#eventForm').addEventListener('submit', async (e) => {
  e.preventDefault();
  const itemId = $('#efItemId').value;
  try {
    await api(`/api/sync-items/${itemId}/events`, 'POST', {
      label: $('#efLabel').value.trim(),
      detail: $('#efDetail').value,
      kind: $('#efKind').value,
    });
    $('#eventModal').hidden = true;
    await load();
  } catch (err) { toast(err.message); }
});

/* ---------- 收藏页 ---------- */
function tagOptions() {
  const tags = new Set();
  bench.futureItems.forEach((f) => (f.tags || []).forEach((t) => tags.add(t)));
  const sel = $('#qTag');
  const cur = sel.value;
  sel.innerHTML = '<option value="">全部标签</option>' + [...tags].sort().map((t) => `<option>${esc(t)}</option>`).join('');
  sel.value = cur;
}
function renderFuture() {
  tagOptions();
  const kw = ($('#qKeyword').value || '').trim().toLowerCase();
  const st = $('#qStatus').value;
  const tag = $('#qTag').value;
  const list = bench.futureItems.filter((f) =>
    (!kw || (f.title + ' ' + (f.summary || '') + ' ' + (f.tags || []).join(' ')).toLowerCase().includes(kw)) &&
    (!st || f.status === st) &&
    (!tag || (f.tags || []).includes(tag)));
  $('#futureEmpty').hidden = bench.futureItems.length > 0;
  $('#futureList').innerHTML = list.map((f) => `
    <article class="card future-card" data-fid="${f.id}">
      <h3>${esc(f.title)}</h3>
      <p>${esc(f.summary || '（没有一句话摘要）')}</p>
      <div class="tag-row">
        <span class="tag status">${esc(f.status)}</span>
        ${(f.tags || []).map((t) => `<span class="tag">${esc(t)}</span>`).join('')}
        <span style="margin-left:auto;font-size:12px;color:var(--muted)">${fmtDay(f.created_at)}</span>
      </div>
    </article>`).join('') || '<p class="empty-note">没有符合筛选的收藏。</p>';
}
$('#qKeyword').addEventListener('input', renderFuture);
$('#qStatus').addEventListener('change', renderFuture);
$('#qTag').addEventListener('change', renderFuture);

$('#futureList').addEventListener('click', (e) => {
  const card = e.target.closest('[data-fid]');
  if (!card) return;
  const f = bench.futureItems.find((x) => x.id === Number(card.dataset.fid));
  if (!f) return;
  $('#futureDetail').innerHTML = `
    <div class="future-detail">
      <h3>${esc(f.title)}</h3>
      <p class="meta-line">${esc(f.status)} · ${fmtTime(f.created_at)}${f.priceInfo ? ` · ${esc(f.priceInfo)}` : ''}</p>
      <div class="tag-row">${(f.tags || []).map((t) => `<span class="tag">${esc(t)}</span>`).join('')}</div>
      <dl>
        <dt>一句话摘要</dt><dd>${esc(f.summary || '—')}</dd>
        <dt>为什么有用</dt><dd>${esc(f.whyUseful || '—')}</dd>
        <dt>使用场景</dt><dd>${esc(f.scenario || '—')}</dd>
        <dt>来源</dt><dd>${esc(f.source || '—')}${f.sourceUrl ? `\n${esc(f.sourceUrl)}` : ''}</dd>
        <dt>核实要点</dt><dd>${esc(f.keyPoints || '—')}</dd>
        <dt>价格 / 有效期</dt><dd>${esc(f.priceInfo || '—')}</dd>
      </dl>
      <div class="todo-actions">
        <button class="btn-mini" id="editFutureBtn">编辑</button>
        <button class="btn-mini danger" id="delFutureBtn">删除</button>
      </div>
    </div>`;
  $('#futureModal').hidden = false;
  $('#editFutureBtn').addEventListener('click', () => {
    $('#futureModal').hidden = true;
    openFutureForm(f);
  });
  $('#delFutureBtn').addEventListener('click', async () => {
    if (!confirm('确定删除这条收藏吗？')) return;
    await api(`/api/future-items/${f.id}`, 'DELETE');
    $('#futureModal').hidden = true;
    await load();
  });
});

function openFutureForm(f) {
  $('#futureFormTitle').textContent = f ? '编辑收藏' : '收藏一个';
  $('#ffId').value = f ? f.id : '';
  $('#ffTitle').value = f ? f.title : '';
  $('#ffSummary').value = f ? f.summary : '';
  $('#ffWhy').value = f ? f.whyUseful : '';
  $('#ffScenario').value = f ? f.scenario : '';
  $('#ffSource').value = f ? f.source : '';
  $('#ffSourceUrl').value = f ? (f.sourceUrl || '') : '';
  $('#ffKeyPoints').value = f ? f.keyPoints : '';
  $('#ffPrice').value = f ? f.priceInfo : '';
  $('#ffTags').value = f ? (f.tags || []).join('，') : '';
  $('#ffStatus').value = f ? f.status : '收藏中';
  $('#futureFormModal').hidden = false;
}
$('#addFutureBtn').addEventListener('click', () => openFutureForm(null));
$('#futureForm').addEventListener('submit', async (e) => {
  e.preventDefault();
  const id = $('#ffId').value;
  const payload = {
    title: $('#ffTitle').value.trim(),
    summary: $('#ffSummary').value.trim(),
    whyUseful: $('#ffWhy').value.trim(),
    scenario: $('#ffScenario').value.trim(),
    source: $('#ffSource').value.trim(),
    sourceUrl: $('#ffSourceUrl').value.trim(),
    keyPoints: $('#ffKeyPoints').value.trim(),
    priceInfo: $('#ffPrice').value.trim(),
    tags: $('#ffTags').value,
    status: $('#ffStatus').value,
  };
  try {
    if (id) await api(`/api/future-items/${id}`, 'PATCH', payload);
    else await api('/api/future-items', 'POST', payload);
    $('#futureFormModal').hidden = true;
    await load();
  } catch (err) { toast(err.message); }
});

/* ---------- 统计页 ---------- */
const RING_COLORS = { '进行中': '#5B8DEF', '等待中': '#F6C453', '需确认': '#E8833A', '已完成': '#58B368', '已暂停': '#B9B2A5' };
function renderStats() {
  const s = bench.stats;
  if (!s) return;
  $('#kpiRow').innerHTML = `
    <div class="card kpi"><b>${s.total}</b><span>代办总数（全部）</span></div>
    <div class="card kpi"><b>${s.done}</b><span>已完成（全部）</span></div>
    <div class="card kpi"><b>${s.completionRate}%</b><span>完成率（全部）</span></div>
    <div class="card kpi"><b>${s.totalEvents}</b><span>过程节点（全部）</span></div>`;
  const max = Math.max(1, ...s.last7Days.map((d) => d.count));
  $('#barChart').innerHTML = s.last7Days.map((d, i) => `
    <div class="bar-col">
      <span class="bar-val">${d.count}</span>
      <div class="bar ${i === 6 ? 'today' : ''}" style="height:${Math.max(4, (d.count / max) * 96)}px"></div>
      <span class="bar-day">${d.date.slice(5)}${i === 6 ? '·今' : ''}</span>
    </div>`).join('');
  // 环状图（SVG 圆环，全部版本口径）
  const total = Math.max(1, s.total);
  const R = 46, C = 2 * Math.PI * R;
  let offset = 0;
  const segs = STATUS_ENUM.filter((st) => (s.byStatus[st] || 0) > 0).map((st) => {
    const frac = (s.byStatus[st] || 0) / total;
    const seg = `<circle cx="60" cy="60" r="${R}" fill="none" stroke="${RING_COLORS[st]}" stroke-width="16"
      stroke-dasharray="${(frac * C).toFixed(1)} ${C.toFixed(1)}" stroke-dashoffset="${(-offset * C).toFixed(1)}"
      transform="rotate(-90 60 60)"/>`;
    offset += frac;
    return seg;
  }).join('');
  $('#ringWrap').innerHTML = `
    <svg width="120" height="120" viewBox="0 0 120 120">
      <circle cx="60" cy="60" r="${R}" fill="none" stroke="#EEE" stroke-width="16"/>${segs}
      <text x="60" y="56" text-anchor="middle" font-size="20" font-weight="800" fill="currentColor">${s.total}</text>
      <text x="60" y="74" text-anchor="middle" font-size="11" fill="var(--muted)">条代办</text>
    </svg>`;
  $('#statusLegend').innerHTML = STATUS_ENUM.map((st) => `
    <li><span class="dot" style="background:${RING_COLORS[st]}"></span>${st}：${s.byStatus[st] || 0} 条</li>`).join('');
  $('#detailRows').innerHTML = s.detailRows.length
    ? s.detailRows.map((r) => `<div class="detail-row"><span>${r.date}</span><b>${r.count} 个节点</b></div>`).join('')
    : '<p class="empty-note">还没有节点记录。</p>';
}

/* ---------- 动态页 ---------- */
function renderActivity() {
  const all = [];
  bench.syncItems.forEach((it) => it.events.forEach((ev) => all.push({ ...ev, itemTitle: it.title })));
  all.sort((a, b) => (a.created_at < b.created_at ? 1 : -1));
  $('#activityEmpty').hidden = all.length > 0;
  const list = $('#activityList');
  list.innerHTML = all.map((ev) => `
    <article class="card activity-item">
      <span class="ev-kind">${esc(ev.kind)}</span><b>${esc(ev.label)}</b>
      <span class="ev-meta"> · ${esc(ev.itemTitle)} · ${fmtTime(ev.created_at)} · ${ev.progress}%</span>
      ${ev.detail ? `<div>${esc(ev.detail)}</div>` : ''}
    </article>`).join('');
  list.scrollTop = 0; // 最新在最上面，默认定位到最新
}

/* ---------- 弹窗关闭 ---------- */
$$('[data-close]').forEach((b) => b.addEventListener('click', () => { $(`#${b.dataset.close}`).hidden = true; }));
$$('.modal').forEach((m) => m.addEventListener('click', (e) => { if (e.target === m) m.hidden = true; }));

load().catch((err) => { document.body.insertAdjacentHTML('beforeend', `<p style="text-align:center;color:#C0392B">加载失败：${esc(err.message)}</p>`); });
```

## 附录 D：server.js（后端：Express + SQLite，REST 接口与校验）

```js
/**
 * 工作间工作台 · 独立复刻实现
 * Node.js + Express + SQLite（Node 内置 node:sqlite，无需原生编译）
 *
 * 数据口径（与线上工作台一致，仅字段结构，不含任何真实数据）：
 * - 代办条目 sync_items：title、subtitle、source（主对话/旁聊/手动，必填）、
 *   progress 0-100（只升不降）、status（进行中/等待中/需确认/已完成/已暂停）、
 *   currentStep、nextStep、created_at、updated_at、completed_at
 * - 过程节点 sync_events：label（≤120）、detail（≤500）、
 *   kind（创建/进度/状态/节点/完成/备注）、progress、created_at
 * - 收藏 future_items：title、summary、whyUseful、scenario、source、keyPoints、
 *   priceInfo、tags、status（收藏中/已用上/已过期）、created_at、updated_at
 *
 * 启动：npm install && npm start → http://localhost:3000
 * 数据文件：./data/workbench.db（首次启动自动创建；备份/迁移直接复制该文件）
 */
'use strict';

const path = require('path');
const fs = require('fs');
const express = require('express');
const { DatabaseSync } = require('node:sqlite');
const { importData } = require('./lib/import');

const PORT = process.env.PORT ? Number(process.env.PORT) : 3000;
const DATA_DIR = path.join(__dirname, 'data');
const DB_PATH = path.join(DATA_DIR, 'workbench.db');

fs.mkdirSync(DATA_DIR, { recursive: true });
const db = new DatabaseSync(DB_PATH);
db.exec('PRAGMA journal_mode = WAL');
db.exec(`
  CREATE TABLE IF NOT EXISTS sync_items (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    subtitle TEXT NOT NULL DEFAULT '',
    source TEXT NOT NULL,
    progress INTEGER NOT NULL DEFAULT 0,
    status TEXT NOT NULL DEFAULT '进行中',
    current_step TEXT NOT NULL DEFAULT '',
    next_step TEXT NOT NULL DEFAULT '',
    sort_order INTEGER NOT NULL DEFAULT 0,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    completed_at TEXT
  );
  CREATE TABLE IF NOT EXISTS sync_events (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    item_id INTEGER NOT NULL REFERENCES sync_items(id) ON DELETE CASCADE,
    label TEXT NOT NULL,
    detail TEXT NOT NULL DEFAULT '',
    kind TEXT NOT NULL DEFAULT '节点',
    progress INTEGER NOT NULL DEFAULT 0,
    created_at TEXT NOT NULL
  );
  CREATE TABLE IF NOT EXISTS future_items (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    summary TEXT NOT NULL DEFAULT '',
    why_useful TEXT NOT NULL DEFAULT '',
    scenario TEXT NOT NULL DEFAULT '',
    source TEXT NOT NULL DEFAULT '',
    source_url TEXT,
    key_points TEXT NOT NULL DEFAULT '',
    price_info TEXT NOT NULL DEFAULT '',
    tags TEXT NOT NULL DEFAULT '[]',
    status TEXT NOT NULL DEFAULT '收藏中',
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL
  );
`);

const STATUS_ENUM = ['进行中', '等待中', '需确认', '已完成', '已暂停'];
const SOURCE_ENUM = ['主对话', '旁聊', '手动'];
const KIND_ENUM = ['创建', '进度', '状态', '节点', '完成', '备注'];
const FUTURE_STATUS_ENUM = ['收藏中', '已用上', '已过期'];

const nowIso = () => new Date().toISOString();
const clampProgress = (v) => Math.max(0, Math.min(100, Math.round(Number(v) || 0)));

function bad(res, msg) {
  return res.status(400).json({ ok: false, error: msg });
}
function parseTags(input) {
  if (Array.isArray(input)) return input.map(String).map((s) => s.trim()).filter(Boolean);
  if (typeof input === 'string') return input.split(/[,，、]/).map((s) => s.trim()).filter(Boolean);
  return [];
}

/* ---------- 数据整形 ---------- */
function itemRow(r) {
  return {
    id: r.id,
    title: r.title,
    subtitle: r.subtitle,
    source: r.source,
    progress: r.progress,
    status: r.status,
    currentStep: r.current_step,
    nextStep: r.next_step,
    sortOrder: r.sort_order,
    created_at: r.created_at,
    updated_at: r.updated_at,
    completed_at: r.completed_at,
    events: db.prepare('SELECT * FROM sync_events WHERE item_id = ? ORDER BY id ASC')
      .all(r.id).map(eventRow),
  };
}
function eventRow(r) {
  return {
    id: r.id,
    itemId: r.item_id,
    label: r.label,
    detail: r.detail,
    kind: r.kind,
    progress: r.progress,
    created_at: r.created_at,
  };
}
function futureRow(r) {
  let tags = [];
  try { tags = JSON.parse(r.tags || '[]'); } catch { tags = []; }
  return {
    id: r.id,
    title: r.title,
    summary: r.summary,
    whyUseful: r.why_useful,
    scenario: r.scenario,
    source: r.source,
    sourceUrl: r.source_url,
    keyPoints: r.key_points,
    priceInfo: r.price_info,
    tags,
    status: r.status,
    created_at: r.created_at,
    updated_at: r.updated_at,
  };
}
function addEvent(itemId, { label, detail = '', kind = '节点', progress = 0 }) {
  const r = db.prepare(
    'INSERT INTO sync_events (item_id, label, detail, kind, progress, created_at) VALUES (?, ?, ?, ?, ?, ?)'
  ).run(itemId, label, detail, kind, clampProgress(progress), nowIso());
  return eventRow(db.prepare('SELECT * FROM sync_events WHERE id = ?').get(r.lastInsertRowid));
}
function getItem(id) {
  const r = db.prepare('SELECT * FROM sync_items WHERE id = ?').get(id);
  return r ? itemRow(r) : null;
}

/* ---------- 统计（全部按真实时间戳算，精确到分钟，不估算） ---------- */
function computeStats() {
  const items = db.prepare('SELECT * FROM sync_items').all();
  const events = db.prepare('SELECT * FROM sync_events ORDER BY created_at ASC').all();
  const futures = db.prepare('SELECT * FROM future_items').all();

  const total = items.length;
  const done = items.filter((i) => i.status === '已完成').length;
  const doing = items.filter((i) => i.status !== '已完成').length;
  const byStatus = {};
  for (const s of STATUS_ENUM) byStatus[s] = items.filter((i) => i.status === s).length;

  // 柱状图：只看最近 7 天（按自然日，含今天），统计每天的过程节点数
  const days = [];
  const today = new Date();
  today.setHours(0, 0, 0, 0);
  for (let i = 6; i >= 0; i--) {
    const d = new Date(today);
    d.setDate(d.getDate() - i);
    const key = d.toISOString().slice(0, 10);
    days.push({ date: key, count: 0 });
  }
  const dayIndex = new Map(days.map((d, i) => [d.date, i]));
  for (const e of events) {
    const key = String(e.created_at).slice(0, 10);
    if (dayIndex.has(key)) days[dayIndex.get(key)].count += 1;
  }

  // 明细行：全部版本口径，按天汇总节点数（倒序）
  const perDay = new Map();
  for (const e of events) {
    const key = String(e.created_at).slice(0, 10);
    perDay.set(key, (perDay.get(key) || 0) + 1);
  }
  const detailRows = [...perDay.entries()]
    .sort((a, b) => (a[0] < b[0] ? 1 : -1))
    .map(([date, count]) => ({ date, count }));

  return {
    total,
    done,
    doing,
    completionRate: total ? Math.round((done / total) * 100) : 0,
    totalEvents: events.length,
    totalFuture: futures.length,
    byStatus,
    last7Days: days,
    detailRows,
  };
}

/* ---------- 服务 ---------- */
const app = express();
app.use(express.json({ limit: '1mb' }));
app.use(express.static(path.join(__dirname, 'public')));

// 全量数据（结构与线上 getbench 对应）
app.get('/api/bench', (req, res) => {
  const items = db.prepare('SELECT * FROM sync_items ORDER BY sort_order ASC, id ASC').all().map(itemRow);
  const futures = db.prepare('SELECT * FROM future_items ORDER BY id DESC').all().map(futureRow);
  res.json({ ok: true, syncItems: items, futureItems: futures, stats: computeStats() });
});

app.get('/api/stats', (req, res) => res.json({ ok: true, stats: computeStats() }));

// ---- 导入（与 node scripts/import.js 同一份规则，见 lib/import.js 与 DATA-IMPORT.md） ----
app.post('/api/import', (req, res) => {
  try {
    const summary = importData(db, req.body || {});
    res.json({ ok: true, summary });
  } catch (err) {
    res.status(400).json({ ok: false, error: err.message });
  }
});

// ---- 代办条目 ----
app.post('/api/sync-items', (req, res) => {
  const b = req.body || {};
  if (!b.title || typeof b.title !== 'string' || !b.title.trim()) return bad(res, 'title 必填');
  if (b.title.trim().length > 80) return bad(res, 'title 不超过 80 字');
  if (!SOURCE_ENUM.includes(b.source)) return bad(res, 'source 必填，只能是：主对话 / 旁聊 / 手动');
  if (b.status && !STATUS_ENUM.includes(b.status)) return bad(res, 'status 不在枚举内');
  const progress = clampProgress(b.progress ?? 0);
  const status = b.status || '进行中';
  const t = nowIso();
  const maxSort = db.prepare('SELECT COALESCE(MAX(sort_order), 0) AS m FROM sync_items').get().m;
  const r = db.prepare(
    `INSERT INTO sync_items (title, subtitle, source, progress, status, current_step, next_step, sort_order, created_at, updated_at, completed_at)
     VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)`
  ).run(
    b.title.trim(), String(b.subtitle || ''), b.source, progress, status,
    String(b.currentStep || ''), String(b.nextStep || ''),
    maxSort + 1, t, t, status === '已完成' ? t : null
  );
  const item = getItem(r.lastInsertRowid);
  addEvent(item.id, { label: '记录创建', detail: String(b.subtitle || ''), kind: '创建', progress });
  res.status(201).json({ ok: true, item: getItem(item.id) });
});

app.patch('/api/sync-items/:id', (req, res) => {
  const id = Number(req.params.id);
  const cur = db.prepare('SELECT * FROM sync_items WHERE id = ?').get(id);
  if (!cur) return res.status(404).json({ ok: false, error: '条目不存在' });
  const b = req.body || {};
  const patch = {};
  if (b.title !== undefined) {
    if (!String(b.title).trim() || String(b.title).trim().length > 80) return bad(res, 'title 须为 1-80 字');
    patch.title = String(b.title).trim();
  }
  if (b.subtitle !== undefined) patch.subtitle = String(b.subtitle);
  if (b.source !== undefined) {
    if (!SOURCE_ENUM.includes(b.source)) return bad(res, 'source 不在枚举内');
    patch.source = b.source;
  }
  let progressChanged = false;
  let statusChanged = false;
  if (b.progress !== undefined) {
    const p = clampProgress(b.progress);
    if (p < cur.progress) return bad(res, `进度只升不降：当前 ${cur.progress}%，不能改回 ${p}%`);
    patch.progress = p;
    progressChanged = p !== cur.progress;
  }
  if (b.status !== undefined) {
    if (!STATUS_ENUM.includes(b.status)) return bad(res, 'status 不在枚举内');
    patch.status = b.status;
    statusChanged = b.status !== cur.status;
  }
  if (b.currentStep !== undefined) patch.currentStep = String(b.currentStep);
  if (b.nextStep !== undefined) patch.nextStep = String(b.nextStep);
  if (Object.keys(patch).length === 0) return res.json({ ok: true, item: getItem(id) });

  const col = { title: 'title', subtitle: 'subtitle', source: 'source', progress: 'progress', status: 'status', currentStep: 'current_step', nextStep: 'next_step' };
  const sets = Object.keys(patch).map((k) => `${col[k]} = ?`).join(', ');
  const t = nowIso();
  const completedAt = patch.status === '已完成' ? t : (patch.status ? null : cur.completed_at);
  db.prepare(`UPDATE sync_items SET ${sets}, updated_at = ?, completed_at = ? WHERE id = ?`)
    .run(...Object.values(patch), t, completedAt, id);

  const after = getItem(id);
  if (progressChanged) {
    addEvent(id, { label: '进度更新', detail: `进度 ${cur.progress}% → ${after.progress}%`, kind: '进度', progress: after.progress });
  }
  if (statusChanged) {
    const kind = after.status === '已完成' ? '完成' : '状态';
    addEvent(id, { label: '状态变更', detail: `状态 ${cur.status} → ${after.status}`, kind, progress: after.progress });
  }
  res.json({ ok: true, item: getItem(id) });
});

app.delete('/api/sync-items/:id', (req, res) => {
  const id = Number(req.params.id);
  const cur = db.prepare('SELECT * FROM sync_items WHERE id = ?').get(id);
  if (!cur) return res.status(404).json({ ok: false, error: '条目不存在' });
  db.prepare('DELETE FROM sync_events WHERE item_id = ?').run(id);
  db.prepare('DELETE FROM sync_items WHERE id = ?').run(id);
  res.json({ ok: true });
});

// ---- 过程节点 ----
app.post('/api/sync-items/:id/events', (req, res) => {
  const id = Number(req.params.id);
  const cur = db.prepare('SELECT * FROM sync_items WHERE id = ?').get(id);
  if (!cur) return res.status(404).json({ ok: false, error: '条目不存在' });
  const b = req.body || {};
  if (!b.label || typeof b.label !== 'string' || !b.label.trim()) return bad(res, 'label 必填');
  if (b.label.trim().length > 120) return bad(res, 'label 不超过 120 字');
  if (b.detail !== undefined && String(b.detail).length > 500) return bad(res, 'detail 不超过 500 字符');
  if (b.kind && !KIND_ENUM.includes(b.kind)) return bad(res, 'kind 不在枚举内');
  const ev = addEvent(id, {
    label: b.label.trim(),
    detail: String(b.detail || ''),
    kind: b.kind || '节点',
    progress: b.progress !== undefined ? clampProgress(b.progress) : cur.progress,
  });
  res.status(201).json({ ok: true, event: ev });
});

app.delete('/api/sync-items/:id/events/:eventId', (req, res) => {
  const r = db.prepare('DELETE FROM sync_events WHERE id = ? AND item_id = ?')
    .run(Number(req.params.eventId), Number(req.params.id));
  if (r.changes === 0) return res.status(404).json({ ok: false, error: '节点不存在' });
  res.json({ ok: true });
});

// ---- 收藏区 ----
app.post('/api/future-items', (req, res) => {
  const b = req.body || {};
  if (!b.title || typeof b.title !== 'string' || !b.title.trim()) return bad(res, 'title 必填');
  if (b.status && !FUTURE_STATUS_ENUM.includes(b.status)) return bad(res, 'status 不在枚举内');
  const t = nowIso();
  const r = db.prepare(
    `INSERT INTO future_items (title, summary, why_useful, scenario, source, source_url, key_points, price_info, tags, status, created_at, updated_at)
     VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)`
  ).run(
    b.title.trim(), String(b.summary || ''), String(b.whyUseful || ''), String(b.scenario || ''),
    String(b.source || ''), b.sourceUrl ? String(b.sourceUrl) : null,
    String(b.keyPoints || ''), String(b.priceInfo || ''),
    JSON.stringify(parseTags(b.tags)), b.status || '收藏中', t, t
  );
  res.status(201).json({ ok: true, item: futureRow(db.prepare('SELECT * FROM future_items WHERE id = ?').get(r.lastInsertRowid)) });
});

app.patch('/api/future-items/:id', (req, res) => {
  const id = Number(req.params.id);
  const cur = db.prepare('SELECT * FROM future_items WHERE id = ?').get(id);
  if (!cur) return res.status(404).json({ ok: false, error: '收藏不存在' });
  const b = req.body || {};
  const patch = {};
  for (const [key, col] of [['title', 'title'], ['summary', 'summary'], ['whyUseful', 'why_useful'], ['scenario', 'scenario'], ['source', 'source'], ['sourceUrl', 'source_url'], ['keyPoints', 'key_points'], ['priceInfo', 'price_info']]) {
    if (b[key] !== undefined) patch[col] = String(b[key]);
  }
  if (b.tags !== undefined) patch.tags = JSON.stringify(parseTags(b.tags));
  if (b.status !== undefined) {
    if (!FUTURE_STATUS_ENUM.includes(b.status)) return bad(res, 'status 不在枚举内');
    patch.status = b.status;
  }
  if (patch.title !== undefined && !patch.title.trim()) return bad(res, 'title 不能为空');
  if (Object.keys(patch).length === 0) return res.json({ ok: true, item: futureRow(cur) });
  const sets = Object.keys(patch).map((k) => `${k} = ?`).join(', ');
  db.prepare(`UPDATE future_items SET ${sets}, updated_at = ? WHERE id = ?`)
    .run(...Object.values(patch), nowIso(), id);
  res.json({ ok: true, item: futureRow(db.prepare('SELECT * FROM future_items WHERE id = ?').get(id)) });
});

app.delete('/api/future-items/:id', (req, res) => {
  const r = db.prepare('DELETE FROM future_items WHERE id = ?').run(Number(req.params.id));
  if (r.changes === 0) return res.status(404).json({ ok: false, error: '收藏不存在' });
  res.json({ ok: true });
});

app.use((req, res) => res.status(404).json({ ok: false, error: 'not found' }));

app.listen(PORT, () => {
  console.log(`工作间工作台已启动：http://localhost:${PORT}`);
  console.log(`数据文件：${DB_PATH}`);
});
```

## 附录 E：lib/import.js（导入逻辑，接口与命令行脚本共用）

```js
/**
 * 导入逻辑（API 路由与命令行脚本共用）
 *
 * 导入格式：
 * {
 *   "syncItems": [
 *     { "title": "…", "subtitle": "…", "source": "主对话|旁聊|手动",
 *       "progress": 0, "status": "进行中|等待中|需确认|已完成|已暂停",
 *       "currentStep": "…", "nextStep": "…",
 *       "events": [ { "label": "…", "detail": "…", "kind": "创建|进度|状态|节点|完成|备注",
 *                     "progress": 0, "created_at": "2026-01-01T00:00:00.000Z" } ] }
 *   ],
 *   "futureItems": [
 *     { "title": "…", "summary": "…", "whyUseful": "…", "scenario": "…",
 *       "source": "…", "sourceUrl": "…", "keyPoints": "…", "priceInfo": "…",
 *       "tags": ["…"], "status": "收藏中|已用上|已过期" }
 *   ]
 * }
 *
 * 去重 / 覆盖规则（写死，不可配置，避免误操作）：
 * - 代办条目按 title 精确匹配去重。已存在 → 更新说明类字段与状态，
 *   progress 只取 max（只升不降，导入也不能把进度写回去）；
 *   不存在 → 新建，并自动补一条 kind=创建 的节点（与手工新建一致）。
 * - 节点按 (label, detail, kind, created_at) 四元组去重，已存在则跳过，
 *   不存在则追加；节点不更新、不覆盖。
 * - 收藏条目按 title 精确匹配去重。已存在 → 用导入值覆盖提供的字段
 *   （created_at 保留，updated_at 刷新）；不存在 → 新建。
 * - 校验失败的记录整条跳过（不写入），原因记进 summary.skipped，
 *   其余合法记录继续导入；progress 非法（非数字、<0、>100）直接拒绝该条。
 */
'use strict';

const STATUS_ENUM = ['进行中', '等待中', '需确认', '已完成', '已暂停'];
const SOURCE_ENUM = ['主对话', '旁聊', '手动'];
const KIND_ENUM = ['创建', '进度', '状态', '节点', '完成', '备注'];
const FUTURE_STATUS_ENUM = ['收藏中', '已用上', '已过期'];

const nowIso = () => new Date().toISOString();
const clampProgress = (v) => Math.max(0, Math.min(100, Math.round(Number(v) || 0)));

function validProgress(v) {
  return typeof v === 'number' && Number.isFinite(v) && v >= 0 && v <= 100;
}
function parseTags(input) {
  if (Array.isArray(input)) return input.map(String).map((s) => s.trim()).filter(Boolean);
  if (typeof input === 'string') return input.split(/[,，、]/).map((s) => s.trim()).filter(Boolean);
  return [];
}

/** 校验一条代办；返回 null 表示通过，否则返回原因字符串 */
function validateSyncItem(b) {
  if (!b || typeof b !== 'object') return '不是对象';
  if (!b.title || typeof b.title !== 'string' || !b.title.trim()) return 'title 必填';
  if (b.title.trim().length > 80) return 'title 超过 80 字';
  if (!SOURCE_ENUM.includes(b.source)) return 'source 必须是：主对话 / 旁聊 / 手动';
  if (b.status !== undefined && !STATUS_ENUM.includes(b.status)) return 'status 不在枚举内';
  if (b.progress !== undefined && !validProgress(b.progress)) return 'progress 必须是 0-100 的数字';
  if (b.events !== undefined && !Array.isArray(b.events)) return 'events 必须是数组';
  for (const ev of b.events || []) {
    const r = validateEvent(ev);
    if (r) return `节点校验失败：${r}`;
  }
  return null;
}
function validateEvent(ev) {
  if (!ev || typeof ev !== 'object') return '不是对象';
  if (!ev.label || typeof ev.label !== 'string' || !ev.label.trim()) return 'label 必填';
  if (ev.label.trim().length > 120) return 'label 超过 120 字';
  if (ev.detail !== undefined && String(ev.detail).length > 500) return 'detail 超过 500 字符';
  if (ev.kind !== undefined && !KIND_ENUM.includes(ev.kind)) return 'kind 不在枚举内';
  if (ev.progress !== undefined && !validProgress(ev.progress)) return 'progress 必须是 0-100 的数字';
  if (ev.created_at !== undefined && Number.isNaN(Date.parse(ev.created_at))) return 'created_at 不是合法时间';
  return null;
}
function validateFutureItem(b) {
  if (!b || typeof b !== 'object') return '不是对象';
  if (!b.title || typeof b.title !== 'string' || !b.title.trim()) return 'title 必填';
  if (b.status !== undefined && !FUTURE_STATUS_ENUM.includes(b.status)) return 'status 不在枚举内';
  return null;
}

function insertEvent(db, itemId, ev) {
  const t = ev.created_at && !Number.isNaN(Date.parse(ev.created_at)) ? new Date(ev.created_at).toISOString() : nowIso();
  return db.prepare(
    'INSERT INTO sync_events (item_id, label, detail, kind, progress, created_at) VALUES (?, ?, ?, ?, ?, ?)'
  ).run(itemId, String(ev.label).trim(), String(ev.detail || ''), ev.kind || '节点',
    ev.progress !== undefined ? clampProgress(ev.progress) : 0, t);
}

/**
 * 执行导入。db 为 node:sqlite 的 DatabaseSync 实例。
 * 返回 { created: {syncItems, events, futureItems}, updated: {syncItems, futureItems},
 *         skipped: [{type, title, reason}], errors: [] }
 * 导入是幂等的：同一份文件重复导入，第二次只会更新已存在条目、跳过已存在节点，
 * 不会产生重复条目或重复节点。
 */
function importData(db, payload) {
  const summary = {
    created: { syncItems: 0, events: 0, futureItems: 0 },
    updated: { syncItems: 0, futureItems: 0 },
    skipped: [],
  };
  if (!payload || typeof payload !== 'object') throw new Error('导入内容必须是 JSON 对象');

  for (const b of payload.syncItems || []) {
    const reason = validateSyncItem(b);
    const title = b && typeof b.title === 'string' ? b.title.trim() : '(无标题)';
    if (reason) { summary.skipped.push({ type: 'syncItem', title, reason }); continue; }
    const progress = b.progress !== undefined ? clampProgress(b.progress) : 0;
    const status = b.status || '进行中';
    const t = nowIso();
    const existing = db.prepare('SELECT * FROM sync_items WHERE title = ?').get(title);
    let itemId;
    if (existing) {
      db.prepare(
        `UPDATE sync_items SET subtitle = ?, source = ?, progress = MAX(progress, ?), status = ?,
         current_step = ?, next_step = ?, updated_at = ?, completed_at = ? WHERE id = ?`
      ).run(
        String(b.subtitle || ''), b.source, progress, status,
        String(b.currentStep || ''), String(b.nextStep || ''), t,
        status === '已完成' ? (existing.completed_at || t) : null, existing.id
      );
      itemId = existing.id;
      summary.updated.syncItems += 1;
    } else {
      const maxSort = db.prepare('SELECT COALESCE(MAX(sort_order), 0) AS m FROM sync_items').get().m;
      const r = db.prepare(
        `INSERT INTO sync_items (title, subtitle, source, progress, status, current_step, next_step, sort_order, created_at, updated_at, completed_at)
         VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)`
      ).run(title, String(b.subtitle || ''), b.source, progress, status,
        String(b.currentStep || ''), String(b.nextStep || ''), maxSort + 1, t, t,
        status === '已完成' ? t : null);
      itemId = r.lastInsertRowid;
      summary.created.syncItems += 1;
      // 与手工新建一致：自动补一条“创建”节点
      insertEvent(db, itemId, { label: '记录创建', detail: String(b.subtitle || ''), kind: '创建', progress, created_at: t });
      summary.created.events += 1;
    }
    for (const ev of b.events || []) {
      const dup = db.prepare(
        'SELECT id FROM sync_events WHERE item_id = ? AND label = ? AND detail = ? AND kind = ? AND created_at = ?'
      ).get(itemId, String(ev.label).trim(), String(ev.detail || ''), ev.kind || '节点',
        ev.created_at && !Number.isNaN(Date.parse(ev.created_at)) ? new Date(ev.created_at).toISOString() : '');
      if (dup) continue;
      insertEvent(db, itemId, ev);
      summary.created.events += 1;
    }
  }

  for (const b of payload.futureItems || []) {
    const reason = validateFutureItem(b);
    const title = b && typeof b.title === 'string' ? b.title.trim() : '(无标题)';
    if (reason) { summary.skipped.push({ type: 'futureItem', title, reason }); continue; }
    const t = nowIso();
    const existing = db.prepare('SELECT * FROM future_items WHERE title = ?').get(title);
    const row = [
      String(b.summary || ''), String(b.whyUseful || ''), String(b.scenario || ''),
      String(b.source || ''), b.sourceUrl ? String(b.sourceUrl) : null,
      String(b.keyPoints || ''), String(b.priceInfo || ''),
      JSON.stringify(parseTags(b.tags)), b.status || '收藏中',
    ];
    if (existing) {
      db.prepare(
        `UPDATE future_items SET summary = ?, why_useful = ?, scenario = ?, source = ?, source_url = ?,
         key_points = ?, price_info = ?, tags = ?, status = ?, updated_at = ? WHERE id = ?`
      ).run(...row, t, existing.id);
      summary.updated.futureItems += 1;
    } else {
      db.prepare(
        `INSERT INTO future_items (title, summary, why_useful, scenario, source, source_url, key_points, price_info, tags, status, created_at, updated_at)
         VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)`
      ).run(title, ...row, t, t);
      summary.created.futureItems += 1;
    }
  }

  return summary;
}

module.exports = { importData, STATUS_ENUM, SOURCE_ENUM, KIND_ENUM, FUTURE_STATUS_ENUM };
```

*文件完。复刻时按提示词全文搭建；初始状态为空，不带任何种子数据。*
