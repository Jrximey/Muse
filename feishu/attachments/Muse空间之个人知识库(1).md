# 个人知识库 · 复刻提示词（完整版）

用途：把下面代码块里的内容发给自己的 Muse，它会按此搭建一个一样的个人知识库（静态 Space）。

说明：
- 不含用户数据：原空间的个人文章、标题、搜索关键词、密码、令牌一律清除；数据替换成 5 篇虚构示例长文用于展示（每文件夹一篇），标题、副标题、关键词、兑换码、下载卡均为明显虚构的示例内容。
- 体例：规格文档写法，表格 + 条款；附录是参考实现的完整源码（index.html 单文件 + space.json），照抄改编，不要凭印象重写样式与动效参数。
- 另附第 13 节技术栈、第 14 节配置，附录是参考实现源码原文。
- 目标运行环境：Muse Space（静态 artifact）。附录源码就是静态单文件实现，可原样作为 Space 的 index.html；文章正文内嵌在源码的 Markdown 块里，换内容按第 11 节五处同步。

```text
1. 任务
搭建一个静态 Space，命名为「个人知识库」，放到侧边栏。定位：把收藏的文章、提示词、教程、清单原文存好，分文件夹放，搜关键词就能翻出来，手机上也能看。只读阅读器：没有编辑、新增、收藏的页面按钮，新增文章靠改源码（第 11 节）。初始数据为 5 篇虚构示例长文（每文件夹一篇）用于展示，换成自己的文章时五处同步。

2. 参考来源（复刻时按此取样式与动效依据）
- Claude 风格阅读排版（https://claude.ai）：暖米色侧边栏、墨色文字、衬线正文、选中项细竖条标记的直接来源。在此基础上做成特刊刊头：暖米白纸面、鼠尾草绿与墨绿、暖金点缀。
- Google Fonts（https://fonts.google.com）：Archivo、Inter、Noto Serif SC、Great Vibes，外链加载，离线回退系统字体，版式不崩。
- Markdown 渲染为自研渲染器，无外部库：附录 A 里的 parseMarkdown 与 parseInline，支持语法见第 9 节。
- 参考实现（单文件静态 HTML + 内嵌 Markdown + assets 配图）：本提示词附录源码的出处；个人数据已全部清除，数据为 5 篇虚构示例长文。

3. 总体结构
- 固定外壳：html 与 body height 100dvh、overflow hidden，整页不滚动，各栏独立滚动。两个邮戳水印 fixed、opacity .055、rotate -14deg 与 11deg，纯装饰不挡点击。
- 左侧边栏 308px：刊头区与搜索框固定不滚动，目录区独立滚动。刊头含 54px 锯齿圆章、标题「个人知识库」19px、副题、英文章头行、花体装饰字。
- 右主栏：61px 顶栏（侧边栏开关、当前文章标题、右侧英文小字标记，640px 以下隐藏）+ 阅读区独立滚动，正文最大宽 860px 居中，底部上一篇/下一篇。
- 底部 toast：复制成功时底部居中胶囊提示。
- 默认打开索引总览首页。无 URL 路由、无哈希深链、无历史记录。

4. 数据模型（文章内嵌单文件，无数据库）
4.1 文章正文
| 存放 | 格式 | 说明 |
| script type=text/markdown，id=md-home / md-doc01 起顺延 | Markdown 原文 | 首行是 kicker，渲染时剔除，由 KICKERS 表单独渲染；正文一字不改 |
| assets 文件夹 | 图片文件 | 正文相对路径引用，如 assets/example.png |
4.2 三张表（与正文一一对应，新增文章三处同步）
| 表 | 内容 | 说明 |
| ORDER | home, doc01, doc02 依次数字序 | 决定上一篇/下一篇顺序 |
| TITLES | 每篇标题 | 与侧边栏标题一致，顶栏与 pager 用 |
| KICKERS | 每篇 kicker | 正文上方小字，如 01 · 配置与使用 |
4.3 侧边栏条目
| 字段 | 说明 |
| data-target | 文章 id，如 doc01 |
| data-search | 人工维护的搜索关键词：项目名、英文名、别名、工具名 |
| 编号胶囊 / 标题 / 副标题 | 编号等宽 11px 描边圆角，标题 13.5px，副标题 11.5px 灰字 |
4.4 文件夹（5 个，可折叠，示例长文每文件夹一篇）
| 文件夹 | 示例长文 |
| 配置与使用 | 索引总览（home）+ 示例长文01 · 提示词与配置手册 |
| 云电脑与 GPU | 示例长文02 · 云端算力使用指南（文末下载卡演示） |
| 视频与分镜 | 示例长文03 · 视频分镜脚本合集（第六节搜索直达演示） |
| 开源项目与工具 | 示例长文04 · 开源项目归档清单（原样渲染例外演示） |
| 超级羊毛 | 示例长文05 · 优惠与兑换码合集 |
两套顺序刻意不同，不得合并：侧边栏按文件夹主题分组浏览，上一篇/下一篇按 ORDER 数字序阅读。

5. 功能与交互（静态空间无服务端动作，全部前端实现，行为以附录源码为准）
| 功能 | 触发 | 行为 |
| 切文章 | 点侧边栏条目 | 渲染正文、顶栏标题更新、入场动画重播、选中高亮、阅读区滚回顶部、自动展开该篇目录 |
| 文件夹折叠 | 点文件夹头 | 折叠或展开，箭头 rotate -90deg，展开动画 |
| 文章目录 | 每篇自动生成 | 扫描 H1/H2/H3，剔除首个 H1，分级目录链接；同时只展开一篇；点目录平滑滚动，跨篇先切换再滚 |
| scroll-spy | 阅读滚动 | 以阅读区顶加 90px 为界高亮当前章节，左侧 2px 竖条，需要时把目录项滚入可视区 |
| 搜索 | 搜索框输入 | 目录级子串过滤，见第 10 节 |
| 上一篇/下一篇 | 底部 pager | 按 ORDER 数字序，含对方标题，首尾禁用显示「没有了」 |
| 侧边栏收起 | 顶栏开关 | 桌面滑出；移动端抽屉加遮罩，见第 9 节 |
| 复制 | 代码块/链接块/下载卡复制按钮 | 复制全文、URL 或提取密码，toast 提示 |

6. 业务规则（铁律，不得放宽）
- 原文一字不改：文章正文存什么样就显示什么样，不摘要、不改写、不润色。导入 Markdown 先下载原文件，再原样直接导入，不经过模型改写；导入后按字节数与行数核对源与目标一致。
- 重要名词不用中文方括号包裹：写入文件时方括号里的内容会被吞。写纯文本，写完 grep 核对。原文自带的方括号标记属于原文，原样保留并逐字比对。
- 改动只动点名范围：改一篇文章或一个分组，只动那处，其余正文、文件夹、首页计数一律不动；改完逐字核对。
- 搜索边界：只搜目录与 data-search，不搜正文全文。新增文章同步维护 data-search；正文深处小节用搜索直达按钮补通道。
- 密码与令牌不进正文、不进公开链接：下载卡提取密码只写在 renderExtra 一处；分享前全文搜一遍，有则先删再分享。
- 空间改完确认新版生效：交付时确认新版本号或新内容已加载，不把旧缓存交过去。
- 页面不写作者名，不放广告、推广链接、联系方式。

7. UI 设计（全部参数照抄附录 A 的 style）
7.1 浅色特刊主题变量
--bg #f6f1e2；--surface #efe7d2；--surface2 #e7dcc0；--ink #2c3026；--ink2 #45483c；--ink3 #7c7e6e；--line #ddd0ad；--line2 #c3b083；--accent #5c7052；--accent-hover #42543a；--accent-soft #dde3cf；--gold #a98d54；--gold-ink #7d6535；--red #b3272d；--code-bg #252a20；--code-ink #f0ead6；--chip #e9e0c8；--card-hover #fdfaf1；--sb-bg #f0e9d6；--sb-hover #e7dec4；--sb-active #d9e0c4；--sb-accent #42543a；--seal #20211c；--shadow 0 2px 10px rgba(44,48,38,.08)；--radius 16px；--sidebar-w 308px；--topbar-h 61px。
背景纸纹：双 radial-gradient 暖金与鼠尾草光晕，加横竖 repeating-linear-gradient 细纹。
7.2 深色模式（prefers-color-scheme: dark 自动，无手动开关）
--bg #21241d；--surface #292c23；--ink #ede8d4；--accent #a9bd97；--gold #c6a96a；--red #e0655f；--code-bg #161813；--sb-bg #262922；--sb-active #333a2b；--seal #ede8d4，其余整套替换；纸纹改浅色低透明。meta color-scheme 写 light dark。
7.3 字体与排版
Google Fonts 外链 Archivo 500/600/700、Inter 400-700、Noto Serif SC 400/600/700、Great Vibes。--font-sans 为 Archivo, Inter, PingFang SC, Hiragino Sans GB, Microsoft YaHei, system-ui；--font-serif 为 Noto Serif SC, Copernicus, Tiempos Headline, Georgia, Songti SC, STSong，body 默认衬线；--font-script 为 Great Vibes；--font-mono 为 ui-monospace, SF Mono, Menlo, Consolas。
正文段落与列表 15.5px、行高 1.95 与 1.9、颜色 --ink2；H1 clamp(28px, 4.8vw, 38px)、行高 1.28、字重 600，下方 58x2px 金线；H2 22px、行高 1.4、字重 400、margin 38px 0 13px；H3 16.5px、字重 600；kicker 11.5px 无衬线、字重 600、letter-spacing .22em、大写、金色；引用块 --accent-soft 底加 16px 圆角；表格 14.5px，表头 --surface2 底；图片 max-width 100%、12px 圆角描边；代码与链接块等宽 13.5px、行高 1.75、padding 13px 92px 13px 16px，横滑细滚动条；复制按钮胶囊 12.5px。
7.4 组件尺寸
顶栏 padding 10px 14px，开关按钮 min-height 40px 胶囊描边，当前标题 16px 衬线，右侧标记 10.5px 无衬线 letter-spacing .24em 大写；搜索框胶囊 999px 圆角、padding 10px 14px 10px 38px、min-height 42px，focus 绿边加 3px 光晕；文件夹头 11.5px 无衬线字重 600、letter-spacing .14em、min-height 38px；文章条目 padding 10px 12px、min-height 44px、10px 圆角，hover 与选中背景过渡 .32s；阅读区 max-width 860px、padding 34px 26px 72px，移动端 24px 18px 60px；pager 按钮 flex 1、padding 13px 15px、min-height 52px、14px 圆角，下一篇右对齐，禁用 opacity .35；下载卡 surface 底、16px 圆角、padding 20px，下载按钮 accent 底胶囊 min-height 46px。触控目标普遍 min-height 44px。viewport-fit=cover。

8. 动效（全部参数照抄附录 A；只保留这些轻动画，不加别的）
- 顶栏与布局 fadeIn .5s；切页正文 riseIn .45s cubic-bezier(.22,.61,.36,1)，上移 6px 淡入。
- 文件夹与目录展开 groupIn .42s 与 .35s；侧边栏桌面 margin .35s，移动抽屉 transform .32s cubic-bezier(.32,.72,.24,1)；遮罩 opacity .28s。
- hover 与 active 背景过渡 .18s 到 .32s；prefers-reduced-motion 时全部禁用。

9. 各区详细行为
9.1 Markdown 渲染（自研，无外部依赖）
parseMarkdown 与 parseInline 支持：H1 到 H6、段落、粗体、斜体、行内代码、图片、链接、裸 URL 自动成链、围栏代码块、引用块（递归）、表格、无序与有序嵌套列表、分隔线。
渲染后处理 decorate：代码块包深色圆角块加复制按钮；宽表格包横向滚动容器；标题加锚点 id，格式 h-{文章id}-{序号}，以六、开头的 H2 固定锚点 sec6；外链 target=_blank、rel=noopener，包成深色链接块，单行不换行、块内横滑、复制按钮复制 URL；行内代码中的完整 URL 或域名加路径同样换深色链接块，普通命令与文件名保持浅色小片随文断行；页内锚点平滑滚动。
9.2 例外机制（按篇开关，示例长文各演示一处）
- 原样渲染例外（示例长文04）：整篇普通链接行内样式、行内代码浅色小片，不包深色块。源码里 render 给正文挂 .orig-doc 类、decorate 对该篇跳过两处包裹。换到自己的文章时改 id，不需要就删例外分支。
- 下载卡（示例长文02 文末）：renderExtra 只对该篇渲染下载卡，含文件名、说明、大小、打开下载页按钮、提取密码与复制密码按钮。换自己的文件信息，不需要就改成只清空附加区。
- 搜索直达（示例长文03 第六节）：搜示例关键词时目录下方出现直达按钮，点按跳到 sec6。换自己的关键词与目标小节，不需要就删按钮与逻辑。
9.3 侧边栏与抽屉
桌面顶栏开关切换侧边栏滑出（margin-left -308px）；移动端 820px 以下侧边栏为 fixed 抽屉，width min(320px, 86vw)、z-index 60，加遮罩，两步类实现双向滑动，关闭 330ms 后移出渲染。点侧边栏与交互元素之外的空白区关闭侧边栏，点文章、链接、按钮不关；Esc 关抽屉；点遮罩关抽屉。640px 以下隐藏顶栏右侧标记。

10. 搜索与目录计算
- 搜索匹配：条目文本（标题加副标题加编号）加 data-search 关键词串，全部转小写后子串匹配。单关键词，无分词、无模糊、无拼音、不搜正文。
- 命中显示、未命中隐藏（含其目录 wrap）；含命中项的文件夹自动展开，无命中文件夹整体隐藏；索引总览单独按「索引总览 首页」匹配；全无命中显示「目录里没有匹配的条目」；清空恢复全部。
- 目录生成：同一渲染器扫描每篇 H1/H2/H3，剔除首个 H1，生成分级链接（l1 13.5px 粗、l2 13px 半粗、l3 12.5px 缩进 25px，左侧竖线）；同时只展开一篇。
- scroll-spy：阅读区顶加 90px 为界判定当前章节，高亮左侧 2px 竖条，需要时把目录项滚入可视区。

11. 新增一篇文章的流程（五处同步，缺一不可）
1) 正文：新增 script type=text/markdown 块，id 按编号顺延，首行写 kicker，正文原文一字不改；Markdown 文件先下载原文件再原样导入，导入后按字节数与行数核对。
2) 侧边栏：对应文件夹下加条目（编号胶囊、标题、副标题），写 data-search 关键词。
3) 三张表：ORDER 末尾加新 id，TITLES 与 KICKERS 各加一条。
4) 首页：条目清单加一行，计数加一。
5) 配图：图片放 assets，正文相对路径引用，核对引用与文件一一对应。
删示例文章同理五处一起删。改完逐字核对正文与源文件一致，grep 核对重要名词都在，确认新版生效再交付。

12. 验收清单（建完后逐项核对，全部打勾才算完成；有任何一项对不上就如实汇报）
- 外观：暖米白纸面、鼠尾草绿与墨绿、暖金点缀；侧边栏 308px、顶栏 61px、正文最大宽 860px；深色自动切换；无作者名、无广告。
- 结构：刊头与搜索固定、目录独立滚动；5 文件夹可折叠；默认打开索引总览；整页不滚动、各栏独立滚动。
- 示例长文：5 篇都在，目录、表格、代码块、引用、列表、链接渲染正常；示例长文02 文末下载卡可复制密码；示例长文04 链接行内样式；搜示例关键词出现直达按钮并跳到示例长文03 第六节；示例长文05 兑换码可一键复制。
- 搜索：标题、副标题、data-search 关键词命中；无命中提示；清空恢复；含命中项文件夹自动展开。
- 导航：切篇、自动目录、scroll-spy、上一篇/下一篇数字序、首尾禁用；桌面收起、移动抽屉加遮罩、空白点击关闭、Esc 关闭。
- 数据：附录 A 复制后逐字节一致；ORDER、TITLES、KICKERS、侧边栏、首页清单五处一致；不含任何个人文章、密码、令牌。

13. 技术栈
- 形态：单文件静态 Space。index.html（结构、样式、渲染器、全部文章正文内嵌）加 assets 配图加 space.json（name 个人知识库、runtime static、entry index.html、platformVersion 15、managedCronJobs 空数组）。无服务端动作、无数据库、无定时任务。
- 唯一外部依赖：Google Fonts。离线回退系统字体，版式不崩；要完全离线把字体下载到 assets 并改 link 为本地路径。
- 目标运行环境：Muse Space（静态 artifact），附录 A 原样作为 index.html，附录 B 作为 space.json，slug 按自己的空间名改。

14. 配置
- 改空间名：space.json 的 name 与 slug、index.html 的 title 与刊头标题，三处一致。
- 改文件夹名：改侧边栏文件夹头文字即可，文章归属靠条目在哪个文件夹里，不靠名字匹配。
- 加删文章：按第 11 节五处同步；编号不复用或整体重排，二选一并保持五处一致。
- 下载卡：renderExtra 里改文件名、大小、链接、提取密码，或改成只清空附加区。
- 搜索直达：改关键词与目标小节，或删按钮与逻辑。
- 原样渲染例外：改到需要原样渲染的那一篇，或删例外分支全部走深色链接块。
- 分享：静态空间可生成公开链接；分享前全文搜密码、令牌、个人敏感信息，有则先删再分享。
- 备份与迁移：复制 index.html、space.json、assets 整个文件夹即可完整复现。
```

