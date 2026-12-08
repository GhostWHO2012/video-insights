# 《Saltmere 落地页教程》翻译参考（2026-12-07 按链接重新整理）

- 原帖：https://x.com/MengTo/status/2128485987714244793（作者 Meng To）
- 这次 X 页面抓不到（网站禁止抓取），帖子原文没读到。下面按本地视频字幕整理，专名用 Meng To 的 GitHub Skills 仓库、ThreeUI 页面和 OpenAI 官网核对过。
- 旧参考是另一期《41 分钟 Astra + Three.js + Codex 教程》的（DiffUI、cardgame / renaissance 网站在本片都没出现），旧文件改名为“翻译参考（旧，与视频不符）.md”留底。

## 作者
Meng To：设计师兼开发者，DesignCode（设计课程平台）创始人，ThreeUI（开源 Three.js 组件、着色器和落地页库，threeui.com）作者；在 GitHub 开源大量 agent Skill（MengTo/Skills）。

## 内容主线（约 31 分钟）
- 做的是虚构海岸观测站 Saltmere 的 3D 落地页：3D 观测仪器、会化成粒子的纸鹤和纸伞、可交互的地形图。
  Meng To 在 GitHub 上写：30 分钟有了可用原型，成品用了四天、约 20 小时 agent 时间；片中说约 250 条提示词、一个对话。
- 四步法：① 概念图（先出图，再写代码）② 首屏主体（把一个物体做到位）③ 逐层打磨（一次一句短指令）④ 让 agent 自己做图片和视频。
- 后半段：Claude Code 通过 Higgsfield MCP 做新区块“水上一日”（A Day on the Water）：GPT Image 出静帧，Seedance 做 5 秒循环视频。
- 页面本体是在 Codex 里用 GPT-6.2 Astra 做的；有一位 OpenAI 联合创始人转发过这个页面（片中没点名）。
- 赞助：Mobbin（真实产品设计案例库，有 Claude 连接器）。结尾推 designcode.io 完整课程和黑五折扣。

## 已核实的专名
| 原文 | 说明 / 译法 |
|---|---|
| Saltmere | 页面名，保留英文 |
| Seedream 5.0 Pro / Seedream 5.5 | 字节的图像模型。概念图用 5.0 Pro，透明 PNG 图层用 5.5（GitHub 上 Folvra 项目同样写法），两个版本都对 |
| Higgsfield | Higgsfield（AI 平台），图像/视频模型聚合平台，有 Claude 用的 MCP |
| GPT Image / Seedance | 图像模型 / 视频生成模型 |
| GPT-6.2 Astra | OpenAI 的模型，在 Codex 和 ChatGPT 里可用；写法带连字符 |
| Codex | Codex（AI 编程工具） |
| Fable 5.2 / Opus 5.5 | Claude 的模型，片中一个当协调者，一个跑子任务 |
| ThreeUI | ThreeUI（Three.js 组件库） |
| mesh3d.gallery | 3D / WebGL 网站合集（字幕原来识别成 Mesh 3D Gallery） |
| Collect UI、Dribbble、Recent.design、Awwwards、Mobbin | 灵感网站，保留原名 |
| Divan Raj | 产品设计师（Dribbble / Behance 主页） |
| Hover Particle Dissolve、3D Feature Objects、Interactive Topography、Gradient Border Flashlight | Saltmere 开源的四个 Skill：悬停粒子消散、功能区的 3D 物体、交互式地形图、带手电筒光的渐变边框 |

## 没查到、照原话保留
- Bilal Gurshan（开源 React 液态玻璃的作者）拼写
- press shader（译“按压着色器”）、Studio Glass、Silva（ThreeUI 模板名）、Tide Range（页面卡片名）

## 术语
| 原文 | 译法 |
|---|---|
| landing page | 落地页 |
| hero / hero object | 首屏 / 首屏主体 |
| concepts | 概念图 |
| layers（第三步） | 逐层打磨 |
| prompt / note | 提示词 / 短指令 |
| skill | Skill（技能指令） |
| agent | agent（智能体） |
| connector / MCP | 连接器 / MCP（模型上下文协议） |
| procedural | 程序化生成 |
| shader | 着色器 |
| god rays | god rays（丁达尔光束） |
| liquid glass | 液态玻璃 |
| border gradient | 渐变边框 |
| credits | 积分 |
| vibe coding | 保留英文 |

## 来源
- GitHub MengTo/Skills：Saltmere 介绍、四个开源 Skill、Seedream 5.0 Pro / 5.5 用法
- 21st.dev / threeui.com：ThreeUI 介绍
- OpenAI《Introducing GPT-6.2 Astra and Sol》
- mesh3d.gallery 介绍页、Divan Raj 的 Dribbble / Behance
