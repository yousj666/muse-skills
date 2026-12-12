---
name: vibe-motion-design
description: Vibe Coding 动效与组件资源总汇：MotionSites（灵感/模板）、React Bits 与 Magic UI、Aceternity（现成动效组件）、GSAP + ScrollTrigger（滚动与时间线）、Anime.js（轻量 DOM/SVG 动画）、Motion（React 声明式动画）、Lenis（平滑滚动）、Three.js/R3F（3D）、Lottie（动画资产）、shadcn/ui + Tailwind（底座）。写网页/App 界面、落地页、动效页面时先查本 skill 选型，再动手写。
---

# Vibe Motion Design — 动效与组件资源总汇

用户 2026-11-03 亲订：以后 Vibe Coding 的设计与动效，优先从下面这些地方取材与拼装——MotionSites、React-Bits、GSAP Skills、Anime.js，并扩展了更多同类资源。与既有设计 skill 的分工：

- `local-frontend-design` / `local-taste-skill` / baoyu-design：定视觉方向与品味。
- `local-avoid-ai-design`（去 AI 味）：交付前审计，紫渐变、Inter、三卡片居中 hero 等套路一律不过关。
- **本 skill**：管「动效和现成组件从哪来、怎么选、怎么拼」。

## 资源总表

### 用户点名的四个
1. **MotionSites**（motionsites.ai）——动效网站灵感库/模板与提示词参考。动手前先在这里找 1–2 个参考，定下页面的动效基调（节奏、滚动叙事方式、转场风格），不要凭空想动效。
2. **React Bits**（reactbits.dev）——React 动效组件库（文字动画、背景、交互元素、WebGL 效果），依赖少、复制源码进项目改。适合落地页、产品页的点睛组件。
3. **GSAP + GSAP Skills**（gsap.com；GitHub 上的 gsap skills）——时间线与滚动驱动动画的王牌：ScrollTrigger 做滚动叙事、视差、钉住分段；GSAP 现已全免费（含原 Club 插件 SplitText、MorphSVG 等）。复杂动效、长滚动页面首选。
4. **Anime.js**（animejs.com，v4）——轻量模块化动画库，DOM/SVG/时间线都行，按需引模块。适合非 React 页面、嵌入式小页面、图标与微交互，不想引入大引擎时用它。

### 追加资源（同生态、可直接拼）
5. **Magic UI**（magicui.design）——150+ Tailwind + Motion 动效组件（光束边框、闪光按钮、文字揭示等），与 shadcn/ui 同生态，shadcn CLI 可拉。
6. **Motion**（motion.dev，原 Framer Motion）——React 声明式动画默认选择：状态切换、布局动画、手势。React 项目里不用 GSAP 的那部分动效归它。
7. **Lenis**（GitHub: darkroomengineering/lenis）——平滑滚动。配 GSAP ScrollTrigger 是当前滚动叙事的标准组合；单独用也能立刻提升页面质感。
8. **Aceternity UI**（ui.aceternity.com）——视觉冲击力强的落地页组件（聚光灯、3D 卡片、星空背景等），复制改，适合需要「哇」一下的页面。
9. **Three.js / React Three Fiber**——需要真 3D/WebGL 场景时才上；背景级的 WebGL 效果优先用 React Bits 的现成组件，别为一个背景手写 Three。
10. **Lottie**（lottiefiles.com / lottie-web、dotLottie）——设计师动画资产：加载动画、图标动效、空状态插画动起来。
11. **shadcn/ui + Tailwind CSS**——基础组件与样式底座默认组合；Magic UI、React Bits 的组件大多按这套约定写，拼装摩擦最小。

## 选型速查

| 场景 | 首选 |
|---|---|
| 滚动叙事 / 长页面 / 视差钉住 | GSAP ScrollTrigger + Lenis |
| React 页面里的状态/布局动画 | Motion |
| 落地页点睛组件（文字、背景、按钮） | React Bits / Magic UI / Aceternity 抄改 |
| 轻量页面、非 React、SVG 动画 | Anime.js |
| 灵感与动效基调 | 先看 MotionSites |
| 3D 场景 | React Three Fiber（背景效果先找 React Bits） |
| 图标/插画级动效 | Lottie |
| 基础组件底座 | shadcn/ui + Tailwind |

