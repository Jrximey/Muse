# 超级羊毛空间 · 复刻提示词（完整版）

用途：把下面代码块里的内容发给自己的 Muse，它会按此搭建一个一样的超级羊毛空间。

改动（相对原框架包）：
- 广告已删：标题区作者注明整段删除；提示词内不要求写作者名，不放广告、推广链接、联系方式。
- 风格已定死：方向 B 清单报纸，不走三方向自选；风格依据与链接见第 2 节。
- 后来意见已并入：第 13 节。
- 体例：规格文档写法，表格 + 条款，不写叙事；全部链接与参数以原文为准。
- 另附第 15 节技术栈、第 16 节配置，附录是复刻包全部源码原文（种子数据不附，从 3 条框架种子起步）。

```text
1. 任务
搭建一个 fullstack Space，命名为「超级羊毛空间」，放到侧边栏。定位：全球优惠 × 论坛爆料 × 免费额度，一站薅齐。

2. 风格
- 方向：清单报纸风（方向 B）。亮黄底、红黑大字、爆炸贴价签，报纸标题风，信息密度高、更新频繁。
- 风格依据：花叔 Design skill，alchaincyf/huashu-design v3.3.0，仓库地址 https://github.com/alchaincyf/huashu-design。按本提示词给出的样式参数直接做，不用再走三方向自选流程，不用装 skill；仓库链接备查，样式细节以本提示词为准。
- 导航吸顶。
- 动效克制：只保留黑色截止滚动条的跑马灯与必要的悬停反馈，删除其他装饰动效。
- 页面不写作者名，不放广告、推广链接、联系方式。

3. 页面结构（从上到下）
1) 标题区：主标题「超级羊毛空间」；副标题「全球优惠 × 论坛爆料 × 免费额度 —— 一站薅齐」；可配一个装饰性小爆贴（样式与文字随风格走，不强制）。
2) 黑色截止滚动条：黑底 #111、黄字 #ffcf00、700 粗、14px、padding 9px 14px、margin 20px 0、3px 黑边框、overflow hidden、单行不换行。内容为近期截止事项，格式如「11-15 截止：Anker 电站抽奖 · 11-30 截止：七牛云每天 1 亿 Token · 12-31 截止：YouTrip 4% 返现 · 今日论坛新增 6 条」。必须自动横向轮播（跑马灯），不是静止单行：轨道 display flex、width max-content，含两段内容完全相同的 .ticker-chunk（第二段 aria-hidden），CSS 关键帧横向平移 translateX(0) → translateX(-50%)、30 秒匀速、无限循环，滚完正好接上、不跳帧；鼠标悬停暂停；仅在用户开启系统减动效（prefers-reduced-motion）时改为静止展示。动画不得用 @media (min-width: 768px) 之类的宽度门槛限制——所有宽度都要滚动。只写 overflow-x: auto 或静止单行是不合格的。
3) 顶部总览四卡：优惠 / 额度 / 帖子 / 7 天内截止。
4) 红色「马上截止」榜：聚合三区 30 天内到期条目，一行横滑卡片，卡片高 116px。
5) 三个分区（标签切换，默认全部或按以下顺序）：全球优惠、论坛爆料、免费额度。
6) 已结束档案：过期优惠与已结束额度单独归档查看。

4. 分区与分类
- 全球优惠 7 分类：ai（AI 订阅）、crypto（Crypto）、ucard（U 卡）、bank（海外银行）、vps（VPS/云服务）、software（软件与数字服务）、other（其他）。
- 论坛爆料 4 源：LINUX DO（linuxdo）、小众软件（appinn）、NodeSeek（nodeseek）、V2EX（v2ex），只留近 7 天的帖。
- 免费额度 5 分类：llm_api（大模型 API）、ai_app（AI 应用试用）、cloud（云服务）、devtool（开发工具）、compute（免费算力）。

5. 搜索与筛选
- 统一关键词搜索（标题、简介、厂商）。
- 只看已核实：仅显示 verification = verified 的优惠 / verified = true 的额度。
- 只看免费：仅显示真正免费，优惠 cost_type = free，额度 costType = free。
- 按到期排序：额度按到期时间排序，无到期时间的排后面，显示「未公布」。

6. 手动刷新（步进式）
- 页面提供手动刷新按钮。点击后按分区/来源步进推进，前端实时显示进度（当前分类/来源、已完成/剩余），不许整轮塞进一个请求。
- 优惠逐分类步进（一次一个分类，refreshDealCategory）。
- 论坛一次 refreshForum，四源并行抓取、按来源记成功/失败。
- 雷达步进式：radarStartRefresh 秒回 → 按来源分小段 radarStep 推进 → radarFinish 收尾；单次提取超时 55 秒，失败段自动重试一次。

7. 数据模型

7.1 优惠（deals）
| 字段 | 类型 | 说明 |
| title | 字符串，必填（≥3 字符） | 活动名称 |
| category | 枚举 | ai / crypto / ucard / bank / vps / software / other |
| summary | 字符串 | 优惠内容 |
| value_text | 文本 | 实际价值文本，如 $400、Free Trial |
| value_usd | 数字，可空 | 实际价值（美元） |
| conditions | 字符串 | 参与条件 |
| regions | 字符串，可空 | 适用国家或地区 |
| start_date | 日期 YYYY-MM-DD，可空 | 开始时间 |
| end_date | 日期 YYYY-MM-DD，可空 | 截止时间 |
| steps | 字符串 | 参与步骤 |
| official_url | 字符串，可空 | 官方活动链接（无官网时为空） |
| source_name / source_url | 字符串 | 信息来源名 / 来源链接 |
| last_verified_at | ISO 时间戳 | 最后验证时间 |
| risk_notes | 字符串 | 风险提示 |
| id | 数字主键 | 系统字段 |
| cost_type | 枚举 | free 真正免费 / trial 免费试用 / deposit_required 需要充值 / trading_volume 需要交易量 / invite_required 需要邀请条件 / paid_discount 付费折扣 |
| verification | 枚举 | verified 已核实 / unverified 待核实 |
| status | 枚举 | active 在架 / expired 已过期 |
| first_seen_at | ISO 时间戳 | 首次发现时间 |
规则：不编造优惠，不把未经证实的信息当作事实；优先官方网站、官方公告和可信来源；无法验证的标「待核实」；区分真正免费、免费试用、需要充值、需要交易量、需要邀请条件。抽奖奖池金额不计入实际价值（代码级拦截：抽奖/有机会类强制不计金额价值、不进高价值统计）。

7.2 论坛帖子（posts）
| 字段 | 类型 | 说明 |
| id | 数字主键 | 系统字段 |
| title | 字符串 | 帖子标题，原文照抄 |
| source | 枚举 | linuxdo / appinn / nodeseek / v2ex |
| tag | 枚举 | 免费 / 限免 / 低价 |
| author | 字符串，可空 | 发帖人（搜索兜底来源无作者时为 null） |
| publishedAt | 时间，可空 | 发帖时间；LINUX DO / NodeSeek 为搜索摘要推断，非论坛原生时间戳，个别可能差一天 |
| discoveredAt | ISO 时间戳 | 发现时间 |
| heat | 数字 | 热度（回帖数）；除 V2EX 外其余三源搜索兜底不带回帖数，热度为 0 |
| url | 字符串 | 帖子链接 |
| excerpt | 字符串 | 摘要，原文片段照抄 |
规则：只留近 7 天的帖；论坛帖是网友爆料，须标来源和「待核实」，不能当已验证优惠推；头条（hero）取热度最高的一条。

7.3 免费额度（offers）
| 字段 | 类型 | 说明 |
| title | 字符串 | 标题 |
| summary | 字符串 | 简介 |
| quota | 字符串 | 额度，如「每天 1 亿 Token 免费」 |
| conditions | 字符串 | 领取条件 |
| region | 字符串 | 适用地区，可为「未注明」 |
| cost / costType | 文本 / 枚举 | 成本文本；costType = free / trial / credit |
| risk | 字符串 | 风险，可为「未注明」 |
| expiresAt / expiryText | 日期 YYYY-MM-DD 或 null / 文本 | 到期时间；没有公布就写「未公布」，如「至 2026-11-30」 |
| sourceName / sourceUrl | 字符串 | 来源名 / 来源链接，每条线索保留来源链接 |
| officialUrl | 字符串 | 官方领取入口 |
| lastVerified | 日期 YYYY-MM-DD | 最后核实日期 |
| id | 数字主键 | 系统字段 |
| vendor | 字符串 | 厂商名 |
| category | 枚举 | llm_api 大模型 API / ai_app AI 应用试用 / cloud 云服务 / devtool 开发工具 / compute 免费算力 |
| verified | 布尔 | true 已核实 / false 未核实 |
| status | 枚举 | active 在架 / ended 已结束 |
| firstSeen | 日期 | 首次发现日期 |
规则：找不到官方依据就标「未核实」；到期自动转入已结束档案；七项评分（额度、可信度、领取难度、实用性、适用人群、紧迫性、风险）v1 未做，不得编造评分。

7.4 采集记录（run history）
每轮采集按来源/分类单独记一行，字段：轮次 id、开始/结束时间、找到条数（found）、新增（inserted）、更新（updated）、过期（expired）、状态（ok / partial / 部分失败）、备注（note，失败时写清分类与原因分类：搜索/提取 × 超时/限流/网络/校验）。采集记录与轮次状态是验收依据，不得清空、不得改写。

8. 服务端动作（20 个，缺一不可。原框架 19 个，后来数据治理又加了 1 个 governanceCleanup。动作名大小写说明：服务端注册的动作名为小驼峰，如 refreshDealCategory；artifact.list_actions 返回的为全小写，如 refreshdealcategory；两者指同一动作）
| 动作 | 参数 | 说明 |
| dealsBoard | {} | 返回全部优惠、采集轮次记录、统计数（active / expired / expiring_7d / high_value / verified / unverified） |
| forumBoard | {} | 返回当前论坛看板：头条帖、各来源分栏、条数、最新一轮刷新状态 |
| radarBoard | {} | 返回全部额度（在架 + 已结束档案）、最新一轮刷新（含各来源结果）、服务端当天日期（Asia/Shanghai） |
| listPosts | {limit（默认 100，最大 200）, source（可选：linuxdo / appinn / nodeseek / v2ex）, tag（可选：免费 / 限免 / 低价）} | 按来源/标签筛选列出帖子，最新在前 |
| refreshDealCategory | {category: ai / crypto / ucard / bank / vps / software / other} | 采集一个优惠分类全流程（搜索 + 推理提取 + 去重入库 + 过期归档），失败记自己的一行分类记录；定时刷新的基本单元 |
| refreshAllDeals | {} | 整轮采集：按顺序逐分类跑，每分类入库后才跑下一个，失败分类重试一次（更小数据量），最后归档过期；仅供手动/代理整轮跑，定时刷新不用它 |
| ingestDeals | {deals: [...]（最多 50 条；单条字段与 addDeal 相同）} | 存入外部研究任务收集的优惠候选，执行与定时采集相同的去重与过期规则 |
| refreshForum | {} | 抓取 LINUX DO、小众软件、NodeSeek、V2EX 最新帖子，只留近 7 天，按来源记成功/失败 |
| radarRefreshSource | {source: lanmao / jidan / baipiaoji / openrouter} | 驱动一个雷达来源的剩余分段（从轮次状态里存的分段游标续跑），跑完若是最后一个未完成来源则自动收尾本轮；每日刷新的基本单元 |
| radarRefreshAll | {} | 可续跑清扫：轮询驱动本轮每个未完成来源的剩余分段（每源一次有界推进，约 300 秒总预算），全部来源有结果后收尾；每日 10:35 跑一次 |
| radarStartRefresh | {} | 开始一轮雷达刷新，秒回轮次 id；随后由 radarStep 推进、radarFinish 收尾，单次请求不跑长 |
| radarStep | {runId: 数字, source: lanmao / jidan / baipiaoji / openrouter, chunkIndex: 0-30 的整数} | 推进一轮刷新：单来源单分段（抓取 + 一次有界推理提取 + 入库），反复调用直到该来源完成；某分段提取失败返回 chunkFailed=true，用同一个 chunkIndex 再调一次可重试一次，第二次失败则跳过该段 |
| radarFinish | {runId: 数字} | 收尾一轮刷新：下架过期额度、为最多 12 条解析官方领取链接、启动 AIHot 浏览任务、按来源结果定轮次最终状态 |
| radarSeedInitial | {} | 一次性写入 3 条建站时已核实种子（ZCode、OpenRouter :free、七牛云 Conatus），幂等：已存在则更新，永不重复 |
| saveAiHotFindings | {runId: 数字, items: [{title, vendor, category, ...}], note: "", readOk: true} | 保存 AIHot 浏览任务从 https://aihot.news/free-tokens 读到的额度，并把 AIHot 来源结果记到刷新轮次上；单条必填 title / vendor / category（llm_api / ai_app / cloud / devtool / compute），其余字段有默认值（sourceUrl / officialUrl 默认 https://aihot.news/free-tokens） |
| bootstrapRefresh | {} | 轻量首次加载：只做秒回的无推理工作——写入雷达种子 + 跑一次纯抓取的论坛刷新，数秒完成；优惠分类与雷达整轮不链在这里，各走自己的独立定时调用 |
| addDeal | 全部 16 个字段必填：title（≥3 字符）、category、summary、value_text、value_usd（可 null）、conditions、regions、start_date（可 null）、end_date（可 null）、steps、official_url、source_url、source_name、verification（verified / unverified）、cost_type（free / trial / deposit_required / trading_volume / invite_required / paid_discount）、risk_notes | 手动加一条优惠，带来源链接 |
| updateDeal | {id: 数字, status: active / expired（可选）, verification: verified / unverified（可选）} | 改一条优惠的核实状态或生命周期状态（人工精选用） |
| deleteDeal | {id: 数字} | 按 id 删一条优惠 |
| governanceCleanup | {} | 一次性数据治理（幂等）：按归一化规则合并已确认的重复优惠/帖子/额度，修正错配的 source/official 链接，清洗 offers.vendor 为厂商短名，清掉指向通用导航页的 official_url，并用官方模型列表刷新 OpenRouter :free 条目；只合并重复组，不删非重复条目 |

9. 采集与刷新逻辑

9.1 优惠
- 7 分类各一个独立定时任务（refreshDealCategory），每 2 小时一轮、彼此错开 12 分钟（锚点见第 10 节）。
- 每次调用只做一个分类：搜索 → 推理提取 → 去重入库 → 过期归档；失败只影响该分类，并单独记一行带原因的采集记录。
- 重试：失败分类重试一次，形状为 3 条结果 / 最多 3 条 / 75 秒（少进少出、多给时间）。
- 看板「立即采集」改逐分类步进带进度显示；原整轮动作 refreshAllDeals 保留给手动整轮跑，改为顺序执行、逐分类落库。
- 去重：官方入口与厂商+标题两级兜底（见 9.4）。
- 过期自动归档：截止日期已过的优惠移入已结束档案，不删除。
- 抽奖奖池金额不计入实际价值（代码级拦截：抽奖/有机会类强制不计金额价值、不进高价值统计）。

9.2 论坛
- 定时任务每小时跑一次 refreshForum（锚点 18:08:23，Asia/Shanghai）。
- 四个来源与抓取方式：V2EX 公开 API，正常；小众软件 RSS，正常；LINUX DO 的 /latest.json 直连被 Cloudflare 拦（403），走搜索索引兜底，发帖日期按搜索摘要推断，非论坛原生时间戳，个别可能差一天，热度为 0（搜索兜底不带回帖数）；NodeSeek 直连被封（403），走搜索索引兜底，同上，日期为推断、热度为 0。
- 只留近 7 天的帖，超期清掉；每轮按来源记成功/失败，挂了在版面顶部黄条标出。
- 论坛帖是网友爆料，须标来源和「待核实」，不能当已验证优惠推。泛词命中的帖子一律标待核实，不要当可参与优惠推（已知案例：NodeSeek 一条 ProtonMail 政策通知帖是泛词命中、非可参与优惠）。

9.3 雷达
- 四个来源各一个独立定时调用（radarRefreshSource），每天：09:41 懒猫 / 09:53 鸡蛋 / 10:05 白嫖计 / 10:17 OpenRouter（Asia/Shanghai）；最后完成的来源自动收尾本轮。
- 10:35 加一次 radarRefreshAll 可续跑清扫（轮询驱动本轮每个未完成来源的剩余分段，约 300 秒总预算），全部来源有结果后收尾。
- 分段：懒猫 6 条一段；鸡蛋 3 条一段；白嫖计 7 条一段；单次提取超时 55 秒。
- 轮次状态：每段进度和重试次数存进轮次状态；失败先原地重试一次，再失败跳过该段继续整源；撞截止（时间预算用尽）不记失败、不推进，下次调用从原段续跑。
- 四个来源与抓取方式：懒猫 AI（lanmao）：https://lanmao.ai/zh/offers.md，站上有 341 条人工核实表；本轮候选 48 条（新增/有变的），6 条一段。赛博鸡蛋（jidan）：https://jidan.si/c/credit，列表 24 条。白嫖计（baipiaoji）：https://baipiaoji.com/limits.json，结构化 JSON，131 条已核实（共列 700），CC BY 4.0 需署名回链。OpenRouter 官方核查（openrouter）：官方模型列表 API；查官方模型列表、记录 :free 数量（阵容会轮换，以实查为准）；如 Crouton Alpha 未在官方列表出现，标「未核实」。AIHot Token 羊毛（aihot）：https://aihot.news/free-tokens，客户端渲染页，须走浏览任务读取、回传后由 saveAiHotFindings 入库；不是直连抓取。
- 官方链接解析移到收尾限量做（radarFinish 最多 12 条）。
- 种子：建站时先写 3 条已核实种子（radarSeedInitial，幂等）：ZCode、七牛云 Conatus、OpenRouter :free（见第 12 节）。
- 到期自动转入已结束档案；找不到官方依据标「未核实」；每条线索保留来源链接。

9.4 去重
- 优惠去重：官方活动链接相同即同一条；无官方链接时用厂商 + 标题两级兜底（先比官方入口，再比厂商+标题）。
- 额度去重：同上两级兜底。
- 论坛去重：同一来源同一帖子链接只留一条。
- 已知案例：ZCode 曾因种子与 AIHot 回传来源链接不同出现两条，已用两级兜底修掉，去重后只剩一条（种子，已核实）。

9.5 失败记录与公示
- 失败要按原因分类记进采集记录（搜索/提取 × 超时/限流/网络/校验），不得只记「失败」二字。
- 部分失败不得记整体成功：轮次状态为 partial 或备注写「部分失败：分类[原因]」，看板顶部黄条公示失败的分类/来源。

10. 定时任务清单（13 个，全部启用；时区 Asia/Shanghai）
| 任务 id | 动作 | 参数 | 时间 |
| chao-ji-yang-mao-refresh-ai | refreshDealCategory | {"category":"ai"} | 锚点 17:21，每 2 小时 |
| chao-ji-yang-mao-refresh-crypto | refreshDealCategory | {"category":"crypto"} | 锚点 17:33，每 2 小时 |
| chao-ji-yang-mao-refresh-ucard | refreshDealCategory | {"category":"ucard"} | 锚点 17:45，每 2 小时 |
| chao-ji-yang-mao-refresh-bank | refreshDealCategory | {"category":"bank"} | 锚点 17:57，每 2 小时 |
| chao-ji-yang-mao-refresh-vps | refreshDealCategory | {"category":"vps"} | 锚点 18:09，每 2 小时 |
| chao-ji-yang-mao-refresh-software | refreshDealCategory | {"category":"software"} | 锚点 18:21，每 2 小时 |
| chao-ji-yang-mao-refresh-other | refreshDealCategory | {"category":"other"} | 锚点 18:33，每 2 小时 |
| chao-ji-yang-mao-refresh-forum-1h | refreshForum | {} | 锚点 18:08:23，每 1 小时 |
| chao-ji-yang-mao-radar-lanmao | radarRefreshSource | {"source":"lanmao"} | 09:41，每天 |
| chao-ji-yang-mao-radar-jidan | radarRefreshSource | {"source":"jidan"} | 09:53，每天 |
| chao-ji-yang-mao-radar-baipiaoji | radarRefreshSource | {"source":"baipiaoji"} | 10:05，每天 |
| chao-ji-yang-mao-radar-openrouter | radarRefreshSource | {"source":"openrouter"} | 10:17，每天 |
| chao-ji-yang-mao-radar-sweep | radarRefreshAll | {} | 10:35，每天 |
注意：旧的雷达整轮定时任务 chao-ji-yang-mao-refresh-radar-daily 已删除，不得恢复。旧的整轮优惠任务 global-deal-hunter-refresh-2h 也已删除，与本空间无关，不得恢复。

11. 已修复的坑（搭建时必须按本节执行，不得用旧做法。每条格式：规则 / 禁止 / 依据）

11.1 优惠采集：单分类独立任务，错峰跑
- 规则：7 个分类拆成 7 个独立单分类定时任务，每 2 小时一轮、彼此错开 12 分钟（锚点：ai 17:21、crypto 17:33、ucard 17:45、bank 17:57、vps 18:09、software 18:21、other 18:33，Asia/Shanghai）；每次调用只做一个分类的搜索 + 提取 + 入库，失败只影响该分类，并单独记一行带原因的采集记录；重试用 3 条结果 / 最多 3 条 / 75 秒。
- 禁止：7 分类并行塞进一次调用；把重试超时上限调低（60 秒 → 45 秒会掐死慢而能成的调用）；只调超时数值修结构问题（50 秒 → 80 秒无效）。
- 依据：单分类 33.7 秒；7 分类并行 64.8 秒，叠加整点推理拥堵后整批超时。

11.2 雷达：分来源独立调用 + 断点续跑
- 规则：雷达拆成四个分来源独立定时调用（09:41 懒猫 / 09:53 鸡蛋 / 10:05 白嫖计 / 10:17 OpenRouter，最后完成的来源自动收尾），加 10:35 一次可续跑清扫（radarRefreshAll）；每段进度和重试次数存进轮次状态；失败先原地重试一次，再失败跳过该段继续整源；撞截止不记失败、不推进，下次调用从原段续跑；懒猫分段 6 条。
- 禁止：一个调用串跑约 16 段提取；一段提取失败就整源放弃；懒猫分段过大（12 条一段）。
- 依据：单调用串跑 16 段，593 秒仍 partial、懒猫整源失败；懒猫站上 341 条、本轮候选 48 条，每段提取几十秒，600 秒预算跑不完。

11.3 bootstrap 只做秒回工作
- 规则：bootstrapRefresh 只保留秒回的无推理工作（雷达种子 + 论坛抓取），数秒完成；优惠分类和雷达整轮不链在 bootstrap 里，各走自己的独立定时调用。
- 禁止：把种子 + 论坛 + 7 个优惠分类 + 整轮雷达全塞进一次 bootstrap 调用。
- 依据：一个调用只有一个推理截止预算，前段吃光预算、尾部被拒绝启动（雷达三段全报 deadline too close）。

11.4 手动刷新必须步进式
- 规则：手动刷新改步进式——radarStartRefresh 秒回，按来源分小段推进（懒猫 6 条/段、白嫖计 7 条/段、赛博鸡蛋 3 条/段），每段一次短请求，前端实时显示进度；单次提取超时 55 秒，失败段自动重试一次；官方链接解析移到收尾限量做。
- 禁止：整轮核实（四源抓取 + 多轮 AI 提取 + 十几个详情页抓取）全塞进一个请求。
- 依据：单次请求耗时数分钟，超网关等待上限，前端只收到 Gateway request timed out，而服务端其实已落库。

11.5 失败必须分类记录、公示，不得记整体成功
- 规则：失败按「搜索/提取 × 超时/限流/网络/校验」分类写进采集记录；部分失败明确标「部分失败：分类[原因]」，看板顶部黄条公示；任一分类/来源失败，轮次不得记整体成功。
- 禁止：try/catch 吞掉单分类错误后整体返回 ok。
- 依据：早期曾出现“定时任务显示成功、实际 7 分类全超时、0 条入库”的假成功。

11.6 去重用官方入口与厂商+标题两级兜底
- 规则：去重先比官方入口（官方链接 / 官方领取入口），没有官方链接时再比厂商 + 标题；两级都对不上才算新条目。
- 禁止：只比单一字段（如只比标题或只比来源链接）。
- 依据：ZCode 因种子与 AIHot 回传来源链接不同，同一条额度在板上出现两条。

12. 初始种子数据（框架种子）
以下 3 条是框架启动时种下的数据（radarSeedInitial，幂等：已存在则更新，永不重复），不是数据快照。新空间的优惠、帖子、额度库一律不导入旧快照，靠定时任务自己采集慢慢补。

种子 1（ZCode）
- id：1；标题：智谱 ZCode 新用户 5 天免费；厂商：智谱 ZCode；分类：devtool
- 简介：ZCode 新用户连接 BigModel 账号后自动获得体验套餐：首次使用起 5 天内，每天 800 万 Token 免费额度，不用先付费就能在真实项目里跑 Agent
- 额度：5 天免费 · 每天 800 万 Token（GLM-5.3 300 万/天 + GLM-5.3-Flash 500 万/天）
- 领取条件：新用户；下载 ZCode 客户端登录，首次启动选择「连接 BigModel」完成授权
- 适用地区：全球；成本：免费，免绑卡、无需预充值；costType：trial
- 风险：体验期只有 5 天，结束后即失效；两份额度各算各的，每天刷新
- 到期时间：expiresAt=null；expiryText：自首次使用起 5 天
- 来源：赛博鸡蛋；来源链接：https://jidan.si/free/252-zcode-new-user-5day-trial-8m-tokens-daily；官方领取入口：https://zcode.z.ai/
- 最后核实日期：2026-11-12；首次发现：2026-11-12；核实状态：verified=true；生命周期：status=active

种子 2（OpenRouter :free，verified=false，标「未核实」）
- id：2；标题：OpenRouter:free 免费模型（含 Crouton Alpha）；厂商：OpenRouter；分类：llm_api
- 简介：OpenRouter 提供一批:free 后缀免费模型，阵容不定期轮换。懒猫 AI 2026-11-07 记录为 18 个；2026-11-12 查 OpenRouter 官方模型列表 API 显示 13 个:free，且未找到名为 Crouton Alpha 的模型，该单条暂无官方依据
- 额度：免费模型调用（:free 系列，当前官方列表 13 个）
- 领取条件：邮箱注册；需海外网络；适用地区：海外；成本：免费；costType：free
- 风险：免费模型阵容会不定期轮换，限速低于付费档；Crouton Alpha 未在官方当前模型列表中查到
- 到期时间：expiresAt=null；expiryText：未公布（常驻免费层，阵容轮换）
- 来源：懒猫 AI；来源链接：https://lanmao.ai/zh/o/openrouter-free-models/；官方领取入口：https://openrouter.ai/models
- 最后核实日期：2026-11-12；首次发现：2026-11-12；核实状态：verified=false；生命周期：status=active

种子 3（七牛云 Conatus）
- id：3；标题：七牛云 Conatus 融合模型限时免费；厂商：七牛云；分类：llm_api
- 简介：1024 程序员节活动期间，已实名认证账号每天可免费调用 Conatus 融合模型 1 亿 Token，每日 00:00 重置；用完直接停止调用，不扣费。模型 ID 为 qiniu/conatus-free，1M 上下文
- 额度：每天 1 亿 Token 免费
- 领取条件：国内手机号注册并完成实名认证；未认证不发放免费额度
- 适用地区：国内直连；成本：免费；任意一笔满 100 元到账充值可升至每日 10 亿（付费升档，非本条范围）；costType：trial
- 风险：Conatus 是匿名融合模型，官方未公布具体组成，效果以实测为准；活动结束即停止调用，不要把生产流量压在上面
- 到期时间：expiresAt=2026-11-30；expiryText：至 2026-11-30
- 来源：懒猫 AI；来源链接：https://lanmao.ai/zh/o/qiniu-conatus-free-daily-100m-tokens/；官方领取入口：https://www.qiniu.com/ai/free-models/conatus-2026
- 最后核实日期：2026-11-12；首次发现：2026-11-12；核实状态：verified=true；生命周期：status=active

13. 后来意见适配（原空间建好后用户又提的几轮意见，复刻时直接按最终状态做，不用再走一遍返工）
- 作者名清除：页面任何位置都不写作者名，不留作者注明行。
- 导航吸顶：顶部导航滚动时吸顶固定，始终可见。
- 动效克制：只保留黑色截止滚动条的跑马灯与必要的悬停反馈，删掉其他装饰动效。
- 三组重复合并：用 governanceCleanup 做一次性数据治理（幂等）：按归一化规则合并已确认的重复优惠/帖子/额度，修正错配的 source/official 链接，清洗 offers.vendor 为厂商短名，清掉指向通用导航页的 official_url，并用官方模型列表刷新 OpenRouter :free 条目；只合并重复组，不删非重复条目。原空间治理后优惠总数从 94 并到 73 再并到 64，计数口径以去重后的实际条数为准。
- 红色「马上截止」榜：一行横滑卡片，卡片高 116px。
- 未定的不做：P1/P2 清单用户还没定，复刻时不要擅自开工。

14. 验收清单（建完后逐项核对，全部打勾才算完成；有任何一项对不上就如实汇报）
- 外观与结构：风格为清单报纸风（亮黄底、红黑大字、爆炸贴价签），导航吸顶；主标题「超级羊毛空间」、副标题「全球优惠 × 论坛爆料 × 免费额度 —— 一站薅齐」；页面上没有作者名、没有广告；黑色截止滚动条自动横向轮播（所有宽度都会动，手机上也要动，不是静止单行）、顶部总览四块白卡、红色「马上截止」榜齐全；三个分区（全球优惠 / 论坛爆料 / 免费额度）标签切换正常；已结束档案可查看。
- 功能：关键词搜索、只看已核实、只看免费、按到期排序均可用；手动刷新为步进式（前端实时显示进度），不整轮塞进一个请求。
- 数据：3 条框架种子已写入（ZCode、七牛云 Conatus、OpenRouter :free 未核实，Crouton Alpha 未出现），字段与第 12 节一致；ZCode 在额度里只有一条（去重两级兜底生效）；库不含旧快照：优惠、帖子、额度均靠定时任务采集慢慢补，不导入旧数据。
- 动作与定时任务：服务端动作 20 个（原框架 19 个 + 数据治理 1 个），动作名与第 8 节一致；定时任务 13 个，id 与时间表与第 10 节一致（7 个优惠分类每 2 小时错峰、论坛每小时、雷达每日 5 个）；旧的雷达整轮任务与整轮优惠任务均不存在（不得恢复）。
- 采集逻辑：优惠为单分类独立调用、错峰 12 分钟；重试为 3 条结果 / 最多 3 条 / 75 秒；雷达为分来源独立调用 + 断点续跑；懒猫分段 6 条；失败重试一次再跳过该段；撞截止不记失败；bootstrap 只做秒回工作（种子 + 论坛抓取）；失败按原因分类记入采集记录、看板顶部黄条公示；部分失败不记整体成功。
- 首次完整采集跑完后：雷达轮次 status 为 ok、五源全绿；优惠各分类均有成功记录。允许的正常现象：个别分类偶发提取超时（如 software 提取超时、记为部分失败），属定稿逻辑内的可接受现象——失败只影响该分类、下轮重试；不得因此改回并行整轮做法。

15. 技术栈
- 语言与运行环境：Node.js ≥ 22.5（用到内置 node:sqlite，无需编译原生模块）；CommonJS（package.json 的 "type": "commonjs"）；入口 server.js；默认端口 3000（环境变量 PORT 可改）。
- 依赖（仅 3 个）：express ^4.21.2（HTTP 服务与静态文件）、node-cron ^3.0.3（13 个定时任务）、undici ^6.21.3（只在配了 httpProxy 时用，代理请求）。
- 数据：SQLite 单文件 data/wool.db（首次启动自动创建；WAL 模式；备份直接复制文件）；种子快照 seed-data/*.json（首次启动自动导入——注意：本复刻提示词不附种子数据，复刻的空间从 3 条框架种子起步，靠定时任务自己采集）。
- 前端：单页（public/index.html + style.css + app.js），无构建步骤、无框架；手机优先（max-width 720px）。
- 配置加载优先级：环境变量 > config.json > 默认值（见附录 lib/config.js）；config.json 不进 git、不进压缩包，里面不要放密钥——本项目不需要任何密钥。
- 时区：Asia/Shanghai（服务端日期与定时任务）。
- 接口与线上动作的对应关系：见附录 README.md 的接口一览表（19 个端点一一对应线上 19 个动作，另有 import / export / health 3 个本地附加接口）。
- 目标运行环境对照：Muse Space（fullstack artifact）——REST 端点按第 8 节与附录 README 的映射表改成 Space 服务端动作，SQLite 表改成平台存储，node-cron 定时任务改成 Space 的定时任务（时间表见第 10 节）；前端单页结构与样式参数直接沿用。
- 注意（时间表默认值不同）：附录 config.example.json 里的时间表是本地包的默认值，与第 10 节线上时间表锚点不完全一致——雷达五源完全一致（09:41/09:53/10:05/10:17/10:35）；优惠 7 分类本地默认值用整点分钟（ai :00、bank :12、crypto :24、software :36、ucard :48、vps 奇数小时 :00、other 奇数小时 :12，每 2 小时），线上锚点是 17:21/17:33/17:45/17:57/18:09/18:21/18:33；论坛本地默认值是每小时 :05，线上锚点是 18:08:23。复刻 Space 时按第 10 节，本地跑包时按 config.example.json。
- 注意（分类名默认值不同）：附录 config.example.json 里的分类中文名是本地包的默认值（ai AI 工具、bank 银行开户、crypto 加密返利、software 软件订阅、ucard 虚拟卡、vps 服务器、other 其他羊毛），与第 4 节线上分类名不完全一致；复刻 Space 时按第 4 节。

16. 配置（部署与配置方法）
- 本地运行：npm install && npm start，打开 http://localhost:3000；改端口：PORT=8080 npm start。
- 配置文件：cp config.example.json config.json 再改；优先级：环境变量 > config.json > 默认值。
- 全部配置项：port（默认 3000，环境变量 PORT）、dbPath（默认 data/wool.db，WOOL_DB_PATH）、timezone（默认 Asia/Shanghai，WOOL_TZ）、fetchTimeoutMs（默认 20000 毫秒，WOOL_FETCH_TIMEOUT_MS）、userAgent（默认 Chrome 131 UA，被某站 403 时可换一个）、httpProxy（默认空字符串即直连，WOOL_HTTP_PROXY；代理路径未在本机验证）、disableScheduler（默认 false，设 true 停掉全部 13 个定时任务，WOOL_DISABLE_SCHEDULER=1）、dealCategories / dealCategoryNames / dealSources、forumSources / forumSourceNames / forumSourceUrls、radarCategories / radarCategoryNames / radarSources、schedules（13 个定时任务的时间表）；NODE_ENV 只影响日志啰嗦程度，Docker 里默认 production。
- 增删分类/来源：改 config.json，不用改代码。新增一个优惠分类改三处：dealCategories 里加代号、dealCategoryNames 里加中文名、dealSources 里加该分类的抓取来源 URL 列表；论坛来源与雷达来源同理（完整写法见附录 CONFIG.md）。
- 定时任务：应用内 13 个（node-cron），时间表见第 10 节；本地包默认值见 config.example.json（与第 10 节锚点不同处见第 15 节）；停掉全部定时任务：WOOL_DISABLE_SCHEDULER=1 npm start。
- 数据：首次启动自动导入 seed-data 快照（复刻版提示词不附种子数据，从 3 条框架种子起步）；删库重建：停服务，删 data/wool.db（及同名的 -wal / -shm），再启动；备份：停服务后复制 data/wool.db 一个文件，或调 GET /api/export 导出全量 JSON；迁移到新机器：把项目文件夹拷过去，再把 wool.db 放进 data/，npm install && npm start；导入：POST /api/import 或 node scripts/import.js <文件.json>。
- 健康检查：GET /api/health，返回数量、种子、定时任务状态。
- Docker：docker build -t wool . && docker run -p 3000:3000 wool；Dockerfile 见附录（FROM node:22-alpine，npm install --omit=dev，EXPOSE 3000，CMD node server.js，NODE_ENV=production）；数据文件在 data/，要持久化需挂卷。
- 采集器验证状态（2026-12-04 本机核实，实话）：已验证能取——OpenRouter 模型列表 API、V2EX 最新 API、小众软件 RSS、AIHot 免费额度页、懒猫 AI 结构化数据文件、赛博鸡蛋 JSON-LD 清单、白嫖计首页；待验证——LINUX DO（本机直连失败、走代理 403）、NodeSeek（本机 403/超时）、优惠分类通用抓取（启发式提取，未做端到端入库验证）；任何一个来源失败只影响该来源：记一条失败的采集记录，旧数据保留，页面会注明失败来源。
- Space 复刻版的配置：按第 10 节建 13 个定时任务；初始只写 3 条框架种子（第 12 节）；数据从空起步，不导入旧快照。
```