附录：参考实现源码（照抄改编；行为与口径以源码为准，样式与动效参数以 index.html 里的 style 为准）

## 附录 A：index.html（单文件：结构 + 样式 + 渲染器 + 5 篇示例长文）

```html
<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
<meta name="color-scheme" content="light dark" />
<link rel="icon" href="data:," />
<title>个人知识库</title>
<!-- build: link-unify-2 — 正文外链、裸 URL、行内代码里的网址一律渲染为与代码块相同的深色圆角块(单行不换行、块内横向滑动、右端复制按钮) -->
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Archivo:wght@500;600;700&family=Great+Vibes&family=Inter:wght@400;500;600;700&family=Noto+Serif+SC:wght@400;600;700&display=swap" rel="stylesheet" />
<style>
:root{
  /* 特刊主题:暖米白做旧纸面 + 鼠尾草绿/墨绿 + 暖金,正红只作小点缀 */
  --bg:#f6f1e2; --surface:#efe7d2; --surface2:#e7dcc0; --ink:#2c3026; --ink2:#45483c; --ink3:#7c7e6e;
  --line:#ddd0ad; --line2:#c3b083;
  --accent:#5c7052; --accent-hover:#42543a; --accent-ink:#fdfaf0; --accent-soft:#dde3cf;
  --gold:#a98d54; --gold-ink:#7d6535; --gold-soft:#efe6cd;
  --red:#b3272d;
  --amber:#5c7052; --amber-soft:#efe7d2;
  --code-bg:#252a20; --code-ink:#f0ead6; --code-btn:#3a4130;
  --chip:#e9e0c8;
  --card-hover:#fdfaf1;
  --sb-bg:#f0e9d6; --sb-ink:#2c3026; --sb-ink2:#7c7e6e; --sb-line:#ddd0ad;
  --sb-hover:#e7dec4; --sb-active:#d9e0c4; --sb-accent:#42543a; --sb-ph:#9a9887;
  --seal:#20211c; --seal-ink:#f3ecd9;
  --shadow:0 2px 10px rgba(44,48,38,.08);
  --radius:16px;
  --sidebar-w:308px;
  --topbar-h:61px;
  --font-sans:"Archivo","Inter","PingFang SC","Hiragino Sans GB","Microsoft YaHei",system-ui,-apple-system,"Segoe UI",sans-serif;
  --font-serif:"Noto Serif SC","Copernicus","Tiempos Headline",Georgia,"Songti SC","STSong",serif;
  --font-script:"Great Vibes","Noto Serif SC",cursive;
  --font-mono:ui-monospace,"SF Mono",Menlo,Consolas,"Liberation Mono",monospace;
}
@media (prefers-color-scheme: dark){
  :root{
    --bg:#21241d; --surface:#292c23; --surface2:#323529; --ink:#ede8d4; --ink2:#cfcbb7; --ink3:#9d9c8b;
    --line:#3f4234; --line2:#5a5c48;
    --accent:#a9bd97; --accent-hover:#c2d4ae; --accent-ink:#21241d; --accent-soft:#333a2b;
    --gold:#c6a96a; --gold-ink:#d3b878; --gold-soft:#33301f;
    --red:#e0655f;
    --amber:#a9bd97; --amber-soft:#292c23;
    --code-bg:#161813; --code-ink:#ece7d3; --code-btn:#2c2f24;
    --chip:#323529;
    --card-hover:#2d3026;
    --sb-bg:#262922; --sb-ink:#ede8d4; --sb-ink2:#9d9c8b; --sb-line:#3f4234;
    --sb-hover:#2f332a; --sb-active:#333a2b; --sb-accent:#c2d4ae; --sb-ph:#8a897b;
    --seal:#ede8d4; --seal-ink:#26281f;
    --shadow:0 2px 12px rgba(0,0,0,.4);
  }
}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{height:100%}
html{overflow:hidden;overscroll-behavior:none}
body{
  margin:0;color:var(--ink);font-family:var(--font-serif);-webkit-font-smoothing:antialiased;
  height:100dvh;overflow:hidden;overscroll-behavior:none;
  display:flex;flex-direction:column;
  background-color:var(--bg);
  background-image:
    radial-gradient(ellipse at 16% 10%, rgba(169,141,84,.10), transparent 55%),
    radial-gradient(ellipse at 86% 92%, rgba(92,112,82,.10), transparent 52%),
    repeating-linear-gradient(0deg, rgba(44,48,38,.016) 0 1px, transparent 1px 3px),
    repeating-linear-gradient(90deg, rgba(44,48,38,.013) 0 1px, transparent 1px 4px);
}
@media (prefers-color-scheme: dark){
  body{
    background-image:
      radial-gradient(ellipse at 16% 10%, rgba(198,169,106,.06), transparent 55%),
      radial-gradient(ellipse at 86% 92%, rgba(169,189,151,.05), transparent 52%),
      repeating-linear-gradient(0deg, rgba(237,232,212,.012) 0 1px, transparent 1px 3px),
      repeating-linear-gradient(90deg, rgba(237,232,212,.010) 0 1px, transparent 1px 4px);
  }
}
::selection{background:rgba(169,141,84,.30)}
button,[role="button"],select,summary,input:not([type="checkbox"],[type="radio"]){min-height:2.25rem}
a{color:var(--accent);text-underline-offset:3px;word-break:break-all;transition:color .18s ease}
a:hover{color:var(--accent-hover)}
button{font-family:inherit;cursor:pointer;touch-action:manipulation}
button:focus:not(:focus-visible),a:focus:not(:focus-visible){outline:none}
:focus-visible{outline:2px solid var(--gold);outline-offset:2px}

/* ---------- top bar (fixed, never scrolls away) ---------- */
.topbar{
  flex:0 0 var(--topbar-h);display:flex;align-items:center;gap:10px;
  padding:10px 14px;background:transparent;border-bottom:1px solid var(--line);
}
.icon-btn{
  display:inline-flex;align-items:center;justify-content:center;gap:6px;
  min-width:40px;min-height:40px;padding:6px 12px;border:1px solid var(--line);border-radius:999px;
  background:var(--surface);color:var(--ink);font-size:15px;line-height:1;
  transition:background-color .18s ease,border-color .18s ease;
}
.icon-btn:hover{border-color:var(--line2);background:var(--surface2)}
.topbar .crumb{font-family:var(--font-serif);font-weight:400;font-size:16px;letter-spacing:-.01em;color:var(--ink2);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.topbar .spacer{flex:1}
.topbar-mark{
  font-family:var(--font-sans);font-size:10.5px;font-weight:600;letter-spacing:.24em;
  color:var(--ink3);white-space:nowrap;text-transform:uppercase;
}
@media (max-width:640px){.topbar-mark{display:none}}

/* ---------- 特刊装饰:锯齿圆章 / 刊头 / 花体署名 / 条形码 / 邮戳水印 ---------- */
.sb-brand-row{display:flex;align-items:center;gap:12px}
.seal{position:relative;width:54px;height:54px;flex:0 0 auto}
.seal i{position:absolute;inset:4px;background:var(--seal);border-radius:7px}
.seal i:nth-child(2){transform:rotate(30deg)}
.seal i:nth-child(3){transform:rotate(60deg)}
.seal .seal-txt{
  position:absolute;inset:0;z-index:1;display:flex;flex-direction:column;align-items:center;justify-content:center;
  color:var(--seal-ink);font-family:var(--font-sans);line-height:1.15;text-align:center;
}
.seal .seal-txt b{font-size:15px;font-weight:700;letter-spacing:.04em}
.seal .seal-txt small{font-size:7.5px;font-weight:600;letter-spacing:.08em}
.masthead{
  margin-top:13px;padding-top:9px;border-top:1px solid var(--sb-line);
  font-family:var(--font-sans);font-size:9.5px;font-weight:600;letter-spacing:.26em;
  color:var(--sb-ink2);text-transform:uppercase;white-space:nowrap;overflow:hidden;
}
.signature{
  font-family:var(--font-script);font-size:27px;line-height:1;color:var(--red);
  margin-top:2px;transform:rotate(-3deg);transform-origin:left center;
}
.sb-footer{margin-top:22px;padding:14px 10px 0;border-top:1px solid var(--sb-line)}
.barcode{display:block;width:118px;height:30px;color:var(--sb-ink);opacity:.75}
.sb-footer-line{
  margin-top:5px;font-family:var(--font-sans);font-size:8.5px;font-weight:600;
  letter-spacing:.22em;color:var(--sb-ink2);text-transform:uppercase;
}
.stamp{
  position:fixed;z-index:3;pointer-events:none;color:var(--ink);
  opacity:.055;transform:rotate(-14deg);
}
.stamp svg{display:block;width:100%;height:100%}
.stamp-a{width:172px;height:172px;top:96px;right:4.5vw}
.stamp-b{width:138px;height:138px;bottom:52px;left:calc(var(--sidebar-w) + 3vw);transform:rotate(11deg)}
body.sb-hidden .stamp-b{left:3vw}
@media (max-width:820px){.stamp-b{left:4vw}.stamp-a{right:5vw;top:84px}}

/* ---------- layout: fixed shell, each pane scrolls itself ---------- */
.layout{flex:1;min-height:0;display:flex;align-items:stretch}
.main-col{flex:1;min-width:0;min-height:0;display:flex;flex-direction:column}
.sidebar{
  width:var(--sidebar-w);flex:0 0 var(--sidebar-w);height:100%;min-height:0;
  display:flex;flex-direction:column;overflow:hidden;
  background-color:var(--sb-bg);color:var(--sb-ink);
  background-image:repeating-linear-gradient(0deg, rgba(44,48,38,.014) 0 1px, transparent 1px 3px),repeating-linear-gradient(90deg, rgba(44,48,38,.011) 0 1px, transparent 1px 4px);
  border-right:1px solid var(--sb-line);
  padding:18px 14px 0;transition:margin-left .35s ease, transform .38s ease;
}
/* 刊头 / 标题 / 搜索 / 索引总览固定不动,只有下面的目录列表在这个小窗口里滚动 */
.nav-scroll{
  flex:1;min-height:0;overflow-y:auto;overscroll-behavior:contain;
  padding:2px 0 26px;
  scrollbar-width:thin;scrollbar-color:var(--sb-line) transparent;
}
.nav-scroll::-webkit-scrollbar{width:6px}
.nav-scroll::-webkit-scrollbar-thumb{background:var(--sb-line);border-radius:3px}
body.sb-hidden .sidebar{margin-left:calc(var(--sidebar-w) * -1)}
.reader{flex:1;min-width:0;min-height:0;overflow-y:auto;overflow-x:hidden;overscroll-behavior:contain}
.scrim{position:fixed;inset:0;background:rgba(20,20,19,.42);opacity:0;pointer-events:none;transition:opacity .28s ease;z-index:55}
body.sb-in .scrim{opacity:1;pointer-events:auto}

/* sidebar internals (light warm beige) */
.sb-brand{padding:2px 10px 14px;border-bottom:1px solid var(--sb-line);margin-bottom:14px}
.sb-brand .sb-title{font-family:var(--font-serif);font-size:19px;font-weight:600;letter-spacing:-.01em;color:var(--sb-ink)}
.sb-brand .sb-sub{font-size:12px;color:var(--sb-ink2);margin-top:3px}
.searchbox{position:relative;margin-bottom:10px}
.searchbox input{
  width:100%;padding:10px 14px 10px 38px;border:1px solid var(--sb-line);border-radius:999px;
  background:var(--card-hover);color:var(--sb-ink);font-size:14px;font-family:inherit;min-height:42px;
  transition:border-color .18s ease,box-shadow .18s ease;
}
.searchbox input::placeholder{color:var(--sb-ph)}
.searchbox input:focus{outline:none;border-color:var(--accent);box-shadow:0 0 0 3px rgba(92,112,82,.22)}
.searchbox svg{position:absolute;left:12px;top:50%;transform:translateY(-50%);color:var(--sb-ink2);pointer-events:none}
.nav-home{
  position:relative;display:flex;align-items:center;gap:9px;width:100%;text-align:left;padding:10px 12px;min-height:44px;
  border:none;border-radius:10px;background:none;color:var(--sb-ink);font-size:14px;font-weight:500;
  transition:background-color .32s ease,color .32s ease;
}
.nav-home svg{color:var(--sb-ink2);flex:0 0 auto;transition:color .32s ease}
.nav-home:hover{background:var(--sb-hover)}
.nav-home:active{background:var(--sb-active)}
.nav-home.active{background:var(--sb-active)}
.nav-home.active svg{color:var(--sb-accent)}
.group{margin-top:16px}
.group-head{
  display:flex;align-items:center;gap:6px;width:100%;text-align:left;padding:8px 10px;min-height:38px;
  background:none;border:none;color:var(--sb-ink2);font-family:var(--font-sans);font-size:11.5px;font-weight:600;letter-spacing:.14em;
  transition:color .32s ease;
}
.group-head:hover{color:var(--sb-ink)}
.group-head .chev{transition:transform .38s ease;font-size:11px}
.group.closed .group-head .chev{transform:rotate(-90deg)}
.group.closed .group-items{display:none}
.group-items{display:flex;flex-direction:column;gap:2px}
.group:not(.closed) .group-items{animation:groupIn .42s ease both}
@keyframes groupIn{from{opacity:0;transform:translateY(-3px)}to{opacity:1;transform:translateY(0)}}
.nav-item{
  position:relative;display:flex;gap:10px;align-items:flex-start;width:100%;text-align:left;padding:10px 12px;min-height:44px;
  border:none;border-radius:10px;background:none;color:var(--sb-ink);font-size:13.5px;line-height:1.6;
  transition:background-color .32s ease,color .32s ease;
}
.nav-item:hover{background:var(--sb-hover)}
.nav-item:active{background:var(--sb-active)}
.nav-item.active{background:var(--sb-active)}
.nav-item .num{
  flex:0 0 auto;font-family:var(--font-mono);font-size:11px;color:var(--sb-ink2);background:none;
  border:1px solid var(--sb-line);border-radius:999px;padding:1px 7px;margin-top:2px;
  transition:color .32s ease,border-color .32s ease;
}
.nav-item.active .num{color:var(--sb-accent);border-color:color-mix(in srgb,var(--sb-accent) 55%,transparent)}
.nav-item .t{flex:1;min-width:0}
.nav-item .t small{display:block;color:var(--sb-ink2);font-size:11.5px;line-height:1.5;margin-top:1px}
.nav-item.hidden,.group.hidden,.nav-home.hidden{display:none}
.no-result{display:none;padding:14px 10px;color:var(--sb-ink2);font-size:13.5px;line-height:1.6}
.no-result.show{display:block}
.search-hint{display:none;width:100%;text-align:left;padding:12px 10px;margin-top:4px;background:none;border:none;border-top:1px dashed var(--sb-line);color:var(--sb-ink2);font:inherit;font-size:13px;line-height:1.65;cursor:pointer}
.search-hint.show{display:block}
.search-hint:hover{color:var(--sb-ink)}

/* ---------- 分级目录:每篇文章下方自动生成的标题大纲 ---------- */
.nav-wrap{position:relative}
.nav-wrap.wrap-hidden{display:none}
.nav-wrap .nav-item{padding-right:40px}
.toc-toggle{
  position:absolute;top:7px;right:4px;width:32px;height:32px;min-height:32px;padding:0;
  display:flex;align-items:center;justify-content:center;
  border:none;border-radius:8px;background:none;color:var(--sb-ink2);font-size:11px;line-height:1;
  transition:transform .3s ease,background-color .2s ease,color .2s ease;
}
.toc-toggle:hover{background:var(--sb-hover);color:var(--sb-ink)}
.nav-wrap.toc-open .toc-toggle{transform:rotate(180deg)}
.toc{display:none;margin:2px 0 6px 17px;padding:4px 0 6px;border-left:1px solid var(--sb-line)}
.nav-wrap.toc-open .toc{display:block;animation:groupIn .35s ease both}
.toc-link{
  position:relative;display:block;width:100%;text-align:left;border:none;background:none;color:var(--sb-ink2);
  padding:5px 10px;min-height:32px;line-height:1.55;border-radius:0 8px 8px 0;
  transition:background-color .25s ease,color .25s ease;
}
.toc-link:hover{background:var(--sb-hover);color:var(--sb-ink)}
.toc-link.toc-l1{font-size:13.5px;font-weight:700;color:var(--sb-ink);padding-left:12px}
.toc-link.toc-l2{font-size:13px;font-weight:600;color:var(--sb-ink);padding-left:12px}
.toc-link.toc-l3{font-size:12.5px;font-weight:400;padding-left:25px}
.toc-link.current{background:var(--sb-active);color:var(--sb-accent);font-weight:600}
.toc-link.current::before{content:"";position:absolute;left:-1px;top:6px;bottom:6px;width:2px;border-radius:2px;background:var(--sb-accent)}
.md h1,.md h2,.md h3{scroll-margin-top:16px}

/* ---------- reader / markdown ---------- */
.reader-inner{max-width:860px;margin:0 auto;padding:34px 26px 72px}
/* 长链接 / 长 URL(纯文本或链接)必须在正文宽度内断行,不得撑宽页面 */
.md{overflow-wrap:anywhere}
/* 正文链接统一渲染为深色代码块小窗,与代码块完全一致:深色圆角块、等宽字体、单行不换行,
   长链接在块内横向滑动,右端带复制按钮;结构由 decorate() 把外链 <a> 包成 .codeblock.linkblock,
   行内代码里写的网址(带协议的 URL、github.com/… 这类域名路径)也由 decorate() 换成同一结构,
   不再留浅色小条;例外:doc04《示例长文04》整篇按刚换完主题时那一刻的渲染——普通链接
   保持原来的行内样式、行内代码是随正文自然断行的浅色小片(见下方 .orig-doc 覆盖),都不包深色块(decorate() 里对 doc04 跳过两处包裹);
   页内 # 锚点仍是普通行内链接,不套此样式 */
.link-scroll{
  overflow-x:auto;white-space:nowrap;padding:13px 92px 13px 16px;
  font-family:var(--font-mono);font-size:13.5px;line-height:1.75;color:var(--code-ink);
  scrollbar-width:thin;scrollbar-color:rgba(255,255,255,.28) transparent;
}
.link-scroll::-webkit-scrollbar{height:5px}
.link-scroll::-webkit-scrollbar-thumb{background:rgba(255,255,255,.28);border-radius:3px}
.md .linkblock a{
  display:inline;max-width:none;overflow:visible;background:none;border-radius:0;padding:0;
  font-family:inherit;font-size:inherit;color:var(--code-ink);text-decoration:none;vertical-align:baseline;
}
.md .linkblock a:hover{color:var(--code-ink);text-decoration:underline}
.md .kicker{font-family:var(--font-sans);font-size:11.5px;font-weight:600;letter-spacing:.22em;text-transform:uppercase;color:var(--gold-ink);margin:0 0 12px}
.md h1{font-family:var(--font-serif);font-size:clamp(28px,4.8vw,38px);line-height:1.28;margin:0 0 16px;font-weight:600;letter-spacing:-.01em}
.md h1::after{content:"";display:block;width:58px;height:2px;background:var(--gold);margin-top:16px;opacity:.75}
.md h2{font-family:var(--font-serif);font-size:22px;line-height:1.4;margin:38px 0 13px;padding-top:6px;font-weight:400;letter-spacing:-.01em}
.md h2:first-of-type{margin-top:10px}
.md h3{font-size:16.5px;margin:24px 0 8px;font-weight:600}
.md p{font-size:15.5px;line-height:1.95;margin:0 0 16px;color:var(--ink2)}
.md ul,.md ol{margin:0 0 16px;padding-left:22px}
.md li{font-size:15.5px;line-height:1.9;margin-bottom:7px;color:var(--ink2)}
.md li::marker{color:var(--accent)}
.md strong{font-weight:700;color:var(--ink)}
.md img{display:block;max-width:100%;height:auto;border-radius:12px;border:1px solid var(--line);margin:10px 0;background:var(--surface2)}
.md blockquote{
  margin:16px 0;padding:14px 16px;border-radius:var(--radius);background:var(--accent-soft);
  border:1px solid var(--line);font-size:14.5px;line-height:1.8;color:var(--ink2);
}
.md blockquote p{margin:0;font-size:14.5px}
.md blockquote p + p{margin-top:8px}
.md hr{border:none;border-top:1px solid var(--line);margin:26px 0}
.md table{width:100%;border-collapse:collapse;margin:14px 0 20px;font-size:14.5px;background:transparent;border:1px solid var(--line);border-radius:12px}
.md th,.md td{padding:10px 13px;text-align:left;border-bottom:1px solid var(--line);line-height:1.7;vertical-align:top}
.md tr:last-child th,.md tr:last-child td{border-bottom:none}
.md th{color:var(--ink2);font-weight:600;background:var(--surface2)}
.table-wrap{overflow-x:auto;margin:14px 0 20px}
.table-wrap table{margin:0}
.md code{font-family:var(--font-mono);font-size:.88em;background:var(--chip);border-radius:5px;padding:1px 6px;white-space:nowrap}
.md :not(pre)>code{display:inline-block;max-width:100%;overflow-x:auto;vertical-align:-.3em}
.md :not(pre)>code::-webkit-scrollbar{height:4px}
.md :not(pre)>code::-webkit-scrollbar-thumb{background:var(--line2);border-radius:2px}
/* 例外:doc04《示例长文04》按刚换完主题时那一刻的渲染——那时还没有行内代码小窗横滑
   这套后加的改动,行内代码是随正文自然断行的浅色小片:恢复行内流式排版,不 nowrap、
   不 inline-block、不出小窗滚动条;由 render() 给 #mdView 挂 .orig-doc 类,只在 doc04 生效 */
.md.orig-doc :not(pre)>code{display:inline;max-width:none;overflow:visible;white-space:normal;vertical-align:baseline}
/* 代码块统一为截图样式:深色圆角块,复制按钮置于块内右端与代码同行(短块同行、长块固定右上角),
   代码不换行,超长部分在块内横向滑动;右侧内边距留给按钮,代码不压字 */
.codeblock{position:relative;margin:12px 0 18px;max-width:100%;background:var(--code-bg);border-radius:var(--radius);overflow:hidden}
.md td .codeblock{margin:6px 0}
.md li .codeblock{margin:8px 0 10px}
.md pre{
  margin:0;background:transparent;color:var(--code-ink);border-radius:0;padding:13px 92px 13px 16px;overflow-x:auto;
  font-family:var(--font-mono);font-size:13.5px;line-height:1.75;white-space:pre;
  scrollbar-width:thin;scrollbar-color:rgba(255,255,255,.28) transparent;
}
.md pre::-webkit-scrollbar{height:5px}
.md pre::-webkit-scrollbar-thumb{background:rgba(255,255,255,.28);border-radius:3px}
.md pre code{background:none;padding:0;font-size:inherit;color:inherit;white-space:inherit}
.copy-btn{
  position:absolute;top:9px;right:10px;z-index:2;flex:none;min-height:32px;padding:5px 14px;border-radius:999px;border:1px solid rgba(255,255,255,.28);
  background:var(--code-btn);color:#f0eee6;font-size:12.5px;cursor:pointer;transition:border-color .18s ease;
}
.copy-btn:hover{border-color:rgba(255,255,255,.55)}

/* apk download + file card (rendered under the markdown) */
.dl-card{padding:20px;background:var(--surface);border:1px solid var(--line);border-radius:var(--radius);margin:18px 0 8px;text-align:center;transition:background-color .18s ease,border-color .18s ease}
.dl-card:hover,.file-card:hover{background:var(--card-hover);border-color:var(--line2)}
.dl-card .size{font-family:var(--font-serif);font-size:30px;font-weight:400;margin:4px 0 2px}
.dl-card .sub{color:var(--ink3);font-size:13px;margin-bottom:14px}
.dl-btn{
  display:inline-flex;align-items:center;justify-content:center;min-height:46px;padding:10px 28px;border-radius:999px;
  background:var(--accent);color:var(--accent-ink);font-weight:600;font-size:15.5px;text-decoration:none;border:none;
  transition:background-color .18s ease;
}
.dl-btn:hover{background:var(--accent-hover);color:var(--accent-ink)}
.pwd-row{display:flex;align-items:center;justify-content:center;gap:10px;margin-top:14px;flex-wrap:wrap}
.pwd-row .pwd{font-family:var(--font-mono);font-size:19px;letter-spacing:.25em;background:var(--chip);border-radius:10px;padding:6px 14px 6px 18px}
.pwd-copy{min-height:38px;padding:6px 16px;border-radius:999px;border:1px solid var(--line2);background:var(--surface);color:var(--ink);font-size:13.5px;transition:background-color .18s ease}
.pwd-copy:hover{background:var(--surface2)}
.file-card{padding:18px;background:var(--surface);border:1px solid var(--line);border-radius:var(--radius);margin:14px 0;transition:background-color .18s ease,border-color .18s ease}
.file-card .fname{font-family:var(--font-mono);font-size:16px;font-weight:700;word-break:break-all}
.file-card .fmeta{color:var(--ink3);font-size:13.5px;margin-top:5px;line-height:1.7}

.pager{display:flex;gap:10px;margin-top:44px;padding-top:20px;border-top:1px solid var(--line)}
.pager button{
  flex:1;padding:13px 15px;min-height:52px;border:1px solid var(--line);border-radius:14px;background:var(--surface);
  color:var(--ink);text-align:left;font-size:14px;line-height:1.5;
  transition:border-color .18s ease,background-color .18s ease;
}
.pager button:hover{border-color:var(--accent);background:var(--surface2)}
.pager button small{display:block;color:var(--ink3);font-size:12px}
.pager button.next{text-align:right}
.pager button:disabled{opacity:.35;cursor:default}
.pager button:disabled:hover{border-color:var(--line)}
.toast{
  position:fixed;left:50%;bottom:26px;transform:translate(-50%,20px);background:var(--ink);color:var(--bg);
  padding:10px 20px;border-radius:999px;font-size:14px;opacity:0;pointer-events:none;transition:.25s;z-index:80;
}
.toast.show{opacity:1;transform:translate(-50%,0)}

/* ---------- restrained Claude-style motion: soft fades, slight rise ---------- */
@keyframes fadeIn{from{opacity:0}to{opacity:1}}
@keyframes riseIn{from{opacity:0;transform:translateY(6px)}to{opacity:1;transform:translateY(0)}}
.topbar,.layout{animation:fadeIn .5s ease both}
.reader-inner.page-enter{animation:riseIn .45s cubic-bezier(.22,.61,.36,1) both}
@media (prefers-reduced-motion: reduce){ *{transition:none !important;animation:none !important} }

/* mobile: sidebar is a fixed drawer, always on top of the scrolling reader */
@media (max-width:820px){
  .sidebar{
    position:fixed;top:0;left:0;height:100dvh;width:min(320px,86vw);flex-basis:auto;z-index:60;
    box-shadow:0 4px 28px rgba(20,20,19,.35);padding-top:18px;display:none;
    transform:translateX(-106%);transition:transform .32s cubic-bezier(.32,.72,.24,1);
  }
  body.sb-hidden .sidebar{margin-left:0}
  body.sb-open .sidebar{display:flex}
  body.sb-in .sidebar{transform:translateX(0)}
  .reader-inner{padding:24px 18px 60px}
}
</style>
</head>
<body>

<div class="stamp stamp-a" aria-hidden="true">
  <svg viewBox="0 0 120 120">
    <defs><path id="stampCirA" d="M60,60 m-45,0 a45,45 0 1,1 90,0 a45,45 0 1,1 -90,0"/></defs>
    <circle cx="60" cy="60" r="57" fill="none" stroke="currentColor" stroke-width="1.6"/>
    <circle cx="60" cy="60" r="33" fill="none" stroke="currentColor" stroke-width="1.2"/>
    <text font-family="Archivo, Inter, sans-serif" font-size="10.5" font-weight="600" letter-spacing="2.5" fill="currentColor"><textPath href="#stampCirA">FOR DISPLAY ONLY · PERSONAL ARCHIVE ·</textPath></text>
    <text x="60" y="66" text-anchor="middle" font-family="Archivo, Inter, sans-serif" font-size="15" font-weight="700" letter-spacing="1" fill="currentColor">KB</text>
  </svg>
</div>
<div class="stamp stamp-b" aria-hidden="true">
  <svg viewBox="0 0 120 120">
    <defs><path id="stampCirB" d="M60,60 m-45,0 a45,45 0 1,1 90,0 a45,45 0 1,1 -90,0"/></defs>
    <circle cx="60" cy="60" r="57" fill="none" stroke="currentColor" stroke-width="1.6"/>
    <circle cx="60" cy="60" r="33" fill="none" stroke="currentColor" stroke-width="1.2"/>
    <text font-family="Archivo, Inter, sans-serif" font-size="10.5" font-weight="600" letter-spacing="2.5" fill="currentColor"><textPath href="#stampCirB">FOR DISPLAY ONLY · PERSONAL ARCHIVE ·</textPath></text>
    <text x="60" y="66" text-anchor="middle" font-family="Archivo, Inter, sans-serif" font-size="15" font-weight="700" letter-spacing="1" fill="currentColor">KB</text>
  </svg>
</div>

<div class="layout">
  <div class="scrim" id="scrim"></div>

  <aside class="sidebar" id="sidebar" aria-label="知识库目录">
    <div class="sb-brand">
      <div class="sb-brand-row">
        <div class="seal" aria-hidden="true"><i></i><i></i><i></i><span class="seal-txt"><b>01</b><small>VOL · 特刊</small></span></div>
        <div>
          <div class="sb-title">个人知识库</div>
          <div class="sb-sub">提示词汇总</div>
        </div>
      </div>
      <div class="masthead" aria-hidden="true">Personal Archive — Special Issue</div>
      <div class="signature" aria-hidden="true">Knowledge</div>
    </div>
    <div class="searchbox">
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"><circle cx="11" cy="11" r="7"/><path d="m20 20-3.8-3.8"/></svg>
      <input id="search" type="search" placeholder="在目录里搜索…" aria-label="搜索目录" />
    </div>

    <div class="nav-scroll" id="navScroll">
    <div class="group" data-group>
      <button class="group-head" data-group-toggle><span class="chev">▾</span>Muse 配置与使用</button>
      <div class="group-items">
        <button class="nav-home active" data-target="home"><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 10.5 12 3l9 7.5"/><path d="M5 9.5V21h14V9.5"/></svg><span>索引总览</span></button>
        <button class="nav-item" data-target="doc01" data-search="提示词 配置 prompt 示例长文01"><span class="num">01</span><span class="t">示例长文01 · 提示词与配置手册<small>提示词写法 · 配置清单 · 常见坑</small></span></button>
        
      </div>
    </div>

    <div class="group" data-group>
      <button class="group-head" data-group-toggle><span class="chev">▾</span>云电脑与 GPU</button>
      <div class="group-items">
        <button class="nav-item" data-target="doc02" data-search="云电脑 gpu 算力 示例长文02"><span class="num">02</span><span class="t">示例长文02 · 云端算力使用指南<small>开通连接 · 费用口径 · 故障排查</small></span></button>
      </div>
    </div>

    <div class="group" data-group>
      <button class="group-head" data-group-toggle><span class="chev">▾</span>视频与分镜</button>
      <div class="group-items">
        <button class="nav-item" data-target="doc03" data-search="视频 分镜 脚本 examplekeyword 示例长文03"><span class="num">03</span><span class="t">示例长文03 · 视频分镜脚本合集<small>镜头表 · 提示词模板 · 验收</small></span></button>
        
        
        
      </div>
    </div>

    <div class="group" data-group>
      <button class="group-head" data-group-toggle><span class="chev">▾</span>开源项目与工具</button>
      <div class="group-items">
        <button class="nav-item" data-target="doc04" data-search="开源 github 项目 示例长文04"><span class="num">04</span><span class="t">示例长文04 · 开源项目归档清单<small>仓库链接 · 星数协议 · 选型</small></span></button>
        
        
        
        
        
        
        
        
      </div>
    </div>

    <div class="group" data-group>
      <button class="group-head" data-group-toggle><span class="chev">▾</span>超级羊毛</button>
      <div class="group-items">
        <button class="nav-item" data-target="doc05" data-search="优惠 兑换码 羊毛 示例长文05"><span class="num">05</span><span class="t">示例长文05 · 优惠与兑换码合集<small>兑换码 · 有效期 · 领取规则</small></span></button>
        
        
      </div>
    </div>

    <p class="no-result" id="noResult">目录里没有匹配的条目。</p>
    <button class="search-hint" id="searchHint" type="button">示例：搜 examplekeyword 可直达示例长文03第六节</button>

    <div class="sb-footer" aria-hidden="true">
      <svg class="barcode" viewBox="0 0 118 30" preserveAspectRatio="none" fill="currentColor"><rect x="0" y="0" width="2" height="30"/><rect x="4" y="0" width="1" height="30"/><rect x="7" y="0" width="3" height="30"/><rect x="12" y="0" width="1" height="30"/><rect x="15" y="0" width="2" height="30"/><rect x="19" y="0" width="4" height="30"/><rect x="25" y="0" width="1" height="30"/><rect x="28" y="0" width="2" height="30"/><rect x="32" y="0" width="1" height="30"/><rect x="35" y="0" width="3" height="30"/><rect x="40" y="0" width="2" height="30"/><rect x="44" y="0" width="1" height="30"/><rect x="47" y="0" width="4" height="30"/><rect x="53" y="0" width="2" height="30"/><rect x="57" y="0" width="1" height="30"/><rect x="60" y="0" width="3" height="30"/><rect x="65" y="0" width="1" height="30"/><rect x="68" y="0" width="2" height="30"/><rect x="72" y="0" width="4" height="30"/><rect x="78" y="0" width="1" height="30"/><rect x="81" y="0" width="2" height="30"/><rect x="85" y="0" width="1" height="30"/><rect x="88" y="0" width="3" height="30"/><rect x="93" y="0" width="2" height="30"/><rect x="97" y="0" width="1" height="30"/><rect x="100" y="0" width="4" height="30"/><rect x="106" y="0" width="2" height="30"/><rect x="110" y="0" width="1" height="30"/><rect x="113" y="0" width="3" height="30"/></svg>
      <div class="sb-footer-line">Personal Knowledge Archive</div>
    </div>
    </div>
  </aside>

  <div class="main-col">
    <header class="topbar">
      <button class="icon-btn" id="sbToggle" aria-label="收起或展开目录" title="收起 / 展开目录">☰</button>
      <div class="crumb" id="crumb">索引总览</div>
      <div class="spacer"></div>
      <span class="topbar-mark" aria-hidden="true">Personal Archive</span>
    </header>

    <main class="reader" id="reader">
    <div class="reader-inner">
      <article class="md" id="mdView"></article>
      <div id="extraView"></div>

      <nav class="pager" aria-label="上一篇下一篇">
        <button id="prevBtn"><small>← 上一篇</small><span id="prevTitle"></span></button>
        <button id="nextBtn" class="next"><small>下一篇 →</small><span id="nextTitle"></span></button>
      </nav>
    </div>
    </main>
  </div>
</div>

<div class="toast" id="toast">已复制</div>

<!-- ================= Markdown 原文（直接渲染，不放原文链接） ================= -->

<script type="text/markdown" id="md-home">
个人知识库 · 索引

# 提示词汇总

这里是索引总览示例。个人知识库把收藏的文章、提示词、教程、清单原文存好，分文件夹放，搜关键词就能翻出来，手机上也能看。这一页是默认打开的首页，列全部条目与阅读说明，换成自己的内容时同步改这里的清单与计数。

## 全部条目

- 01 · 配置与使用 — 示例长文01 · 提示词与配置手册：提示词写法、配置清单、常见坑。
- 02 · 云电脑与 GPU — 示例长文02 · 云端算力使用指南：开通、连接、跑任务、费用与故障排查，文末带下载卡演示。
- 03 · 视频与分镜 — 示例长文03 · 视频分镜脚本合集：镜头表、提示词模板、验收方法，第六节是搜索直达演示。
- 04 · 开源项目与工具 — 示例长文04 · 开源项目归档清单：仓库链接、星数与协议、选型结论，本篇是原样渲染例外演示。
- 05 · 超级羊毛 — 示例长文05 · 优惠与兑换码合集：兑换码代码块、有效期表、领取规则。

## 阅读说明

左侧目录按文件夹浏览，点条目切换文章，每篇自动生成分级目录，滚动时高亮当前章节。底部上一篇/下一篇按编号顺序阅读。顶部搜索框搜目录与关键词，不搜正文全文，关键词在每篇的 data-search 里维护。原文一字不改，查到就是当时存的那版，不怕链接失效、帖子被删。

</script>

<script type="text/markdown" id="md-doc01">
01 · 配置与使用

# 示例长文01 · 提示词与配置手册

这是一篇虚构示例长文，用来展示知识库的长文阅读效果：分级目录、表格、代码块、引用、列表都会在这篇里出现。把整块替换成自己的文章原文即可，一字不改。

## 一、提示词的基本结构

一条好用的提示词通常分四段：角色、任务、约束、输出格式。角色决定语气与视角，任务说清要做什么，约束划清边界，输出格式决定结果能不能直接用。四段缺一段，结果就容易飘。

### 1.1 角色段怎么写

角色不要写得太玄。写清身份、经验范围、说话风格就够了。比如「你是一名有十年经验的编辑，说话直接，不堆术语」，比「你是一个无所不知的智能助手」有用得多。

### 1.2 约束段怎么写

- 不许编造：不知道就直说不知道，不许把猜测写成事实。
- 只改点名范围：改一处不动其他处，改完逐字核对。
- 先确认再动手：意图不明确时先复述理解，等点头再改。
- 交成品不交教程：能干的活直接干完，把结果交出来。

## 二、常用模板

| 模板 | 用途 | 关键句 |
| --- | --- | --- |
| 总结模板 | 把长文压成要点 | 只保留结论与证据，不写过程 |
| 改写模板 | 换语气不换意思 | 意思一字不改，只换说法 |
| 检查模板 | 逐项核对清单 | 全部打勾才算完成，对不上如实汇报 |
| 提取模板 | 从原文抽字段 | 原文照抄，不摘要、不润色 |

## 三、配置清单示例

```text
# 示例配置，替换成自己的
model = example-model
temperature = 0.7
max_tokens = 4096
language = zh-CN
```

配置改完要验证：跑一条最短的测试，确认新配置真的生效，再交付。只说改好了、实际还在用旧配置，是最常见的返工来源。

## 四、常见坑

> 坑一：把示例当事实。示例里的数字、链接、名字都是占位，换成自己的之前不要直接引用。

> 坑二：重要名词用中文方括号包裹，写入文件时方括号里的内容会被吞。写纯文本，写完 grep 核对一遍。

> 坑三：改动扩散。只改用户点的范围，不顺手重排、不顺手润色。

## 五、验收方法

1. 逐项核对清单，全部打勾才算完成。
2. 原文类内容按字节数与行数核对源与目标一致。
3. 有任何一项对不上，如实汇报，不拿差不多蒙混。

## 六、小结

提示词与配置都一样：写清、写死、验过再交付。这一篇展示了目录、表格、代码块、引用与列表的渲染，下一篇展示下载卡。

</script>

<script type="text/markdown" id="md-doc02">
02 · 云电脑与 GPU

# 示例长文02 · 云端算力使用指南

这是一篇虚构示例长文，展示长教程的写法，文末带一张下载卡演示。把整块替换成自己的教程原文，下载卡在源码 renderExtra 里改文件名、链接与提取密码。

## 一、开通前先确认三件事

第一，任务到底吃不吃算力。小模型推理、批量转写、视频渲染是三类完全不同的负载，选错档位要么跑不动，要么白花钱。第二，数据能不能出本机。涉及隐私与密钥的任务先想清边界，密钥不进聊天记录、不进普通文件。第三，时长与预算。先估一轮要跑多久、多少钱，再决定开哪一档。

## 二、连接步骤

1. 打开云端控制台，选镜像与档位，确认区域与可用量。
2. 启动实例，等状态变为运行中，记下连接地址与端口。
3. 本地用终端或浏览器连接，先跑一条最短命令验证通路。
4. 把任务文件传上去，先小样本试跑，再放全量。

```bash
# 示例命令，替换成自己的
ssh user@example-host
nvidia-smi
python run_task.py --input sample.txt --output out.txt
```

## 三、费用口径

| 档位 | 适合任务 | 计费方式 | 注意事项 |
| --- | --- | --- | --- |
| 入门档 | 小模型推理、转写 | 按小时 | 空转也计费，跑完及时关 |
| 进阶档 | 批量生成、渲染 | 按小时 | 先小样本估时再放全量 |
| 旗舰档 | 大模型训练 | 按小时 | 预算先封顶，设自动停机 |

费用以控制台实时显示为准，本文档里的档位与口径都是示例。跑之前设好预算上限与自动停机，避免忘关机一夜烧完额度。

## 四、故障排查

### 4.1 连不上

先分清是实例没起来、网络不通、还是凭证不对。实例状态、连接地址、端口、密钥四项逐个核对，不要一上来就重装。

### 4.2 跑到一半断了

任务要能断点续跑：进度落盘、结果分段保存、重跑时跳过已完成部分。长任务不做断点，断一次全白跑。

### 4.3 结果不对

先拿小样本对答案，确认输入、参数、版本三项一致，再怀疑模型本身。版本不一致是最常见的隐形坑。

## 五、安全提醒

- 密钥与令牌不进聊天记录、不进普通文件、不进公开链接。
- 分享页面前全文搜一遍密码与令牌，有则先删再分享。
- 下载卡里的提取密码只写在下载卡一处，不抄进正文其他地方。

## 六、小结

云端算力的核心是三件事：选对档位、断点续跑、跑完关机。文末下载卡是本篇的附加区演示，文件名、大小、链接、提取密码都换成自己的。

</script>

<script type="text/markdown" id="md-doc03">
03 · 视频与分镜

# 示例长文03 · 视频分镜脚本合集

这是一篇虚构示例长文，展示分镜脚本的存法。第六节是搜索直达演示：在目录搜索框输入示例关键词，目录下方会出现直达按钮，点按跳到第六节。

## 一、分镜脚本的固定字段

每个镜头写清五件事：时长、画幅、画面内容、镜头运动、声音。字段固定，生成时才不会每段都重新猜。人物与场景先锁定，再写节拍，限制清单最后写。

## 二、镜头表示例

| 镜头 | 时长 | 画面 | 镜头运动 | 声音 |
| --- | --- | --- | --- | --- |
| 1 | 3 秒 | 清晨街道，雾气未散 | 缓慢推进 | 环境声，远处鸟鸣 |
| 2 | 4 秒 | 主角推门走出，抬头看天 | 跟拍 | 脚步声，衣料摩擦 |
| 3 | 3 秒 | 特写：手里的车票 | 静止微推 | 风声渐强 |
| 4 | 5 秒 | 列车进站，人群流动 | 横移 | 广播声，刹车声 |

## 三、提示词模板

```text
时长画幅：9 秒，16:9
人物：示例主角，短发，深色外套，全程同一张脸
场景：清晨车站，暖色晨光，薄雾
节拍：0-3 秒街道推进，3-6 秒推门跟拍，6-9 秒列车进站横移
镜头语言：电影感，浅景深，运动平稳
声音：环境声为主，无对白
限制：不要字幕，不要水印，不要多余人物
```

## 四、生成与拼接

- 先逐段生成，每段只做一个动作，动作多了模型会糊。
- 拼接前逐段抽帧验收：人物一致性、画面崩坏、字幕水印，三项过关再拼。
- 口播与字幕单独做，不混在画面提示词里。

## 五、验收清单

1. 人物全程同一张脸、同一套衣服。
2. 镜头运动与脚本一致，没有无故跳切。
3. 无字幕、无水印、无多余肢体。
4. 时长与画幅符合脚本，声音与画面对齐。

## 六、搜索直达演示小节

这一节的标题以六、开头，源码给它固定锚点 sec6。搜索框输入示例关键词时，目录下方出现直达按钮，点按直接滚到这一节。用法：某个关键词只出现在某篇正文深处小节、目录搜索又搜不到正文时，用直达按钮补一条通道。换成自己的关键词与目标小节，或不需要时删掉按钮与对应逻辑，配置说明里写了改法。

## 七、小结

分镜先锁定人物与场景，再写节拍与限制，生成后抽帧验收。脚本原文存进知识库，下次直接照着拍，不用重新想。

</script>

<script type="text/markdown" id="md-doc04">
04 · 开源项目与工具

# 示例长文04 · 开源项目归档清单

这是一篇虚构示例长文，展示开源项目归档的存法。本篇是原样渲染例外演示：普通链接保持行内样式，行内代码里的网址随正文断行，不包深色链接块。其他文章的外链与网址代码会包成深色块带复制按钮，对比着看就明白例外的作用。

## 一、归档格式

每个项目记五项：仓库地址、特点、星数、协议、核实日期。星数与协议以核实当日仓库页面为准，过期就更新日期，不拿旧数字当现况。

## 二、项目清单示例

### 示例项目甲

- 仓库：https://github.com/example/project-alpha
- 特点：单文件工具，零依赖，打开就能用，适合做阅读器与清单页。
- 星数与协议：示例数字，替换成核实当日的真实值，协议 MIT。

### 示例项目乙

- 仓库：`github.com/example/project-beta`
- 特点：命令行小工具，批量处理文件，支持断点续跑与结果落盘。
- 星数与协议：示例数字，协议 Apache-2.0。

### 示例项目丙

- 仓库：[示例项目丙主页](https://example.com/project-gamma)
- 特点：可视化组件库，动效克制，参数写在样式变量里好改。
- 星数与协议：示例数字，协议 MIT。

## 三、选型表

| 项目 | 适合场景 | 依赖 | 协议 | 结论 |
| --- | --- | --- | --- | --- |
| 示例项目甲 | 阅读器、清单页 | 无 | MIT | 首选，改起来最快 |
| 示例项目乙 | 批量处理 | 运行时一门 | Apache-2.0 | 任务型场景用 |
| 示例项目丙 | 可视化页面 | 浏览器即可 | MIT | 动效参考 |

## 四、核实方法

1. 打开仓库原页，看最近提交、发布记录、协议文件，三项齐全才记。
2. 星数、协议、更新时间以当日页面为准，写清核实日期。
3. 作者自己的说法标成作者的说法，不当成已验证结论。
4. 装得上的实际安装试一遍，装不上的写清卡在哪。

## 五、小结

归档的价值在下次选型时不用重新调研。地址、特点、星数、协议、核实日期五项齐全，结论一句话，这篇就合格。

</script>

<script type="text/markdown" id="md-doc05">
05 · 超级羊毛

# 示例长文05 · 优惠与兑换码合集

这是一篇虚构示例长文，展示兑换码合集的存法：每个码一个独立代码块，右端复制按钮点按即复制。码与奖励都是示例，换成自己的真实内容。

## 一、通用兑换码

### EXAMPLE2026（示例码一）

```
EXAMPLE2026
```

奖励：示例奖励，具体以兑换结果为准。有效期：示例日期，过期作废。来源：示例来源，官方确认后再记。

### EXAMPLE2026B（示例码二）

```
EXAMPLE2026B
```

奖励：示例礼包。注意：未经官方证实的码要标明未证实，不与官方码混排。

## 二、渠道专属码

### 渠道甲

```
EXAMPLE-CHANNEL-A
```

### 渠道乙

```
EXAMPLE-CHANNEL-B
```

## 三、有效期表

| 码 | 奖励 | 有效期 | 状态 |
| --- | --- | --- | --- |
| EXAMPLE2026 | 示例奖励 | 示例日期 | 可用 |
| EXAMPLE2026B | 示例礼包 | 示例日期 | 未证实 |
| EXAMPLE-CHANNEL-A | 渠道头像 | 名额有限 | 先到先得 |
| EXAMPLE-CHANNEL-B | 渠道头像 | 名额有限 | 先到先得 |

## 四、领取规则

- 先看有效期与名额，过期与限量码优先领。
- 免费不等于没条件，领之前看清要不要绑卡、要不要实名。
- 兑换路径写清：设置、账号、兑换码，奖励进邮箱领取，路径以官方说明为准。
- 别兑错：同名活动、相似游戏的码容易混进来，核对前缀再兑。

## 五、小结

兑换码合集的核心是码能一键复制、有效期一眼看清、未证实的标明。过期条目及时归档或删除，不留过期信息误导下次。

</script>





























<script>
(function(){
  var ORDER = ["home","doc01","doc02","doc03","doc04","doc05"];
  var TITLES = {
    home:"索引总览",
    doc01:"示例长文01 · 提示词与配置手册",
    doc02:"示例长文02 · 云端算力使用指南",
    doc03:"示例长文03 · 视频分镜脚本合集",
    doc04:"示例长文04 · 开源项目归档清单",
    doc05:"示例长文05 · 优惠与兑换码合集"
  };
  var KICKERS = {
    home:"个人知识库 · 索引",
    doc01:"01 · 配置与使用",
    doc02:"02 · 云电脑与 GPU",
    doc03:"03 · 视频与分镜",
    doc04:"04 · 开源项目与工具",
    doc05:"05 · 超级羊毛"
  };
  var current = "home";
  var mdView = document.getElementById("mdView");
  var extraView = document.getElementById("extraView");
  var reader = document.getElementById("reader");
  var crumb = document.getElementById("crumb");

  function getSource(id){
    var el = document.getElementById("md-" + id);
    if (!el) return "";
    var lines = el.textContent.replace(/^\n+/, "").split("\n");
    /* first line of each source is the kicker label; drop it, it is rendered separately */
    if (lines.length && lines[0].indexOf("·") !== -1 && lines[0].length < 30) lines.shift();
    while (lines.length && lines[0].trim() === "") lines.shift();
    return lines.join("\n");
  }

  function decorate(){
    /* copy buttons on code blocks */
    mdView.querySelectorAll("pre").forEach(function(pre){
      if (pre.parentElement.classList.contains("codeblock")) return;
      var wrap = document.createElement("div");
      wrap.className = "codeblock";
      pre.parentNode.insertBefore(wrap, pre);
      wrap.appendChild(pre);
      var btn = document.createElement("button");
      btn.className = "copy-btn"; btn.type = "button"; btn.textContent = "复制";
      btn.addEventListener("click", function(){ copyText(pre.textContent); });
      wrap.appendChild(btn);
    });
    /* wide tables scroll inside their own wrap, never the page */
    mdView.querySelectorAll("table").forEach(function(t){
      if (t.parentElement.classList.contains("table-wrap")) return;
      var w = document.createElement("div");
      w.className = "table-wrap";
      t.parentNode.insertBefore(w, t);
      w.appendChild(t);
    });
    /* heading anchor ids for the sidebar outline, in document order;
       doc03 section six keeps its long-standing sec6 anchor */
    var hi = 0;
    mdView.querySelectorAll("h1,h2,h3").forEach(function(h){
      if (h.tagName === "H2" && h.textContent.indexOf("六、") === 0) h.id = "sec6";
      else if (!h.id) h.id = "h-" + current + "-" + hi;
      hi++;
    });
    mdView.querySelectorAll("a").forEach(function(a){
      var href = a.getAttribute("href") || "";
      if (href.charAt(0) === "#") {
        a.addEventListener("click", function(e){
          e.preventDefault();
          var t = document.getElementById(href.slice(1));
          if (t) {
            var reduce = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
            t.scrollIntoView({ behavior: reduce ? "auto" : "smooth", block: "start" });
          }
        });
      } else {
        a.setAttribute("target", "_blank"); a.setAttribute("rel", "noopener");
        /* 例外:doc04《示例长文04》整篇按最初原样,普通链接保持行内样式,不包深色块 */
        if (current === "doc04") return;
        /* 外链统一包成深色代码块小窗:与代码块同结构(滚动层 + 右端复制按钮),
           单行不换行,长链接在块内横向滑动;复制按钮复制链接地址本身 */
        var lwrap = document.createElement("div");
        lwrap.className = "codeblock linkblock";
        var lscroll = document.createElement("div");
        lscroll.className = "link-scroll";
        a.parentNode.insertBefore(lwrap, a);
        lscroll.appendChild(a);
        lwrap.appendChild(lscroll);
        var lbtn = document.createElement("button");
        lbtn.className = "copy-btn"; lbtn.type = "button"; lbtn.textContent = "复制";
        lbtn.addEventListener("click", function(){ copyText(href); });
        lwrap.appendChild(lbtn);
      }
    });
    /* 行内代码里写的网址同样换成深色代码块小窗,不留浅色小条:
       带协议的完整 URL,或 github.com/… 这类「域名/路径」形态,都按外链处理;
       命令、端口、文件名等普通行内代码仍是浅色小片,不动;
       例外:doc04《示例长文04》整篇按原样,行内代码里的 github.com/… 地址
       保持原来的浅色行内代码小片,不换深色块(用户 2026-11-28 定,只改回这一篇) */
    mdView.querySelectorAll("code").forEach(function(code){
      if (current === "doc04") return;
      if (code.parentElement && code.parentElement.tagName === "PRE") return;
      if (code.closest(".codeblock")) return;
      var txt = code.textContent.trim();
      var url = null;
      if (/^https?:\/\/\S+$/.test(txt)) url = txt;
      else if (/^[a-z0-9-]+(\.[a-z0-9-]+)+\/\S+$/i.test(txt)) url = "https://" + txt;
      if (!url) return;
      var cwrap = document.createElement("div");
      cwrap.className = "codeblock linkblock";
      var cscroll = document.createElement("div");
      cscroll.className = "link-scroll";
      var na = document.createElement("a");
      na.href = url; na.target = "_blank"; na.rel = "noopener"; na.textContent = txt;
      code.parentNode.insertBefore(cwrap, code);
      cscroll.appendChild(na);
      cwrap.appendChild(cscroll);
      var cbtn = document.createElement("button");
      cbtn.className = "copy-btn"; cbtn.type = "button"; cbtn.textContent = "复制";
      cbtn.addEventListener("click", function(){ copyText(url); });
      cwrap.appendChild(cbtn);
      code.remove();
    });
  }

  /* ---------- self-contained markdown renderer (no external dependency) ---------- */
  function escapeHtml(s){
    return s.replace(/&/g,"&amp;").replace(/</g,"&lt;").replace(/>/g,"&gt;").replace(/"/g,"&quot;");
  }

  function parseInline(text){
    var codes = [];
    text = text.replace(/`([^`\n]+)`/g, function(m, c){
      codes.push("<code>" + escapeHtml(c) + "</code>");
      return "\u0001" + (codes.length - 1) + "\u0002";
    });
    text = text.replace(/!\[([^\]]*)\]\(([^)\s]+)\)/g, function(m, alt, url){
      codes.push('<img src="' + escapeHtml(url) + '" alt="' + escapeHtml(alt) + '" loading="lazy">');
      return "\u0001" + (codes.length - 1) + "\u0002";
    });
    text = escapeHtml(text);
    text = text.replace(/\[([^\]]+)\]\(([^)\s]+)\)/g, function(m, label, url){
      return '<a href="' + url + '">' + label + "</a>";
    });
    /* 裸 URL(正文里直接写的网址)也自动成链接,与 markdown 链接统一走深色代码块小窗样式;
       已生成的 HTML 标签整体跳过,避免改动 href 属性 */
    text = text.replace(/(<[^>]+>)|(https?:\/\/[^\s<>"'()）】，。；：、*`]+)/g, function(m, tag, url){
      if (tag) return tag;
      var trail = "";
      while (url.charAt(url.length - 1) === ".") { trail += "."; url = url.slice(0, -1); }
      return '<a href="' + url + '">' + url + "</a>" + trail;
    });
    text = text.replace(/\*\*([^*]+)\*\*/g, "<strong>$1</strong>");
    text = text.replace(/__([^_]+)__/g, "<strong>$1</strong>");
    text = text.replace(/(^|[^*\w])\*([^*\n]+)\*/g, "$1<em>$2</em>");
    text = text.replace(/\u0001(\d+)\u0002/g, function(m, n){ return codes[+n]; });
    return text;
  }

  function splitRow(r){
    r = r.trim().replace(/^\|/, "").replace(/\|\s*$/, "");
    return r.split("|").map(function(c){ return c.trim(); });
  }
  function isTableSep(l){
    return /^\s*\|?[\s:|-]+\|?\s*$/.test(l) && l.indexOf("-") !== -1;
  }
  function isBlockStart(lines, i){
    var l = lines[i];
    if (/^\s*```/.test(l)) return true;
    if (/^#{1,6}\s+/.test(l)) return true;
    if (/^\s*(-{3,}|\*{3,}|_{3,})\s*$/.test(l)) return true;
    if (/^\s*>/.test(l)) return true;
    if (/^\s*([-*+]|\d+[.)])\s+/.test(l)) return true;
    if (/^\s*\|/.test(l) && i + 1 < lines.length && isTableSep(lines[i + 1])) return true;
    return false;
  }

  function listHTML(items){
    var html = "", cur = null;
    items.forEach(function(it){
      var t = it.ordered ? "ol" : "ul";
      if (t !== cur) {
        if (cur) html += "</" + cur + ">";
        html += "<" + t + (it.ordered && it.num && it.num !== 1 ? ' start="' + it.num + '"' : "") + ">";
        cur = t;
      }
      html += "<li>" + it.content + "</li>";
    });
    if (cur) html += "</" + cur + ">";
    return html;
  }

  function parseMarkdown(src){
    var lines = src.split("\n");
    var out = [];
    var i = 0;
    function isBlank(l){ return /^\s*$/.test(l); }
    while (i < lines.length) {
      var line = lines[i];
      if (isBlank(line)) { i++; continue; }

      /* fenced code block */
      if (/^\s*```/.test(line)) {
        var buf = [];
        i++;
        while (i < lines.length && !/^\s*```\s*$/.test(lines[i])) { buf.push(lines[i]); i++; }
        i++;
        out.push("<pre><code>" + escapeHtml(buf.join("\n")) + "</code></pre>");
        continue;
      }
      /* heading */
      var h = line.match(/^(#{1,6})\s+(.*)$/);
      if (h) {
        var lvl = h[1].length;
        out.push("<h" + lvl + ">" + parseInline(h[2].trim()) + "</h" + lvl + ">");
        i++; continue;
      }
      /* horizontal rule */
      if (/^\s*(-{3,}|\*{3,}|_{3,})\s*$/.test(line)) { out.push("<hr>"); i++; continue; }
      /* blockquote */
      if (/^\s*>/.test(line)) {
        var q = [];
        while (i < lines.length && /^\s*>/.test(lines[i])) {
          q.push(lines[i].replace(/^\s*>\s?/, ""));
          i++;
        }
        out.push("<blockquote>" + parseMarkdown(q.join("\n")) + "</blockquote>");
        continue;
      }
      /* table */
      if (/^\s*\|/.test(line) && i + 1 < lines.length && isTableSep(lines[i + 1])) {
        var head = splitRow(line);
        i += 2;
        var rows = [];
        while (i < lines.length && /^\s*\|/.test(lines[i]) && !isBlank(lines[i])) { rows.push(splitRow(lines[i])); i++; }
        var t = "<table><thead><tr>" + head.map(function(c){ return "<th>" + parseInline(c) + "</th>"; }).join("") + "</tr></thead><tbody>";
        rows.forEach(function(r){
          t += "<tr>" + r.map(function(c){ return "<td>" + parseInline(c) + "</td>"; }).join("") + "</tr>";
        });
        t += "</tbody></table>";
        out.push(t);
        continue;
      }
      /* list */
      var lm = line.match(/^(\s*)([-*+]|(\d+)[.)])\s+(.*)$/);
      if (lm) {
        var baseIndent = lm[1].length;
        var items = [];
        while (i < lines.length) {
          var l = lines[i];
          if (isBlank(l)) {
            var j = i;
            while (j < lines.length && isBlank(lines[j])) j++;
            if (j < lines.length) {
              var nl = lines[j].match(/^(\s*)([-*+]|\d+[.)])\s+/);
              var ct = lines[j].match(/^(\s+)\S/);
              if ((nl && nl[1].length >= baseIndent) || (ct && ct[1].length > baseIndent && items.length)) { i = j; continue; }
            }
            break;
          }
          var m = l.match(/^(\s*)([-*+]|(\d+)[.)])\s+(.*)$/);
          if (m) {
            var ind = m[1].length;
            if (ind < baseIndent) break;
            if (ind === baseIndent) {
              items.push({ ordered: !!m[3], num: m[3] ? parseInt(m[3], 10) : null, content: parseInline(m[4]) });
              i++; continue;
            }
            var sub = [];
            while (i < lines.length && !isBlank(lines[i])) {
              var sm = lines[i].match(/^(\s*)\S/);
              if (sm && sm[1].length > baseIndent) { sub.push(lines[i]); i++; } else break;
            }
            if (items.length && sub.length) items[items.length - 1].content += parseMarkdown(sub.join("\n"));
            continue;
          }
          var cm = l.match(/^(\s+)\S/);
          if (cm && cm[1].length > baseIndent && items.length) {
            items[items.length - 1].content += " " + parseInline(l.trim());
            i++; continue;
          }
          break;
        }
        out.push(listHTML(items));
        continue;
      }
      /* paragraph */
      var para = [];
      while (i < lines.length && !isBlank(lines[i])) {
        if (para.length && isBlockStart(lines, i)) break;
        para.push(lines[i]);
        i++;
      }
      out.push("<p>" + parseInline(para.join("\n")) + "</p>");
    }
    return out.join("\n");
  }

  function render(id){
    var src = getSource(id);
    /* doc04 整篇按刚换完主题时那一刻的渲染:.orig-doc 让行内代码恢复随文断行的小片 */
    mdView.classList.toggle("orig-doc", id === "doc04");
    mdView.innerHTML = '<p class="kicker">' + KICKERS[id] + "</p>" + parseMarkdown(src);
    decorate();
    renderExtra(id);
  }

  function renderExtra(id){
    extraView.innerHTML = "";
    if(id !== "doc02") return;
    extraView.innerHTML =
      '<div class="dl-card">' +
        '<div class="dl-title">示例文件.zip</div>' +
        '<div class="sub">示例下载卡：把文件名、大小、下载链接换成自己的。</div>' +
        '<div class="size">示例大小</div>' +
        '<a class="dl-btn" href="https://example.com/download" target="_blank" rel="noopener">打开下载页</a>' +
        '<div class="pwd-row" style="font-size:13.5px;color:var(--ink2)">' +
          '提取密码 <span class="pwd">示例密码</span>' +
          '<button class="pwd-copy" id="pwdCopy" type="button">复制密码</button>' +
        '</div>' +
      '</div>';
    var btn = document.getElementById("pwdCopy");
    if(btn) btn.addEventListener("click", function(){
      if(navigator.clipboard) navigator.clipboard.writeText("示例密码");
      showToast("已复制");
    });
  }

  var prevBtn = document.getElementById("prevBtn");
  var nextBtn = document.getElementById("nextBtn");
  var prevTitle = document.getElementById("prevTitle");
  var nextTitle = document.getElementById("nextTitle");

  function show(id){
    if (ORDER.indexOf(id) === -1) return;
    current = id;
    render(id);
    if (crumb) crumb.textContent = TITLES[id];
    var inner = document.querySelector(".reader-inner");
    inner.classList.remove("page-enter");
    void inner.offsetWidth;
    inner.classList.add("page-enter");
    document.querySelectorAll(".nav-item,.nav-home").forEach(function(el){
      el.classList.toggle("active", el.getAttribute("data-target") === id);
    });
    var i = ORDER.indexOf(id);
    if (i > 0) { prevBtn.disabled = false; prevTitle.textContent = TITLES[ORDER[i-1]]; }
    else { prevBtn.disabled = true; prevTitle.textContent = "没有了"; }
    if (i < ORDER.length - 1) { nextBtn.disabled = false; nextTitle.textContent = TITLES[ORDER[i+1]]; }
    else { nextBtn.disabled = true; nextTitle.textContent = "没有了"; }
    reader.scrollTop = 0;
    setTocOpen(id, true);
    setTimeout(spy, 60);
  }
  document.querySelectorAll("[data-target]").forEach(function(el){
    el.addEventListener("click", function(){ show(el.getAttribute("data-target")); });
  });
  prevBtn.addEventListener("click", function(){
    var i = ORDER.indexOf(current); if (i > 0) show(ORDER[i-1]);
  });
  nextBtn.addEventListener("click", function(){
    var i = ORDER.indexOf(current); if (i < ORDER.length - 1) show(ORDER[i+1]);
  });

  /* group collapse */
  document.querySelectorAll("[data-group-toggle]").forEach(function(btn){
    btn.addEventListener("click", function(){
      btn.closest("[data-group]").classList.toggle("closed");
    });
  });

  /* sidebar collapse / drawer: two-step classes so the mobile drawer
     slides both ways, then leaves the tree entirely once closed */
  var toggle = document.getElementById("sbToggle");
  var drawerTimer = null;
  function openDrawer(){
    clearTimeout(drawerTimer);
    document.body.classList.add("sb-open");
    requestAnimationFrame(function(){
      requestAnimationFrame(function(){ document.body.classList.add("sb-in"); });
    });
  }
  function closeDrawer(){
    if (!document.body.classList.contains("sb-open")) return;
    document.body.classList.remove("sb-in");
    clearTimeout(drawerTimer);
    drawerTimer = setTimeout(function(){ document.body.classList.remove("sb-open"); }, 330);
  }
  toggle.addEventListener("click", function(){
    if (window.innerWidth <= 820) {
      if (document.body.classList.contains("sb-open")) closeDrawer();
      else openDrawer();
    } else {
      document.body.classList.toggle("sb-hidden");
    }
  });
  document.getElementById("scrim").addEventListener("click", closeDrawer);
  /* sidebar closes only on a click outside it AND outside any control:
     clicks on articles, section links and group folds are inside the sidebar
     and never close it; clicks on interactive elements anywhere else — the
     prev/next pager, copy buttons, download links, in-article links — must
     not close it either. Only the scrim and non-interactive blank areas of
     the reader / top bar close it (mobile drawer and desktop alike). */
  document.addEventListener("click", function(e){
    if (e.target.closest("#sidebar") || e.target.closest("#sbToggle")) return;
    if (e.target.closest("a, button, input, textarea, select, label, summary, [role='button'], [contenteditable]")) return;
    if (window.innerWidth <= 820) closeDrawer();
    else document.body.classList.add("sb-hidden");
  });
  document.addEventListener("keydown", function(e){
    if (e.key === "Escape") closeDrawer();
  });

  /* search filter */
  var search = document.getElementById("search");
  var noResult = document.getElementById("noResult");
  var searchHint = document.getElementById("searchHint");
  searchHint.addEventListener("click", function(){
    show("doc03");
    setTimeout(function(){
      var t = document.getElementById("sec6");
      if (t) t.scrollIntoView({ block: "start" });
    }, 80);
  });
  search.addEventListener("input", function(){
    var q = search.value.trim().toLowerCase();
    var anyVisible = false;
    document.querySelectorAll(".nav-item").forEach(function(item){
      var hay = (item.textContent + " " + (item.getAttribute("data-search") || "")).toLowerCase();
      var hit = !q || hay.indexOf(q) !== -1;
      item.classList.toggle("hidden", !hit);
      var wrap = item.closest(".nav-wrap");
      if (wrap) wrap.classList.toggle("wrap-hidden", !hit);
      if (hit) anyVisible = true;
    });
    var doc03Item = document.querySelector('.nav-item[data-target="doc03"]');
    var termHit = /examplekeyword|examplekeyword2/.test(q);
    searchHint.classList.toggle("show", !!q && termHit && !!doc03Item && !doc03Item.classList.contains("hidden"));
    document.querySelectorAll("[data-group]").forEach(function(g){
      var visible = g.querySelectorAll(".nav-item:not(.hidden)").length > 0 ||
        !!g.querySelector(".nav-home:not(.hidden)");
      g.classList.toggle("hidden", !!q && !visible);
      if (q && visible) g.classList.remove("closed");
    });
    var homeBtn = document.querySelector(".nav-home");
    var homeHit = !q || "索引总览 首页".indexOf(q) !== -1;
    homeBtn.classList.toggle("hidden", !homeHit);
    if (homeHit) anyVisible = true;
    noResult.classList.toggle("show", !!q && !anyVisible);
  });

  /* copy helpers */
  var toast = document.getElementById("toast");
  var toastTimer = null;
  function showToast(msg){
    toast.textContent = msg;
    toast.classList.add("show");
    clearTimeout(toastTimer);
    toastTimer = setTimeout(function(){ toast.classList.remove("show"); }, 1600);
  }
  function copyText(text){
    if (navigator.clipboard && navigator.clipboard.writeText) {
      navigator.clipboard.writeText(text).then(function(){ showToast("已复制"); }, function(){ showToast("复制失败，请长按选择"); });
    } else {
      var ta = document.createElement("textarea");
      ta.value = text; ta.style.position = "fixed"; ta.style.opacity = "0";
      document.body.appendChild(ta); ta.select();
      try { document.execCommand("copy"); showToast("已复制"); }
      catch (e) { showToast("复制失败，请长按选择"); }
      document.body.removeChild(ta);
    }
  }

  /* ---------- sidebar outline: H1/H2/H3 auto-detected per article ----------
     Headings are scanned with the very same renderer that draws the article,
     so outline order and anchor ids always match the live document. */
  var tocData = {};   /* docId -> [{level, text, id}] */
  var tocWraps = {};  /* docId -> .nav-wrap element */
  function scanHeadings(id){
    var tmp = document.createElement("div");
    tmp.innerHTML = parseMarkdown(getSource(id));
    var list = [];
    tmp.querySelectorAll("h1,h2,h3").forEach(function(h, i){
      var hid = (h.tagName === "H2" && h.textContent.indexOf("六、") === 0) ? "sec6" : "h-" + id + "-" + i;
      list.push({ level: +h.tagName.charAt(1), text: h.textContent.trim(), id: hid });
    });
    /* the first H1 is the article's own title — already the sidebar label */
    if (list.length && list[0].level === 1) list.shift();
    return list;
  }
  function setTocOpen(id, open){
    Object.keys(tocWraps).forEach(function(k){
      var on = !!open && k === id;
      tocWraps[k].classList.toggle("toc-open", on);
      var t = tocWraps[k].querySelector(".toc-toggle");
      if (t) t.setAttribute("aria-expanded", on ? "true" : "false");
    });
  }
  function markCurrentToc(id, hid){
    var wrap = tocWraps[id];
    if (!wrap) return;
    wrap.querySelectorAll(".toc-link").forEach(function(l){
      var on = l.getAttribute("data-toc") === hid;
      l.classList.toggle("current", on);
      if (on && wrap.classList.contains("toc-open")) {
        var ns = document.getElementById("navScroll");
        var lr = l.getBoundingClientRect(), nr = ns.getBoundingClientRect();
        if (lr.top < nr.top + 4 || lr.bottom > nr.bottom - 4) l.scrollIntoView({ block: "nearest" });
      }
    });
  }
  function gotoHeading(id, hid){
    function go(){
      var t = document.getElementById(hid);
      if (t) {
        var reduce = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
        t.scrollIntoView({ behavior: reduce ? "auto" : "smooth", block: "start" });
      }
      markCurrentToc(id, hid);
    }
    if (current !== id) { show(id); setTimeout(go, 60); }
    else go();
  }
  function buildTocs(){
    document.querySelectorAll(".nav-item[data-target]").forEach(function(item){
      var id = item.getAttribute("data-target");
      var heads = scanHeadings(id);
      tocData[id] = heads;
      if (!heads.length) return;
      var wrap = document.createElement("div");
      wrap.className = "nav-wrap";
      item.parentNode.insertBefore(wrap, item);
      wrap.appendChild(item);
      var tog = document.createElement("button");
      tog.type = "button";
      tog.className = "toc-toggle";
      tog.setAttribute("aria-label", "展开或收起本篇的章节目录");
      tog.setAttribute("aria-expanded", "false");
      tog.textContent = "▾";
      tog.addEventListener("click", function(){
        setTocOpen(id, !wrap.classList.contains("toc-open"));
      });
      wrap.appendChild(tog);
      var toc = document.createElement("div");
      toc.className = "toc";
      heads.forEach(function(hd){
        var b = document.createElement("button");
        b.type = "button";
        b.className = "toc-link toc-l" + hd.level;
        b.textContent = hd.text;
        b.setAttribute("data-toc", hd.id);
        b.addEventListener("click", function(){ gotoHeading(id, hd.id); });
        toc.appendChild(b);
      });
      wrap.appendChild(toc);
      tocWraps[id] = wrap;
    });
  }
  /* scroll-spy: highlight the section currently being read */
  var spyTick = false;
  function spy(){
    if (spyTick) return;
    spyTick = true;
    requestAnimationFrame(function(){
      spyTick = false;
      if (!tocWraps[current]) return;
      var limit = reader.getBoundingClientRect().top + 90;
      var curId = null;
      mdView.querySelectorAll("h1,h2,h3").forEach(function(h){
        if (h.id && h.getBoundingClientRect().top <= limit) curId = h.id;
      });
      markCurrentToc(current, curId);
    });
  }
  reader.addEventListener("scroll", spy, { passive: true });

  buildTocs();
  show("home");
})();
</script>
</body>
</html>
```

## 附录 B：space.json（slug 按自己的空间名改，其余照抄）

```json
{
  "name": "个人知识库",
  "slug": "ge-ren-zhi-shi-ku",
  "runtime": "static",
  "entry": "index.html",
  "platformVersion": 15,
  "managedCronJobs": []
}
```

## 附录 C：assets 配图说明

原空间的配图是个人文章截图，不随本提示词附带。复刻时新建 assets 文件夹，自己的图片放进去，正文用相对路径引用，如 assets/example.png；图片渲染规则已在附录 A 的 CSS 里（max-width 100%、12px 圆角描边）。图标 icon.webp 按自己的喜好生成，不影响功能。新增带图文章时核对图片引用与 assets 文件一一对应。

*文件完。复刻时按提示词全文搭建；初始数据为 5 篇虚构示例长文，不带任何个人数据。*