## 拼装铁律

1. **一个项目只选一个主动效引擎**：GSAP、Motion、Anime.js 三选一做时间线主力，其余只做组件内自带动画；三套引擎混着写必乱。
2. **组件是抄来改的，不是堆的**：React Bits / Magic UI / Aceternity 的组件进项目后必须统一改成本项目的颜色、字体、间距与圆角，服从已定的设计方向；原样堆砌 = 一眼 AI 味。
3. **先定基调再写码**：先在 MotionSites 找参考、定动效节奏，再动手；批准过的界面稿仍是合同，动效不得改掉已批准的布局与信息结构。
4. **性能底线**：只动 `transform` / `opacity`；重型 WebGL 背景在移动端降级或关掉；尊重 `prefers-reduced-motion`；首屏不被动画堵住（内容先出、动画随后）。
5. **交付前过一遍 `local-avoid-ai-design`**：动效再炫，紫渐变、玻璃拟态滥用、无意义的数字装饰照样打回。

## 安装速查

```bash
npm i gsap            # 含 ScrollTrigger 等全部插件（已免费）
npm i animejs         # v4，按需 import { animate, createTimeline } from 'animejs'
npm i motion          # React 声明式动画
npm i lenis           # 平滑滚动
# React Bits / Magic UI / Aceternity：官网复制组件源码进项目（Magic UI 也可走 shadcn CLI）
npx shadcn@latest add <magicui-component-url>
```

## 用户口径衔接

- yousj.cc 的任何新页面：页脚必须带备案号「闽ICP备2024081644号-2」与联系邮箱 yousj@yousj.cc。
- 公网页面不得写用户基础设施细节。
- 用户偏好：宁可简单顺滑，不要炫技炫到卡、到难用。

## 液态玻璃 Liquid Glass（2026-12-12 用户亲订，做页面必上）

用户口径：**以后做页面，液态玻璃都要弄上**——顶栏、按钮、卡片、弹窗、底栏默认液态玻璃质感，不做平涂死板面。已实证部署在 yousj.cc 首页（2026-12-12，悬浮药丸顶栏 + 导航液滴回弹）。

### 网页 CSS 配方（直接抄改）
```css
.glass{
  background:linear-gradient(180deg,rgba(255,255,255,.16),rgba(255,255,255,.03) 45%,rgba(255,255,255,0) 70%),
             linear-gradient(180deg,rgba(38,34,20,.42),rgba(15,13,8,.5));
  backdrop-filter:blur(22px) saturate(1.9) brightness(1.12);
  -webkit-backdrop-filter:blur(22px) saturate(1.9) brightness(1.12);
  border:1px solid rgba(255,255,255,.28);
  border-radius:999px; /* 卡片用 20-28px */
  box-shadow:0 18px 44px rgba(0,0,0,.5),
    inset 0 1px 0 rgba(255,255,255,.55),   /* 顶部高光边 */
    inset 0 -1px 0 rgba(255,255,255,.14),
    inset 1px 0 0 rgba(255,255,255,.18),
    inset -1px 0 0 rgba(255,255,255,.1);
}
/* 液滴交互：悬停放大回弹、按下压缩 */
.glass a{transition:all .35s cubic-bezier(.34,1.56,.64,1)}
.glass a:hover{background:linear-gradient(180deg,rgba(255,255,255,.28),rgba(255,255,255,.08));
  box-shadow:inset 0 1px 0 rgba(255,255,255,.6),0 6px 18px rgba(0,0,0,.35);
  transform:translateY(-1px) scale(1.04)}
.glass a:active{transform:scale(.96)}
```
要点：玻璃下面必须有真实内容/背景透出来才成立（纯色平底上别硬套）；高光边靠 inset 阴影四边分开给；模糊 18-22px + saturate 1.7-1.9 + brightness 1.08-1.12；深色站底色压暗、浅色站反过来。移动端 backdrop-filter 贵，大面积玻璃控制在顶栏/底栏/弹窗，卡片群慎用全屏模糊。