附录：复刻包源码原文（照抄改编；行为、校验、口径以源码为准；种子数据不附，见第 16 节）

## 附录 A：server.js（后端入口：Express + SQLite，19 个接口 + 定时任务）

```js
/**
* 超级羊毛空间 · 独立复刻实现
* Node.js + Express + SQLite（Node 内置 node:sqlite，无需编译原生模块）
*
* 三区：全球优惠（7 分类）/ 论坛爆料（4 源）/ 免费额度（5 分类）。
* 19 个线上动作一一对应成 REST 接口（见 README.md「接口一览」）。
* 首次启动自动导入 seed-data/ 下的快照（优惠 728 / 帖子 113 / 额度 367）；
* 之后靠应用内定时任务（node-cron，13 个）自己刷新。
*
* 启动：npm install && npm start → http://localhost:3000
* 数据文件：./data/wool.db（首次启动自动创建；备份/迁移直接复制该文件）
*/
'use strict';

const path = require('path');
const fs = require('fs');
const express = require('express');
const { DatabaseSync} = require('node:sqlite');
const cfg = require('./lib/config');
const { ensureSchema, dealRow, postRow, offerRow, runRow, computeDealStats} = require('./lib/db');
const { importData, seedFrameworkOffers} = require('./lib/import');
const fetchers = require('./lib/fetchers');
const { startScheduler} = require('./lib/scheduler');

const PORT = cfg.port || 3000;
const DATA_DIR = path.join(__dirname, path.dirname(cfg.dbPath || 'data/wool.db'));
const DB_PATH = path.isAbsolute(cfg.dbPath)? cfg.dbPath: path.join(__dirname, cfg.dbPath);
const SEED_DIR = path.join(__dirname, 'seed-data');

fs.mkdirSync(path.dirname(DB_PATH), { recursive: true});
const db = new DatabaseSync(DB_PATH);
db.exec('PRAGMA journal_mode = WAL');
ensureSchema(db);

const nowIso = () => new Date().toISOString();
function serverToday() {
try {
return new Intl.DateTimeFormat('en-CA', { timeZone: cfg.timezone || 'Asia/Shanghai'}).format(new Date());
} catch {
return new Date().toISOString().slice(0, 10);
}
}
function bad(res, msg) { return res.status(400).json({ ok: false, error: msg});}
function normTitle(t) {
return String(t || '').toLowerCase().replace(/[\s\-_·•，。、！？!?,.()（）《》'"“”]+/g, '');
}

/* ---------- 首次启动自动导入种子快照 ---------- */
function autoSeed() {
const n = db.prepare('SELECT COUNT(*) c FROM deals').get().c;
if (n > 0) return null;
const summary = { deals: 0, posts: 0, offers: 0, runs: 0, skipped: 0};
for (const f of ['deals.json', 'forum.json', 'radar.json']) {
const p = path.join(SEED_DIR, f);
if (!fs.existsSync(p)) continue;
const payload = JSON.parse(fs.readFileSync(p, 'utf8'));
const s = importData(db, payload);
for (const k of Object.keys(summary)) summary[k] += s[k] || 0;
}
seedFrameworkOffers(db);
console.log(`首次启动：已导入种子快照 ${JSON.stringify(summary)}`);
return summary;
}
const seedSummary = autoSeed();

/* ---------- 采集记录 ---------- */
function recordRun(kind, scope, startedAt) {
const r = db.prepare(
'INSERT INTO runs (kind, scope, status, found, inserted, updated, expired, note, started_at, finished_at) VALUES (?,?,?, 0, 0, 0, 0,?,?,?)'
).run(kind, scope, 'running', '', startedAt, null);
return r.lastInsertRowid;
}
function finishRun(id, { status, found = 0, inserted = 0, updated = 0, expired = 0, note = ''}) {
db.prepare('UPDATE runs SET status=?, found=?, inserted=?, updated=?, expired=?, note=?, finished_at=? WHERE id=?')
.run(status, found, inserted, updated, expired, note, nowIso(), id);
}

/* ---------- 入库（去重：优惠按归一化标题+来源；帖子按 URL；额度按归一化标题+来源） ---------- */
function nextId(table) {
const r = db.prepare(`SELECT COALESCE(MAX(id), 0) + 1 AS n FROM ${table}`).get();
return r.n;
}
function upsertDeal(d) {
const key = normTitle(d.title);
const ex = db.prepare('SELECT * FROM deals WHERE source_name = ?').all(d.source_name || '')
.find((r) => normTitle(r.title) === key);
const t = nowIso();
if (ex) {
// 启发式抓取的条目只有标题、没有正文（summary == title）时，不覆盖已有的正文/步骤/风险提示
const thin = (d.summary || '') === d.title || !(d.summary || '').trim();
db.prepare(`UPDATE deals SET summary=?, value_text=?, value_usd=?, cost_type=?, status=?,
verification=?, end_date=?, source_url=?, official_url=?, conditions=?, steps=?, risk_notes=?,
last_verified_at=? WHERE id=?`).run(
thin ? ex.summary : (d.summary || ''), d.value_text || ex.value_text, d.value_usd ?? ex.value_usd,
d.cost_type || 'free', d.status || 'active', d.verification === 'verified' ? 'verified' : ex.verification, d.end_date || ex.end_date,
d.source_url || ex.source_url, d.official_url || ex.official_url,
thin ? ex.conditions : (d.conditions || ''), thin ? ex.steps : (d.steps || ''),
thin ? ex.risk_notes : (d.risk_notes || ''), t, ex.id);
return { inserted: 0, updated: 1, id: ex.id };
}
const id = nextId('deals');
db.prepare(`INSERT INTO deals (id, category, title, summary, value_text, value_usd, cost_type, status,
verification, start_date, end_date, source_name, source_url, official_url, conditions, steps,
risk_notes, regions, first_seen_at, last_verified_at)
VALUES (?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?)`).run(
id, d.category || 'other', d.title, d.summary || '', d.value_text || '', d.value_usd ?? null,
d.cost_type || 'free', d.status || 'active', d.verification || 'unverified',
d.start_date || null, d.end_date || null, d.source_name || '', d.source_url || '',
d.official_url || '', d.conditions || '', d.steps || '', d.risk_notes || '',
d.regions || null, t, d.last_verified_at || null);
return { inserted: 1, updated: 0, id };
}
function upsertPost(p) {
const ex = p.url? db.prepare('SELECT id FROM forum_posts WHERE url =?').get(p.url): null;
const t = nowIso();
if (ex) {
db.prepare('UPDATE forum_posts SET title=?, excerpt=?, heat=?, tag=? WHERE id=?')
.run(p.title, p.excerpt || '', p.heat || 0, p.tag || null, ex.id);
return { inserted: 0, updated: 1, id: ex.id};
}
const id = nextId('forum_posts');
db.prepare(`INSERT INTO forum_posts (id, source, title, url, author, excerpt, heat, tag, published_at, discovered_at)
VALUES (?,?,?,?,?,?,?,?,?,?)`).run(
id, p.source, p.title, p.url || '', p.author || null, p.excerpt || '',
p.heat || 0, p.tag || null, p.published_at || null, t);
return { inserted: 1, updated: 0, id};
}
// 详情页 URL 去重（只认每条额度独有的详情页；列表页 URL 不参与，避免 AIHot 这类共用列表页的来源被错并）
const DETAIL_URL_PATTERNS = {
  '懒猫 AI': /^https:\/\/lanmao\.ai\/zh\/o\/[^/]+\/$/,
  '赛博鸡蛋': /^https:\/\/jidan\.si\/free\/\d+-/,
  '白嫖计': /^https:\/\/baipiaoji\.com\/tools\/[^/]+\/?$/,
};
function findOfferByDetailUrl(sourceName, url) {
  const pat = DETAIL_URL_PATTERNS[sourceName];
  if (!pat || !pat.test(url || '')) return null;
  return db.prepare('SELECT * FROM radar_offers WHERE source_name = ? AND source_url = ?').get(sourceName, url) || null;
}

function upsertOffer(o) {
const key = normTitle(o.title);
let ex = findOfferByDetailUrl(o.source_name, o.source_url);
if (!ex) {
const rows = db.prepare('SELECT id, title FROM radar_offers WHERE source_name = ?').all(o.source_name || '');
ex = rows.find((r) => normTitle(r.title) === key);
}
const t = nowIso();
if (ex) {
// 解析器只有标题、没有正文（summary == title）时，不覆盖已有的简介/额度/条件/风险提示
const thin = (o.summary || '') === o.title || !(o.summary || '').trim();
const cur = db.prepare('SELECT * FROM radar_offers WHERE id=?').get(ex.id);
db.prepare(`UPDATE radar_offers SET summary=?, quota=?, cost=?, cost_type=?, status=?, verified=?,
expires_at=?, expiry_text=?, conditions=?, region=?, risk=?, source_url=?, official_url=?,
last_verified=? WHERE id=?`).run(
thin ? cur.summary : (o.summary || ''), thin ? cur.quota : (o.quota || ''),
o.cost || cur.cost, o.cost_type || 'free', o.status || 'active',
o.verified ? 1 : cur.verified, o.expires_at || cur.expires_at, o.expiry_text || cur.expiry_text,
thin ? cur.conditions : (o.conditions || ''), o.region || cur.region,
thin ? cur.risk : (o.risk || ''), o.source_url || cur.source_url,
o.official_url || cur.official_url, o.last_verified || t.slice(0, 10), ex.id);
return { inserted: 0, updated: 1, id: ex.id };
}
const id = nextId('radar_offers');
db.prepare(`INSERT INTO radar_offers (id, category, title, vendor, summary, quota, cost, cost_type,
status, verified, expires_at, expiry_text, conditions, region, risk, source_name, source_url,
official_url, first_seen, last_verified)
VALUES (?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?)`).run(
id, o.category || 'llm_api', o.title, o.vendor || o.title, o.summary || '', o.quota || '',
o.cost || '', o.cost_type || 'free', o.status || 'active', o.verified? 1: 0,
o.expires_at || null, o.expiry_text || '', o.conditions || '', o.region || '',
o.risk || '', o.source_name || '', o.source_url || '', o.official_url || '',
o.first_seen || t.slice(0, 10), o.last_verified || t.slice(0, 10));
return { inserted: 1, updated: 0, id};
}

/* ---------- 刷新逻辑（供接口与定时任务共用） ---------- */
async function refreshDealCategory(category) {
const started = nowIso();
const runId = recordRun('deal', category, started);
try {
const res = await fetchers.fetchDealCategory(cfg, category);
let ins = 0, upd = 0;
for (const d of res.items || []) {
const r = upsertDeal(d);
ins += r.inserted; upd += r.updated;
}
finishRun(runId, { status: res.status, found: res.found, inserted: ins, updated: upd, note: res.note || ''});
return { ok: true, runId, found: res.found, inserted: ins, updated: upd, note: res.note || ''};
} catch (e) {
finishRun(runId, { status: 'failed', note: e.message});
return { ok: false, runId, error: e.message};
}
}

async function refreshForum() {
const started = nowIso();
const results = {};
let totalFound = 0, totalIns = 0, totalUpd = 0;
for (const src of cfg.forumSources || []) {
const runId = recordRun('forum', src, started);
try {
const fn = fetchers.FORUM_FETCHERS[src];
if (!fn) throw new Error(`未知论坛来源 ${src}`);
const res = await fn(cfg);
let ins = 0, upd = 0;
for (const p of res.items || []) {
const r = upsertPost(p);
ins += r.inserted; upd += r.updated;
}
finishRun(runId, { status: res.status, found: res.found, inserted: ins, updated: upd, note: res.note || ''});
results[src] = { status: res.status, found: res.found, inserted: ins, updated: upd, note: res.note || ''};
totalFound += res.found; totalIns += ins; totalUpd += upd;
} catch (e) {
finishRun(runId, { status: 'failed', note: e.message});
results[src] = { status: 'failed', found: 0, inserted: 0, updated: 0, note: e.message};
}
}
return { ok: true, results, found: totalFound, inserted: totalIns, updated: totalUpd};
}

/* 雷达轮次状态存在 radar_runs 表（单行，id 自增；最新一行即当前轮） */
function getLatestRadarRun() {
const r = db.prepare('SELECT * FROM radar_runs ORDER BY id DESC LIMIT 1').get();
if (!r) return null;
try {
return { id: r.id,...JSON.parse(r.state_json || '{}'), updated_at: r.updated_at};
} catch {
return { id: r.id, sources: {}, updated_at: r.updated_at};
}
}
function saveRadarRun(state) {
const r = db.prepare('INSERT INTO radar_runs (state_json, updated_at) VALUES (?,?)')
.run(JSON.stringify(state), nowIso());
return r.lastInsertRowid;
}
function updateRadarRun(id, state) {
db.prepare('UPDATE radar_runs SET state_json=?, updated_at=? WHERE id=?')
.run(JSON.stringify(state), nowIso(), id);
}

async function refreshRadarSource(source, runState) {
const fn = fetchers.RADAR_FETCHERS[source];
if (!fn) throw new Error(`未知雷达来源 ${source}`);
const res = await fn(cfg);
let ins = 0, upd = 0;
for (const o of res.items || []) {
const r = upsertOffer(o);
ins += r.inserted; upd += r.updated;
}
const entry = {
status: res.status, found: res.found, inserted: ins, updated: upd,
skipped: [], note: res.note || '', next_chunk: 1, total_chunks: 1,
};
if (runState) {
runState.sources[source] = entry;
updateRadarRun(runState.id, runState);
}
return { ok: true, source,...entry};
}

function radarSweep() {
const today = serverToday();
const r = db.prepare("UPDATE radar_offers SET status='ended' WHERE status='active' AND expires_at IS NOT NULL AND expires_at <?")
.run(today);
return { ok: true, ended: r.changes, today};
}

/* ---------- 服务与接口（19 个线上动作一一对应） ---------- */
const app = express();
app.use(express.json({ limit: '5mb' }));
app.use(express.static(path.join(__dirname, 'public')));

app.get('/api/health', (req, res) => {
  res.json({
    ok: true,
    server_today: serverToday(),
    counts: {
      deals: db.prepare('SELECT COUNT(*) c FROM deals').get().c,
      posts: db.prepare('SELECT COUNT(*) c FROM forum_posts').get().c,
      offers: db.prepare('SELECT COUNT(*) c FROM radar_offers').get().c,
    },
    seed: seedSummary,
    scheduler: schedulerInfo,
  });
});

/* dealsboard：全部优惠 + 采集记录 + 统计 */
app.get('/api/deals', (req, res) => {
  const deals = db.prepare('SELECT * FROM deals ORDER BY id DESC').all().map(dealRow);
  const runs = db.prepare("SELECT * FROM runs WHERE kind='deal' ORDER BY id DESC LIMIT 30").all().map(runRow);
  res.json({ ok: true, deals, runs, stats: computeDealStats(db, serverToday()), server_today: serverToday() });
});

/* forumboard：近 7 天帖子 + 头条 + 各来源最新状态 + 失败来源 */
app.get('/api/forum', (req, res) => {
  const weekAgo = new Date(Date.now() - 7 * 24 * 3600 * 1000).toISOString();
  const posts = db.prepare(
    'SELECT * FROM forum_posts WHERE published_at IS NULL OR published_at >= ? ORDER BY COALESCE(published_at, discovered_at) DESC'
  ).all(weekAgo).map(postRow);
  const all = db.prepare('SELECT * FROM forum_posts ORDER BY id DESC').all().map(postRow);
  const heroId = all.length ? all.reduce((a, b) => (b.heat > a.heat ? b : a)).id : null;
  const runs = db.prepare("SELECT * FROM runs WHERE kind='forum' ORDER BY id DESC LIMIT 20").all().map(runRow);
  const latestBySource = {};
  for (const src of cfg.forumSources || []) {
    const r = db.prepare("SELECT * FROM runs WHERE kind='forum' AND scope=? ORDER BY id DESC LIMIT 1").get(src);
    latestBySource[src] = r ? runRow(r) : null;
  }
  const failedSources = Object.entries(latestBySource)
    .filter(([, r]) => r && r.status === 'failed')
    .map(([s]) => s);
  const today = serverToday();
  const todayNew = db.prepare('SELECT COUNT(*) c FROM forum_posts WHERE substr(COALESCE(discovered_at, published_at), 1, 10) = ?')
    .get(today).c;
  res.json({
    ok: true, posts, total: all.length, today_new: todayNew, hero_id: heroId,
    runs, latest_by_source: latestBySource, failed_sources: failedSources,
  });
});

/* radarboard：全部额度（在架+已结束）+ 最新一轮 + 服务端日期 */
app.get('/api/radar', (req, res) => {
  const offers = db.prepare('SELECT * FROM radar_offers ORDER BY id DESC').all().map(offerRow);
  res.json({ ok: true, offers, latest_run: getLatestRadarRun(), server_today: serverToday() });
});

/* adddeal / updatedeal / deletedeal */
app.post('/api/deals', (req, res) => {
  const b = req.body || {};
  if (!b.title || !String(b.title).trim()) return bad(res, 'title 必填');
  if (b.category && !(cfg.dealCategories || []).includes(b.category)) return bad(res, `category 不在 7 分类内：${(cfg.dealCategories || []).join('、')}`);
  const r = upsertDeal({ ...b, title: String(b.title).trim() });
  res.status(201).json({ ok: true, id: r.id, item: dealRow(db.prepare('SELECT * FROM deals WHERE id=?').get(r.id)) });
});

app.patch('/api/deals/:id', (req, res) => {
  const id = Number(req.params.id);
  const cur = db.prepare('SELECT * FROM deals WHERE id=?').get(id);
  if (!cur) return res.status(404).json({ ok: false, error: '优惠不存在' });
  const b = req.body || {};
  const allowed = ['title', 'summary', 'value_text', 'value_usd', 'cost_type', 'status', 'verification',
    'start_date', 'end_date', 'category', 'source_name', 'source_url', 'official_url',
    'conditions', 'steps', 'risk_notes', 'regions'];
  const patch = {};
  for (const k of allowed) if (b[k] !== undefined) patch[k] = b[k];
  if (patch.status && !['active', 'expired'].includes(patch.status)) return bad(res, 'status 只能是 active / expired');
  if (patch.verification && !['verified', 'unverified'].includes(patch.verification)) return bad(res, 'verification 只能是 verified / unverified');
  if (Object.keys(patch).length === 0) return res.json({ ok: true, item: dealRow(cur) });
  const sets = Object.keys(patch).map((k) => `${k} = ?`).join(', ');
  db.prepare(`UPDATE deals SET ${sets}, last_verified_at=? WHERE id=?`)
    .run(...Object.values(patch), nowIso(), id);
  res.json({ ok: true, item: dealRow(db.prepare('SELECT * FROM deals WHERE id=?').get(id)) });
});

app.delete('/api/deals/:id', (req, res) => {
  const r = db.prepare('DELETE FROM deals WHERE id=?').run(Number(req.params.id));
  if (r.changes === 0) return res.status(404).json({ ok: false, error: '优惠不存在' });
  res.json({ ok: true });
});

/* ingestdeals：外部候选批量入库（最多 50 条） */
app.post('/api/deals/ingest', (req, res) => {
  const items = (req.body && req.body.deals) || (Array.isArray(req.body) ? req.body : []);
  if (!Array.isArray(items)) return bad(res, 'deals 须为数组');
  if (items.length > 50) return bad(res, '一次最多 50 条');
  let ins = 0, upd = 0;
  for (const d of items) {
    if (!d || !d.title) continue;
    const r = upsertDeal(d);
    ins += r.inserted; upd += r.updated;
  }
  res.json({ ok: true, received: items.length, inserted: ins, updated: upd });
});

/* refreshdealcategory / refreshalldeals */
app.post('/api/deals/refresh/:category', async (req, res) => {
  const cat = req.params.category;
  if (!(cfg.dealCategories || []).includes(cat)) return bad(res, `未知分类 ${cat}`);
  res.json(await refreshDealCategory(cat));
});

app.post('/api/deals/refresh-all', async (req, res) => {
  const results = {};
  for (const cat of cfg.dealCategories || []) {
    results[cat] = await refreshDealCategory(cat);
  }
  res.json({ ok: true, results });
});

/* refreshforum */
app.post('/api/forum/refresh', async (req, res) => {
  res.json(await refreshForum());
});

/* listposts */
app.get('/api/forum/posts', (req, res) => {
  const { source, tag } = req.query;
  let sql = 'SELECT * FROM forum_posts WHERE 1=1';
  const args = [];
  if (source) { sql += ' AND source=?'; args.push(source); }
  if (tag) { sql += ' AND tag=?'; args.push(tag); }
  sql += ' ORDER BY COALESCE(published_at, discovered_at) DESC LIMIT 200';
  res.json({ ok: true, posts: db.prepare(sql).all(...args).map(postRow) });
});

/* radarseedinitial：一次性写入 3 条框架种子（幂等） */
app.post('/api/radar/seed', (req, res) => {
  const n = seedFrameworkOffers(db);
  res.json({ ok: true, upserted: n, seeds: ['智谱 ZCode 新用户 5 天免费', 'OpenRouter :free 免费模型', '七牛云 Conatus 融合模型限时免费'] });
});

/* radarstartrefresh：开始一轮雷达刷新，秒回轮次 id */
app.post('/api/radar/refresh/start', (req, res) => {
  const state = { sources: {}, aihot: { status: 'pending', inserted: 0, updated: 0, note: '' }, finished_at: null, started_at: nowIso() };
  for (const key of Object.keys(cfg.radarSources || {})) {
    if (key === 'aihot') continue;
    state.sources[key] = { status: 'pending', found: 0, inserted: 0, updated: 0, skipped: [], note: '', next_chunk: 0, total_chunks: 1 };
  }
  const id = saveRadarRun(state);
  res.json({ ok: true, run_id: id, sources: Object.keys(state.sources) });
});

/* radarstep：推进一轮刷新，单来源单分段 */
app.post('/api/radar/refresh/step', async (req, res) => {
  const b = req.body || {};
  const run = b.run_id ? db.prepare('SELECT * FROM radar_runs WHERE id=?').get(Number(b.run_id)) : null;
  const runState = run ? { id: run.id, ...JSON.parse(run.state_json || '{}') } : getLatestRadarRun();
  if (!runState) return bad(res, '没有进行中的雷达轮次，先调 radarstartrefresh');
  const source = b.source;
  if (!source || !fetchers.RADAR_FETCHERS[source]) return bad(res, `未知雷达来源 ${source}`);
  try {
    const r = await refreshRadarSource(source, runState);
    res.json({ ok: true, run_id: runState.id, ...r });
  } catch (e) {
    runState.sources[source] = { status: 'failed', found: 0, inserted: 0, updated: 0, skipped: [], note: e.message, next_chunk: 0, total_chunks: 1 };
    updateRadarRun(runState.id, runState);
    res.json({ ok: false, run_id: runState.id, source, error: e.message });
  }
});

/* radarrefreshsource：驱动一个来源剩余分段；若是最后一个未完成来源则自动收尾 */
app.post('/api/radar/refresh/source/:source', async (req, res) => {
  const source = req.params.source;
  if (!fetchers.RADAR_FETCHERS[source]) return bad(res, `未知雷达来源 ${source}`);
  let runState = getLatestRadarRun();
  if (!runState || runState.finished_at) {
    const state = { sources: {}, aihot: { status: 'pending', inserted: 0, updated: 0, note: '' }, finished_at: null, started_at: nowIso() };
    const id = saveRadarRun(state);
    runState = { id, ...state };
  }
  try {
    const r = await refreshRadarSource(source, runState);
    const pending = Object.entries(runState.sources).filter(([, s]) => s.status === 'pending');
    let finished = null;
    if (pending.length === 0 && !runState.finished_at) {
      finished = radarSweep();
      runState.finished_at = nowIso();
      updateRadarRun(runState.id, runState);
    }
    res.json({ ok: true, run_id: runState.id, ...r, auto_finished: !!finished, sweep: finished || undefined });
  } catch (e) {
    runState.sources[source] = { status: 'failed', found: 0, inserted: 0, updated: 0, skipped: [], note: e.message, next_chunk: 0, total_chunks: 1 };
    updateRadarRun(runState.id, runState);
    res.json({ ok: false, run_id: runState.id, source, error: e.message });
  }
});

/* radarrefreshall：轮询驱动本轮每个未完成来源，全部有结果后收尾 */
app.post('/api/radar/refresh/all', async (req, res) => {
  let runState = getLatestRadarRun();
  if (!runState || runState.finished_at) {
    const state = { sources: {}, aihot: { status: 'pending', inserted: 0, updated: 0, note: '' }, finished_at: null, started_at: nowIso() };
    const id = saveRadarRun(state);
    runState = { id, ...state };
  }
  const results = {};
  for (const source of Object.keys(cfg.radarSources || {})) {
    if (source === 'aihot') continue;
    const cur = runState.sources[source];
    if (cur && cur.status !== 'pending') { results[source] = cur; continue; }
    try {
      results[source] = await refreshRadarSource(source, runState);
    } catch (e) {
      runState.sources[source] = { status: 'failed', found: 0, inserted: 0, updated: 0, skipped: [], note: e.message, next_chunk: 0, total_chunks: 1 };
      updateRadarRun(runState.id, runState);
      results[source] = { status: 'failed', error: e.message };
    }
  }
  const sweep = radarSweep();
  runState.finished_at = nowIso();
  updateRadarRun(runState.id, runState);
  res.json({ ok: true, run_id: runState.id, results, sweep });
});

/* radarfinish：收尾一轮（下架过期额度） */
app.post('/api/radar/refresh/finish', (req, res) => {
  const runState = getLatestRadarRun();
  const sweep = radarSweep();
  if (runState && !runState.finished_at) {
    runState.finished_at = nowIso();
    updateRadarRun(runState.id, runState);
  }
  res.json({ ok: true, run_id: runState ? runState.id : null, sweep });
});

/* saveaihotfindings：保存 AIHot 浏览任务读到的额度 */
app.post('/api/radar/aihot', (req, res) => {
  const b = req.body || {};
  const offers = b.offers || b.findings || [];
  if (!Array.isArray(offers)) return bad(res, 'offers 须为数组');
  let ins = 0, upd = 0;
  for (const o of offers) {
    if (!o || !o.title) continue;
    const r = upsertOffer({ ...o, source_name: 'AIHot', source_url: 'https://aihot.news/free-tokens' });
    ins += r.inserted; upd += r.updated;
  }
  const runState = getLatestRadarRun();
  if (runState) {
    runState.aihot = { status: 'done', inserted: ins, updated: upd, note: b.note || '' };
    updateRadarRun(runState.id, runState);
  }
  res.json({ ok: true, inserted: ins, updated: upd, run_id: runState ? runState.id : null });
});

/* bootstraprefresh：轻量首次加载——写入雷达种子 + 跑一次论坛刷新 */
app.post('/api/bootstrap', async (req, res) => {
  const seeded = seedFrameworkOffers(db);
  const forum = await refreshForum();
  res.json({ ok: true, seeded, forum });
});

/* governancecleanup：一次性数据治理（幂等） */
app.post('/api/governance/cleanup', async (req, res) => {
  const report = { merged_deals: 0, merged_posts: 0, merged_offers: 0, fixed_vendor: 0, cleared_official: 0, openrouter_refreshed: false };
  // 1) 合并重复优惠：同归一化标题+同来源只留 id 最小的一条
  const dealGroups = new Map();
  for (const d of db.prepare('SELECT id, title, source_name FROM deals').all()) {
    const k = `${d.source_name || ''}||${normTitle(d.title)}`;
    if (!dealGroups.has(k)) dealGroups.set(k, []);
    dealGroups.get(k).push(d.id);
  }
  for (const ids of dealGroups.values()) {
    if (ids.length > 1) {
      ids.sort((a, b) => a - b);
      const [, ...dup] = ids;
      for (const id of dup) db.prepare('DELETE FROM deals WHERE id=?').run(id);
      report.merged_deals += dup.length;
    }
  }
  // 2) 合并重复帖子：同 URL 只留一条
  const postGroups = new Map();
  for (const p of db.prepare('SELECT id, url FROM forum_posts WHERE url IS NOT NULL').all()) {
    if (!postGroups.has(p.url)) postGroups.set(p.url, []);
    postGroups.get(p.url).push(p.id);
  }
  for (const ids of postGroups.values()) {
    if (ids.length > 1) {
      ids.sort((a, b) => a - b);
      const [, ...dup] = ids;
      for (const id of dup) db.prepare('DELETE FROM forum_posts WHERE id=?').run(id);
      report.merged_posts += dup.length;
    }
  }
  // 3) 合并重复额度
  const offerGroups = new Map();
  for (const o of db.prepare('SELECT id, title, source_name FROM radar_offers').all()) {
    const k = `${o.source_name || ''}||${normTitle(o.title)}`;
    if (!offerGroups.has(k)) offerGroups.set(k, []);
    offerGroups.get(k).push(o.id);
  }
  for (const ids of offerGroups.values()) {
    if (ids.length > 1) {
      ids.sort((a, b) => a - b);
      const [, ...dup] = ids;
      for (const id of dup) db.prepare('DELETE FROM radar_offers WHERE id=?').run(id);
      report.merged_offers += dup.length;
    }
  }
  // 4) 厂商名清洗：去掉额度 vendor 里的多余后缀
  for (const o of db.prepare('SELECT id, vendor FROM radar_offers').all()) {
    const clean = String(o.vendor || '').replace(/(官网免费 API|免费 API|免费模型|免费版|免费档)$/, '').trim();
    if (clean && clean !== o.vendor) {
      db.prepare('UPDATE radar_offers SET vendor=? WHERE id=?').run(clean, o.id);
      report.fixed_vendor += 1;
    }
  }
  // 5) 清掉指向通用导航页的 official_url（只留具体页面）
  const r = db.prepare("UPDATE radar_offers SET official_url='' WHERE official_url IN ('https://lanmao.ai/', 'https://jidan.si/', 'https://baipiaoji.com/', 'https://aihot.news/free-tokens')").run();
  report.cleared_official = r.changes;
  // 6) 用官方模型列表刷新 OpenRouter :free 条目
  try {
    const res = await fetchers.fetchOpenRouter(cfg);
    for (const o of res.items) upsertOffer(o);
    report.openrouter_refreshed = true;
  } catch (e) {
    report.openrouter_refreshed = false;
    report.openrouter_error = e.message;
  }
  res.json({ ok: true, report });
});

/* POST /api/import：批量导入（与 node scripts/import.js 同一份规则） */
app.post('/api/import', (req, res) => {
  try {
    const summary = importData(db, req.body || {});
    res.json({ ok: true, summary });
  } catch (err) {
    res.status(400).json({ ok: false, error: err.message });
  }
});

/* GET /api/export：全量导出（备份用） */
app.get('/api/export', (req, res) => {
  res.json({
    ok: true,
    deals: db.prepare('SELECT * FROM deals ORDER BY id').all().map(dealRow),
    forum: db.prepare('SELECT * FROM forum_posts ORDER BY id').all().map(postRow),
    radar: db.prepare('SELECT * FROM radar_offers ORDER BY id').all().map(offerRow),
    runs: db.prepare('SELECT * FROM runs ORDER BY id').all().map(runRow),
    server_today: serverToday(),
  });
});

app.use((req, res) => res.status(404).json({ ok: false, error: 'not found' }));

/* ---------- 定时任务 ---------- */
let schedulerInfo = { enabled: false, jobs: [] };
if (!cfg.disableScheduler) {
  const ctx = { refreshDealCategory, refreshForum, refreshRadarSource, radarSweep };
  schedulerInfo = { enabled: true, ...startScheduler(ctx, cfg) };
} else {
  console.log('定时任务已停用（WOOL_DISABLE_SCHEDULER=1）');
}

app.listen(PORT, () => {
  console.log(`超级羊毛空间已启动：http://localhost:${PORT}`);
  console.log(`数据文件：${DB_PATH}`);
  console.log(`服务端日期：${serverToday()}，定时任务：${schedulerInfo.enabled ? `${schedulerInfo.jobs.length} 个已排` : '已停用'}`);
});
```

## 附录 B：lib/config.js（配置加载）

```js
/**
 * 超级羊毛空间 · 配置加载
 *
 * 优先级：环境变量 > 项目根目录 config.json > config.example.json 里的默认值。
 * 不在代码里写死任何密钥与私人地址；config.json 不进包、不进 git。
 * 全部配置项与默认值见 CONFIG.md。
 */
