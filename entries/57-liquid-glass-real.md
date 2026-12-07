# 液态玻璃真折射组件（bilalgursen/liquid-glass 真包）

- 段位：第 10 段 完整案例与模式（真包案例，与条目 14 同例）
- 状态：待试（trial）
- 一句话结论：这是库里第一套「真折射」玻璃——不是 CSS 近似：开源包 bilalgursen/liquid-glass 的 WebGL2 引擎实时拍下控件背后的画面、在透镜里按光学参数弯折再画回来，按钮按下去会膨胀、滑杆拇指张成透镜把轨道掰弯、标签透镜滑过之处字和色块被放大扭曲。组件文件按作者规矩逐字节复制、永不改，只用文档化 props 定制。
- 效果图：[assets/liquid-glass-real.png](../assets/liquid-glass-real.png)（成品演示实拍：分镜制作台场景里按住「画面亮度」滑杆——拇指已张成宽透镜，透镜内的蓝色填充轨与灰轨被明显弯折放大；上方照片头图、玻璃卡、标签透镜、蓝色玻璃钮同框）
- 拆解数值：
  - 引擎原理（真家伙，与条目 24/53–56 的 CSS 近似根本不同）：每个玻璃件是一块 WebGL2 透镜——引擎用快照管线把控件背后的 DOM 画面（颜色、渐变、图片、文字、视频均可）拍成纹理，按折射轮廓在边缘弯折采样，再叠 tint、镜面高光与投影合成；快照只在背景变化时重拍，静止零开销（Free at rest）。演示里照片头图就是被快照折射的真图片（同源图片可安全绘制）
  - 作者铁律（仓库 AGENTS.md 与 skills/liquid-glass/SKILL.md，照办）：组件源文件逐字节复制使用、永不修改，只能通过文档化 props、className 与 CSS 变量 `--glass-tint` 定制；不许自写 shader、不许移植引擎、不许改组件标识符；本地副本在 `vendor/liquid-glass/`（克隆原仓）与 `build/lg57/`（构建工程，组件原样复制、只写自有场景代码）
  - 依赖口径（按 README/SKILL 标注）：引擎本体零依赖；GlassButton、GlassBadge、GlassActionButton、GlassSlideToConfirm 四件无 UI SDK 依赖；其余组件与 controls（RangeSlider / Switch / Checkbox）依赖 `@ui-sdk/core`＋`@ui-sdk/react`（beta，两包须同版本精确锁定，本次锁定 0.1.0-beta.13）；栈为 React 19＋Tailwind CSS v4，依赖全装项目本地 node_modules（44 个包），无全局安装
  - 本条选用的 6 件（场景需要什么用什么）：GlassButton（Press——按下透镜膨胀、高光增强，clear 与 tinted 两档，tinted 以主蓝 #1B7CF5 作 --glass-tint）、GlassTabs（Travel——透镜在标签间滑移、滑过处内容被放大弯折）、GlassCard（Hold——边缘把背后色块弯折）、RangeSlider（Slide——按住拇指张成透镜、弯折轨道，moon→sun / 音量两根，数值真驱动照片压暗层）、Switch（Flip——通知 / 自动备份两枚）、GlassSlideToConfirm（Drag——拇指变清玻璃、蓝色填充拉出黏性颈，滑满触发真异步发布：解码关键帧后状态行翻「已发布」）
  - 未选用的 13 件及原因：GlassLayer / GlassPanel / GlassSheet / GlassDialog / GlassPopover / GlassMenu / GlassDock / GlassToolbar / GlassToast / GlassIconButton / GlassActionButton / GlassBadge / Checkbox——一个场景装不下整套浮层体系（Sheet/Dialog/Menu/Dock/Toast 与本场景无关），Checkbox 与 Switch 在设置区功能重叠；不是装不上（依赖已全装并验证 controls 渲染器可用），是场景取舍，日后有对应场景再按同法引入
  - 本体场景（真产品场景，背景必须有细节折射才看得出）：736px 宽「雁回关 · 雪桥对决」分镜制作台——真照片头图（山湖照片，带标题排版）＋浅色分层底（大字水印、蓝/橙色块）＋GlassTabs（今日/本周/本月/全片，完成数 6/38/121/214 真切换）＋GlassCard 正在播放卡（照片缩略＋进度）＋双 GlassButton＋双滑杆＋双开关＋滑动确认发布条＋底部小字 credits；舞台内只有产品界面该有的字
  - 引擎参数口径（组件内建、文档标注，本条未改）：Slider 光学 refraction 37 / dispersion 0.12 / rimIntensity 0.55 量级、按压弹簧 speed 16 · bounce 0.4 量级——与条目 53–56 引用的 Liquid Glass UI 文档同源（该仓库即文档站源码工程）
  - 空间内嵌方式（照条目 14 先例）：真包组件＋自有场景用 Vite lib 模式打成单个 IIFE bundle（约 554KB，CSS 折进 JS 注入），挂空间 assets 以普通 script 引入，暴露 `LiquidGlass57.mount(el, {photoUrl})`；空间演示构建器挂载真 React 渲染，未走 iframe 退路
  - 帧率（如实测）：独立页无头 Chromium（SwiftShader 软件 WebGL2、DSF1、场景 736×1084）——静止 60fps、滑杆拖动期 120fps（该 harness 刷新率 120Hz）、最差帧 16.8ms、无控制台错误；这是软件渲染参考数，真机 GPU 未实测，手感与帧率以真机为准
  - 静止态口径（别误判）：GlassTabs 透镜与 GlassSlideToConfirm 按官方设计静止时呈磨砂白、动起来才变清玻璃弯折背景——静止截图看不出折射，必须看拖动/滑移进行态（效果图即进行态实拍）
- 动效：全部动效来自真包引擎本身（弹簧物理＋WebGL2 透镜），场景层只接状态：标签切换换完成数、亮度杆拖动照片实时变亮/压暗、预览钮播放/暂停互换、滑动确认走完发布状态翻行；演示里没有任何 CSS 仿制玻璃
- 来源：GitHub 仓库 https://github.com/bilalgursen/liquid-glass （MIT 开源，作者 bilalgursen；即 liquidglass.onemorethink.dev 文档站的源码工程），用户挑中 2026-12-07 并拍板「用真包建第 57 条」；组件文件按其 AGENTS.md / SKILL.md 规矩逐字节复制使用
- 适用项目：需要真折射玻璃质感的关键浮件（Pack / 导演台的重点操作区、发布确认、媒体控制条）；整页铺开要掂量性能与包体（单 bundle 约 554KB），正文阅读区仍禁用玻璃（条目 24 纪律）