### 安卓 / 微信侧参考（GitHub 开源，免费）
- 微信/QQ 底栏液态玻璃 LSPosed 模块：https://github.com/liuran001/wechat-liquidglass （libxposed API 102，AGSL 折射+液滴拖拽；2026-09-27 更新到 0.2.3）。同类效果有人套壳收费卖（如「轻透 QingTou」5 元多），一律用开源版，不花钱。
- 做安卓界面要液态玻璃：参考其单 pass AGSL 透镜管线（SDF 折射、边缘色散、弹簧液滴参数），参数表在该仓库 README。

## UI Beauty Atlas 交互图谱（2026-12-12 用户发图亲订）

用户口径：以后做页面要看着这套图谱，**有需要用到的交互，就要用它**——按场景挑对应模式和提示词落地，不要做死板静态页。来源图：用户 2026-12-12 发的 UI BEAUTY ATLAS 02–07 页截图（存 workspace/user/files/13411–13416）。

### 02 按钮与导航 BUTTONS & NAVIGATION
- 分栏切换器 Segmented Switcher：白色滑块平滑切换选项。提示词：点击后白色滑块用 300ms ease 滑动到新位置，圆角 12px，柔和投影，选中项字重加粗。
- 吸附按键 Attractive Button：光标靠近时按钮轻微跟随。提示词：光标 enter 时向指针方向位移 8px，220ms spring 缓动，离开回弹；图标发光晕，支持键盘聚焦。
- 缩放程序坞 Zoom Dock：光标 proximity 自动放大图标，macOS 般流畅。提示词：光标 x 位置映射邻近图标 scale 1→1.4，跟随鼠标平滑过渡，弹出 hover 名称提示气泡。
- 浮动标签栏 Floating Navigation：半透明毛玻璃导航悬浮于内容之上（与液态玻璃章节叠用）。提示词：底部居中胶囊，毛玻璃 backdrop-blur 20px，中间凸起主按钮，选中项图标+文字高亮，微上滑出现。

### 03 卡片与容器 CARDS & CONTAINERS
- 立体倾斜卡 3D Perspective Card：跟随光标轻微倾斜，高光流转。提示词：按光标位置 rotateX/rotateY ±10°，跟随平滑 lerp，叠加随光照移动的渐变高光层，离开复位。
- 卡片形变 Morphing Card：小卡片原地生长为详情弹层。提示词：以源卡片为锚点用 FLIP 动画放大到居中弹层，圆角/阴影同步过渡，背景加毛玻璃遮罩，返回原路收回。
- 焦点卡片 Focus Card：当前卡片放大聚焦、两侧弱化退后。提示词：当前卡片 scale 1、两侧 scale .86 且透明度 .6，Z 轴层叠，切换 500ms ease，中间卡投影加深突出。
- 延展卡片 Extendable Card：点击平滑展开更多内容。提示词：点击后高度 auto→expanded 300ms ease，内容 fade+slide 淡入，箭头旋转 180°，可手风琴互斥展开。

### 04 菜单与浮层 MENUS & OVERLAYS
- 自适应浮层 Adaptive Popover：锚定触发元素自动定位，带箭头指回来源。提示词：相对触发器自动计算位置并避让边界，带指向箭头，开关切换即时生效，滚动时跟随或自动关闭。
- 延展工具栏 Expanding Toolbar：点主按钮向上展开二级操作。提示词：中心 + 点击后操作以扇形/纵向依次弹起（stagger 40ms），+ 旋转 45°，点外部收回。
- 场景菜单 Contextual Menu：右键就地唤起，破坏性操作用红色区分。提示词：在指针处弹出并自动避让窗口边缘，150ms scale+fade，危险项红色，分隔线分组，点击外部关闭。
- 快捷指令台 Command Bar：一个入口唤起全部操作，键盘即可完成。提示词：⌘K 唤起，顶部搜索实时过滤（模糊匹配），↑↓ 导航高亮、↵ 执行，弹出 200ms 缩放淡入+毛玻璃遮罩。