'use strict';

const fs = require('fs');
const path = require('path');

function loadJson(file) {
  try {
    return JSON.parse(fs.readFileSync(file, 'utf8'));
  } catch {
    return {};
  }
}

function deepMerge(base, over) {
  const out = Array.isArray(base) ? [...base] : { ...base };
  for (const [k, v] of Object.entries(over || {})) {
    if (v && typeof v === 'object' && !Array.isArray(v) && base && typeof base[k] === 'object' && !Array.isArray(base[k])) {
      out[k] = deepMerge(base[k], v);
    } else if (v !== undefined) {
      out[k] = v;
    }
  }
  return out;
}

const ROOT = path.join(__dirname, '..');
let cfg = loadJson(path.join(ROOT, 'config.example.json'));
cfg = deepMerge(cfg, loadJson(path.join(ROOT, 'config.json')));

// 环境变量覆盖（只覆盖最常用的几项；完整覆盖走 config.json）
if (process.env.PORT) cfg.port = Number(process.env.PORT);
if (process.env.WOOL_DB_PATH) cfg.dbPath = process.env.WOOL_DB_PATH;
if (process.env.WOOL_HTTP_PROXY) cfg.httpProxy = process.env.WOOL_HTTP_PROXY;
if (process.env.WOOL_TZ) cfg.timezone = process.env.WOOL_TZ;
if (process.env.WOOL_FETCH_TIMEOUT_MS) cfg.fetchTimeoutMs = Number(process.env.WOOL_FETCH_TIMEOUT_MS);
if (process.env.WOOL_DISABLE_SCHEDULER === '1') cfg.disableScheduler = true;

