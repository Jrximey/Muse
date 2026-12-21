
09 · 资源清单

# 3D 小屋与 AI 办公室开源项目归档

来源：用户 2026-11-27 发来的评论区合集，共 10 个项目，要求归类并收入个人知识库，各附项目地址、介绍、效果图；另有 RedSkill 商店技能 photo-to-3d-room（编号 12355554），用户要求装上并跑出结果图，一并计入。以下介绍均经 GitHub API 与 README 原文核实，星标与协议为 2026-11-27 实查数据；效果图地址均验证可打开。

> **新增提示（2026-11-28）**：本篇文末第六节追加了第 9 条 gogh 与第 10 条 littlecity.io，[点此直达文末第六节 ↓](#sec6)

## 一、AI 干活可视化：3D 办公室 / 3D 家，AI 的状态实时映射到角色

### 1. Toolfolk-for-DSH

- 项目地址：https://github.com/zkl22492-star/Toolfolk-for-DSH
- 介绍：把 DSH（DeepSeek Harness）的插件与模型调用过程可视化成 3D 数字办公室。插件即员工、工位即岗位、调用即任务。六名员工各有固定岗位：查资料、写东西、联网、记会话、跑命令、调度，谁在干活、在干什么、为什么这么干、最后交付了什么，一眼看得见。装完 DSH 里多一个 3D 办公室页面。作者自述：还在开发中，当个能玩的玩具，准备优化 3D 美术资源与体验。
- 安装：已发布至 DSH 插件市场，搜索「toolfolk-for-dsh」即可体验。作者个人网站：ljcblog.cn。
- 星标 3，MIT 协议，JavaScript，2026-09-11 创建。
- 效果图：
- ![DSH 3D AI 工作室实机](https://raw.githubusercontent.com/zkl22492-star/Toolfolk-for-DSH/main/docs/assets/studio-live-room.png)
- ![思维流气泡](https://raw.githubusercontent.com/zkl22492-star/Toolfolk-for-DSH/main/docs/assets/studio-live-bubbles.png)

### 2. agent-home

- 项目地址：https://github.com/zanllp/agent-home
- 介绍：给大肥鱼和你的 Agent 一个可以回去的家。这是一个给现有 Agent 使用的 3D 生活环境 harness：你的 Agent 负责思考，通过工具在家里行动、布置和观察，你在浏览器里看它生活。使用方法就是把「把 github: zanllp/agent-home 这个项目跑起来」这句话复制给 agent。需 Node.js 22.12+ 和 Chrome/Chromium，启动后打开 http://127.0.0.1:19130/ 。支持换衣服（大肥鱼 5 套新衣服）、接入 QQBot。
- 来源备注：评论区 @mdldm-maitian 推荐。
- 星标 5，MIT 协议，JavaScript，2026-11-01 创建。
- 效果图：
- ![家庭预设实机](https://raw.githubusercontent.com/zanllp/agent-home/main/docs/images/family-afternoon.jpg)
- ![试衣间：水手校服、运动校服、针织裙、冬裙、睡衣](https://raw.githubusercontent.com/zanllp/agent-home/main/docs/images/wardrobe.jpg)

## 二、3D 小屋场景：可走进去玩的房间

### 3. line-art-style-magic-cabin（魔女的魔法小屋）

- 项目地址：https://github.com/YIBI2333/line-art-style-magic-cabin
- 介绍：一个线稿风格的 3D 魔法小屋。操控一只软软的史莱姆在魔法小屋里生活。单 HTML 页面实现，Three.js r128。三种视角切换（固定 / 第三人称 / 第一人称）、昼夜循环、七种天气（晴、多云、雾、雨、暴雨、雪、暴雪）、壁炉与吊灯可点燃熄灭、路牌与便签文字可编辑。楼内陈设：原木餐桌、暖桌、书架、大魔女坩埚、塔罗牌桌、大床、书桌、星象仪、月光盆栽。
- 在线预览：https://yibi2333.github.io/line-art-style-magic-cabin/ ；https://yibi2333.fun/house
- 星标 45，MIT 协议，HTML，2026-08-26 创建。
- 效果图：README 里没有图片，效果以两个在线预览链接为准。

### 4. lofi-room_by_Astra（慢慢房间 · Lofi Room）

- 项目地址：https://github.com/ACKEYTLC/lofi-room_by_Astra
- 介绍：一个可以旋转、探索和互动的 3D Lofi 房间：黄昏的光从百叶窗之间落进来，老 Macintosh 的终端在滚动，CRT 电视播放原创像素画面，风扇、植物、音响、蒸汽和窗边风铃让这个小房间一直有呼吸。原创 BGM《窗边留座 / Window Seat》。Blender 源文件是唯一事实来源，网页使用导出的 GLB；79,527 个三角面。可点击抽屉、风扇、电话、台灯、地球仪、百叶窗等；可切换黄昏、深夜等时刻。Windows 便携版 EXE 双击即运行。
- 星标 29，无协议声明，2026-09-06 创建。
- 效果图：
- ![Lofi Room 主视觉](https://raw.githubusercontent.com/ACKEYTLC/lofi-room_by_Astra/main/docs/final-desktop-detail.png)
- ![黄昏房间](https://raw.githubusercontent.com/ACKEYTLC/lofi-room_by_Astra/main/blender/renders/phase3-web-dusk.png)
- ![深夜房间](https://raw.githubusercontent.com/ACKEYTLC/lofi-room_by_Astra/main/blender/renders/phase3-web-night.png)

### 5. larktun-monitor（云雀通房屋场景与宣传片工程）

- 项目地址：https://github.com/OwnDing/larktun-monitor
- 介绍：云雀通房屋场景与 40 秒竖屏宣传片工程。影片制作分支为 `film/v1`。`Larktun_Home.blend` 是保留的房屋源工程；影片改动位于 `Larktun_Film.blend`。注意：这是一个房屋场景加宣传片制作工程，不是一个能打开玩的 3D 房间或工具。
- 星标 28，无协议声明，默认分支 film/v1，2026-09-12 创建。
- 效果图：README 里没有图片。

## 三、家居 / 3D 设计工具：浏览器里设计房子

### 6. OpenHome3D

- 项目地址：https://github.com/yuyou-dev/OpenHome3D
- 介绍：卡通风格 3D 家居设计器，完全在浏览器里运行：程序化布局、赛璐璐卡通渲染、337 个 CC0 家具模型，不用后端、不用 API key。从一室、两室户型起步，布局引擎自动布置家具，再自由编辑房间、门窗与家具。本地 Codex CLI 可做两件事：读平面图生成房间、把卡通场景重绘成写实、电影、动漫等风格。Bilibili Toy 传送门：https://www.bilibili.com/toy/home3d/index.html
- 在线试用：https://yuyou-dev.github.io/OpenHome3D/
- 星标 200，MIT 协议，TypeScript，2026-08-03 创建。
- 效果图：
- ![可编辑的卡通房间](https://raw.githubusercontent.com/yuyou-dev/OpenHome3D/main/docs/screenshot-main.png)
- ![同一场景的 AI 写实重绘](https://raw.githubusercontent.com/yuyou-dev/OpenHome3D/main/docs/ai-repaint-photoreal.webp)
- ![家具浏览器](https://raw.githubusercontent.com/yuyou-dev/OpenHome3D/main/docs/screenshot-browser.png)

### 7. MLSharp-3D-Maker-by-GemosDodo

- 项目地址：https://huggingface.co/GemosDodo/MLSharp-3D-Maker-by-GemosDodo/blob/main/MLSharp-3D-Maker-by-GemosDodo.zip
- 介绍：Hugging Face 上的一个 3D 制作工具下载包。仓库页面无功能介绍，README 只有 Apache-2.0 声明；仓库里只有一个 zip 下载包。功能以 zip 内实际内容为准，此处不编造。
- 28 likes，Apache-2.0，2026-01-14 创建。
- 效果图：无。

## 四、顺带：开发者工作台（不是 3D 房间，是机房式项目管理）

### 8. workstation-OPC（开发者工作台）

- 项目地址：https://github.com/cyberdaddyleo/workstation-OPC
- 介绍：面向独立开发者与一人公司的本地个人工作台，集中管理项目入口、收支、迭代任务、资料证书和 AI 助手。单文件 HTML，打开即用；个人免费，商用需授权。手上的项目放进一间「机房」：多端项目是服务器机柜，PC 端项目是电脑，手机端项目是手机；收入、成本、利润按项目自动汇总，证书和资料拖进来就收好，到期前会提醒。
- 在线试用：https://cyberdaddyleo.github.io/workstation-OPC/
- 星标 58，协议未声明，HTML，2026-10-30 创建。
- 效果图：
- ![机房](https://raw.githubusercontent.com/cyberdaddyleo/workstation-OPC/main/screenshots/studio.png)
- ![收支](https://raw.githubusercontent.com/cyberdaddyleo/workstation-OPC/main/screenshots/studio-revenue.png)

## 五、照片转 3D 房间技能 photo-to-3d-room（RedSkill 商店，编号 12355554）

- 技能：RedSkill 商店技能 12355554，名 photo-to-3d-room，v1.1.0。输入一张室内照片，生成可进入、旋转和点击物件的真实三维房间网页；内含 React Three Fiber 模板、四季时段切换。商店（redskill 0.1.0）与技能均已安装到本机。
- 如实记录：装好的技能包缺核心文件（没有脚手架脚本与模板源码），按文档跑不起来，商店里也找不到完整版；已改按该技能自己的规范（SKILL.md 与适配、验收文档），用用户的微缩小屋全景图加 6 张分区特写加小人三视图/六态图直接搭了一个页面——六区、小人六态、四季四时段、热点卡片齐全，页面名「照片转三维房间」。
- 验收状态：自动验收未通过（审计抓取超时）；上一版探针曾实测加载成功、零控制台错误；用户 2026-11-27 手机实拍确认页面正常显示（见下图结果图）。夜晚变暗一项本次截图未验（图中为正午），待后续再验。



### 结果图（手机实拍，2026-11-27）

![手机实拍：已进入小屋](06-photo-3droom-result.jpg)

用户手机实拍确认：页面正常打开，已进入小屋；小人（橘色绒球帽）站在书桌前；数字热点 1、3、4 可见；季节（春）与时段（正午）切换器、六态切换（专注工作选中）均正常显示。

## 六、2026-11-28 追加：抖音评论区再发现的两条

来源：用户 2026-11-28 发来的两张抖音评论区截图，要求计入本篇。以下要点已经 Steam 商店页与 GitHub 仓库核实；评论区里没核实到的说法单独标注，不当作已核实记录。

### 9. gogh：虚拟形象与专注（Steam 商业游戏，非开源）

- Steam 地址：https://store.steampowered.com/app/3213850/gogh_Focus_with_Your_Avatar
- 基本信息：《gogh: 虚拟形象与专注》（gogh: Focus with Your Avatar），开发者 / 发行商均为 ambr，2025 年 4 月 30 日发行。注意：这是 Steam 上的商业游戏，不是开源项目。
- 玩法：把角色创建、房间建造与效率工具结合在一起的多人陪伴沙盒。
- 捏角色：自由定制虚拟形象，可改发型、服装与配色。
- 建房间：自由建造自己的房间，摆放家具与装饰、调整颜色，还能把自己的图片与 GIF 放进房间里展示。
- 多人自习室：支持最多 16 人一起待在虚拟空间里各自专注，互相陪伴。
- 效率工具：内置番茄钟、待办事项与白噪音，配合专注场景使用。
- 桌面陪伴：有桌面迷你窗口模式，角色可以常驻桌面陪着你。
- 其他：支持面部追踪；可通过创意工坊分享自己搭建的空间。
- 来源备注：抖音评论里有人说这游戏「还可以做饭、骑小电驴」，这是评论者的说法，未在 Steam 介绍中核实，此处只作备注，不算已核实功能。

### 10. littlecity.io：开源微型手绘城市建造游戏

- GitHub：https://github.com/yaoderek/littlecity.io
- 在线玩：https://littlecity.io （浏览器直接打开就能玩，手机也能玩，不用安装）
- 基本信息：作者 Derek Yao，MIT 协议，仓库 2026-11-21 创建。
- 玩法：微型手绘风城市建造游戏。只要放下几个方块，就会慢慢长成一座小镇，居民随之搬进来生活。
- 内容量：有 80 多种特殊建筑和事件可以发现、解锁。
- 破坏与重建：可以用核弹、UFO 摧毁建筑，然后再重新建起来。
- 技术特点：TypeScript + Three.js 实现；项目里没有美术资源文件，画面里所有线条都是代码画出来的。
- 本地运行：需要 Node 22.12+，`git clone` 仓库后 `npm install`，再 `npm run dev` 即可本地跑起来。