### 05 图片与内容 MEDIA & CONTENT
- 悬停速览 Hover Preview：悬停列表项即在大图区预览。提示词：hover 列表项时大图区交叉淡入对应图片与信息，200ms crossfade，选中项高亮，键盘 focus 同样触发。
- 对照滑块 Comparison Slider：拖动分割线对比前后效果。提示词：两张图裁切重叠，拖动中央手柄实时改变 clip 宽度，手柄支持鼠标/触摸拖拽，加 subtle 阴影分隔。
- 连贯元素转场 Connected Transition：缩略图放大为详情主图，元素「飞」过去。提示词：用 View Transition / FLIP 让缩略图位移放大到详情位，位置尺寸连续插值，其余内容淡入淡出。
- 滑动图廊 Swipe Gallery：横向拖拽自由浏览，露出下一张暗示可继续探索。提示词：横向 overflow 滚动 + 鼠标拖拽惯性，卡片露出下一张边缘提示可滑动，配进度指示与左右箭头。

### 06 数据与反馈 DATA & FEEDBACK
- 进度演进 Progress Flow：把长任务拆成阶段，清晰展示「现在到哪了、还要多久」。提示词：进度条平滑增长至百分比，步骤节点 done/doing/wait 三态各异，doing 加脉冲发光，显示各阶段耗时。
- 层叠提示 Notification Stack：多条反馈层叠排列，状态分色。提示词：新 toast 从顶部滑入，多条纵向层叠，成功/信息/失败分绿蓝红色，可自动消失或手动关闭，支持重试操作。
- 递增计数 Counting Animation：数字滚动递增、柱状图依次生长。提示词：数值用 easeOut 计数动画从 0 滚到目标，柱状图按序 stagger 生长，涨用绿、跌用红，prefers-reduced-motion 降级。
- 占位骨架 Placeholder Screen：用结构轮廓代替空白。提示词：按真实内容结构绘制灰色占位块，shimmer 流光 1.4s 循环，加载完成后交叉淡入真实内容，圆角与布局一致。

### 07 工作区 WORKSPACE
- 批量圈选 Range Selection：拖拽框选或点选多个项目。提示词：拖拽生成虚线选框，与选框相交的卡片批量高亮勾选，Shift 点选追加，顶部显示已选数量与批量操作栏。
- 重排网格 Reorderable Grid：按住卡片拖动重排，占位提示目标位置。提示词：按住手柄拖起卡片 scale 1.05+投影加深，其余项平滑让位，目标位置显示占位框，松手落位并保存顺序。
- 就地编辑 In-Place Editing：双击名称就地编辑，确认即保存。提示词：双击文本转为输入框并自动全选，↵/失焦保存、Esc 取消，保存后轻微成功反馈，编辑态加圆角描边高亮。
- 弹性面板 Flexible Panels：拖动分隔条自由调整宽度。提示词：拖动分隔条实时改变两侧 flex 宽度，光标 col-resize，设定最小/最大宽度，双击分隔条复位默认比例。

## 性能优化铁律（2026-12-12 用户亲订）

以后写的页面都要做性能优化，不然一卡一卡的。液态玻璃和交互再好看，卡顿一律打回：
- 只动 transform/opacity；动画用 rAF 节流，pointermove 不直接写样式风暴（合并到一帧）。
- backdrop-filter 是最贵的效果：只给顶栏/底栏/弹窗/少量卡片，大面积和长列表禁用；移动端降模糊半径或关掉。
- 图片压缩+合适尺寸+懒加载；字体子集化/系统字体优先；JS 按需加载、不阻塞首屏。
- 长列表虚拟滚动或分页；滚动监听 passive + 节流；尊重 prefers-reduced-motion。
- 交付前自测：低端机/节流 CPU 下滚动和动画不掉帧，首屏内容先出、动画随后。