module.exports = cfg;
```

## 附录 C：lib/db.js（建表与行整形、统计口径）

```js
/**
 * 超级羊毛空间 · 数据库建表与行整形（server.js 与 scripts/import.js 共用）
 *
 * 表（字段与种子快照一致，全部 snake_case 存库，接口出 camelCase）：
 *   deals        优惠：id, category, title, summary, value_text, value_usd,
 *                  cost_type, status(active/expired), verification(verified/unverified),
 *                  start_date, end_date, source_name, source_url, official_url,
 *                  conditions, steps, risk_notes, regions, first_seen_at, last_verified_at
 *   forum_posts  论坛帖子：id, source, title, url, author, excerpt, heat, tag,
 *                  published_at, discovered_at
 *   radar_offers 免费额度：id, category, title, vendor, summary, quota, cost,
 *                  cost_type, status(active/ended), verified, expires_at, expiry_text,
 *                  conditions, region, risk, source_name, source_url, official_url,
 *                  first_seen, last_verified
 *   runs         采集记录：id, kind(deal/forum), scope, status, found, inserted,
 *                  updated, expired, note, started_at, finished_at
 *   radar_runs   雷达轮次：id, state_json, updated_at
 */
'use strict';

const SCHEMA = `
CREATE TABLE IF NOT EXISTS deals (
  id INTEGER PRIMARY KEY,
  category TEXT NOT NULL DEFAULT 'other',
  title TEXT NOT NULL DEFAULT '',
  summary TEXT NOT NULL DEFAULT '',
  value_text TEXT,
  value_usd REAL,
  cost_type TEXT NOT NULL DEFAULT 'free',
  status TEXT NOT NULL DEFAULT 'active',
  verification TEXT NOT NULL DEFAULT 'unverified',
  start_date TEXT,
  end_date TEXT,
  source_name TEXT,
  source_url TEXT,
  official_url TEXT,
  conditions TEXT,
  steps TEXT,
  risk_notes TEXT,
  regions TEXT,
  first_seen_at TEXT,
  last_verified_at TEXT
);
CREATE TABLE IF NOT EXISTS forum_posts (
  id INTEGER PRIMARY KEY,
  source TEXT NOT NULL DEFAULT '',
  title TEXT NOT NULL DEFAULT '',
  url TEXT,
  author TEXT,
  excerpt TEXT,
  heat INTEGER NOT NULL DEFAULT 0,
  tag TEXT,
  published_at TEXT,
  discovered_at TEXT
);
CREATE TABLE IF NOT EXISTS radar_offers (
  id INTEGER PRIMARY KEY,
  category TEXT NOT NULL DEFAULT 'llm_api',
  title TEXT NOT NULL DEFAULT '',
  vendor TEXT NOT NULL DEFAULT '',
  summary TEXT NOT NULL DEFAULT '',
  quota TEXT,
  cost TEXT,
  cost_type TEXT NOT NULL DEFAULT 'free',
  status TEXT NOT NULL DEFAULT 'active',
  verified INTEGER NOT NULL DEFAULT 0,
  expires_at TEXT,
  expiry_text TEXT,
  conditions TEXT,
  region TEXT,
  risk TEXT,
  source_name TEXT,
  source_url TEXT,
  official_url TEXT,
  first_seen TEXT,
  last_verified TEXT
);
CREATE TABLE IF NOT EXISTS runs (
  id INTEGER PRIMARY KEY,
  kind TEXT NOT NULL DEFAULT '',
  scope TEXT NOT NULL DEFAULT '',
  status TEXT NOT NULL DEFAULT '',
  found INTEGER NOT NULL DEFAULT 0,
  inserted INTEGER NOT NULL DEFAULT 0,
  updated INTEGER NOT NULL DEFAULT 0,
  expired INTEGER NOT NULL DEFAULT 0,
  note TEXT NOT NULL DEFAULT '',
  started_at TEXT,
  finished_at TEXT
);
CREATE TABLE IF NOT EXISTS radar_runs (
  id INTEGER PRIMARY KEY,
  state_json TEXT NOT NULL DEFAULT '{}',
  updated_at TEXT
);
CREATE INDEX IF NOT EXISTS idx_deals_status ON deals(status);
CREATE INDEX IF NOT EXISTS idx_deals_category ON deals(category);
CREATE INDEX IF NOT EXISTS idx_deals_end ON deals(end_date);
CREATE INDEX IF NOT EXISTS idx_posts_source ON forum_posts(source);
CREATE INDEX IF NOT EXISTS idx_offers_status ON radar_offers(status);
CREATE INDEX IF NOT EXISTS idx_offers_category ON radar_offers(category);
`;

function ensureSchema(db) {
  db.exec(SCHEMA);
}

const bool = (v) => (v ? true : false);
const numOrNull = (v) => (v === null || v === undefined || v === '' ? null : Number(v));

function dealRow(r) {
  return {
    id: r.id, category: r.category, title: r.title, summary: r.summary,
    value_text: r.value_text, value_usd: numOrNull(r.value_usd), cost_type: r.cost_type,
    status: r.status, verification: r.verification, start_date: r.start_date, end_date: r.end_date,
    source_name: r.source_name, source_url: r.source_url, official_url: r.official_url,
    conditions: r.conditions, steps: r.steps, risk_notes: r.risk_notes, regions: r.regions,
    first_seen_at: r.first_seen_at, last_verified_at: r.last_verified_at,
  };
}
function postRow(r) {
  return {
    id: r.id, source: r.source, title: r.title, url: r.url, author: r.author,
    excerpt: r.excerpt, heat: r.heat, tag: r.tag, published_at: r.published_at,
    discovered_at: r.discovered_at,
  };
}
function offerRow(r) {
  return {
    id: r.id, category: r.category, title: r.title, vendor: r.vendor, summary: r.summary,
    quota: r.quota, cost: r.cost, cost_type: r.cost_type, status: r.status,
    verified: bool(r.verified), expires_at: r.expires_at, expiry_text: r.expiry_text,
    conditions: r.conditions, region: r.region, risk: r.risk, source_name: r.source_name,
    source_url: r.source_url, official_url: r.official_url, first_seen: r.first_seen,
    last_verified: r.last_verified,
  };
}
function runRow(r) {
  return {
    id: r.id, kind: r.kind, scope: r.scope, status: r.status, found: r.found,
    inserted: r.inserted, updated: r.updated, expired: r.expired, note: r.note,
    started_at: r.started_at, finished_at: r.finished_at,
  };
}

/** 高价值口径：核对种子快照得出的规则——在架且面值 ≥ 100 美元/元 */
function computeDealStats(db, serverToday) {
  const today = serverToday || new Date().toISOString().slice(0, 10);
  const active = db.prepare('SELECT COUNT(*) c FROM deals WHERE status = ?').get('active').c;
  const expired = db.prepare('SELECT COUNT(*) c FROM deals WHERE status = ?').get('expired').c;
  const verified = db.prepare("SELECT COUNT(*) c FROM deals WHERE status='active' AND verification='verified'").get().c;
  const unverified = db.prepare("SELECT COUNT(*) c FROM deals WHERE status='active' AND verification='unverified'").get().c;
  const highValue = db.prepare('SELECT COUNT(*) c FROM deals WHERE status = ? AND value_usd >= 100').get('active').c;
  const expiring7d = db.prepare(
    "SELECT COUNT(*) c FROM deals WHERE status='active' AND end_date IS NOT NULL AND end_date >= ? AND end_date <= date(?, '+7 days')"
  ).get(today, today).c;
  return { active, expired, expiring_7d: expiring7d, high_value: highValue, verified, unverified };
}

module.exports = { ensureSchema, dealRow, postRow, offerRow, runRow, computeDealStats };
```

## 附录 D：lib/fetchers.js（采集器：论坛四源、雷达五源、优惠分类通用抓取）

```js
/**
 * 超级羊毛空间 · 采集器
 *
 * 每个采集器只做一件事：取一个公开来源，返回归一化后的候选条目。
 * 全部用全局 fetch + 浏览器 UA，不登录、不带任何密钥。
 *
 * 实测状态（2026-12-04 本机 curl 核实，见 CONFIG.md「采集器验证状态」）：
 *   已验证 200 可取：OpenRouter 模型列表 API、V2EX 最新 API、小众软件 RSS、
 *     AIHot 免费额度页、懒猫 AI 首页、赛博鸡蛋免费 API 页、白嫖计首页。
 *   待验证：LINUX DO（本机直连失败、走代理 403）、NodeSeek（本机 403/超时）、
 *     优惠分类通用抓取（启发式提取，未做端到端入库验证）。
 * 任何一个来源失败只影响该来源：返回 status failed + 原因，记进 runs 表，
 * 不抛错、不中断其他来源。
 */
'use strict';

let ProxyAgent = null;
try { ({ ProxyAgent } = require('undici')); } catch { ProxyAgent = null; }

function dispatcher(cfg) {
  if (cfg && cfg.httpProxy && ProxyAgent) return new ProxyAgent(cfg.httpProxy);
  return undefined;
}

async function fetchText(url, cfg) {
  const timeoutMs = (cfg && cfg.fetchTimeoutMs) || 20000;
  const ctrl = new AbortController();
  const t = setTimeout(() => ctrl.abort(), timeoutMs);
  try {
    const opts = {
      headers: {
        'User-Agent': (cfg && cfg.userAgent) || 'Mozilla/5.0',
        Accept: 'text/html,application/json,*/*',
        'Accept-Language': 'zh-CN,zh;q=0.9,en;q=0.8',
      },
      signal: ctrl.signal,
    };
    const d = dispatcher(cfg);
    if (d) opts.dispatcher = d;
    const r = await fetch(url, opts);
    if (!r.ok) throw new Error(`HTTP ${r.status}`);
    return await r.text();
  } finally {
    clearTimeout(t);
  }
}

function stripTags(s) {
  return String(s || '').replace(/<[^>]+>/g, '').replace(/&amp;/g, '&').replace(/&lt;/g, '<')
    .replace(/&gt;/g, '>').replace(/&quot;/g, '"').replace(/&#39;/g, "'").replace(/&nbsp;/g, ' ')
    .replace(/\s+/g, ' ').trim();
}

function tagForTitle(title) {
  const t = String(title || '');
  if (/限免|限时免费|限时领/.test(t)) return '限免';
  if (/免费|白嫖|0元|零元|不要钱/.test(t)) return '免费';
  if (/折扣|优惠|便宜|低价|立减|特价|大促|黑五/.test(t)) return '低价';
  return null;
}

function categoryForText(text) {
  const t = String(text || '');
  if (/API|模型|Token|推理|LLM|大模型/.test(t)) return 'llm_api';
  if (/云|服务器|VPS|主机|CDN|对象存储/.test(t)) return 'cloud';
  if (/算力|GPU|推理卡|H100|A100|4090/.test(t)) return 'compute';
  if (/IDE|编辑器|开发|代码|Git|部署|CI|CLI|工具/.test(t)) return 'devtool';
  return 'ai_app';
}

function within7Days(iso) {
  if (!iso) return true;
  const d = new Date(iso);
  if (Number.isNaN(d.getTime())) return true;
  return Date.now() - d.getTime() <= 7 * 24 * 3600 * 1000;
}

function todayStr(tz) {
  try {
    return new Intl.DateTimeFormat('en-CA', { timeZone: tz || 'Asia/Shanghai' }).format(new Date());
  } catch {
    return new Date().toISOString().slice(0, 10);
  }
}

/* ---------- 论坛四源 ---------- */

async function fetchV2ex(cfg) {
  const body = await fetchText('https://www.v2ex.com/api/topics/latest.json', cfg);
  const arr = JSON.parse(body);
  const posts = [];
  for (const t of Array.isArray(arr) ? arr : []) {
    const created = t.created ? new Date(t.created * 1000).toISOString() : null;
    if (created && !within7Days(created)) continue;
    posts.push({
      source: 'v2ex', title: stripTags(t.title), url: t.url || `https://www.v2ex.com/t/${t.id}`,
      author: t.member ? t.member.username : null,
      excerpt: stripTags(t.content || '').slice(0, 200),
      heat: Number(t.replies) || 0, tag: tagForTitle(t.title),
      published_at: created, discovered_at: new Date().toISOString(),
    });
  }
  return { source: 'v2ex', found: posts.length, items: posts, status: 'ok', note: '' };
}

async function fetchAppinn(cfg) {
  const xml = await fetchText('https://www.appinn.com/feed/', cfg);
  const posts = [];
  const items = xml.match(/<item>[\s\S]*?<\/item>/g) || [];
  for (const it of items) {
    const pick = (tag) => {
      const m = it.match(new RegExp(`<${tag}[^>]*>([\\s\\S]*?)</${tag}>`));
      return m ? stripTags(m[1].replace(/<!\[CDATA\[([\s\S]*?)\]\]>/g, '$1')) : '';
    };
    const pub = pick('pubDate');
    const published = pub ? new Date(pub).toISOString() : null;
    if (published && !within7Days(published)) continue;
    const link = pick('link');
    if (!link) continue;
    posts.push({
      source: 'appinn', title: pick('title'), url: link, author: null,
      excerpt: pick('description').slice(0, 200), heat: 0,
      tag: tagForTitle(pick('title')), published_at: published,
      discovered_at: new Date().toISOString(),
    });
  }
  return { source: 'appinn', found: posts.length, items: posts, status: 'ok', note: '' };
}

async function fetchLinuxdo(cfg) {
  const body = await fetchText('https://linux.do/latest.json', cfg);
  const data = JSON.parse(body);
  const topics = (data.topic_list && data.topic_list.topics) || [];
  const posts = [];
  for (const t of topics) {
    const created = t.created_at ? new Date(t.created_at).toISOString() : null;
    if (created && !within7Days(created)) continue;
    posts.push({
      source: 'linuxdo', title: stripTags(t.title), url: `https://linux.do/t/topic/${t.id}`,
      author: null, excerpt: stripTags(t.excerpt || '').slice(0, 200),
      heat: Number(t.like_count || 0) + Number(t.reply_count || 0),
      tag: tagForTitle(t.title), published_at: created,
      discovered_at: new Date().toISOString(),
    });
  }
  return { source: 'linuxdo', found: posts.length, items: posts, status: 'ok', note: '' };
}

async function fetchNodeseek(cfg) {
  const html = await fetchText('https://www.nodeseek.com/', cfg);
  const posts = [];
  const seen = new Set();
  const re = /<a[^>]+href="(\/post-\d+[^"]*)"[^>]*>([\s\S]*?)<\/a>/g;
  let m;
  while ((m = re.exec(html)) && posts.length < 30) {
    const title = stripTags(m[2]);
    const url = `https://www.nodeseek.com${m[1]}`;
    if (!title || title.length < 4 || seen.has(url)) continue;
    seen.add(url);
    posts.push({
      source: 'nodeseek', title, url, author: null, excerpt: '', heat: 0,
      tag: tagForTitle(title), published_at: null, discovered_at: new Date().toISOString(),
    });
  }
  if (posts.length === 0) throw new Error('未解析到帖子链接（页面结构可能已变）');
  return { source: 'nodeseek', found: posts.length, items: posts, status: 'ok', note: '首页启发式解析，无发布时间' };
}

/* ---------- 雷达五源 ---------- */

async function fetchOpenRouter(cfg) {
  const body = await fetchText('https://openrouter.ai/api/v1/models', cfg);
  const data = JSON.parse(body);
  const models = (data.data || []).filter((m) => String(m.id || '').endsWith(':free'));
  const today = todayStr(cfg && cfg.timezone);
  const item = {
    category: 'llm_api', title: 'OpenRouter :free 免费模型', vendor: 'OpenRouter',
    summary: `OpenRouter 官方模型列表 API（openrouter.ai/api/v1/models）当前列出 ${models.length} 个 :free 后缀免费模型，邮箱注册即可调用，阵容不定期轮换。`,
    quota: `免费模型调用（:free 系列，官方列表当前 ${models.length} 个）`,
    cost: '免费', cost_type: 'free', status: 'active', verified: true,
    expires_at: null, expiry_text: '未公布（常驻免费层，阵容轮换）',
    conditions: '邮箱注册即可调用', region: '海外', risk: '免费模型阵容会不定期轮换，限速低于付费档',
    source_name: '懒猫 AI', source_url: 'https://lanmao.ai/zh/o/openrouter-free-models/',
    official_url: 'https://openrouter.ai/models', first_seen: '2026-11-25', last_verified: today,
  };
  return { source: 'openrouter', found: models.length, items: [item], status: 'ok', note: `官方列表 :free 模型 ${models.length} 个` };
}

async function fetchAihot(cfg) {
  const html = await fetchText('https://aihot.news/free-tokens', cfg);
  const today = todayStr(cfg && cfg.timezone);
  const items = [];
  const liRe = /<li class="scroll-mt-20[\s\S]*?<\/li>/g;
  let m;
  while ((m = liRe.exec(html))) {
    const block = m[0];
    const titleM = block.match(/text-ui-body font-semibold text-ink">([^<]+)</);
    if (!titleM) continue;
    const title = stripTags(titleM[1]);
    const descM = block.match(/block truncate[^>]*>([^<]+)</);
    const desc = descM ? stripTags(descM[1]) : '';
    const quotaM = block.match(/title="([^"]+)"/);
    items.push({
      category: categoryForText(title + desc), title, vendor: title.split(/[ ·\s]/)[0] || title,
      summary: desc || title, quota: quotaM ? stripTags(quotaM[1]).replace(/\n/g, ' ') : '',
      cost: '免费', cost_type: 'free', status: 'active', verified: false,
      expires_at: null, expiry_text: '未公布', conditions: '', region: '未注明', risk: '未注明',
      source_name: 'AIHot', source_url: 'https://aihot.news/free-tokens', official_url: '',
      first_seen: today, last_verified: today,
    });
  }
  if (items.length === 0) throw new Error('未解析到额度条目（页面结构可能已变）');
  return { source: 'aihot', found: items.length, items, status: 'ok', note: `页面解析出 ${items.length} 条` };
}

