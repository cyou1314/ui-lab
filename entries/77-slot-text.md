# 滚轮文字（每字自己的滚轮）

- 段位：第 7 段 动效与交互（状态点动效 · 数值/文案滚动），关联条目 64 滚动数字下载按钮、75 解码文字
- 状态：待试（trial）
- 一句话结论：文案变化不是淡入也不是打字机——每个字有自己的老虎机滚轮，旧字滚出、新字滚入，数值与状态变化被做成可看的机械动作。
- 效果图：[assets/slot-text.png](../assets/slot-text.png)（成品实拍：数据卡大数字与状态标签滚轮中途）
- 拆解数值：
  - 真包：slot-text（MIT，npm `slot-text`，零依赖、纯 CSS transform、vanilla/React/Vue 同核，npm 包元数据 author Daniel Belyi、仓库 Danilaa1/slot-text，站点 textmotion.dev；与原帖作者 @dwhitedesign 并记不混同）——空间内嵌真包真渲染并引入其 style.css，不手画仿品；版本以空间 package 锁定为准
  - 本体场景：数据指标卡（浅色分层底、卡面白、发丝线），大数字（照原帖 12,480 量级）＋状态标签（Copy→Copied 一类）＋按钮文案三处同场；舞台外小条切数值/状态触发滚动
  - 机制（原帖＋包文档核对）：每字一个裁剪格，旧字与新字纵列，transform 纵滚到位；variant（Words/Numbers/Status）、direction（Up/Down）、stagger、duration、spring（Default/Smooth/Snappy/Bouncy）可调；中断安全、快速连改不排队不撕裂
  - 数值（建议）：数字 stagger 约 35ms/位、时长约 450ms、Snappy 弹簧；标签 stagger 约 25ms/字；等宽数字防宽度跳
  - 与 64 分工：64 是下载按钮三位百分比 odometer 专用三态；本条是通用文案/数值滚轮原语，64 可视为其特例应用
  - 与 75 分工：75 乱码解码是信息显形；本条新旧替换是机械滚动
  - 减动效：直接换文案无滚动（包本身无减动效检查时由外层关动画补齐，正文标注）
  - 无障碍：真文案给 aria-label，滚轮格 aria-hidden
- 动效：切数值/点复制，大数字逐位滚到新值、标签逐字滚成新文案、按钮文案同步滚
- 来源：X @dwhitedesign 帖 https://x.com/dwhitedesign/status/2064751654033928463 ，用户挑中 2026-12-17（12-17 候选 4 号）；真包 slot-text@0.3.4（MIT，github.com/Danilaa1/slot-text / npm slot-text）
- 适用项目：指标数字、状态标签、按钮文案、计数器等短文案原地变化；长句不套