function linksFromHtml(html, pathRe, base) {
  const out = [];
  const seenUrl = new Set();
  const seenTitle = new Set();
  const re = /<a[^>]+href="([^"]+)"[^>]*>([\s\S]*?)<\/a>/g;
  let m;
  while ((m = re.exec(html))) {
    const href = m[1];
    if (!pathRe.test(href)) continue;
    const text = stripTags(m[2]);
    if (!text || text.length < 3 || text.length > 90) continue;
    // 跳过导航/占位文案（不是真正的条目）
    if (/→|Details page|查看详情|了解更多|Learn more|Skip to|跳到/i.test(text)) continue;
    const url = href.startsWith('http') ? href : base + href;
    const titleKey = text.toLowerCase().replace(/[\s\-_·•，。、！？!?,.()（）【】《》'"“”]+/g, '');
    if (seenUrl.has(url) || seenTitle.has(titleKey)) continue;
    seenUrl.add(url);
    seenTitle.add(titleKey);
    out.push({ url, text });
  }
  return out;
}

async function fetchLanmao(cfg) {
  const today = todayStr(cfg && cfg.timezone);
  // 首选结构化数据文件 data/services.en.js（413 条，与首页数字一致）；
  // 取不到时退回首页 <noscript> 兜底列表解析。
  let items = [];
  let note = '';
  // 首选中文数据文件 services.js（413 条，标题与种子快照一致）；再试英文版；最后退回首页 noscript 列表
  const dataUrls = ['https://lanmao.ai/data/services.js', 'https://lanmao.ai/data/services.en.js'];
  let lastErr = null;
  for (const u of dataUrls) {
    try {
      const js = await fetchText(u, cfg);
      const start = js.indexOf('window.LANMAO_DATA = ');
      if (start < 0) throw new Error('数据文件里没有 LANMAO_DATA');
      items = parseLanmaoData(js.slice(start + 'window.LANMAO_DATA = '.length), today);
      note = `数据文件 ${u.split('/').pop()} 解析出 ${items.length} 条`;
      lastErr = null;
      break;
    } catch (e) { lastErr = e; }
  }
  if (items.length === 0) {
    const html = await fetchText('https://lanmao.ai/', cfg);
    items = parseLanmaoNoscript(html, today);
    note = `数据文件失败（${lastErr ? lastErr.message : '未知'}），改用首页 noscript 列表解析出 ${items.length} 条`;
  }
  if (items.length === 0) throw new Error('未解析到额度条目（页面结构可能已变）');
  return { source: 'lanmao', found: items.length, items, status: 'ok', note };
}

// 从 window.LANMAO_DATA = [...] 里按括号配对取出 JSON 数组（不执行远端代码）
function parseLanmaoData(text, today) {
  const start = text.indexOf('[');
  if (start < 0) return [];
  let depth = 0, inStr = false, esc = false;
  for (let i = start; i < text.length; i++) {
    const c = text[i];
    if (inStr) {
      if (esc) esc = false;
      else if (c === '\\') esc = true;
      else if (c === '"') inStr = false;
      continue;
    }
    if (c === '"') inStr = true;
    else if (c === '[') depth += 1;
    else if (c === ']') {
      depth -= 1;
      if (depth === 0) {
        const arr = JSON.parse(text.slice(start, i + 1));
        return arr.map((e) => lanmaoEntry(e, today)).filter(Boolean);
      }
    }
  }
  return [];
}

function lanmaoEntry(e, today) {
  if (!e || !e.id || !e.name) return null;
  const goals = e.goals || [];
  let category = 'ai_app';
  if (goals.includes('api')) category = 'llm_api';
  else if (goals.includes('code')) category = 'devtool';
  else if (goals.includes('compute')) category = 'compute';
  else if (goals.includes('cloud')) category = 'cloud';
  const costType = e.offerType === 'credits' ? 'credit'
    : (e.offerType === 'promo' || e.offerType === 'bundled') ? 'trial' : 'free';
  return {
    category, title: e.name, vendor: e.vendor || e.name,
    summary: e.quotaDetail || e.quota || e.name, quota: e.quota || '',
    cost: '免费', cost_type: costType, status: 'active', verified: false,
    expires_at: e.deadline || null,
    expiry_text: e.deadline ? `至 ${e.deadline}` : (e.validity === 'long-term' ? '长期' : e.validity === 'limited' ? '限时' : '可能变动'),
    conditions: '', region: e.region === 'cn' ? '国内直连' : e.region === 'overseas' ? '海外' : '未注明',
    risk: '未注明', source_name: '懒猫 AI',
    source_url: `https://lanmao.ai/zh/o/${e.id}/`,
    official_url: e.signupUrl || e.sourceUrl || '',
    first_seen: (e.addedDate || today).slice(0, 10), last_verified: (e.lastVerified || today).slice(0, 10),
  };
}

// 首页 <noscript> 兜底列表：<li><a href="官网">标题</a> — 厂商 · <a href="/o/slug/">Details page →</a></li>
function parseLanmaoNoscript(html, today) {
  const items = [];
  const re = /<li>\s*<a href="([^"]+)">([^<]+)<\/a>\s*—\s*([^·<]+)·\s*<a href="(\/o\/[^"]+)">/g;
  let m;
  while ((m = re.exec(html))) {
    const title = stripTags(m[2]).trim();
    if (!title) continue;
    items.push({
      category: categoryForText(title), title, vendor: stripTags(m[3]).trim() || title,
      summary: title, quota: '', cost: '免费', cost_type: 'free', status: 'active', verified: false,
      expires_at: null, expiry_text: '未公布', conditions: '', region: '未注明', risk: '未注明',
      source_name: '懒猫 AI', source_url: `https://lanmao.ai/zh${m[4]}`,
      official_url: m[1], first_seen: today, last_verified: today,
    });
  }
  return items;
}

async function fetchJidan(cfg) {
  const html = await fetchText('https://jidan.si/deals/free-api', cfg);
  const today = todayStr(cfg && cfg.timezone);
  const items = [];
  // 页内嵌的 schema.org ItemList（name + url），共 22 条左右
  const scripts = html.match(/<script type="application\/ld\+json">[\s\S]*?<\/script>/g) || [];
  for (const sc of scripts) {
    const raw = sc.replace(/<script[^>]*>/, '').replace(/<\/script>/, '');
    let data;
    try { data = JSON.parse(raw); } catch { continue; }
    const lists = Array.isArray(data) ? data : [data];
    for (const l of lists) {
      if (!l || l['@type'] !== 'ItemList' || !Array.isArray(l.itemListElement)) continue;
      for (const el of l.itemListElement) {
        if (!el || !el.name) continue;
        const url = el.url || '';
        const isDetail = url.startsWith('https://jidan.si/free/');
        items.push({
          category: categoryForText(el.name), title: el.name, vendor: el.name,
          summary: el.name, quota: '', cost: '免费', cost_type: 'free', status: 'active', verified: false,
          expires_at: null, expiry_text: '未公布', conditions: '', region: '未注明', risk: '未注明',
          source_name: '赛博鸡蛋', source_url: isDetail ? url : 'https://jidan.si/deals/free-api',
          official_url: isDetail ? '' : url, first_seen: today, last_verified: today,
        });
      }
    }
  }
  if (items.length === 0) throw new Error('未解析到额度条目（页面结构可能已变）');
  return { source: 'jidan', found: items.length, items, status: 'ok', note: `JSON-LD 清单解析出 ${items.length} 条` };
}

async function fetchBaipiaoji(cfg) {
  const html = await fetchText('https://baipiaoji.com/', cfg);
  const today = todayStr(cfg && cfg.timezone);
  const links = linksFromHtml(html, /^\/tools\/[^/]+\/?$/, 'https://baipiaoji.com');
  const items = links.map((l) => ({
    category: categoryForText(l.text), title: l.text, vendor: l.text,
    summary: l.text, quota: '', cost: '免费', cost_type: 'free', status: 'active', verified: false,
    expires_at: null, expiry_text: '未公布', conditions: '', region: '未注明', risk: '未注明',
    source_name: '白嫖计', source_url: l.url, official_url: '', first_seen: today, last_verified: today,
  }));
  if (items.length === 0) throw new Error('未解析到工具链接（页面结构可能已变）');
  return { source: 'baipiaoji', found: items.length, items, status: 'ok', note: `首页解析出 ${items.length} 条` };
}

/* ---------- 优惠分类通用抓取（启发式，未做端到端入库验证） ---------- */

const DEAL_KEYWORDS = /免费|优惠|折扣|返现|赠送|立减|0元|试用|立得|补贴|红包|免单|送|省/i;

async function fetchDealCategory(cfg, category) {
  const sources = (cfg.dealSources && cfg.dealSources[category]) || [];
  const today = todayStr(cfg && cfg.timezone);
  const items = [];
  const seen = new Set();
  const notes = [];
  for (const src of sources) {
    try {
      const html = await fetchText(src, cfg);
      const host = new URL(src).hostname;
      const links = linksFromHtml(html, /^(\/|https?:\/\/)/, '');
      for (const l of links) {
        if (!DEAL_KEYWORDS.test(l.text)) continue;
        if (l.text.length < 8) continue; // 跳过“看卡片优惠”这类导航短文案
        const key = l.text;
        if (seen.has(key)) continue;
        seen.add(key);
        items.push({
          category, title: l.text.slice(0, 80), summary: l.text, value_text: '', value_usd: null,
          cost_type: 'free', status: 'active', verification: 'unverified',
          start_date: null, end_date: null, source_name: host, source_url: l.url || src,
          official_url: '', conditions: '', steps: '', risk_notes: '启发式抓取，未人工核实',
          regions: null, first_seen_at: new Date().toISOString(), last_verified_at: null,
        });
      }
    } catch (e) {
      notes.push(`${src}: ${e.message}`);
    }
  }
  return {
    source: category, found: items.length, items,
    status: items.length ? 'ok' : 'failed',
    note: notes.join('；') || (items.length ? '' : '未解析到优惠链接'),
  };
}

const FORUM_FETCHERS = { v2ex: fetchV2ex, appinn: fetchAppinn, linuxdo: fetchLinuxdo, nodeseek: fetchNodeseek };
const RADAR_FETCHERS = {
  openrouter: fetchOpenRouter, aihot: fetchAihot, lanmao: fetchLanmao,
  jidan: fetchJidan, baipiaoji: fetchBaipiaoji,
};

module.exports = {
  fetchText, fetchV2ex, fetchAppinn, fetchLinuxdo, fetchNodeseek,
  fetchOpenRouter, fetchAihot, fetchLanmao, fetchJidan, fetchBaipiaoji,
  fetchDealCategory, FORUM_FETCHERS, RADAR_FETCHERS, stripTags, tagForTitle, categoryForText,
};
```

## 附录 E：lib/import.js（导入逻辑 + 3 条框架种子）

```js
/**
 * 超级羊毛空间 · 数据导入（API 与命令行脚本共用）
 *
 * 接受三种文件形状（与 seed-data/ 下的快照一致）：
 *   deals:  { deals: [...], runs: [...] }        或直接是 deals 数组
 *   forum:  { posts: [...], runs: [...] }        或直接是 posts 数组
 *   radar:  { offers: [...], latest_run: {...} } 或直接是 offers 数组
 * 也可以一次传组合对象：{ deals, forum, radar }，每个值是上面任一形状。
 * 按 id 去重（INSERT OR REPLACE），重复导入不产生重复行。
 */
'use strict';

const DEAL_FIELDS = ['id', 'category', 'title', 'summary', 'value_text', 'value_usd', 'cost_type',
  'status', 'verification', 'start_date', 'end_date', 'source_name', 'source_url', 'official_url',
  'conditions', 'steps', 'risk_notes', 'regions', 'first_seen_at', 'last_verified_at'];
const POST_FIELDS = ['id', 'source', 'title', 'url', 'author', 'excerpt', 'heat', 'tag', 'published_at', 'discovered_at'];
const OFFER_FIELDS = ['id', 'category', 'title', 'vendor', 'summary', 'quota', 'cost', 'cost_type',
  'status', 'verified', 'expires_at', 'expiry_text', 'conditions', 'region', 'risk',
  'source_name', 'source_url', 'official_url', 'first_seen', 'last_verified'];
const RUN_FIELDS = ['id', 'kind', 'scope', 'status', 'found', 'inserted', 'updated', 'expired',
  'note', 'started_at', 'finished_at'];

function pick(row, fields) {
  const out = {};
  for (const f of fields) {
    let v = row[f];
    if (v === undefined) v = null;
    if (typeof v === 'boolean') v = v ? 1 : 0;
    out[f] = v;
  }
  return out;
}

function upsertMany(db, table, fields, rows) {
  const cols = fields.join(', ');
  const marks = fields.map(() => '?').join(', ');
  const stmt = db.prepare(`INSERT OR REPLACE INTO ${table} (${cols}) VALUES (${marks})`);
  let n = 0;
  db.exec('BEGIN');
  try {
    for (const row of rows || []) {
      if (!row || typeof row !== 'object') continue;
      const p = pick(row, fields);
      stmt.run(...fields.map((f) => p[f]));
      n += 1;
    }
    db.exec('COMMIT');
  } catch (e) {
    try { db.exec('ROLLBACK'); } catch { /* already rolled back */ }
    throw e;
  }
  return n;
}

/** 3 条框架种子（建站时已核实；radarseedinitial 幂等写入） */
const FRAMEWORK_SEEDS = [
  {
    id: 1, category: 'devtool', title: '智谱 ZCode 新用户 5 天免费', vendor: '智谱 ZCode',
    summary: 'ZCode 新用户连接 BigModel 账号后自动获得体验套餐：首次使用起 5 天内，每天 800 万 Token 免费额度，不用先付费就能在真实项目里跑 Agent。',
    quota: '5 天免费 · 每天 800 万 Token（GLM-5.3 300 万/天 + GLM-5.3-Flash 500 万/天）',
    cost: '免费，免绑卡、无需预充值', cost_type: 'trial', status: 'active', verified: true,
    expires_at: null, expiry_text: '自首次使用起 5 天',
    conditions: '新用户；下载 ZCode 客户端登录，首次启动选择「连接 BigModel」完成授权',
    region: '全球', risk: '体验期只有 5 天，结束后即失效；两份额度各算各的，每天刷新',
    source_name: '赛博鸡蛋', source_url: 'https://jidan.si/free/252-zcode-new-user-5day-trial-8m-tokens-daily',
    official_url: 'https://zcode.z.ai/', first_seen: '2026-11-25', last_verified: '2026-11-12',
  },
  {
    id: 2, category: 'llm_api', title: 'OpenRouter :free 免费模型', vendor: 'OpenRouter',
    summary: 'OpenRouter 官方模型列表 API（openrouter.ai/api/v1/models）当前列出 12 个 :free 后缀免费模型，邮箱注册即可调用，阵容不定期轮换——本条依据即官方列表本身。注：此前流传的 Crouton Alpha 未出现在官方当前列表中，不列入本条内容。',
    quota: '免费模型调用（:free 系列，官方列表当前 12 个）',
    cost: '免费', cost_type: 'free', status: 'active', verified: true,
    expires_at: null, expiry_text: '未公布（常驻免费层，阵容轮换）',
    conditions: '邮箱注册即可调用', region: '海外',
    risk: '免费模型阵容会不定期轮换，限速低于付费档',
    source_name: '懒猫 AI', source_url: 'https://lanmao.ai/zh/o/openrouter-free-models/',
    official_url: 'https://openrouter.ai/models', first_seen: '2026-11-25', last_verified: '2026-12-04',
  },
  {
    id: 3, category: 'llm_api', title: '七牛云 Conatus 融合模型限时免费', vendor: '七牛云',
    summary: '1024 程序员节活动期间，已实名认证账号每天可免费调用 Conatus 融合模型 1 亿 Token，每日 00:00 重置；用完直接停止调用，不扣费。模型 ID 为 qiniu/conatus-free，1M 上下文。',
    quota: '每天 1 亿 Token 免费',
    cost: '免费；任意一笔满 100 元到账充值可升至每日 10 亿（付费升档，非本条范围）', cost_type: 'trial',
    status: 'ended', verified: true, expires_at: '2026-11-30', expiry_text: '至 2026-11-30',
    conditions: '国内手机号注册并完成实名认证；未认证不发放免费额度',
    region: '国内直连', risk: 'Conatus 是匿名融合模型，官方未公布具体组成，效果以实测为准；活动结束即停止调用，不要把生产流量压在上面',
    source_name: '懒猫 AI', source_url: 'https://lanmao.ai/zh/o/qiniu-conatus-free-daily-100m-tokens/',
    official_url: 'https://www.qiniu.com/ai/free-models/conatus-2026', first_seen: '2026-11-25', last_verified: '2026-11-12',
  },
];

function seedFrameworkOffers(db) {
  return upsertMany(db, 'radar_offers', OFFER_FIELDS, FRAMEWORK_SEEDS);
}

/**
 * 导入 payload，返回 { deals, posts, offers, runs, skipped } 计数。
 * 顶层键 deals/forum/radar 各自接受数组或文件形状对象；
 * 也接受裸快照文件本身：{ deals:[...], runs:[...] }、{ posts:[...], runs:[...] }、
 * { offers:[...], latest_run:{...} }（即 seed-data/*.json 原样）。
 */
function importData(db, payload) {
  if (!payload || typeof payload !== 'object') throw new Error('导入数据须为 JSON 对象');
  if (Array.isArray(payload)) throw new Error('顶层数组请用 { deals: [...] } / { forum: [...] } / { radar: [...] } 包一层');
  // 归一化：裸文件形状与组合对象统一成 { deals, forum, radar }
  const norm = {};
  if (payload.deals !== undefined) norm.deals = payload.deals;
  if (payload.forum !== undefined) norm.forum = payload.forum;
  if (payload.radar !== undefined) norm.radar = payload.radar;
  if (norm.deals === undefined && Array.isArray(payload.posts)) norm.forum = payload;
  if (norm.radar === undefined && Array.isArray(payload.offers)) norm.radar = payload;
  // 裸 deals 文件：{ deals:[...], runs:[...] }——上面已取到 deals 数组，但 runs 在顶层对象上
  if (norm.deals !== undefined && Array.isArray(payload.deals) && Array.isArray(payload.runs)) {
    norm.deals = payload;
  }
  if (norm.forum !== undefined && Array.isArray(payload.posts) && Array.isArray(payload.runs) && !norm.forum.runs) {
    norm.forum = payload;
  }

  const summary = { deals: 0, posts: 0, offers: 0, runs: 0, skipped: 0 };

  const asArray = (v, key) => {
    if (Array.isArray(v)) return v;
    if (v && typeof v === 'object' && Array.isArray(v[key])) return v[key];
    return null;
  };

  if (norm.deals !== undefined) {
    const rows = asArray(norm.deals, 'deals');
    if (!rows) throw new Error('deals 须为数组或含 deals 数组的对象');
    summary.deals = upsertMany(db, 'deals', DEAL_FIELDS, rows);
    const runs = norm.deals && norm.deals.runs;
    if (Array.isArray(runs)) summary.runs += upsertMany(db, 'runs', RUN_FIELDS, runs);
  }
  if (norm.forum !== undefined) {
    const rows = asArray(norm.forum, 'posts');
    if (!rows) throw new Error('forum 须为数组或含 posts 数组的对象');
    summary.posts = upsertMany(db, 'forum_posts', POST_FIELDS, rows);
    const runs = norm.forum && norm.forum.runs;
    if (Array.isArray(runs)) summary.runs += upsertMany(db, 'runs', RUN_FIELDS, runs);
  }
  if (norm.radar !== undefined) {
    const rows = asArray(norm.radar, 'offers');
    if (!rows) throw new Error('radar 须为数组或含 offers 数组的对象');
    summary.offers = upsertMany(db, 'radar_offers', OFFER_FIELDS, rows);
    const lr = norm.radar && norm.radar.latest_run;
    if (lr && typeof lr === 'object') {
      db.prepare(`INSERT OR REPLACE INTO radar_runs (id, state_json, updated_at) VALUES (?, ?, ?)`)
        .run(lr.id || 0, JSON.stringify(lr), new Date().toISOString());
    }
  }
  if (summary.deals + summary.posts + summary.offers === 0) summary.skipped = 1;
  return summary;
}

module.exports = { importData, seedFrameworkOffers, FRAMEWORK_SEEDS, DEAL_FIELDS, POST_FIELDS, OFFER_FIELDS };
```

## 附录 F：lib/scheduler.js（13 个定时任务）

```js
/**
 * 超级羊毛空间 · 应用内定时任务（13 个）
 *
 * 节奏与原空间一致（见 CONFIG.md「定时任务表」）：
 *   优惠 7 分类：每 2 小时一轮，彼此错开 12 分钟
 *   论坛：每小时 1 次（四源一起跑）
 *   雷达：懒猫 09:41 / 鸡蛋 09:53 / 白嫖计 10:05 / OpenRouter 10:17，每天一次
 *   雷达清扫：每天 10:35（下架过期额度）
 * 全部时间表都可配：config.json 的 schedules 一节，或环境变量覆盖。
 * 启动时用 WOOL_DISABLE_SCHEDULER=1 可停掉全部定时（只跑接口不自动刷新）。
 */
'use strict';

const cron = require('node-cron');

function startScheduler(ctx, cfg) {
  const jobs = [];
  const tz = cfg.timezone || 'Asia/Shanghai';
  const sched = cfg.schedules || {};
  const log = (...a) => console.log(`[scheduler ${new Date().toISOString()}]`, ...a);

  function add(name, expr, fn) {
    if (!expr) { log(`跳过 ${name}：未配时间表`); return; }
    if (!cron.validate(expr)) { log(`跳过 ${name}：时间表无效 ${expr}`); return; }
    const job = cron.schedule(expr, async () => {
      log(`触发 ${name}`);
      try { await fn(); log(`完成 ${name}`); } catch (e) { log(`${name} 出错：${e.message}`); }
    }, { timezone: tz });
    jobs.push({ name, expr, job });
    log(`已排 ${name}：${expr} (${tz})`);
  }

  // 优惠 7 分类，每 2 小时一轮，错峰 12 分钟
  const catSched = sched.dealCategory || {};
  for (const cat of cfg.dealCategories || []) {
    add(`deal:${cat}`, catSched[cat], () => ctx.refreshDealCategory(cat));
  }
  // 论坛每小时
  add('forum', sched.forum, () => ctx.refreshForum());
  // 雷达四源每天
  const radar = cfg.radarSources || {};
  for (const [key, src] of Object.entries(radar)) {
    if (key === 'aihot') continue; // AIHot 是浏览任务结果，走 saveaihotfindings 手动/接口入库
    add(`radar:${key}`, src.cron, () => ctx.refreshRadarSource(key));
  }
  // 雷达清扫每天 10:35
  add('radar:sweep', sched.radarSweep, () => ctx.radarSweep());

  return {
    jobs: jobs.map((j) => ({ name: j.name, expr: j.expr })),
    stop() { for (const j of jobs) j.job.stop(); },
  };
}

module.exports = { startScheduler };
```

## 附录 G：public/index.html（前端骨架）

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>超级羊毛空间</title>
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="page">
  <header class="masthead">
    <div class="mast-top">
      <span class="mast-kicker">薅 羊 毛 · 每 日 更 新</span>
      <span class="mast-date" id="serverToday">—</span>
    </div>
    <h1 class="mast-title">超级羊毛空间</h1>
    <p class="mast-sub">全球优惠 · 论坛爆料 · 免费额度 —— 只薅真的，不薅假的</p>
    <div class="mast-search">
      <input id="q" type="search" placeholder="搜优惠 / 帖子 / 额度…" autocomplete="off">
      <button id="qClear" type="button" title="清空">×</button>
    </div>
    <div class="mast-filters">
      <label><input type="checkbox" id="fVerified"> 只看已核实</label>
      <label><input type="checkbox" id="fFree"> 只看免费</label>
      <label><input type="checkbox" id="fExpiring"> 按到期排序</label>
    </div>
  </header>

  <!-- 黑色截止滚动条：双份内容无缝循环，30 秒匀速 -->
  <div class="ticker" aria-hidden="true"><div class="ticker-track" id="tickerTrack"></div></div>

  <!-- 总览四卡 -->
  <section class="stats" id="stats">
    <div class="stat"><b id="stActive">—</b><span>在架优惠</span></div>
    <div class="stat"><b id="stExpiring">—</b><span>7 天内截止</span></div>
    <div class="stat"><b id="stHigh">—</b><span>高价值 ≥100</span></div>
    <div class="stat"><b id="stRadar">—</b><span>在架免费额度</span></div>
  </section>

  <!-- 红色「马上截止」榜 -->
  <section class="soon">
    <div class="soon-head">
      <h2>马上截止</h2>
      <span id="soonCount"></span>
      <button class="mini-btn" id="refreshDeals" type="button">刷新优惠</button>
    </div>
    <div class="soon-list" id="soonList"><p class="empty">加载中…</p></div>
    <p class="run-note" id="dealRunNote"></p>
  </section>

  <!-- 三分区 -->
  <nav class="tabs" id="tabs">
    <button data-zone="deals" class="active" type="button">全球优惠 <i id="cDeals"></i></button>
    <button data-zone="forum" type="button">论坛爆料 <i id="cForum"></i></button>
    <button data-zone="radar" type="button">免费额度 <i id="cRadar"></i></button>
  </nav>

  <section class="zone" id="zone-deals">
    <div class="zone-bar">
      <div class="cat-chips" id="dealCats"></div>
      <button class="mini-btn" id="refreshAllDeals" type="button">整轮刷新</button>
    </div>
    <div class="list" id="dealList"><p class="empty">加载中…</p></div>
    <details class="archive">
      <summary>已结束档案（<span id="expiredCount">0</span>）</summary>
      <div class="list" id="expiredList"></div>
    </details>
  </section>

  <section class="zone hidden" id="zone-forum">
    <div class="zone-bar">
      <div class="cat-chips" id="forumSources"></div>
      <button class="mini-btn" id="refreshForum" type="button">刷新论坛</button>
    </div>
    <p class="run-note" id="forumRunNote"></p>
    <div class="list" id="forumList"><p class="empty">加载中…</p></div>
  </section>

  <section class="zone hidden" id="zone-radar">
    <div class="zone-bar">
      <div class="cat-chips" id="radarCats"></div>
      <button class="mini-btn" id="refreshRadar" type="button">刷新雷达</button>
    </div>
    <p class="run-note" id="radarRunNote"></p>
    <div class="list" id="radarList"><p class="empty">加载中…</p></div>
    <details class="archive">
      <summary>已结束额度（<span id="endedCount">0</span>）</summary>
      <div class="list" id="endedList"></div>
    </details>
  </section>

  <footer class="foot">
    <p>数据来自公开来源整理，仅供参考；领之前先看清条件与截止时间。</p>
    <p>本地运行版 · 数据存在本机 SQLite · <button class="link-btn" id="exportBtn" type="button">导出全量 JSON</button></p>
  </footer>
</div>

<!-- 详情弹窗 -->
<div class="modal hidden" id="modal" role="dialog" aria-modal="true">
  <div class="modal-card">
    <button class="modal-x" id="modalClose" type="button">×</button>
    <div id="modalBody"></div>
  </div>
</div>

<script src="app.js"></script>
</body>
</html>
```

## 附录 H：public/style.css（方向 B 清单报纸风格）

```css
/* 超级羊毛空间 · 方向 B 清单报纸：亮黄底、红黑大字、爆炸贴价签 */
:root {
  --paper: #ffd21f;
  --paper-soft: #ffe45e;
  --ink: #111;
  --red: #e63312;
  --red-soft: #fff0ec;
  --card: #fffdf4;
  --line: #111;
  --muted: #5c5c5c;
}
* { box-sizing: border-box; margin: 0; padding: 0; }
html { -webkit-text-size-adjust: 100%; }
body {
  background: var(--paper);
  color: var(--ink);
  font-family: -apple-system, "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", sans-serif;
  line-height: 1.5;
}
.page { max-width: 720px; margin: 0 auto; padding: 0 12px 40px; }
.hidden { display: none !important; }
button { font-family: inherit; cursor: pointer; }
a { color: inherit; }

/* 标题区 */
.masthead { padding: 18px 4px 12px; border-bottom: 4px solid var(--ink); }
.mast-top { display: flex; justify-content: space-between; font-size: 12px; font-weight: 700; letter-spacing: .12em; }
.mast-title { font-size: 44px; line-height: 1.1; font-weight: 900; letter-spacing: .02em; margin: 6px 0 2px; }
.mast-sub { font-size: 14px; font-weight: 600; }
.mast-search { display: flex; gap: 8px; margin-top: 12px; }
.mast-search input {
  flex: 1; min-width: 0; padding: 10px 12px; font-size: 15px;
  border: 2px solid var(--ink); border-radius: 8px; background: #fff;
}
.mast-search button {
  width: 44px; font-size: 22px; font-weight: 900;
  border: 2px solid var(--ink); border-radius: 8px; background: #fff;
}
.mast-filters { display: flex; flex-wrap: wrap; gap: 14px; margin-top: 10px; font-size: 13px; font-weight: 700; }
.mast-filters input { accent-color: var(--red); width: 16px; height: 16px; vertical-align: -3px; }

/* 黑色截止滚动条：双份内容无缝循环，30 秒匀速 */
.ticker { background: #111; color: #ffe45e; overflow: hidden; margin: 12px -12px 0; padding: 8px 0; }
.ticker-track { display: inline-flex; white-space: nowrap; animation: tick 30s linear infinite; font-weight: 800; font-size: 13px; }
.ticker-track span { padding: 0 18px; }
@keyframes tick { from { transform: translateX(0); } to { transform: translateX(-50%); } }

/* 总览四卡 */
.stats { display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; margin-top: 12px; }
.stat {
  background: var(--card); border: 2px solid var(--ink); border-radius: 10px;
  padding: 10px 4px; text-align: center; box-shadow: 3px 3px 0 var(--ink);
}
.stat b { display: block; font-size: 24px; line-height: 1.1; color: var(--red); }
.stat span { font-size: 12px; font-weight: 700; }

/* 马上截止 */
.soon { margin-top: 16px; }
.soon-head { display: flex; align-items: baseline; gap: 8px; }
.soon-head h2 { font-size: 20px; font-weight: 900; color: var(--red); }
.soon-head h2::before { content: "⚠ "; }
.soon-head span { font-size: 12px; color: var(--muted); font-weight: 700; }
.soon-head .mini-btn { margin-left: auto; }
.soon-list { display: flex; gap: 8px; overflow-x: auto; padding: 10px 2px 4px; scrollbar-width: thin; }
.soon-card {
  flex: 0 0 220px; background: var(--red-soft); border: 2px solid var(--red);
  border-radius: 10px; padding: 10px; cursor: pointer;
}
.soon-card b { display: block; font-size: 14px; line-height: 1.35; }
.soon-card .d { margin-top: 6px; font-size: 12px; font-weight: 800; color: var(--red); }
.run-note { font-size: 12px; color: var(--muted); margin: 4px 2px 0; }

/* 分区切换 */
.tabs { display: flex; gap: 8px; margin-top: 18px; position: sticky; top: 0; z-index: 5; background: var(--paper); padding: 8px 0; }
.tabs button {
  flex: 1; padding: 10px 4px; font-size: 15px; font-weight: 900;
  border: 2px solid var(--ink); border-radius: 10px; background: #fff;
}
.tabs button.active { background: var(--ink); color: var(--paper-soft); }
.tabs button i { font-style: normal; font-size: 12px; opacity: .75; }

.zone-bar { display: flex; align-items: center; gap: 8px; margin: 6px 0 10px; flex-wrap: wrap; }
.cat-chips { display: flex; gap: 6px; flex-wrap: wrap; flex: 1; }
.chip {
  padding: 5px 10px; font-size: 12px; font-weight: 800;
  border: 2px solid var(--ink); border-radius: 999px; background: #fff;
}
.chip.active { background: var(--red); border-color: var(--red); color: #fff; }
.mini-btn {
  padding: 7px 12px; font-size: 13px; font-weight: 800;
  border: 2px solid var(--ink); border-radius: 8px; background: #fff; box-shadow: 2px 2px 0 var(--ink);
}
.mini-btn:active { transform: translate(1px, 1px); box-shadow: 1px 1px 0 var(--ink); }
.mini-btn[disabled] { opacity: .5; }

/* 列表卡片 */
.list { display: flex; flex-direction: column; gap: 10px; }
.card {
  position: relative; background: var(--card); border: 2px solid var(--ink);
  border-radius: 12px; padding: 12px 12px 10px; box-shadow: 3px 3px 0 var(--ink);
  cursor: pointer;
}
.card h3 { font-size: 16px; line-height: 1.4; padding-right: 76px; }
.card .sum { font-size: 13px; color: #333; margin-top: 4px; }
.card .meta { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 8px; font-size: 12px; }
.tag {
  display: inline-block; padding: 1px 7px; border-radius: 999px;
  border: 1.5px solid var(--ink); font-weight: 800; background: #fff;
}
.tag.red { background: var(--red); border-color: var(--red); color: #fff; }
.tag.green { background: #0a7d3b; border-color: #0a7d3b; color: #fff; }
.tag.grey { background: #eee; border-color: #999; color: #555; }
.tag.yellow { background: var(--paper-soft); }
.card .src { color: var(--muted); }
.burst {
  position: absolute; top: 10px; right: 10px; max-width: 72px;
  background: var(--red); color: #fff; font-weight: 900; font-size: 12px; line-height: 1.25;
  padding: 6px 8px; text-align: center; transform: rotate(4deg);
  clip-path: polygon(50% 0, 62% 12%, 78% 4%, 84% 20%, 100% 26%, 94% 42%, 100% 58%, 86% 66%, 88% 84%, 70% 84%, 62% 100%, 46% 90%, 28% 98%, 20% 82%, 2% 80%, 8% 62%, 0% 46%, 14% 36%, 8% 18%, 26% 14%);
}
.empty { padding: 18px; text-align: center; color: var(--muted); font-size: 14px; }

/* 档案 */
.archive { margin-top: 14px; }
.archive summary {
  font-weight: 900; font-size: 14px; cursor: pointer;
  padding: 8px 4px; border-top: 2px dashed var(--ink);
}
.archive .card { opacity: .75; }

/* 底部 */
.foot { margin-top: 24px; border-top: 2px solid var(--ink); padding-top: 12px; font-size: 12px; color: #333; }
.foot p { margin-bottom: 6px; }
.link-btn { background: none; border: none; color: var(--red); font-weight: 800; font-size: 12px; text-decoration: underline; padding: 0; }

/* 弹窗 */
.modal {
  position: fixed; inset: 0; background: rgba(0, 0, 0, .55);
  display: flex; align-items: flex-end; justify-content: center; z-index: 50;
}
.modal-card {
  background: var(--card); width: 100%; max-width: 680px; max-height: 85vh; overflow-y: auto;
  border: 3px solid var(--ink); border-radius: 16px 16px 0 0; padding: 18px; position: relative;
}
.modal-x {
  position: absolute; top: 10px; right: 12px; width: 34px; height: 34px; font-size: 20px;
  border: 2px solid var(--ink); border-radius: 50%; background: #fff;
}
.modal-card h2 { font-size: 19px; line-height: 1.4; padding-right: 40px; }
.modal-card .kv { margin-top: 12px; font-size: 14px; }
.modal-card .kv dt { font-weight: 900; margin-top: 8px; }
.modal-card .kv dd { white-space: pre-wrap; word-break: break-word; }
.modal-card .go {
  display: inline-block; margin-top: 14px; padding: 10px 18px; background: var(--red); color: #fff;
  font-weight: 900; border-radius: 10px; text-decoration: none; border: 2px solid var(--ink);
}
@media (min-width: 640px) {
  .modal { align-items: center; }
  .modal-card { border-radius: 16px; }
  .mast-title { font-size: 52px; }
}
```

## 附录 I：public/app.js（前端逻辑）

```js
/* 超级羊毛空间 · 前端：只读本包 SQLite 的接口，不编造数据 */
'use strict';

const $ = (s) => document.querySelector(s);
const DEAL_CATS = { ai: 'AI 工具', bank: '银行开户', crypto: '加密返利', software: '软件订阅', ucard: '虚拟卡', vps: '服务器', other: '其他羊毛' };
const RADAR_CATS = { llm_api: '大模型 API', ai_app: 'AI 应用', devtool: '开发工具', cloud: '云服务', compute: '算力' };
const FORUM_NAMES = { linuxdo: 'LINUX DO', nodeseek: 'NodeSeek', v2ex: 'V2EX', appinn: '小众软件' };
const COST_NAMES = { free: '免费', paid_discount: '付费折扣', trial: '试用', deposit_required: '需充值', invite_required: '需邀请', trading_volume: '需交易量', credit: '送额度' };

let DEALS = [], POSTS = [], OFFERS = [];
let dealStats = null, forumMeta = null, radarRun = null;
let zone = 'deals';
let dealCat = '', forumSrc = '', radarCat = '';

const esc = (s) => String(s ?? '').replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;');
const q = () => ($('#q').value || '').trim().toLowerCase();
const onlyVerified = () => $('#fVerified').checked;
const onlyFree = () => $('#fFree').checked;
const sortExpiring = () => $('#fExpiring').checked;
function matchQ(...parts) {
  const needle = q();
  if (!needle) return true;
  return parts.join(' ').toLowerCase().includes(needle);
}
function daysLeft(end) {
  if (!end) return null;
  const t = new Date(end + 'T23:59:59');
  if (Number.isNaN(t.getTime())) return null;
  return Math.ceil((t - Date.now()) / 86400000);
}
function dateTag(end) {
  const d = daysLeft(end);
  if (d === null) return '';
  if (d < 0) return `<span class="tag grey">已过期</span>`;
  if (d === 0) return `<span class="tag red">今天截止</span>`;
  if (d <= 7) return `<span class="tag red">剩 ${d} 天</span>`;
  return `<span class="tag">剩 ${d} 天</span>`;
}

async function loadAll() {
  const [d, f, r] = await Promise.all([
    fetch('/api/deals').then((x) => x.json()),
    fetch('/api/forum').then((x) => x.json()),
    fetch('/api/radar').then((x) => x.json()),
  ]);
  DEALS = d.deals || [];
  dealStats = d.stats || null;
  $('#serverToday').textContent = d.server_today || '';
  POSTS = f.posts || [];
  forumMeta = f;
  OFFERS = r.offers || [];
  radarRun = r.latest_run;
  renderAll();
}

function renderAll() {
  renderStats(); renderTicker(); renderSoon(); renderDeals(); renderForum(); renderRadar();
  $('#cDeals').textContent = DEALS.filter((x) => x.status === 'active').length;
  $('#cForum').textContent = POSTS.length;
  $('#cRadar').textContent = OFFERS.filter((x) => x.status === 'active').length;
}

function renderStats() {
  if (!dealStats) return;
  $('#stActive').textContent = dealStats.active;
  $('#stExpiring').textContent = dealStats.expiring_7d;
  $('#stHigh').textContent = dealStats.high_value;
  $('#stRadar').textContent = OFFERS.filter((x) => x.status === 'active').length;
}

function renderTicker() {
  const soon = DEALS.filter((x) => x.status === 'active' && x.end_date)
    .sort((a, b) => (a.end_date < b.end_date ? -1 : 1)).slice(0, 12);
  const one = soon.map((x) => `<span>⏰ ${esc(x.title)} · ${esc(x.end_date)} 截止</span>`).join('');
  const half = one || '<span>暂无临近截止的优惠</span>';
  $('#tickerTrack').innerHTML = half + half; // 双份内容，无缝循环
}

function dealCard(x) {
  const v = x.value_text ? `<span class="burst">${esc(x.value_text)}</span>` : '';
  return `<article class="card" data-kind="deal" data-id="${x.id}">
    ${v}<h3>${esc(x.title)}</h3>
    <p class="sum">${esc(x.summary || '')}</p>
    <div class="meta">
      <span class="tag yellow">${esc(DEAL_CATS[x.category] || x.category)}</span>
      ${x.verification === 'verified' ? '<span class="tag green">已核实</span>' : '<span class="tag grey">待核实</span>'}
      <span class="tag">${esc(COST_NAMES[x.cost_type] || x.cost_type || '')}</span>
      ${dateTag(x.end_date)}
      <span class="src">${esc(x.source_name || '')}</span>
    </div></article>`;
}

function renderSoon() {
  const soon = DEALS.filter((x) => x.status === 'active' && x.end_date)
    .sort((a, b) => (a.end_date < b.end_date ? -1 : 1)).slice(0, 10);
  $('#soonCount').textContent = soon.length ? `共 ${soon.length} 条 7 天内截止在前` : '';
  $('#soonList').innerHTML = soon.length ? soon.map((x) => `
    <div class="soon-card" data-kind="deal" data-id="${x.id}">
      <b>${esc(x.title)}</b>
      <div class="d">${esc(x.end_date)} 截止 · ${esc(x.value_text || DEAL_CATS[x.category] || '')}</div>
    </div>`).join('') : '<p class="empty">暂无临近截止</p>';
  const last = (dealStats && dealStats._runs) || null;
  $('#dealRunNote').textContent = '';
  void last;
}

function visibleDeals() {
  let list = DEALS.filter((x) => x.status === 'active');
  if (dealCat) list = list.filter((x) => x.category === dealCat);
  if (onlyVerified()) list = list.filter((x) => x.verification === 'verified');
  if (onlyFree()) list = list.filter((x) => x.cost_type === 'free');
  list = list.filter((x) => matchQ(x.title, x.summary, x.source_name));
  if (sortExpiring()) list = [...list].sort((a, b) => (a.end_date || '9999') < (b.end_date || '9999') ? -1 : 1);
  else list = [...list].sort((a, b) => (a.end_date || '9999') < (b.end_date || '9999') ? -1 : 1);
  return list;
}

function renderDeals() {
  const chips = Object.entries(DEAL_CATS).map(([k, v]) =>
    `<button class="chip${dealCat === k ? ' active' : ''}" data-cat="${k}" type="button">${v}</button>`).join('');
  $('#dealCats').innerHTML = `<button class="chip${!dealCat ? ' active' : ''}" data-cat="" type="button">全部</button>` + chips;
  const list = visibleDeals();
  $('#dealList').innerHTML = list.length ? list.slice(0, 200).map(dealCard).join('') : '<p class="empty">没有符合条件的优惠</p>';
  const expired = DEALS.filter((x) => x.status === 'expired' && matchQ(x.title, x.summary));
  $('#expiredCount').textContent = expired.length;
  $('#expiredList').innerHTML = expired.slice(0, 100).map(dealCard).join('') || '<p class="empty">无</p>';
}

function renderForum() {
  const srcs = Object.keys(FORUM_NAMES);
  $('#forumSources').innerHTML = `<button class="chip${!forumSrc ? ' active' : ''}" data-src="" type="button">全部</button>` +
    srcs.map((s) => `<button class="chip${forumSrc === s ? ' active' : ''}" data-src="${s}" type="button">${FORUM_NAMES[s]}</button>`).join('');
  let list = POSTS;
  if (forumSrc) list = list.filter((x) => x.source === forumSrc);
  list = list.filter((x) => matchQ(x.title, x.excerpt, x.source));
  $('#forumList').innerHTML = list.length ? list.slice(0, 200).map((x) => `
    <article class="card" data-kind="post" data-id="${x.id}">
      <h3>${esc(x.title)}</h3>
      <p class="sum">${esc(x.excerpt || '')}</p>
      <div class="meta">
        <span class="tag yellow">${esc(FORUM_NAMES[x.source] || x.source)}</span>
        ${x.tag ? `<span class="tag red">${esc(x.tag)}</span>` : ''}
        ${x.heat ? `<span class="tag">热度 ${x.heat}</span>` : ''}
        <span class="src">${esc(x.published_at ? x.published_at.slice(0, 10) : '')}</span>
      </div></article>`).join('') : '<p class="empty">没有符合条件的帖子</p>';
  const failed = (forumMeta && forumMeta.failed_sources) || [];
  $('#forumRunNote').textContent = failed.length ? `以下来源最近一次刷新失败：${failed.map((s) => FORUM_NAMES[s] || s).join('、')}（旧数据仍保留）` : '';
}

function offerCard(x) {
  return `<article class="card" data-kind="offer" data-id="${x.id}">
    <h3>${esc(x.title)}</h3>
    <p class="sum">${esc(x.summary || '')}</p>
    <div class="meta">
      <span class="tag yellow">${esc(RADAR_CATS[x.category] || x.category)}</span>
      ${x.verified ? '<span class="tag green">已核实</span>' : '<span class="tag grey">待核实</span>'}
      <span class="tag">${esc(x.quota || x.cost || '')}</span>
      ${x.expiry_text ? `<span class="tag">${esc(x.expiry_text)}</span>` : ''}
      <span class="src">${esc(x.source_name || '')}</span>
    </div></article>`;
}

function renderRadar() {
  const chips = Object.entries(RADAR_CATS).map(([k, v]) =>
    `<button class="chip${radarCat === k ? ' active' : ''}" data-cat="${k}" type="button">${v}</button>`).join('');
  $('#radarCats').innerHTML = `<button class="chip${!radarCat ? ' active' : ''}" data-cat="" type="button">全部</button>` + chips;
  let list = OFFERS.filter((x) => x.status === 'active');
  if (radarCat) list = list.filter((x) => x.category === radarCat);
  if (onlyVerified()) list = list.filter((x) => x.verified);
  if (onlyFree()) list = list.filter((x) => x.cost_type === 'free');
  list = list.filter((x) => matchQ(x.title, x.summary, x.vendor, x.source_name));
  $('#radarList').innerHTML = list.length ? list.slice(0, 200).map(offerCard).join('') : '<p class="empty">没有符合条件的额度</p>';
  const ended = OFFERS.filter((x) => x.status === 'ended' && matchQ(x.title, x.summary));
  $('#endedCount').textContent = ended.length;
  $('#endedList').innerHTML = ended.slice(0, 100).map(offerCard).join('') || '<p class="empty">无</p>';
  $('#radarRunNote').textContent = radarRun && radarRun.finished_at ? `最新一轮雷达刷新完成于 ${radarRun.finished_at.slice(0, 19).replace('T', ' ')}` : '';
}

/* ---------- 详情弹窗 ---------- */
function kv(label, val) {
  if (val === null || val === undefined || val === '') return '';
  return `<dt>${label}</dt><dd>${esc(val)}</dd>`;
}
function openModal(html) {
  $('#modalBody').innerHTML = html;
  $('#modal').classList.remove('hidden');
}
function showDetail(kind, id) {
  if (kind === 'deal') {
    const x = DEALS.find((d) => d.id === Number(id));
    if (!x) return;
    openModal(`<h2>${esc(x.title)}</h2>
      <dl class="kv">
      ${kv('价值', x.value_text)}${kv('费用类型', COST_NAMES[x.cost_type] || x.cost_type)}
      ${kv('状态', x.status === 'active' ? '在架' : '已过期')}${kv('核实', x.verification === 'verified' ? '已核实' : '待核实')}
      ${kv('开始', x.start_date)}${kv('截止', x.end_date)}
      ${kv('简介', x.summary)}${kv('领取步骤', x.steps)}${kv('条件', x.conditions)}
      ${kv('风险提示', x.risk_notes)}${kv('来源', x.source_name)}
      </dl>
      ${x.source_url ? `<a class="go" href="${esc(x.source_url)}" target="_blank" rel="noopener">去来源页面 →</a>` : ''}
      ${x.official_url ? ` <a class="go" href="${esc(x.official_url)}" target="_blank" rel="noopener">去官网 →</a>` : ''}`);
  } else if (kind === 'offer') {
    const x = OFFERS.find((o) => o.id === Number(id));
    if (!x) return;
    openModal(`<h2>${esc(x.title)}</h2>
      <dl class="kv">
      ${kv('厂商', x.vendor)}${kv('额度', x.quota)}${kv('费用', x.cost)}
      ${kv('状态', x.status === 'active' ? '在架' : '已结束')}${kv('核实', x.verified ? '已核实' : '待核实')}
      ${kv('有效期', x.expiry_text)}${kv('简介', x.summary)}${kv('条件', x.conditions)}
      ${kv('地区', x.region)}${kv('风险提示', x.risk)}${kv('来源', x.source_name)}
      ${kv('首次收录', x.first_seen)}${kv('最近核实', x.last_verified)}
      </dl>
      ${x.source_url ? `<a class="go" href="${esc(x.source_url)}" target="_blank" rel="noopener">去来源页面 →</a>` : ''}
      ${x.official_url ? ` <a class="go" href="${esc(x.official_url)}" target="_blank" rel="noopener">去官网 →</a>` : ''}`);
  } else if (kind === 'post') {
    const x = POSTS.find((p) => p.id === Number(id));
    if (!x) return;
    openModal(`<h2>${esc(x.title)}</h2>
      <dl class="kv">
      ${kv('来源', FORUM_NAMES[x.source] || x.source)}${kv('标签', x.tag)}
      ${kv('热度', x.heat)}${kv('发布', x.published_at)}${kv('摘要', x.excerpt)}
      </dl>
      ${x.url ? `<a class="go" href="${esc(x.url)}" target="_blank" rel="noopener">打开原帖 →</a>` : ''}`);
  }
}

/* ---------- 事件 ---------- */
document.addEventListener('click', (e) => {
  const card = e.target.closest('[data-kind]');
  if (card) { showDetail(card.dataset.kind, card.dataset.id); return; }
  const chip = e.target.closest('.chip[data-cat]');
  if (chip) {
    if (chip.closest('#dealCats')) { dealCat = chip.dataset.cat; renderDeals(); }
    if (chip.closest('#radarCats')) { radarCat = chip.dataset.cat; renderRadar(); }
    return;
  }
  const srcChip = e.target.closest('.chip[data-src]');
  if (srcChip) { forumSrc = srcChip.dataset.src; renderForum(); return; }
  const tab = e.target.closest('#tabs button');
  if (tab) {
    zone = tab.dataset.zone;
    document.querySelectorAll('#tabs button').forEach((b) => b.classList.toggle('active', b === tab));
    document.querySelectorAll('.zone').forEach((z) => z.classList.add('hidden'));
    $('#zone-' + zone).classList.remove('hidden');
  }
});
$('#modalClose').addEventListener('click', () => $('#modal').classList.add('hidden'));
$('#modal').addEventListener('click', (e) => { if (e.target.id === 'modal') $('#modal').classList.add('hidden'); });
document.addEventListener('keydown', (e) => { if (e.key === 'Escape') $('#modal').classList.add('hidden'); });

let searchTimer = null;
$('#q').addEventListener('input', () => {
  clearTimeout(searchTimer);
  searchTimer = setTimeout(renderAll, 200);
});
$('#qClear').addEventListener('click', () => { $('#q').value = ''; renderAll(); });
['fVerified', 'fFree', 'fExpiring'].forEach((id) => $('#' + id).addEventListener('change', renderAll));

async function postJSON(url, body) {
  const r = await fetch(url, { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(body || {}) });
  return r.json();
}
function busy(btn, on) { if (btn) btn.disabled = on; }

$('#refreshDeals').addEventListener('click', async (e) => {
  busy(e.currentTarget, true);
  $('#dealRunNote').textContent = '正在刷新优惠…';
  const r = await postJSON('/api/deals/refresh-all');
  await loadAll();
  const done = Object.entries(r.results || {}).map(([k, v]) => `${DEAL_CATS[k] || k}:${v.ok ? `新增 ${v.inserted} 更新 ${v.updated}` : '失败'}`).join('；');
  $('#dealRunNote').textContent = done || '刷新完成';
  busy(e.currentTarget, false);
});
$('#refreshAllDeals').addEventListener('click', (e) => $('#refreshDeals').click());
$('#refreshForum').addEventListener('click', async (e) => {
  busy(e.currentTarget, true);
  $('#forumRunNote').textContent = '正在刷新论坛…';
  const r = await postJSON('/api/forum/refresh');
  await loadAll();
  const done = Object.entries(r.results || {}).map(([k, v]) => `${FORUM_NAMES[k] || k}:${v.status === 'ok' ? `新增 ${v.inserted} 更新 ${v.updated}` : '失败'}`).join('；');
  $('#forumRunNote').textContent = done;
  busy(e.currentTarget, false);
});
$('#refreshRadar').addEventListener('click', async (e) => {
  busy(e.currentTarget, true);
  $('#radarRunNote').textContent = '正在刷新雷达…';
  const r = await postJSON('/api/radar/refresh/all');
  await loadAll();
  const done = Object.entries(r.results || {}).map(([k, v]) => `${k}:${v.status === 'ok' ? `新增 ${v.inserted} 更新 ${v.updated}` : '失败'}`).join('；');
  $('#radarRunNote').textContent = `本轮：${done}；下架过期 ${r.sweep ? r.sweep.ended : 0} 条`;
  busy(e.currentTarget, false);
});
$('#exportBtn').addEventListener('click', async () => {
  const r = await fetch('/api/export').then((x) => x.json());
  const blob = new Blob([JSON.stringify(r, null, 2)], { type: 'application/json' });
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = `wool-export-${new Date().toISOString().slice(0, 10)}.json`;
  a.click();
  URL.revokeObjectURL(a.href);
});

loadAll();
```

## 附录 J：scripts/import.js（命令行导入）

```js
/**
 * 命令行导入：node scripts/import.js <文件.json> [文件2.json ...]
 * 文件形状见 DATA-IMPORT.md：deals.json / forum.json / radar.json 的快照格式，
 * 或 { deals, forum, radar } 组合对象。按 id 去重，重复导入不产生重复行。
 */
'use strict';

const fs = require('fs');
const path = require('path');
const { DatabaseSync } = require('node:sqlite');
const { importData } = require('../lib/import');
const cfg = require('../lib/config');

const files = process.argv.slice(2);
if (files.length === 0) {
  console.error('用法：node scripts/import.js <文件.json> [文件2.json ...]');
  console.error('示例：node scripts/import.js seed-data/deals.json seed-data/forum.json seed-data/radar.json');
  process.exit(1);
}

const dbPath = path.isAbsolute(cfg.dbPath) ? cfg.dbPath : path.join(__dirname, '..', cfg.dbPath);
fs.mkdirSync(path.dirname(dbPath), { recursive: true });
const db = new DatabaseSync(dbPath);
db.exec('PRAGMA journal_mode = WAL');
const { ensureSchema } = require('../lib/db');
ensureSchema(db);

const total = { deals: 0, posts: 0, offers: 0, runs: 0, skipped: 0 };
for (const f of files) {
  const payload = JSON.parse(fs.readFileSync(f, 'utf8'));
  const s = importData(db, payload);
  console.log(`${f}：`, JSON.stringify(s));
  for (const k of Object.keys(total)) total[k] += s[k] || 0;
}
console.log('合计：', JSON.stringify(total));
console.log(`数据库：${dbPath}`);
```

## 附录 K：package.json

```json
{"dependencies":{"express":"^4.21.2","node-cron":"^3.0.3","undici":"^6.21.3"},"description":"超级羊毛空间 · 独立复刻实现：全球优惠 / 论坛爆料 / 免费额度三区聚合，定时采集，清单报纸风格","engines":{"node":">=22.5"},"main":"server.js","name":"chao-ji-yang-mao","scripts":{"import":"node scripts/import.js","start":"node server.js"},"type":"commonjs","version":"1.0.0"}
```

## 附录 L：Dockerfile

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm install --omit=dev
COPY . .
RUN mkdir -p data
EXPOSE 3000
ENV NODE_ENV=production
CMD ["node", "server.js"]
```

## 附录 M：config.example.json（配置模板）

```json
{"dbPath":"data/wool.db","dealCategories":["ai","bank","crypto","software","ucard","vps","other"],"dealCategoryNames":{"ai":"AI 工具","bank":"银行开户","crypto":"加密返利","other":"其他羊毛","software":"软件订阅","ucard":"虚拟卡","vps":"服务器"},"dealSources":{"ai":["https://developer.aliyun.com/","https://www.autodesk.com/"],"bank":["https://www.chbank.com/"],"crypto":["https://www.coinw.com/","https://www.etoro.com/"],"other":["https://ufood.com.hk/"],"software":["https://www.nozbe.com/"],"ucard":["https://penchan.co/zh-cn/crypto/cards/crypto-card-shopping-deals-2026/"],"vps":["https://www.jetsotoday.com/"]},"fetchTimeoutMs":20000,"forumSourceNames":{"appinn":"小众软件","linuxdo":"LINUX DO","nodeseek":"NodeSeek","v2ex":"V2EX"},"forumSourceUrls":{"appinn":"https://www.appinn.com/feed/","linuxdo":"https://linux.do/latest.json","nodeseek":"https://www.nodeseek.com/","v2ex":"https://www.v2ex.com/api/topics/latest.json"},"forumSources":["linuxdo","nodeseek","v2ex","appinn"],"httpProxy":"","port":3000,"radarCategories":["llm_api","ai_app","devtool","cloud","compute"],"radarCategoryNames":{"ai_app":"AI 应用","cloud":"云服务","compute":"算力","devtool":"开发工具","llm_api":"大模型 API"},"radarSources":{"aihot":{"cron":"","name":"AIHot","url":"https://aihot.news/free-tokens"},"baipiaoji":{"cron":"5 10 * * *","name":"白嫖计","url":"https://baipiaoji.com/"},"jidan":{"cron":"53 9 * * *","name":"赛博鸡蛋","url":"https://jidan.si/deals/free-api"},"lanmao":{"cron":"41 9 * * *","name":"懒猫 AI","url":"https://lanmao.ai/"},"openrouter":{"cron":"17 10 * * *","name":"OpenRouter","url":"https://openrouter.ai/api/v1/models"}},"schedules":{"dealCategory":{"ai":"0 0,2,4,6,8,10,12,14,16,18,20,22 * * *","bank":"12 0,2,4,6,8,10,12,14,16,18,20,22 * * *","crypto":"24 0,2,4,6,8,10,12,14,16,18,20,22 * * *","other":"12 1,3,5,7,9,11,13,15,17,19,21,23 * * *","software":"36 0,2,4,6,8,10,12,14,16,18,20,22 * * *","ucard":"48 0,2,4,6,8,10,12,14,16,18,20,22 * * *","vps":"0 1,3,5,7,9,11,13,15,17,19,21,23 * * *"},"forum":"5 * * * *","radarSweep":"35 10 * * *"},"timezone":"Asia/Shanghai","userAgent":"Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36"}
```

## 附录 N：.gitignore

```
node_modules/
data/
*.db
*.db-wal
*.db-shm
.DS_Store
config.json
```

## 附录 O：.dockerignore

```
node_modules/
data/
*.db
*.db-wal
*.db-shm
.DS_Store
config.json
```

## 附录 P：README.md（复刻包说明）

````md
# 超级羊毛空间 · 独立复刻实现

全球优惠 / 论坛爆料 / 免费额度三区聚合，定时自己刷新，清单报纸风格（亮黄底、红黑大字、爆炸贴价签），手机优先。

> 这是**独立复刻实现**，不是平台 artifact 的内部文件导出。
> 包里带了 2026-12-04 导出的全量种子快照：优惠 728 条（在架 516、已过期 212）、
> 论坛帖子 113 条、免费额度 367 条，首次启动自动导入，之后靠定时任务自己更新。
> 种子是公开优惠/帖子数据，不含任何个人信息与密钥（打包前已 grep 核对）。

## 一键运行

```bash
npm install
npm start
```

打开 http://localhost:3000 即可用。默认端口 3000，改端口：

```bash
PORT=8080 npm start
```

运行环境：Node.js ≥ 22.5（用到内置 `node:sqlite`，无需编译原生模块）。
npm 依赖只有三个：`express`、`node-cron`、`undici`（后者只在配了代理时用）。

## 目录结构

```
wool/
├── server.js            # 后端：Express + SQLite，19 个接口 + 定时任务
├── lib/
│   ├── config.js        # 配置加载（环境变量 > config.json > 默认值）
│   ├── db.js            # 建表与行整形、统计口径
│   ├── import.js        # 导入逻辑（接口与命令行脚本共用）+ 3 条框架种子
│   ├── fetchers.js      # 采集器：论坛四源、雷达五源、优惠分类通用抓取
│   └── scheduler.js     # 13 个定时任务
├── scripts/
│   └── import.js        # 命令行导入：node scripts/import.js <文件.json>
├── public/
│   ├── index.html       # 单页前端骨架
│   ├── style.css        # 方向 B 清单报纸风格
│   └── app.js           # 前端逻辑：三区、搜索筛选、详情弹窗、手动刷新
├── seed-data/
│   ├── deals.json       # 种子：优惠 728 条 + 采集记录 30 条
│   ├── forum.json       # 种子：论坛帖子 113 条
│   └── radar.json       # 种子：免费额度 367 条
├── data/
│   └── wool.db          # SQLite 数据文件（首次启动自动创建，不随包分发）
├── config.example.json  # 配置模板（复制改名 config.json 再改）
├── Dockerfile           # Docker 部署
├── README.md
├── CONFIG.md            # 详细配置文档（环境变量、增删来源、改时间表、部署、FAQ）
└── DATA-IMPORT.md       # 数据导入教程（数据模型、两种导入方式、核对方法）
```

## 功能与口径

- **标题区**：站名、服务端日期、搜索框（搜优惠/帖子/额度）、三个筛选（只看已核实 / 只看免费 / 按到期排序）。
- **黑色截止滚动条**：临近截止的优惠横向轮播，双份内容无缝循环、30 秒匀速。
- **总览四卡**：在架优惠 516、7 天内截止 48、高价值 66（在架且面值 ≥ 100）、在架免费额度 357。
- **红色「马上截止」榜**：按截止日期横滑卡片，点卡片看详情。
- **全球优惠**：7 分类（AI 工具 / 银行开户 / 加密返利 / 软件订阅 / 虚拟卡 / 服务器 / 其他羊毛），
  每条含价值爆炸贴、费用类型、核实状态、截止天数；已过期进「已结束档案」。
- **论坛爆料**：LINUX DO / NodeSeek / V2EX / 小众软件四源，只留近 7 天帖子，
  头条是热度最高的帖子；某来源刷新失败时旧数据保留并在页面注明。
- **免费额度**：5 分类（大模型 API / AI 应用 / 开发工具 / 云服务 / 算力），
  含额度、费用、有效期、核实状态；已结束进档案。
- **手动刷新**：优惠整轮、论坛、雷达各有刷新按钮，刷新结果实时显示新增/更新数。
- **详情弹窗**：点任意卡片看全部字段（步骤、条件、风险提示、来源链接、官网链接）。
- **定时任务**：应用内 13 个（见 CONFIG.md「定时任务表」），优惠 7 分类每 2 小时错峰、
  论坛每小时、雷达四源每天 09:41/09:53/10:05/10:17 + 10:35 清扫。
- **统计口径**：高价值 = 在架且面值 ≥ 100；已核实/待核实只算在架；7 天内截止 = 截止日在今天起 7 天内。

## 接口一览（19 个线上动作一一对应）

| 方法 | 路径 | 对应线上动作 | 说明 |
| --- | --- | --- | --- |
| GET | `/api/deals` | dealsboard | 全部优惠、采集记录、统计数 |
| GET | `/api/forum` | forumboard | 近 7 天帖子、头条、各来源状态、失败来源 |
| GET | `/api/radar` | radarboard | 全部额度、最新一轮雷达状态、服务端日期 |
| POST | `/api/deals` | adddeal | 手动加一条优惠 |
| PATCH | `/api/deals/:id` | updatedeal | 改核实状态或生命周期状态 |
| DELETE | `/api/deals/:id` | deletedeal | 按 id 删一条优惠 |
| POST | `/api/deals/ingest` | ingestdeals | 批量存入候选（最多 50 条） |
| POST | `/api/deals/refresh/:category` | refreshdealcategory | 采集一个优惠分类全流程 |
| POST | `/api/deals/refresh-all` | refreshalldeals | 整轮优惠采集（逐分类跑） |
| POST | `/api/forum/refresh` | refreshforum | 抓取四源最新帖子（只留 7 天） |
| GET | `/api/forum/posts?source=&tag=` | listposts | 按来源/标签筛选帖子 |
| POST | `/api/radar/seed` | radarseedinitial | 写入 3 条框架种子（幂等） |
| POST | `/api/radar/refresh/start` | radarstartrefresh | 开始一轮雷达刷新，返回轮次 id |
| POST | `/api/radar/refresh/step` | radarstep | 推进一轮：单来源单分段 |
| POST | `/api/radar/refresh/source/:source` | radarrefreshsource | 驱动一个来源剩余分段 |
| POST | `/api/radar/refresh/all` | radarrefreshall | 驱动本轮全部未完成来源后收尾 |
| POST | `/api/radar/refresh/finish` | radarfinish | 收尾：下架过期额度 |
| POST | `/api/radar/aihot` | saveaihotfindings | 保存 AIHot 浏览任务读到的额度 |
| POST | `/api/bootstrap` | bootstraprefresh | 轻量首次加载：种子 + 论坛刷新 |
| POST | `/api/governance/cleanup` | governancecleanup | 一次性数据治理（去重、清洗、刷新 OpenRouter） |
| POST | `/api/import` | — | 批量导入（见 DATA-IMPORT.md） |
| GET | `/api/export` | — | 全量导出 JSON（备份用） |
| GET | `/api/health` | — | 健康检查：数量、种子、定时任务 |

## 数据文件位置

- SQLite 数据库：`data/wool.db`（首次启动自动创建；种子自动导入）。
- 种子快照：`seed-data/*.json`，删库重建时可随时用 `node scripts/import.js seed-data/*.json` 重新导入。

## 备份 / 迁移数据

- **备份**：服务停止后，直接复制 `data/wool.db` 一个文件就行；或点页面底部的「导出全量 JSON」。
- **迁移到新机器**：把项目文件夹拷过去，再把 `wool.db` 放进 `data/`，`npm install && npm start` 即可。
- **清空重来**：停掉服务，删掉 `data/wool.db`（及同名的 `-wal` / `-shm`），再启动会自动重新导入种子快照。

## 采集器验证状态（实话）

2026-12-04 在本机 curl 核实过（见 CONFIG.md「采集器验证状态」）：

- **已验证能取**：OpenRouter 模型列表 API、V2EX 最新 API、小众软件 RSS、AIHot 免费额度页、
  懒猫 AI 结构化数据文件（`data/services.js`，413 条）、赛博鸡蛋 JSON-LD 清单（22 条）、白嫖计首页。
- **待验证**：LINUX DO（本机直连失败、走代理 403）、NodeSeek（本机 403/超时）、优惠分类通用抓取（启发式提取，未做端到端入库验证）。
- 任何一个来源失败只影响该来源：记一条失败的采集记录，旧数据保留，页面会注明失败来源。
````

## 附录 Q：CONFIG.md（详细配置文档）

````md
# 超级羊毛空间 · 详细配置文档（CONFIG.md）

本文档写给拿到复刻包、要自己改配置的人。所有配置都不用改代码：
复制 `config.example.json` 改名 `config.json` 再改，或用环境变量覆盖。

```bash
cp config.example.json config.json
```

优先级：**环境变量 > config.json > config.example.json 里的默认值**。
`config.json` 不进压缩包、不进 git，里面不要放密钥——本项目本来就不需要任何密钥。

---

## 1. 全部配置项及默认值

| 配置项 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `port` | 数字 | `3000` | HTTP 端口。环境变量 `PORT` 可覆盖 |
| `dbPath` | 字符串 | `data/wool.db` | SQLite 文件路径（相对路径以项目根目录为准）。环境变量 `WOOL_DB_PATH` 可覆盖 |
| `timezone` | 字符串 | `Asia/Shanghai` | 服务端日期与定时任务时区。环境变量 `WOOL_TZ` 可覆盖 |
| `fetchTimeoutMs` | 数字 | `20000` | 采集器单次请求超时（毫秒）。环境变量 `WOOL_FETCH_TIMEOUT_MS` 可覆盖 |
| `userAgent` | 字符串 | Chrome 131 UA | 采集器请求头 UA；被某站 403 时可换一个 |
| `httpProxy` | 字符串 | `""`（直连） | 出站代理，如 `http://127.0.0.1:7890`。环境变量 `WOOL_HTTP_PROXY` 可覆盖。**代理路径未在本机验证**（本机直连已够用，没走代理实测） |
| `disableScheduler` | 布尔 | `false` | 设 `true` 停掉全部 13 个定时任务（只跑接口不自动刷新）。环境变量 `WOOL_DISABLE_SCHEDULER=1` 可覆盖 |
| `dealCategories` | 数组 | `["ai","bank","crypto","software","ucard","vps","other"]` | 优惠 7 分类（见 §2） |
| `dealCategoryNames` | 对象 | 见模板 | 分类代号 → 中文名（页面显示用） |
| `dealSources` | 对象 | 见模板 | 每个优惠分类的抓取来源 URL 列表（见 §2） |
| `forumSources` | 数组 | `["linuxdo","nodeseek","v2ex","appinn"]` | 论坛 4 源（见 §3） |
| `forumSourceNames` | 对象 | 见模板 | 来源代号 → 中文名 |
| `forumSourceUrls` | 对象 | 见模板 | 每个论坛来源的抓取地址 |
| `radarCategories` | 数组 | `["llm_api","ai_app","devtool","cloud","compute"]` | 免费额度 5 分类（见 §4） |
| `radarCategoryNames` | 对象 | 见模板 | 分类代号 → 中文名 |
| `radarSources` | 对象 | 见模板 | 5 个雷达来源：名字、URL、每天定时（见 §4） |
| `schedules` | 对象 | 见模板 | 13 个定时任务的时间表（见 §5） |

### 环境变量一览

| 环境变量 | 作用 | 示例 |
| --- | --- | --- |
| `PORT` | 端口 | `PORT=8080 npm start` |
| `WOOL_DB_PATH` | 数据库路径 | `WOOL_DB_PATH=/var/lib/wool/wool.db npm start` |
| `WOOL_TZ` | 时区 | `WOOL_TZ=UTC npm start` |
| `WOOL_FETCH_TIMEOUT_MS` | 抓取超时 | `WOOL_FETCH_TIMEOUT_MS=30000 npm start` |
| `WOOL_HTTP_PROXY` | 出站代理 | `WOOL_HTTP_PROXY=http://127.0.0.1:7890 npm start` |
| `WOOL_DISABLE_SCHEDULER` | 停定时任务 | `WOOL_DISABLE_SCHEDULER=1 npm start` |
| `NODE_ENV` | 运行环境 | Docker 里默认 `production`，只影响日志啰嗦程度 |

---

## 2. 增删一个优惠分类

优惠分类共 7 个，代号固定写在 `dealCategories` 里；页面中文名在 `dealCategoryNames` 里。

**新增一个分类（例如 `game` 游戏优惠），改 `config.json` 三处：**

```json
{
  "dealCategories": ["ai", "bank", "crypto", "software", "ucard", "vps", "other", "game"],
  "dealCategoryNames": { "...": "...", "game": "游戏优惠" },
  "dealSources": { "...": ["..."], "game": ["https://example.com/game-deals"] },
  "schedules": { "dealCategory": { "...": "...", "game": "24 1,3,5,7,9,11,13,15,17,19,21,23 * * *" } }
}
```

**删除一个分类**：反过来——从 `dealCategories` 里去掉代号，`dealCategoryNames` / `dealSources` / `schedules.dealCategory` 里对应行删掉。
已入库的旧数据不会自动删除；想清掉：

```bash
# 停掉服务后
sqlite3 data/wool.db "DELETE FROM deals WHERE category='game';"
# 或调接口逐条删：DELETE /api/deals/:id
```

**注意**：分类代号只能用小写字母和数字（会被拼进接口路径 `/api/deals/refresh/:category`）。

---

## 3. 增删一个论坛来源

论坛来源共 4 个：`linuxdo`、`nodeseek`、`v2ex`、`appinn`。

**新增一个来源分两步：**

1. `config.json` 里加三处：

```json
{
  "forumSources": ["linuxdo", "nodeseek", "v2ex", "appinn", "newsite"],
  "forumSourceNames": { "...": "...", "newsite": "新站" },
  "forumSourceUrls": { "...": "...", "newsite": "https://newsite.example/feed" }
}
```

2. `lib/fetchers.js` 里加一个采集函数，并在文件末尾的 `FORUM_FETCHERS` 表里注册：

```js
async function fetchNewsite(cfg) {
  const body = await fetchText('https://newsite.example/feed', cfg);
  // 解析出帖子数组，字段见 DATA-IMPORT.md「论坛帖子字段」
  return { source: 'newsite', found: posts.length, items: posts, status: 'ok', note: '' };
}
// 注册：
const FORUM_FETCHERS = { v2ex: fetchV2ex, appinn: fetchAppinn, linuxdo: fetchLinuxdo, nodeseek: fetchNodeseek, newsite: fetchNewsite };
```

采集函数返回的帖子字段：`source`、`title`、`url`、`author`（可空）、`excerpt`（可空）、`heat`（热度数字）、`tag`（`免费` / `低价` / `限免`，可空）、`published_at`（ISO 时间，可空）、`discovered_at`（ISO 时间）。
只留近 7 天的帖子——采集函数里自己过滤，或入库后由 `refreshForum` 按 `published_at` 判断（本实现在采集函数里过滤）。

**删除一个来源**：从 `forumSources` 里去掉代号即可；旧帖子保留在库里，页面仍显示，直到被 7 天窗口自然过滤（只显示近 7 天）。

**各来源抓取方式（现状）**：

| 来源 | 抓取方式 | 状态 |
| --- | --- | --- |
| V2EX | `https://www.v2ex.com/api/topics/latest.json`（官方 JSON API） | 已验证 200 |
| 小众软件 | `https://www.appinn.com/feed/`（RSS） | 已验证 200 |
| LINUX DO | `https://linux.do/latest.json`（Discourse API） | 待验证（本机直连失败、走代理 403） |
| NodeSeek | 首页 HTML 启发式解析 | 待验证（本机 403/超时） |

---

## 4. 增删一个雷达来源

雷达来源共 5 个：`lanmao`（懒猫 AI）、`jidan`（赛博鸡蛋）、`baipiaoji`（白嫖计）、`openrouter`（OpenRouter）、`aihot`（AIHot）。

**新增一个来源分两步：**

1. `config.json` 的 `radarSources` 里加一行：

```json
{
  "radarSources": {
    "...": { "...": "..." },
    "newsite": { "name": "新站", "url": "https://newsite.example/free", "cron": "29 10 * * *" }
  }
}
```

`cron` 是每天触发时间（见 §5 的 cron 写法）；留空 `""` 表示不自动跑，只接受手动刷新。

2. `lib/fetchers.js` 里加一个采集函数，并在 `RADAR_FETCHERS` 表里注册：

```js
async function fetchNewsite(cfg) {
  const html = await fetchText('https://newsite.example/free', cfg);
  // 解析出额度数组，字段见 DATA-IMPORT.md「免费额度字段」
  return { source: 'newsite', found: items.length, items, status: 'ok', note: '' };
}
const RADAR_FETCHERS = { openrouter: fetchOpenRouter, aihot: fetchAihot, lanmao: fetchLanmao, jidan: fetchJidan, baipiaoji: fetchBaipiaoji, newsite: fetchNewsite };
```

**AIHot 特殊**：它没有独立定时任务。线上做法是浏览任务读完 `https://aihot.news/free-tokens` 再调 `saveaihotfindings` 入库；
本包也一样：`POST /api/radar/aihot` 接受 `{ "offers": [...] }` 手动入库；同时 `lib/fetchers.js` 里的 `fetchAihot` 会直接取页面解析（已验证页面 200 可取，解析规则按 2026-12-04 的页面结构写，页面改版要同步改解析器）。

**删除一个来源**：从 `radarSources` 里去掉一行即可；旧额度保留在库里，过期后由每天 10:35 的清扫下架。

---

## 5. 改刷新时间表（13 个定时任务）

时间表在 `config.json` 的 `schedules` 里，cron 写法是 node-cron 的五段式：`分 时 日 月 星期`。

| # | 任务 | 默认时间表 | 说明 |
| --- | --- | --- | --- |
| 1 | 优惠 `ai` | `0 0,2,4,6,8,10,12,14,16,18,20,22 * * *` | 每 2 小时，整点 |
| 2 | 优惠 `bank` | `12 0,2,4,6,8,10,12,14,16,18,20,22 * * *` | 每 2 小时，:12 |
| 3 | 优惠 `crypto` | `24 0,2,4,6,8,10,12,14,16,18,20,22 * * *` | 每 2 小时，:24 |
| 4 | 优惠 `software` | `36 0,2,4,6,8,10,12,14,16,18,20,22 * * *` | 每 2 小时，:36 |
| 5 | 优惠 `ucard` | `48 0,2,4,6,8,10,12,14,16,18,20,22 * * *` | 每 2 小时，:48 |
| 6 | 优惠 `vps` | `0 1,3,5,7,9,11,13,15,17,19,21,23 * * *` | 每 2 小时，奇数小时整点 |
| 7 | 优惠 `other` | `12 1,3,5,7,9,11,13,15,17,19,21,23 * * *` | 每 2 小时，奇数小时 :12 |
| 8 | 论坛 | `5 * * * *` | 每小时 :05 |
| 9 | 雷达 `lanmao` | `41 9 * * *` | 每天 09:41 |
| 10 | 雷达 `jidan` | `53 9 * * *` | 每天 09:53 |
| 11 | 雷达 `baipiaoji` | `5 10 * * *` | 每天 10:05 |
| 12 | 雷达 `openrouter` | `17 10 * * *` | 每天 10:17 |
| 13 | 雷达清扫 | `35 10 * * *` | 每天 10:35，下架过期额度 |

**改法示例**——把论坛改成每 30 分钟、雷达改到下午跑：

```json
{
  "schedules": {
    "forum": "5,35 * * * *",
    "radarSweep": "35 16 * * *"
  }
}
```

雷达四源的时间在 `radarSources.<来源>.cron` 里改（不是 `schedules` 里）。
改完重启服务生效；时间表写错会在启动日志里报 `时间表无效`，该任务会被跳过，其他任务照常跑。

**定时任务失败怎么办**：失败只记一条 `failed` 的采集记录（`runs` 表），不影响其他任务；
页面「论坛」区会注明失败来源。想看失败记录：

```bash
curl http://localhost:3000/api/deals | python3 -m json.tool | grep -A3 '"status": "failed"'
```

---

## 6. 数据导入 / 导出 / 备份

- **导入**：见 [DATA-IMPORT.md](DATA-IMPORT.md)——命令行 `node scripts/import.js <文件.json>` 或 `POST /api/import`，按 id 去重。
- **导出**：页面底部「导出全量 JSON」，或 `curl http://localhost:3000/api/export > backup.json`。
- **备份**：停服务后复制 `data/wool.db` 一个文件。恢复：把文件放回 `data/` 再启动。
- **清空重来**：停服务，删 `data/wool.db`（及 `-wal` / `-shm`），再启动会自动重新导入 `seed-data/` 的快照。
- **只清某一类**：`sqlite3 data/wool.db "DELETE FROM deals WHERE status='expired';"`（先停服务）。

---

## 7. 部署方式

### 本机（最简单）

```bash
npm install
npm start
# 打开 http://localhost:3000
```

常驻运行：`nohup npm start > wool.log 2>&1 &`，或用 pm2：

```bash
npm install -g pm2
pm2 start server.js --name wool
pm2 save && pm2 startup
```

### VPS（以 Ubuntu 为例）

```bash
# 1. 装 Node 22+
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
# 2. 传包、解压、安装、启动
unzip chao-ji-yang-mao-kong-jian-package.zip -d wool && cd wool
npm install
PORT=3000 nohup node server.js > wool.log 2>&1 &
# 3. 如需外网访问：放行防火墙 sudo ufw allow 3000/tcp；
#    建议前面挂 Nginx 反代 + HTTPS，不要直接把 3000 暴露到公网
```

Nginx 反代示例：

```nginx
server {
    listen 80;
    server_name wool.example.com;
    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### Docker

```bash
docker build -t wool .
docker run -d --name wool -p 3000:3000 -v $(pwd)/data:/app/data wool
```

> 注意：Dockerfile 已写好，但打包机上没有 Docker，**没有实际 build/run 验证过**；
> 拿到包的人第一次跑如遇问题，先看 `docker build` 的报错（常见是网络拉不到 `node:22-alpine` 镜像，换个镜像源或先 `docker pull node:22-alpine`）。

数据存在宿主机的 `./data` 里，容器删了数据还在。
改配置：把 `config.json` 拷进容器或挂载：`-v $(pwd)/config.json:/app/config.json`。
改端口：`-p 8080:3000 -e PORT=3000`（容器内端口由 `PORT` 环境变量定，默认 3000）。

---

## 8. 采集器验证状态（实话，不粉饰）

2026-12-04 在打包机上用 curl 核实过各来源的连通性：

| 来源 | 连通性 | 解析 | 结论 |
| --- | --- | --- | --- |
| OpenRouter 模型列表 API | 200，919 KB | 官方 JSON，`:free` 过滤 | **已验证** |
| V2EX 最新 API | 200，306 KB | 官方 JSON | **已验证** |
| 小众软件 RSS | 200，114 KB | 标准 RSS | **已验证** |
| AIHot 免费额度页 | 200，345 KB | 页面结构已按当天 HTML 写解析器 | **已验证**（页面改版要同步改解析器） |
| 懒猫 AI 结构化数据文件 `data/services.js` | 200，816 KB | 413 条结构化数据（中文名、额度、截止、地区） | **已验证**（中文版优先，英文版与首页 noscript 列表作后备） |
| 赛博鸡蛋 JSON-LD 清单 | 200，109 KB | 页内 `ItemList`（22 条，名字 + 链接） | **已验证** |
| 白嫖计首页 | 200，30 KB | `/tools/` 链接提取 | **已验证** |
| LINUX DO | 直连失败、走代理 403 | Discourse JSON 结构已知 | **待验证**：缺一个能通的出口或 API Key |
| NodeSeek | 首页 403、`/feed` 与 `/latest` 超时 | 首页启发式解析 | **待验证**：缺能过的出口或登录态 |
| 优惠分类通用抓取 | 各来源站首页 200 可取 | 启发式链接提取 | **待验证**：未做端到端入库验证，入库的条目标 `待核实` |

**待验证的意思**：代码写了、接口通了，但在本机没跑通一次真实入库；
拿到包的人在自己的网络环境里点一次「刷新」就能验证——成功会在页面显示新增数，
失败会记一条失败记录并在页面注明来源，不会静默假装成功。

---

## 9. 常见问题表（FAQ）

| 问题 | 原因 / 做法 |
| --- | --- |
| `npm install` 报错 | 先确认 Node ≥ 22：`node --version`。`node:sqlite` 是 Node 22.5+ 内置的，低于此版本会报找不到模块 |
| 启动后数量不是 728 / 113 / 367 | `data/wool.db` 已存在且之前导过别的数据。停服务删库重启，会自动重新导入种子 |
| 端口被占 `EADDRINUSE` | 换端口：`PORT=8080 npm start`；或查谁占了：`lsof -i :3000` |
| 页面打开是空白 | 看终端日志有没有报错；再 `curl http://localhost:3000/api/health`，`counts` 有数就是前端问题，`counts` 为 0 就是数据库问题 |
| 刷新某来源一直失败 | 先看失败原因：`curl -s http://localhost:3000/api/deals` 里的 `runs` 有 `note` 字段；常见是对方站 403/超时，换 `userAgent` 或配 `httpProxy` 再试 |
| 定时任务没跑 | 检查是否设了 `WOOL_DISABLE_SCHEDULER=1`；启动日志会打印 `定时任务：13 个已排`，少于 13 个说明有时间表写错被跳过 |
| 想让它只在内网用 | 启动时绑内网地址没有单独配置——用防火墙或 Nginx 的 `allow 192.168.0.0/16; deny all;` 限制 |
| 数据文件越来越大 | 正常：采集记录 `runs` 只保留最近 30 条看板查询（库里全量保留）；想瘦身可定期 `DELETE FROM runs WHERE id < (SELECT MAX(id)-500 FROM runs);` |
| 换了电脑怎么迁移 | 拷整个项目文件夹 + `data/wool.db`，到新机器 `npm install && npm start` |
| 能不能多人共用一个实例 | 能：它是单机服务，多人打开同一个地址看到同一份数据；写操作（增删改）没有登录鉴权，不要直接暴露到公网 |
| 种子里那 3 条框架种子是什么 | ZCode 5 天免费、OpenRouter :free、七牛云 Conatus（已结束），建站时已核实的三条；`POST /api/radar/seed` 可随时幂等重写 |
````

## 附录 R：DATA-IMPORT.md（数据导入教程）

````md
# 数据导入教程（DATA-IMPORT.md）

两种导入方式，用的是同一份规则（`lib/import.js`）：命令行脚本和 `POST /api/import`。
按 `id` 去重：同一 `id` 重复导入会覆盖，不产生重复行；不存在的 `id` 新增。

## 方式一：命令行（推荐，适合整批恢复）

```bash
# 导入种子快照（恢复出厂数据）
node scripts/import.js seed-data/deals.json seed-data/forum.json seed-data/radar.json

# 导入自己导出的备份
node scripts/import.js backup.json
```

每行输出导入计数，例如 `seed-data/deals.json：{"deals":728,"posts":0,"offers":0,"runs":30,"skipped":0}`。

## 方式二：HTTP 接口（适合程序调用）

```bash
curl -X POST http://localhost:3000/api/import \
  -H 'Content-Type: application/json' \
  --data-binary @backup.json
```

返回 `{"ok": true, "summary": {"deals": 728, "posts": 0, "offers": 0, "runs": 30, "skipped": 0}}`。
`summary` 里 `skipped: 1` 表示传进来的对象里三类一个都没认出来（格式不对）。

## 导入格式

顶层对象，三个键各自独立，可只传其中一类。每个键接受两种形状：**数组**，或**文件形状对象**（带 `runs` 等附加字段）。

```json
{
  "deals": { "deals": [ { "id": 1, "category": "ai", "...": "..." } ], "runs": [ { "...": "..." } ] },
  "forum": { "posts": [ { "id": 1, "source": "v2ex", "...": "..." } ], "runs": [] },
  "radar": { "offers": [ { "id": 1, "category": "llm_api", "...": "..." } ], "latest_run": { "...": "..." } }
}
```

简写（数组直接放键下面）也行：

```json
{ "deals": [ { "id": 9001, "category": "ai", "title": "新优惠", "...": "..." } ] }
```

### 优惠字段（deals）

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `id` | 数字 | 是 | 唯一键；不传则自动取 `MAX(id)+1`（仅手动单条接口） |
| `category` | 字符串 | 否 | 7 分类之一：`ai` / `bank` / `crypto` / `software` / `ucard` / `vps` / `other`，默认 `other` |
| `title` | 字符串 | 是 | 标题 |
| `summary` | 字符串 | 否 | 一句话简介 |
| `value_text` | 字符串 | 否 | 价值文字，如 `10美元卡片余额`（页面显示为爆炸贴） |
| `value_usd` | 数字 | 否 | 面值数字；高价值口径 = 在架且 `value_usd >= 100` |
| `cost_type` | 字符串 | 否 | `free` / `paid_discount` / `trial` / `deposit_required` / `invite_required` / `trading_volume` |
| `status` | 字符串 | 否 | `active`（在架）/ `expired`（已过期） |
| `verification` | 字符串 | 否 | `verified`（已核实）/ `unverified`（待核实） |
| `start_date` / `end_date` | 字符串 | 否 | `YYYY-MM-DD`；`end_date` 在今天起 7 天内计入「7 天内截止」 |
| `source_name` | 字符串 | 否 | 来源站名，如 `penchan.co` |
| `source_url` | 字符串 | 否 | 来源文章链接 |
| `official_url` | 字符串 | 否 | 官网链接 |
| `conditions` / `steps` / `risk_notes` | 字符串 | 否 | 条件 / 领取步骤 / 风险提示 |
| `regions` | 字符串 | 否 | 适用地区 |
| `first_seen_at` / `last_verified_at` | 字符串 | 否 | ISO 时间 |

### 论坛帖子字段（forum.posts）

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `id` | 数字 | 是 | 唯一键 |
| `source` | 字符串 | 是 | `linuxdo` / `nodeseek` / `v2ex` / `appinn`（或自己加的来源代号） |
| `title` | 字符串 | 是 | 帖子标题 |
| `url` | 字符串 | 否 | 原帖链接（去重键：同 URL 只留一条） |
| `author` | 字符串 | 否 | 作者，可空 |
| `excerpt` | 字符串 | 否 | 摘要 |
| `heat` | 数字 | 否 | 热度（回复数/点赞数），头条取热度最高的帖子 |
| `tag` | 字符串 | 否 | `免费` / `低价` / `限免`，可空 |
| `published_at` / `discovered_at` | 字符串 | 否 | ISO 时间；页面只显示近 7 天的帖子 |

### 免费额度字段（radar.offers）

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `id` | 数字 | 是 | 唯一键 |
| `category` | 字符串 | 否 | 5 分类之一：`llm_api` / `ai_app` / `devtool` / `cloud` / `compute` |
| `title` | 字符串 | 是 | 额度标题 |
| `vendor` | 字符串 | 否 | 厂商名，默认等于标题 |
| `summary` / `quota` | 字符串 | 否 | 简介 / 额度（如 `每天 800 万 Token`） |
| `cost` / `cost_type` | 字符串 | 否 | 费用文字 / `free` / `credit` / `trial` |
| `status` | 字符串 | 否 | `active`（在架）/ `ended`（已结束） |
| `verified` | 布尔 | 否 | 是否已核实 |
| `expires_at` / `expiry_text` | 字符串 | 否 | `YYYY-MM-DD` / 有效期文字（如 `至 2026-11-30`） |
| `conditions` / `region` / `risk` | 字符串 | 否 | 条件 / 地区 / 风险提示 |
| `source_name` / `source_url` / `official_url` | 字符串 | 否 | 来源站名 / 来源链接 / 官网链接 |
| `first_seen` / `last_verified` | 字符串 | 否 | `YYYY-MM-DD` |

### 采集记录字段（runs，可选）

`deals` / `forum` 对象里的 `runs` 数组：`id`、`kind`（`deal` / `forum`）、`scope`（分类或来源代号）、
`status`（`ok` / `failed` / `running`）、`found`、`inserted`、`updated`、`expired`、`note`、
`started_at`、`finished_at`（ISO 时间）。导入时原样入库，仅供看板展示。

## 导出（备份）

```bash
# 全量导出：优惠 + 帖子 + 额度 + 采集记录
curl http://localhost:3000/api/export > backup-$(date +%F).json

# 只看数量
curl http://localhost:3000/api/health
```

导出的 JSON 可以直接拿去 `node scripts/import.js` 重新导入（格式与导入格式一致）。

## 核对方法（导完必做）

```bash
curl -s http://localhost:3000/api/health | python3 -m json.tool
# 期望：deals 728、posts 113、offers 367（种子快照的数量）
```

如果数量对不上：先看导入命令的输出计数，再看是不是之前库里已有数据（导入是按 id 覆盖，不会翻倍；但你之前手动删过或改过 id 的行会计入差值）。
````

*文件完。复刻时按提示词全文搭建；广告已去掉，风格已按方向 B 定死（花叔 skill 链接见第 2 节），技术栈见第 15 节，配置见第 16 节，源码见附录；种子数据不附，从 3 条框架种子起步。*
