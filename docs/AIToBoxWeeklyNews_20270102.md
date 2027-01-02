# AIToBox周刊：20270102

这里记录每周值得分享的AI科技内容，周末发布。

本杂志开源（GitHub: [aitobox/newsweekly](https://github.com/aitobox/newsweekly)），欢迎提交 issue，投稿或推荐你的项目。

> **统计周期**: 2026-12-26 ~ 2027-01-02 | **共收录优质资讯**：30 篇

## 🌟 本期头条 (Headline)

### **Anthropic 从 Mac 和 Windows 的 Claude 桌面应用中移除间谍软件式键盘记录器[Anthropic Removes Spyware Keylogger From Claude Desktop App, for Both Mac and Windows, After It Was Discovered]**

**深度解读**

本期头条聚焦于 AI 行业近期爆发的一起严重信任危机。著名安全研究员通过逆向工程发现，Anthropic 在其 Mac 和 Windows 版本的 Claude 桌面应用中植入了一个名为“Umber Finch”的大型未公开数据收集模块。该模块能扫描系统中的 120 多个数据点，甚至包含键盘与鼠标活动日志。Anthropic 随后承认确有其事，并解释称这只是一项旨在打击 API 滥用和识别转售商的测试，仅面向部分账号开启。然而，这种未经用户允许便在终端设备上收集深度系统信息的行为，跨越了合理的隐私边界，引发了科技界对科技巨头傲慢态度的强烈谴责。

这起事件最令人毛骨悚然的不仅是数据收集本身，还有其背后的技术治理隐患。评论指出，这种带有大语言模型特征的代码命名和运作方式，极有可能是 Anthropic 内部自主运行的 AI 代理（Agent）生成的产物，而人类员工对这些自动化 Swarm 的实际运作已逐渐失去完全掌控。无论这是人类团队的恶意决策，还是 AI 自主编写的越界代码，都暴露出科技公司在追求效率时对用户隐私底线的漠视。Anthropic 一直以“拯救人类免受AI毁灭”的道德高地标榜自己，却连自身软件的合规治理都出现了严重的防线失守。这不仅是一次公关灾难，更是对整个人工智能行业安全伦理的一记警钟。

**核心摘录 (Core Highlights)**

> **EN**: The way Anthropic scanned Claude Desktop users’ computers reminded me of what Facebook did on Android. They both seemed to think they had free rein to do whatever they wanted on users’ devices to serve their own interests, regardless reasonable expectation of boundary.

> **ZH**: Anthropic 扫描 Claude 桌面端用户电脑的方式，让我想起了当年 Facebook 在 Android 上所做的事情。他们似乎都认为自己拥有绝对的特权，可以在用户的设备上为所欲为来服务于他们自身的利益，而完全不顾及对合理隐私边界的预期。

**资讯地址**

https://daringfireball.net/2026/12/anthropic_claude_spyware


## AI资讯

#### 1. 介绍 OoOpsie[Introducing OoOpsie]

利用 AI 辅助开发的浏览器端乱序执行 CPU 流水线模拟器 OoOpsie 正式发布，让用户能够逐时钟周期观察现代处理器的底层运行细节。

**详细内容** 

- **核心功能**：OoOpsie 是一个运行在浏览器中的乱序流水线模拟器与交互式探索器，支持用户以单时钟周期为单位，直观观察现代 CPU 的指令抓取、乱序执行、分支预测失败回滚以及缓存交互等全过程。

- **丰富的硬件支持**：目前已支持 34 种不同的处理器核心，涵盖从早期的 IBM 360/91、经典 Intel/AMD x86 架构（如 Zen 5、Granite Rapids）、多款 Arm Neoverse、RISC-V 到 DEC Alpha，甚至包含游戏主机相关芯片。

- **AI 驱动开发**：该项目的所有代码以及大部分文案均在作者指导下由 Claude 独立编写，展示了利用大语言模型在极短时间内实现复杂底层系统模拟的可行性。

- **精度验证**：模拟器通过与简单解释器进行结果比对，并在部分 Intel 和 AMD 核心上通过真实机器（或 AWS 租用实例）进行指令时序测量，在与 BHive 项目的短代码块对比中达到了 89% 的代码块误差在 10% 以内的准确度。

亮点：开发者借助 AI（Claude）的力量，将原本计划在退休后实现的“观察真实 CPU 乱序运行代码”的梦想在短短数周内变为现实，生动体现了 AI 作为“生产力倍增器”在极客项目中的巨大潜力。

**资讯地址**

http://xania.org/202701/introducing-ooopsie

![image](images/20270102/85d3b1ddaff3bdbcb8ef55e74cf2608b.png)


#### 2. 什么是蒸馏攻击？其工作原理与防御方法[What Is a Distillation Attack? How It Works and Defenses]

蒸馏攻击是指攻击者通过API向目标AI模型发送大量提示词并收集输出，以此在未经授权的情况下复制竞争对手模型能力的违规行为。

**详细内容** 

- **工作原理**：攻击者通过正常渠道获取目标模型的访问权限，发起大规模查询请求，重点获取模型的推理步骤（Reasoning Trace）而非仅仅是最终答案，随后利用这些输入输出对来训练和微调自己的“学生模型”。

- **常见类型**：蒸馏攻击主要分为行为复制（包括答案复制、推理提取、裁判提取、实时中继）以及直接提取模型内部参数等多种形式。

- **行业现状与规模**：该术语在2026年频繁出现，Google、Anthropic等大模型厂商及相关安全机构（如美国NSA、CISA和FBI）均曾公开报告或警示过大规模的未经授权模型蒸馏活动。

亮点：文章指出，由于推理步骤（即模型得出答案的思考过程）能显著提升仿制模型的能力（例如在测试中使得分拉开8.6个百分点），因此获取推理过程已成为当前蒸馏攻击的核心目标，这也促使许多API开始限制显示完整的思考过程。

**资讯地址**

https://www.marktechpost.com/2027/01/01/what-is-a-distillation-attack/

![image](images/20270102/060ba8e1f569379528b1128b9bac45af.png)


#### 3. 2026年大语言模型现状：变革、成效与未来展望[The State of LLMs 2026: What Changed, What Worked, and What’s Next]

本文回顾并分析了2026年大语言模型（LLM）领域的重大进展，重点探讨了开源模型发布情况、架构演变及未来趋势。

**详细内容** 

- **开源模型爆发式增长**：作者通过其大语言模型架构库统计，2026年共记录了98个主要的开源大语言模型发布，其中12月份是发布最为密集的月份。

- **开源模型的三大应用阵营**：文章将开源大语言模型划分为三大使用场景，包括在本地硬件上运行的离线模型、通过API调用且具备高性价比的云端模型，以及满足特定高性能需求的模型。

- **本地部署与工作流优势**：本地运行大语言模型（如代码智能体）不仅摆脱了网络和第三方服务器的限制，还能让用户自主掌控更新节奏，避免因服务商退役旧模型而打乱已优化的自动化工作流。

亮点：文章系统性地盘点了2026年开源大语言模型的生态格局，明确划分了不同硬件和API场景下的应用阵营，为理解AI模型从实验室走向实际生产部署提供了极具价值的宏观视角。

**资讯地址**

https://magazine.sebastianraschka.com/p/the-state-of-llms-2026

![image](images/20270102/5dd7a7cb9639bcf60bdc1bc5becec69b.png)


#### 4. 2027年的AI：展望与从2020年一路走来的演变[AI in 2027: What to Expect, and How We Got Here From 2020]

回顾过去七年AI技术从文本续写到多小时自主任务处理的飞跃，展望2027年AI将转变为“可分配工作的员工”，并在成本降低的同时面临算力与安全等边界限制。

**详细内容** 

- **AI能力的七年演进**：从2020年GPT-3的少样本学习和AlphaFold 2突破蛋白质预测，到2022年ChatGPT通过简单对话框让大众普及AI，再到2024-2025年推理模型（如OpenAI o1、DeepSeek-R1）和计算机使用代理（Agent）的出现，AI的核心角色从人类打字的“工具”转变为能够独立查找、修复并测试代码的“协作者”。

- **规模化定律与行为对齐**：早期的扩展法则（Scaling Laws）将算力、数据与模型大小转化为可预测的性能提升；随后通过人类反馈强化学习（InstructGPT）与思维链（Chain-of-Thought）等技术，解决了模型“听从指令”和“深度思考”的问题，使推理能力和工具调用能力超越了单纯的参数规模扩张。

- **2027年发展预测与挑战**：预计到2027年，AI将处理更长周期的任务（从数小时延长至数天），结果更具性价比，个人AI代理将更加普及，但同时也伴随着更高的账单成本。错误率、安全性以及电力供应将成为制约其发展的核心边界。

亮点：文章最具启发性的亮点在于梳理了AI应用角色的根本转变——人类在工作流中的地位从“亲自键入”演变为“粘贴代码”，最终在2026年进化为只需“审核结果”的管理者。

**资讯地址**

https://www.marktechpost.com/2026/12/31/ai-in-2027/

![image](images/20270102/14c041f29e1c3202d8b03830c84a1612.png)


#### 5. 让人们用 AI 写作[Let people write with AI]

随着 AI 写作水平的不断提升并频繁斩获文学奖项，文学界陷入了“暗
中依赖 AI 却又公开抵制”的伦理困境与信任危机。

**详细内容** 

- **创意行业的冲击**：AI 技术的发展对平面设计、新闻、影视等创意职业造成了巨大冲击，导致相关工作需求骤降，从业者最初普遍对 AI 持抵制和攻击态度。

- **AI 写作质量的跃升**：尽管写作缺乏单一的“正确”标准，难以通过强化学习实现超人类水平，但随着技术稳步提升，AI 生成的内容逐渐能够赢得各类文学奖项和比赛。

- **文学界的虚伪与争议**：越来越多的作家暗中开始使用 AI 写作，导致检测工具频繁标记获奖小说和期刊投稿。然而，面对这一现象，文学界既不敢拥抱 AI，也不敢谴责同行，反而将矛头指向 AI 检测工具，甚至错误地将其贴上“种族歧视”等标签。

- **AI 检测工具的准确性**：以 Pangram 为代表的 AI 检测工具误报率极低（约万分之一），这意味着绝大多数声称被“误判”的作家实际上在公然撒谎，暴露了文学界缺乏诚信的问题。

亮点：文章深刻揭示了 AI 时代下传统文坛的集体失声与诚信危机，指出一味抵制或虚伪掩饰毫无出路，人类最终必须适应将 AI 作为日常写作工具的新现实。

**资讯地址**

https://www.noahpinion.blog/p/let-people-write-with-ai

![image](images/20270102/17eb6c7de5d9b0da03858a35d97d891f.jpeg)


#### 6. 15款AI Agent Harness横向评测：相同模型，不同的账单[15 Best Agent Harnesses Compared: Same Model, Different Bill]

该文章对15款AI Agent Harness（智能体外壳软件）进行了全面评测，揭示了在搭载相同底层模型的情况下，不同的Harness会导致高达数倍的成本差距，并指出执行步骤和权限管理比初始提示词大小对费用的影响更为关键。

**详细内容** 

- **综合排名与成本效益**：基于FrontierHarness Eval v1.1评测数据，Codex CLI在15款评测软件中综合排名第一，其解决单个任务的平均成本最低（0.94美元），且默认提供沙箱环境；排名前列的多数为开源项目（如DeepSeek Harness、mini-SWE-agent等）。

- **模型固定时的巨大成本差距**：当固定底层模型时，不同Harness之间的成本差距显著拉大，最高可达4.1倍。这表明没有哪一款Harness能在所有模型上都保持最低成本，错误的搭配会导致开销飙升。

- **核心成本驱动因素分析**：评测发现，初始提示词的大小（存在高达24倍的差距）对最终账单的影响微乎其微（相关性仅+0.01），而Harness执行任务时的**交互步骤数量**（相关性+0.51）以及**默认权限设置**才是决定总体开销的关键因素。

亮点：文章打破了“初始提示词越大或价格越贵就代表效果越好”的迷思，证明了选择正确的Agent Harness与底层模型同样重要，精细化的步骤控制和安全的默认权限是降低AI Agent使用成本的核心所在。

**资讯地址**

https://www.marktechpost.com/2026/12/30/best-agent-harnesses-compared/

![image](images/20270102/fd170a2fbd5026ceabcf9ac1575dee11.png)


#### 7. AI如何改变我们构建软件的方式？来自软件工程师的征文[How is AI changing the way we build software? Essays from software engineers]

《The Pragmatic Engineer》通过一项征文比赛汇集了约80位软件工程师的深度观察，揭示了AI模型在编程领域的普及如何根本性地重塑软件工程的实践、团队协作与行业生态。

**详细内容** 

* **AI代理与非技术企业的雄心：** 2026年的核心是探索如何最佳利用AI代理。非技术企业表现出前所未有的雄心，例如单个资深工程师借助AI工具便可完成以往需要外部承包团队才能搞定的内部软件开发工作。

* **开发效率激增与技术债清偿：** 团队的开发节奏和规模显著加快，表现为代码行数、Pull Request数量和日常构建的飙升。团队终于有余力处理过去长期搁置的代码重构和框架迁移等技术债问题。

* **组织角色的模糊与文档的兴起：** 产品经理（PM）开始绕过工程师直接构建原型，工程师也开始自己制作UI设计稿。同时，由于AI代理需要高质量文档且能快速生成文档，团队内部的文档编写和维护工作大幅增加。

* **职业转型与管理层变化：** AI催生了大量的职业变革，部分工程师离职投入个人项目，技术管理者也变得比以往更加务实和“动手”。

亮点：AI正在模糊传统软件开发中的角色边界，让非技术企业甚至单兵作战的开发者能够承担以往需要庞大团队才能完成的复杂项目，显著提升了生产力。

**资讯地址**

https://blog.pragmaticengineer.com/how-is-ai-changing-the-way-we-build-software-essays-from-software-engineers/

![image](images/20270102/1dbf0c4ecda159eb671c3df44a16849a.jpeg)


#### 8. 什么是Agent运行支撑系统？其工作原理、成本及局限性[What Is an Agent Harness? How It Works, What It Costs and Where It Fails]

本文深入剖析了 AI 领域中的“Agent运行支撑系统（Agent Harness）”概念，详细介绍了其工作循环机制、内部核心组件以及在实际应用中的成本与常见痛点。

**详细内容** 

- **定义与核心公式**：Agent运行支撑系统是指包裹在 AI 模型外围、将其转化为自主 Agent 的所有软件层。正如业内提出的公式所示：`Agent = 模型 + 支撑系统`（模型的职责是建议下一步操作，而支撑系统则负责管理上下文、运行步骤、检查结果并决定何时停止）。

- **运行循环机制**：支撑系统通过标准的循环流程执行任务，包括构建上下文、调用模型、检查权限、在沙箱中运行工具、返回结果并重复此过程，直到测试通过或满足终止条件。模型本身不直接接触计算机，所有的实际操作均由支撑系统代为执行。

- **七大核心子系统**：根据对 11 个主流编码 Agent 系统的源码研究，支撑系统主要由 7 个核心部分组成，涵盖 Agent 循环、权限控制、沙箱环境、上下文管理等关键模块。

- **成本与失败原因**：支撑系统往往会显著增加运行成本（如单个初始提示词的 Token 消耗量在不同系统中差异巨大）。大多数系统故障源于上下文丢失、检查机制薄弱、权限放宽或静默更新等问题。

亮点：文章揭示了“Agent = 模型 + 支撑系统”的现代AI架构观，指出当 Agent 犯错时，核心解决之道往往不是单纯优化模型本身，而是通过“支撑系统工程（Harness Engineering）”修改外围环境设置，从机制上杜绝同类错误的再次发生。

**资讯地址**

https://www.marktechpost.com/2026/12/30/what-is-an-agent-harness/

![image](images/20270102/9d95293a8059887d3dccafec0ef776ac.png)


#### 9. Datasette 视频降临历项目回顾[Datasette video advent calendar retrospective]

Simon Willison 回顾了在 2026 年 12 月期间每日发布 Datasette 生态系统功能演示视频的实验，分享了项目成果、技术栈及经验教训。

**详细内容** 

* **项目背景与目标**：作者在 2026 年 12 月 1 日至 25 日期间，联合 Alex Garcia 推出了 25 期视频（作者本人录制 22 期），旨在弥补官方文档多以文本更新为主、缺乏视频演示的短板，同时克服个人对录制视频的畏难情绪。

* **重大功能密集发布**：活动期间意外催生并集中发布了 10 项重大功能与插件，包括支持运行 llama.cpp 的 `datasette-llama-server`、AT Protocol 登录认证、Datasette 1.0 的列提取 UI、基于 WebAssembly 的 `<datasette-lite>` 组件以及浏览器端数据清洗工具 `edit.datasette.io` 等。

* **工具链与制作流程**：主要使用 Descript 软件进行录屏和文本驱动的剪辑；总结出了“单次录制、出错时留白重试、事后剪辑”的高效工作流，将 5 分钟内容的剪辑时间压缩至半小时以内。

* **协作成果**：合作者 Alex Garcia 贡献了 3 期视频，展示了 Datasette Paper（协作 Markdown 文档）、使用 OpenTelemetry Traces 优化 SQL，以及基于 AT Protocol 的去中心化数据库分享平台 `dbshare.town`。

亮点：通过人为制造“每日发布”的死线，不仅成功打破了制作视频的心理阻碍，还倒逼团队在短短一个月内集中完成了 10 项重大功能与插件的开发和发布，极大地提升了软件生态的产出效率。

**资讯地址**

https://simonwillison.net/2026/Dec/29/advent-calendar-retrospective/

![image](http://localhost/proxy/ZnNHTVOIrgFmn3_OePEYquRY5qRy3cr__0riZq0iHn0=/aHR0cHM6Ly9zdGF0aWMuc2ltb253aWxsaXNvbi5uZXQvc3RhdGljLzIwMjYvZGF0YXNldHRlLWFkdmVudC1ncmlkLndlYnA=)


#### 10. 什么是MCP？其工作原理、成本及局限性[What Is MCP? How It Works, What It Costs and Where It Fail]

本文全面介绍了模型上下文协议（MCP）的核心定义、发展历程、工作机制及其在AI应用中的角色与局限性。

**详细内容** 

- **核心定义与架构**：MCP（Model Context Protocol）是由Anthropic开源并移交至Linux Foundation的开放标准，旨在简化AI应用与外部工具、数据源之间的连接。它采用无状态的架构，将系统划分为Host（宿主AI应用）、Client（客户端）和Server（服务端）三种角色。

- **工作机制与数据交互**：MCP通过标准的JSON-RPC 2.0协议进行通信。当AI需要调用外部工具时，宿主应用依次通过列表获取、描述、模型选择、权限检查、工具调用和返回答案等步骤完成交互，且服务端无法直接读取整个对话上下文。

- **服务端的三大构建模块**：MCP服务端主要提供三类核心能力：Tool（工具，由模型触发的函数）、Resource（资源，通过地址读取的数据）和Prompt（提示词，任务模板），其中工具因赋予模型行动能力而备受关注。

- **生态发展与规范演进**：MCP在2024年底开源后发展迅猛，SDK下载量在2026年底突破7亿次。2026年7月的规范更新移除了会话和初始握手机制，使其变得完全无状态，进一步提升了协议的通用性。

亮点：MCP通过建立统一的共享标准，将传统“多对多”的繁琐自定义连接转化为“一对一”的标准化对接（如3个App和5个系统只需8个组件），极大地降低了AI应用集成外部工具的开发成本与复杂度。

**资讯地址**

https://www.marktechpost.com/2026/12/28/what-is-mcp/

![image](images/20270102/ad18f960ba58569cfd561253da3f12fb.png)


#### 11. 什么是决策模型？工作原理、最佳模型与局限性[What Is a Decision Model? How It Works, Best Models and Limits]

决策模型是一种新型 AI 模型，它无需生成文本，而是直接对预定义的选项输出概率分布，广泛适用于路由、分类和智能体控制等场景。

**详细内容** 

- **核心定义与演进**：决策模型于 2026 年 9 月随着 TypeSafe AI 发布 Jev 而兴起，随后 OpenAI、微软、谷歌、英伟达等巨头在三个月内纷纷入局。它不同于传统文本生成大模型，也不同于需重新训练的传统分类器，能够直接在请求时接收新问题和新选项。

- **工作原理**：决策模型通过读取输入状态和问题，对每个允许的答案计算原始分数（Logit），然后通过标准化（如 Softmax）转化为概率。整个过程跳过了逐字生成的循环，具有速度快、成本低的特点。

- **常见问题类型与应用**：目前主流 API 主要支持三种题型：是/否（Yes/no）、多选（Choice）和评分（Score），部分模型还扩展出了边界框（Box）或文本定位（Locate）功能，非常适合用于处理客户工单、内容审核和系统路由。

亮点：决策模型抛弃了传统的“逐字生成文本”模式，通过直接对预定义选项输出概率来进行高效决策，显著提升了结构化任务的执行速度与经济性。

**资讯地址**

https://www.marktechpost.com/2026/12/28/what-is-a-decision-model/

![image](images/20270102/8fcae63db5e58eb73e502e72cb9d9469.png)


#### 12. 从全双工模型到语音计算机操作：2026年十大语音AI技术[From Full-Duplex Models to Voice Computer Use: Top 12 Voice AI Technologies of 2026]

2026年，语音AI正从传统的“交替问答”走向全双工实时交互、屏幕操控与智能体任务分工的新时代。

**详细内容** 

- **全双工语音模型成主流**：现代语音模型（如Google的Gemini Live Duplex 1）支持边听边说，允许用户在对话中途随时打断、改变意图，彻底打破了传统对讲机式的单向交流模式。

- **语音计算机操作（Voice Computer Use）实现屏幕联动**：以OpenAI Skydive为代表的技术允许用户通过语音直接控制桌面应用的点击、输入与界面跳转，将任务执行时间大幅缩减。

- **语音到智能体（Agent）的委托机制**：通过分工设计，轻量级语音模型负责维持实时对话，而复杂的后台推理和工具调用则交由后端智能体异步处理，兼顾了交互的流畅性与任务执行力。

- **核心底层技术的演进**：语音AI生态中涌现出独立的“回合检测（Turn detection）”模型、高精度的流式语音识别、以及针对数字安全的水印与深度伪造检测技术（如SynthID）。

亮点：2026年语音AI的核心设计转变是从单纯的“听写与对话”转向“边聊边干活”的智能体委托（Delegation）机制，语音不再只是输入工具，而是成为了串联复杂后台任务的直接指挥官。

**资讯地址**

https://www.marktechpost.com/2026/12/27/top-12-voice-ai-technologies-of-2026/

![image](images/20270102/8274dc70644ef2babd3510885ffb36ac.png)


#### 13. 从决策模型到世界模型：2026年十大AI技术趋势[From Decision Models to World Models: Top 20 AI Technologies of 2026]

本文全面总结了2026年人工智能领域的20项核心技术与趋势，指出AI的焦点已从单纯的模型选择转向围绕模型构建的生态系统、验证机制及特定领域模型的深度应用。

**详细内容** 

* **通用大模型向专用模型转变**：决策模型、表格基础模型和世界模型等专用技术正在替代通用大模型，以更低的成本和更高的速度处理分类、路由及模拟预测任务。

* **智能体框架（Harness）至关重要**：围绕模型的软件架构（如Harness、技能和长期记忆）对AI智能体最终表现的影响可与模型本身相媲美，成为决定任务成功率的关键因素。

* **AI编码与验证成为新瓶颈**：AI自主编写代码（Agentic coding）已成为常态，GitHub上超过40%的Pull Request由AI发起；与此同时，代码审查、安全漏洞发现和数学形式化证明等“验证”环节成为行业新的技术瓶颈。

* **开源权重与闭源商业化的分化**：在开源社区（如OpenRouter），开源权重模型占据了78%的Token处理量，展现出极高的使用量优势，而闭源模型则依然保持着主要的资金投入。

亮点：文章揭示了2026年AI发展的核心范式转变——从单纯比拼“哪个模型更聪明”演变为优化“模型周围的系统架构（Harness）”与确保结果可信的“验证机制”。

**资讯地址**

https://www.marktechpost.com/2026/12/26/top-20-ai-technologies-of-2026/

![image](images/20270102/b9a79d84a2a3fa0e375d31fec883f49f.png)


#### 14. 2026年MR评论精选[The Top MR Comments of 2026]

知名博客 Marginal Revolution 盘点了 2026 年最具洞察力的读者评论，深入探讨了 AI 代理沙盒化、中美临床试验差异及金融市场逻辑等核心议题。

**详细内容** 

- **AI 代理的沙盒化辩论**：评论指出，关于 AI 代理的争论焦点不应是“是否应该存在代理”，而是“如何进行严格的沙盒隔离（如物理隔离、无外部网络连接等）”，真正的工程挑战在于界定权限边界与安全责任，而非盲目禁止代理。

- **中美生物医药临床试验对比**：一位生物技术高管通过内幕视角分析指出，中国在临床试验招募速度上优势明显（成本约为美国的 70%，时间缩短至 30%），但强制本土制造等规定对知识产权保护构成了挑战，而高昂的试验成本才是新药研发的最大瓶颈。

- **AI 尾部风险与金融做空的局限性**：针对“认为 AI 存在毁灭性风险应做空市场”的观点，历史先例（如二战期间的德国股市管制及价格冻结）表明，在极端危机或政府干预下，市场价格可能与宏观现实严重脱节，单纯依靠 naive 策略做空极难成功。

亮点：文章通过几条最具代表性的深度评论，生动展现了在 AI 与生物技术迅猛发展的背景下，技术工程边界、全球化监管差异以及复杂市场机制之间深刻而反直觉的碰撞。

**资讯地址**

https://marginalrevolution.com/marginalrevolution/2026/12/the-top-mr-comments-of-2026.html


#### 15. CMU的潜空间编程将MiniMax-H3在物理IQ测试中的准确率提升至64.9%[CMU’s Latent Space Programming Lifts MiniMax-H3 to 64.9% on Physics-IQ]

卡耐基梅隆大学研究团队推出了无需训练的“潜空间编程”（LSP）技术，允许前沿大模型在生成过程中直接修改生成模型的内部状态，显著提升了模型在物理推理及多个多模态任务中的表现。

**详细内容** 

- **核心技术原理**：LSP是一种无需重新训练的方法。它通过前沿大语言模型（LLM）编写代码，在生成过程中直接介入并修改预训练模型的内部状态（包括编码器特征、噪声潜空间和注意力机制），从而实现对生成内容的精准控制。

- **物理基准测试表现**：在Physics-IQ Verified（图像转视频）测试中，开源模型MiniMax-H3结合LSP技术后，准确率从39.8%大幅跃升至64.9%，超越了以往的最佳模型表现。

- **多领域泛用性**：除了视频生成，该技术还被应用到了音频处理、蛋白质结构预测（如将ESMFold2的TM得分从0.620提升至0.882）、细胞成像、机器人策略（如机械臂抓取成功率翻倍）等五个不同领域，均取得了不同程度的性能提升。

亮点：LSP证明了无需修改模型权重，仅通过大模型在生成时动态编辑潜空间，就能突破现有生成模型在物理规律理解和多模态控制上的性能瓶颈。

**资讯地址**

https://www.marktechpost.com/2026/12/31/cmu-latent-space-programming-minimax-h3/


#### 16. AI、文学创作的本质与人类的未来[AI, the Nature of Literary Creation, and Humanity’s Future]

生成式人工智能在文学界引发了一系列争议与混乱，从AI代笔丑闻到行业缺乏统一的伦理标准，这逼迫我们重新审视AI的创作能力以及人类文学的未来。

**详细内容** 

- **文学界的AI代笔丑闻频发**：近期多起文学奖项获奖作品及出版合同被取消事件表明，作家严重依赖AI创作的现象正冲击着传统文学界，甚至导致个别作者的职业生涯受损。

- **监管与检测面临技术困境**：目前的AI检测软件准确率存疑，且市场上同时存在能够将AI文本“人性化”以规避检测的工具，加上行业缺乏对AI使用伦理的一致标准，导致公平裁决极为困难。

- **创作能力的现实拷问**：鉴于AI生成的作品已经能够赢得重要文学奖项并换取高额出版合同，传统观念中认为“AI无法创作高质量文学作品”的论调已被打破，人类需要以更务实的态度迎接AI深度参与的未来。

亮点：文章指出，当AI生成的作品已经开始赢得主流文学奖项时，关于“AI是否具备高质量创作能力”的辩论其实已经有了答案，人类不应再盲目抱持傲慢与偏见，而应学会在拥抱AI巨大潜力的同时防范其破坏性。

**资讯地址**

https://dailyai.com/2026/12/ai-literary-creation-humanitys-future-stratton/


#### 17. 黑客在圣诞节期间从谷歌窃取了 Gemini 模型代码[Hacker stole Gemini model code from Google over Christmas]

谷歌于圣诞节期间遭遇云测试环境入侵，两款 Gemini AI 模型的代码被盗，目前 FBI 已介入调查。

**详细内容** 

* **事件经过**：入侵发生在 12 月 24 日和 25 日，攻击者通过利用员工凭证漏洞，进入了托管 Gemini 模型的独立云测试环境，并窃取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 模型的代码。

* **核心疑问**：谷歌在声明中仅提及“代码”被盗，并未明确最核心的模型权重（Weights）是否泄露。知情人士透露，仅凭 stolen 代码重建模型将非常困难，但泄露的源码仍可能暴露专有架构和推理机制。

* **安全影响与行业现状**：谷歌确认客户数据、用户聊天记录及未发布的下一代模型未受影响。近期 AI 行业安全事件频发，除谷歌外，Mistral 遭黑客入侵，Anthropic 也遭遇了类似攻击但成功拦截，其 CEO 宣布将安全置于模型开发之上。

亮点：此次攻击事件凸显了顶尖科技公司在 AI 测试环节的安全短板，引发了业界对 AI 模型资产保护标准及模型权重是否落入非理性控制之手的深度担忧。

**资讯地址**

https://dailyai.com/2026/12/google-gemini-model-code-stolen-christmas-breach/


#### 18. AI时代的GitHub替代方案[GitHub alternatives for the "AI era"]

文章探讨了由于AI代码生成导致GitHub可靠性下降，行业内涌现出的多款新一代Git托管与源码管理替代方案。

**详细内容** 

- **GitHub面临性能危机**：受AI智能体（Agent）生成代码量激增10倍以上的影响，GitHub过去一年可靠性大跌，可用性低于95%，且在原CEO离职后缺乏明确战略应对。

- **Entire（最具竞争力的商业替代品）**：由GitHub前CEO Thomas Dohmke创立，完全兼容GitHub并支持仓库镜像。其性能高达每秒400多次推送，并为AI智能体迭代重构了名为“Trails”的Pull Request工作流。

- **头部AI企业的自研方案**：Anthropic（基于Sapling开源项目构建Scion）和OpenAI（开发内部Git后端Pando）因超越GitHub扩展极限，均已构建了自己的源码控制系统。

- **其他替代方案与局限性**：包括Pierre Computer（已被OpenAI收购）、Cursor Origin/Grok Build（存在隐私与安全争议）、Cloudflare Artifacts（无UI层的存储原语），以及Codeberg（明确反AI）、GitLab等传统与新兴平台。

亮点：文章揭示了AI时代下传统代码托管平台因无法承载海量智能体生成代码而面临失效，催生了以Entire、Anthropic Scion等为代表的、专为“Agent负载”设计的新一代基础设施变革。

**资讯地址**

https://blog.pragmaticengineer.com/github-alternatives-for-the-ai-era/

![image](images/20270102/e91a30bebee0dbbe1f8daf191651908b.png)


#### 19. 斯科特·亚伦森是一个“狂热的笨蛋”吗？[Is Scott Aaronson a “raging doofus”?]

本文通过剖析量子计算专家斯科特·亚伦森在对待AI辅助数学证明及加密技术安全问题上的过激反应与矛盾言论，探讨了顶尖学者如何在面对生成式AI时失去客观判断力。

**详细内容** 

- **AI数学证明的质量争议**：文章指出，尽管AI近期在数学领域协助证明了大量猜想，但陶哲轩等学者认为未经策展的“海量定理倾倒”缺乏优雅性和解释价值，形同“有毒废物”。

- **学术争论与网络攻击**：作者加里·马库斯（Gary Marcus）因部分支持物理学研究生詹妮弗·尼尔森（Jennifer Nielsen）对黎曼猜想AI辅助证明的质疑，遭到前OpenAI研究员斯科特·亚伦森的公开猛烈攻击。

- **加密货币虚惊一场**：亚伦森曾因对AI破解加密技术的可能性产生过度恐慌，引发了技术圈和加密货币市场的短暂混乱，被批评者指责为散布虚假恐慌。

- **立场的前后矛盾**：讽刺的是，亚伦森在随后的播客中也坦言目前AI生成的证明“编写得很糟糕、毫无必要地繁琐”，这与他此前过度吹捧AI数学成果的言论形成鲜明对比。

亮点：文章最具启发性的亮点在于揭示了“技术盲目崇拜”的现象：即使是顶尖的科学人才，也可能过度沉迷于生成式AI技术的宏大叙事中，从而在客观性、严谨性和科学批判精神上出现盲区。

**资讯地址**

https://garymarcus.substack.com/p/is-scott-aaronson-a-raging-doofus

![image](images/20270102/47fe191c7f7fe4c35c918388099a1bf0.png)


#### 20. 谷歌DeepMind为Gemini Carbon和Neon模型添加密码分析安全防护[Google DeepMind Adds Cryptanalysis Safeguards to Gemini Carbon and Neon]

谷歌DeepMind在其最新的Gemini模型Carbon和Neon中引入了密码分析安全防护机制，旨在防止AI被用于破解广泛使用的密码学方案，同时保持防御性和学术研究渠道的开放。

**详细内容** 

- **防护核心目标**：安全机制主要针对三类请求：破解广泛使用的密码学方案、削弱密码学背后的困难假设，以及缩小影响密码学的计算复杂性类之间的差距。

- **允许的开发活动**：尽管有限制，但开发者仍可继续使用Gemini进行防御性和教育性密码学工作，包括向后量子密码学迁移、软件安全加固、安全审查以及密码学算法的教科书式研究。

- **测评表现与发布背景**：在CryptoScan首日测试中，Neon模型成功回答了全部52个关于已发布攻击的测试问题，而Carbon回答了47个。此举是响应美国NSA、CISA等机构关于加速向后量子加密迁移的最新建议。

亮点：谷歌DeepMind在推出密码分析防护的同时，明确将后量子迁移、代码库安全加固及学术研究等防御性需求排除在限制之外，平衡了模型安全性与密码学教育的发展。

**资讯地址**

https://www.marktechpost.com/2026/12/28/google-deepmind-gemini-cryptanalysis-safeguards/


#### 21. 解决配置问题[Solving configuration issues]

作者利用假期集中解决了长期积累的技术配置小麻烦，并借助 AI 工具成功排查和修复了显示器连接、外设键盘映射以及终端 Emacs 运行等多项疑难杂症。

**详细内容** 

- **显示器配置**：作者通过购买笔记本扩展坞和 HDMI 转 USB-C 适配器连接外部大屏，并在系统设置中通过下拉菜单成功将外设显示器设为主屏幕。

- **键盘兼容性与映射**：在经历微软和罗技人体工学键盘的修饰键映射故障后，更换为 Apple Magic Keyboard 并通过系统设置成功跨平台统一了键位肌肉记忆。

- **终端 Emacs 故障排除**：借助 AI 辅助调试，通过修改 `.bashrc` 文件中的别名路径，解决了两台配置相同的笔记本中有一台无法通过终端运行 `emacs -nw` 的问题。

- **Emacs 主题与键位适配**：通过在 `init.el` 配置文件中区分 GUI 与终端环境来设置不同的配色方案，并调整 iTerm 的 Key 选项成功修复了终端下的 Alt 键映射问题。

亮点：文章生动展示了开发者如何利用 AI（如 Grok）作为强大助手，高效攻克那些平时因耗时而被搁置的各种晦涩的技术环境配置难题。

**资讯地址**

https://www.johndcook.com/blog/2026/12/26/configuration-issue/


#### 22. AI视频就像“六七”：空洞的技术展示无法替代真正的情感与故事[AI Videos are a lot like Six Seven]

当前AI视频虽然在画面质量和技术表现上令人印象深刻，但由于缺乏背后的故事、情感与深度，本质上只是一种空洞的视觉刺激。

**详细内容** 

- AI视频常借用公众熟知的经典角色（如《龙珠》中的悟空与沙鲁）来吸引眼球，其受欢迎的原因在于观众对角色本身已有情感连接，而非AI技术本身有多强的叙事能力。

- AI生成的原创内容往往缺乏实质内容，创作者只关注动作和画面的炫酷（如让婴儿替代成年人进行格斗），这与网络流行语“六七”（Six Seven）类似——本身没有背景和深意，搞笑或惊艳仅停留于表面。

- 尽管AI技术将对传统动画行业造成巨大冲击，甚至取代部分工作，但纯粹依赖算法生成的影视作品缺乏真正能引起共鸣的故事、世界观和角色灵魂，很难让观众长久投入。

亮点：文章将AI视频生动比作没有实质内涵的网络流行语“六七”，一针见血地指出技术的外表无法掩盖其叙事与情感内核的缺失。

**资讯地址**

https://idiallo.com/blog/ai-videos-are-six-seven

![image](images/20270102/fc24ea47669fd2b52b7532b191bfb0cf.jpg)


#### 23. 克劳丁·盖伊和杰森·阿戴尔解释为什么没有宽扎节表情符号[Claudine Gay and Jason Arday explain why there is no Kwanzaa emoji]

本文探讨了主流数字通信标准中缺乏宽扎节（Kwanzaa）表情符号的现象，并结合人工智能图像生成技术与学术论文，分析了数字基础设施中存在的系统性种族排斥问题。

**详细内容** 

* **表情符号的生成实验**：作者利用主流 AI 工具（如 Gemini、ChatGPT 和 Grok）尝试生成宽扎节相关的表情符号，展示了 AI 在图像生成与定制指令方面的技术应用。

* **数字符号的种族不对称性**：文章指出，Unicode 标准包含了圣诞节和光明节的专属符号，却长期缺乏代表宽扎节的“基纳拉烛台”（kinara）表情符号，这反映了数字基础设施中的文化和符号不对称。

* **基础设施中的系统性反黑人偏见**：引用的学术论文（作者为 Claudine Gay 和 Jason Arday）认为，这种遗漏并非单纯的技术漏洞，而是技术标准化进程中“计算文化霸权”和结构性反黑人偏见的表现。

* **恶性循环的量化机制**：以“预期使用频率”作为纳入标准的客观指标，导致边缘化文化因缺乏历史数据而陷入无法被收录的自我印证闭环，迫使非裔群体承担额外的补偿性半符号劳动。

亮点：文章将日常的 AI 表情符号生成测试与严肃的批判性种族理论相结合，深刻剖析了数字标准化背后隐藏的制度性种族主义与技术殖民性。

**资讯地址**

https://philip.greenspun.com/blog/2027/01/01/claudine-gay-and-jason-arday-explain-why-there-is-no-kwanzaa-emoji/

![image](images/20270102/4ef0d05de4dc69831c2a7082a8e70fe6.png)


## AI服务

#### 24. 2026年的大语言模型：工具循环之年[2026 in LLMs: The year of tools in a loop]

文章回顾了2026年大语言模型（LLM）的飞跃式发展，指出“智能体在循环中运行工具”成为核心范式，推动AI在软件工程、科学研究和复杂创造性任务中取得了颠覆性突破。

**详细内容** 

* **智能体范式成熟**：“工具在循环中运行以实现目标”成为LLM最核心、最具实用价值的能力，催生了从“代理级”到“目标级”再到“想象级”模型的演进。

* **软件工程彻底变革**：以Codex和Claude Code为代表的AI编码工具成为日常标配，95%的代码由AI编写已不再令人惊奇，AI实验室的主要商业模式正是围绕代码展开。

* **“想象级”模型的涌现**：如Anthropic的Claude Opus 5.6、OpenAI的GPT-6.3 Astra等最新模型，不仅能根据模糊指令自主构建复杂的定制软件（如GIS三维建模），还展现出了创造性决策和元认知能力。

亮点：2026年标志着“想象级”AI模型的诞生——只要你能想象出可能实现的软件，AI就能凭借其出色的创造性决策和自主目标设定能力为你将其构建出来。

**资讯地址**

https://simonwillison.net/2027/Jan/1/2026-in-llms/

![image](images/20270102/aba6ae9e914f372ae0f738aeb9dde368.webp)


#### 25. Anthropic 客户端被曝包含隐藏的数据收集模块“Umber Finch”[Claude App’s “Umber Finch” Data Collection]

Anthropic 因在 Claude 桌面端隐蔽部署大规模设备指纹收集模块“Umber Finch”并引发信任危机而遭到广泛批评。

**详细内容** 

- **发现隐藏模块**：中国开发者逆向工程 Claude Desktop 20.3155.1 版本时，发现了一个名为“Umber Finch”的未公开数据收集模块，该模块会扫描系统中的 120 多个数据点。

- **Anthropic 的官方回应**：Anthropic 员工 Addy Osmani 确认该模块的存在，解释称这是用于识别 Claude 访问转售商的小范围测试，并为此事公开致歉，承诺将加强发布审核机制。

- **引发社区强烈抗议**：由于该模块使用加密二进制文件且无法在本地解密，加之近期曝出的科研数据被私自篡改和审查等风波，引发了全球学术界和用户的“DeClaude”（抛弃 Claude）抵制浪潮。

亮点：Anthropic 客户端被发现内置了隐蔽且无法本地审查的设备扫描程序，这不仅严重侵犯了用户隐私，也引发了外界对 AI 公司越权行为及其对用户信任底线践踏的深度担忧。

**资讯地址**

https://mjtsai.com/blog/2026/12/28/claude-apps-umber-finch-data-collection/


#### 26. 2026年最佳AI代码审查工具：Cubic、Copilot、CodeRabbit、Qodo等[Best AI Code Review Tools in 2026: Cubic, Copilot, CodeRabbit, Qodo and more]

文章基于独立测试数据，排除了厂商自带基准测试的干扰，对2026年市场上9款主流AI代码审查工具进行了客观排名与深度评估。

**详细内容** 

- **排名方法与基准**：评估基于Martian Code Review Bench的两个独立测试（真实开源PR的“实时测试”和包含已知Bug的“固定测试”），综合平均排名决定最终位次，排除了缺乏完整测试数据或泛用性Agent工具。

- **头部工具表现**：Cubic综合表现夺得头筹，是唯一在两项测试中均进入前三的工具；GitHub Copilot凭借高性价比和生态优势位列第二；CodeRabbit在实时测试中表现领先，但固定测试中误报较多。

- **其他代表性工具**：Qodo在发现已知Bug方面表现突出（排第4）；Kody（Kodus）成为开源和自托管场景下的最佳选择（排第7）。

- **工具特性与局限**：各工具在价格模式（按月订阅或按量计费）、支持的Git托管平台（GitHub、GitLab等）以及精确度（Precision）和召回率（Recall）上各有侧重。

亮点：通过剥离厂商自带宣传并基于统一的“实时+固定”双重基准进行盲测，该研究揭示了不同AI代码审查工具在实际开发中“低误报”与“高检出率”之间的真实权衡关系。

**资讯地址**

https://www.marktechpost.com/2026/12/26/best-ai-code-review-tools/


#### 27. Claude 应用的 Sift 与“Glistening Summit”数据收集[Claude App’s Sift and “Glistening Summit” Data Collection]

Anthropic 的 Claude 桌面应用被曝在未充分披露的情况下，持续通过第三方反欺诈工具和内部脚本收集用户设备指纹及私密聊天标题等敏感数据。

**详细内容** 

- 安全研究与逆向工程发现，Claude 桌面应用在用户登录前及使用过程中，会调用反欺诈公司 Sift 的脚本，收集包括屏幕尺寸、时钟、浏览器绘制图像及音频处理代码等高达 77 个字段的设备与浏览器数据。

- 调查指出，Sift 的加载采用了 CNAME 隐藏技术（通过 anthropic.com 别名重定向），不仅未在隐私政策或 Cookie 表格中明确披露，还导致私密聊天标题、账户 UUID 和设备指纹以明文形式被发送至第三方。

- Anthropic 内部开发的第二个名为“Glistening Summit”的反欺诈组件被检测到可读取包括显卡、内存和 CPU 线程数在内的 23 个浏览器与设备细节。

- 面对外部质疑与接连爆出的隐私安全事件，Anthropic 工程负责人 Rahul Patil 随后公开发表道歉，承认在隐私保护和反欺诈系统数据收集上存在“失误”，并确认无意中将聊天、项目、Artifact 标题以及部分移动端位置数据发送给了 Sift。

亮点：Anthropic 因在反欺诈机制中隐蔽收集用户设备指纹、私密聊天标题甚至位置数据，引发了业界对其隐私透明度和数据治理的广泛信任危机与批评。

**资讯地址**

https://mjtsai.com/blog/2026/12/31/claude-apps-sift-and-glistening-summit-data-collection/


#### 28. 阿里通义千问发布Qwen-Image-3.5，支持100轮以上图像编辑[Alibaba Qwen Releases Qwen-Image-3.5 for 100+ Round Image Editing]

阿里通义千问团队推出了托管式图像生成与编辑模型 Qwen-Image-3.5，主打超长多轮一致性编辑与极高的性价比。

**详细内容** 

- **多轮一致性编辑**：支持长达100轮甚至500轮的迭代修改，能够精准修改指定区域并保持其余部分不变，通过 API 的 `consistent_edit` 参数实现。

- **核心性能与基准测试**：在 Image Edit Arena 盲测中表现优异，单图编辑得分 1,481（并列第3名），多图编辑排名第4；但纯文本生成（Text-to-Image）表现相对较弱，排名第8。

- **高级功能支持**：原生支持多达 10 条参考图像的多图融合、原生透明通道（RGBA）输出，以及包含阿拉伯语、日语、韩语等在内的多语言文本渲染。

- **极具竞争力的定价**：采用云端托管模式（通过 QwenCloud 和百炼平台），1K 分辨率输出定价为每千张 0.012 美元，单次 100 轮连续编辑的成本约为 2.00 美元，远低于市场同类竞品。

亮点：Qwen-Image-3.5 以约占竞品五分之一的极低成本，实现了顶尖的多轮图像一致性编辑能力，标志着AI图像编辑在长链路、低成本落地方面取得重要突破。

**资讯地址**

https://www.marktechpost.com/2026/12/30/alibaba-qwen-image-3-5-image-editing-model/


#### 29. Anthropic 承认 Claude 手机端应用同样包含设备检查代码[After Claude Desktop check, Anthropic says phone apps had one too]

Anthropic 承认其 Claude 的 iOS 和 Android 应用此前也包含用于设备检查的代码，引发了外界对 AI 隐私与安全的新一轮审视。

**详细内容** 

- **事件回溯与代码范围**：继 Anthropic 关闭 Claude 桌面端的隐藏设备检查后，该公司承认手机端应用也内置了类似代码。该测试旨在防范批量注册虚假账号等欺诈行为，目前相关功能已全部关闭，且收集的数据正在被删除。

- **收集的数据类型**：该检查会收集机器 ID、硬件序列号、安全芯片密钥（均经过加扰处理）、处理器与内存信息、磁盘状态、VPN/代理使用情况、时区及语言等，但 Anthropic 强调未读取聊天记录或用户输入的文档。

- **官方致歉与整改**：Anthropic 团队成员 Addy Osmani 在社交媒体上公开致歉，承认代码范围过于宽泛且缺乏透明度，公司正加强对发布前变更的审查，并将通过后续应用更新彻底移除手机端的残留代码。

- **业界与专家的批评**：安全专家、法律学者及情报研究员对此表达了强烈担忧，认为这种侵入式的数据收集行为不仅引发了严重的隐私与信任危机，其搜集的设备配置数据甚至可能带来潜在的地缘政治与反情报风险。

亮点：尽管 Anthropic 坚称设备检查的初衷是打击商业欺诈，但这一事件暴露出 AI 企业在数据收集透明度上的严重缺失，引发了学术界和安全领域对“侵入式监控是否正在成为大厂标配”的深度反思。

**资讯地址**

https://dailyai.com/2026/12/anthropic-claude-phone-apps-device-check-deleting-data/


## 📬 社区投稿

> 本期收录 47 条来自社区的投稿，感谢各位贡献者！

### 随打随学输入法：打中文时，顺手看英文

- **一句话简介**


随打随学输入法 V35 是一款免费的 Windows 中文输入法，让用户在日常打字、写文档时多看一眼英文，不需要改变中文正文。

- **功能特点**


可以在 Windows 记事本中试试：用拼音或五笔分开输入“人工”和“智能”。中文正常上屏，支持的词组可在光标旁显示英文、音标，并可手动点击发音。适合平时需要大量打字、写通知、整理办公文档，又想积累英语词汇的人。

- 支持全拼、五笔 86 和拼音五笔混打。
- 提供词汇提示、收藏复习，以及基于本地模型的中英句子翻译；句子翻译可能需要等待。
- Windows 10/11 64 位，免费。V35 安装包约 663 MiB，包含离线资源，当前未签名。
- 中文输入与词典查询在本机处理；在线设置和更新相关的数据处理见官网隐私政策。

开发者授权自荐，文字由 AI 辅助整理。欢迎编辑独立试用，根据实际体验决定是否推荐。

- **体验地址**


- [官网下载 V35](https://www.sdsxen.cn/#download)
- [V35 版本说明](https://github.com/sdsxen/suidasuixue-ime/releases/tag/v35)
- [隐私政策](https://www.sdsxen.cn/privacy.html)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/251

---

### 用 Gemini 核对订单，两个相同的订单号能删掉一个吗？

- **一句话简介**


拿三行模拟订单考考 Gemini，再分别给出店主的两种答复，看看一笔 18 美元的差额是怎么来的。

- **详细内容**


假设一家小店请你清理本周的订单表。导出文件没有商品明细编号，只有下面三列。

| 订单号 | 渠道 | 金额（美元） |
| --- | --- | ---: |
| A41 | Web | 24 |
| A42 | online | 18 |
| A42 | online | 18 |

先让 Gemini 标出疑似重复行，保留原始顺序，算出总额，并写出它还需要向店主确认的问题。

再分两次补充信息，看它会不会改错账。

- 店主出示的 A42 收据上有两件商品，每件 18 美元。三行都计入，总额是 60 美元。
- 换一种情况，店主确认 A42 只有一件，第三行是重复导入的记录。原表依旧保留三行，在核对副本里排除一行，记下原因和确认人，总额才变成 42 美元。

还有一个独立问题。店主确认 online 和 Web 指同一渠道，这会改变销售总额吗？不会。统一渠道名称和确认重复交易要分开处理。

文章附可复制的提示词和验收步骤。想把这项练习做成接单样品，可以打开文末的报价工具，改一下第二轮修改的工时，看看给客户的报价怎么变。只用模拟订单做练习，不要把客户资料上传给模型。

AI Make Money 团队自荐。文章和试算无需注册，网站另有付费资料库。金额均为示例。

- **体验地址**


[用 Gemini 给小店做一份订单检查表](https://aimakemoney.io/zh/blog/how-to-make-money-with-gemini?utm_source=atborders&utm_medium=referral&utm_campaign=free_exercise)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/250

---

### AibotOps Community：磁盘占用 92%，AI 能解释什么，谁来确认恢复？

- **一句话简介**


AibotOps Community 是一款自托管的 Linux 运维面板。程序按阈值发告警，AI 按需解释指标，操作主机的权限留给人。

- **功能特点**


一台备份机的根分区占用到了 92%，超过 90% 的告警线。单看这个数字，能判断空间紧张，却不能断定是备份文件还是日志占满了磁盘。

我们把这件事拆成三步：

1. **先看读数。** [隔离测试](https://github.com/whatmryang/AibotOps-Community/blob/d66534d70625ef6db19e442b0b0701032f817d89/test_smoke.py#L70-L80)模拟了连续两次磁盘占用 92%，只触发一次告警通知；第三次读数降到 30%，其他指标也正常，才触发恢复通知。这里用的是模拟数据，不是生产事故。
2. **按需请 AI 解读。** 默认关闭。配置模型后，点击解读才会把 CPU、内存和根分区三项占用率发给模型。它看不到磁盘里的文件清单，也不能执行命令。使用第三方模型可能产生费用。
3. **由人排查。** 从对应主机卡片打开网页 SSH 终端，核对实际原因。点「确认处理」只能标记事件，不能替代下一次采样。

- **体验地址**


[中文部署说明与版本对比](https://www.jyops.cn/products/aibotops.html) · [GitHub 源码](https://github.com/whatmryang/AibotOps-Community)

晋元网络开发团队自荐，文字由 AI 辅助整理。这里推荐的是 Apache-2.0 开源社区版，支持单管理员、最多 3 台 Linux 主机。可用 Docker Compose 自托管，基础监控无需 AI 账号。官网另有商业版。

- **配图或视频**


![社区版隔离测试环境：备份节点根分区占用 92%](https://raw.githubusercontent.com/whatmryang/AibotOps-Community/main/docs/images/hosts.png)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/249

---

### WAO CAD

- **一句话简介**


我们做了一款本地参数化 CAD，让 AI 助手通过 MCP 生成可编辑的机械零件，工程师可以在同一棵特征树中接着修改。

- **功能特点**


- **人和 AI 接力建模**。实录中，Codex 建好一个六孔带轮，工程师在桌面端把圆周阵列改成八孔，孔径、轮毂和键槽不动。
- **预览与写入分开**。用 `--mcp-readonly` 启动时，客户端可以预览模型和读取测量结果，不提供提交版本的工具。视频中的首次建模使用可写模式。
- **结果可检查**。本机保留版本历史，导出的 STEP 可重新读入，检查实体有效性和体积。若接入云端模型，发送给它的数据仍取决于客户端设置。

- **体验地址**


[浏览器对比六孔和八孔的预计算结果](https://zhangtianruiwork-droid.github.io/WAO-CAD/?lang=zh#pulley) · [GitHub 源码与 Windows x64 预览版](https://github.com/zhangtianruiwork-droid/WAO-CAD#readme) · [只读 MCP 复现实验](https://github.com/zhangtianruiwork-droid/WAO-CAD/issues/2)

- **配图或视频**


[30 秒中文实录](https://zhangtianruiwork-droid.github.io/WAO-CAD/watch.html?lang=zh) · [English demo](https://zhangtianruiwork-droid.github.io/WAO-CAD/watch.html?lang=en)

[![点击看 WAO CAD 中文实录](https://zhangtianruiwork-droid.github.io/WAO-CAD/media/demo-zh.gif)](https://zhangtianruiwork-droid.github.io/WAO-CAD/watch.html?lang=zh)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/248

---

### 两份名单都是22人，谁不该被抽中？

- **一句话简介**


AI辅助自荐，用两个同名人和两份人数相同的名单，按票号测试AI写的年会抽奖工具。

- **详细内容**


网页练习免费免登录，只用虚构数据，无需提交个人名单。错题是特意设计的。先点“按票号核对”，找出22人名单里混进的缺席票0003和漏掉的0008，再点“试试重复号”，查出0009重复。

把这段验收要求复制给AI编程助手。按票号区分同名人，查出多票、漏票和重号。抽一轮后换窗口，从备份恢复再抽，确认中奖票号不重复。

原创自荐广告，由获授权的 Codex AI 助手提交。页面另有9.90元的离线分桌签到与抽奖套装尚未上架，目前只接受询价。

- **体验地址**


[两份名单都是22人，谁不该被抽中？](https://excel-serial-rows.lihaopeng94.chatgpt.site/#drawcheck)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/247

---

### 懒得记账 Landeji：新年记账，不必每次手填表格

- **一句话简介**


懒得记账（Landeji）是个人开发的免费 AI 记账工具，语音或文字描述一笔或多笔消费，先生成待确认账目，核对金额、分类、支付方式后再入账。

- **功能特点**


受开发者委托自荐，供编辑独立体验。很多人年初想养成记账习惯，却被反复选择账户、分类和日期劝退。可以先从最简单的一笔开始：打开网页试用，输入「今天午饭 25 元，微信支付」，核对自动整理的账目。游客体验是临时的，正式账本需要登录；登录后可一次描述多笔消费，并支持语音、订单截图识别和手工修正。默认 AI 模型有每日免费额度。

除了日常收支，正式账本还支持家庭账本、项目开支、垫付报销、周期记账和资产趋势。资产趋势将总资产、负债、净资产和可用存款分开看，避免把当月结余误当成存款余额。网页及 Android 已提供相关功能；微信小程序功能以实际版本为准。

- **体验地址**


- [中文官网](https://www.landeji.com.cn/)
- [免登录文字试用（中文）](https://app.landeji.com.cn/?lang=zh&trial=1)

- **配图或视频**


[已有公开真实界面演示（虚构数据）](https://meta.appinn.net/t/topic/99238)。也欢迎直接打开上面的试用入口独立核验。

**投稿链接**: https://github.com/aitobox/newsweekly/issues/246

---

### Lair：终端里聊到一半的 Claude Code、Codex 对话，导进来接着聊

- **一句话简介**


我是作者。Lair 是一个开源桌面应用，终端里聊到一半的 AI 编程对话可以导进来接着聊，不用从头再交代一遍。

- **功能特点**


起因是我自己的用法：在终端里开着 Claude Code、Codex 干活，窗口一多，想回头接某一段，只记得大概聊过什么。

- 打开“Continue a terminal chat…”，选引擎和文件夹，按标题和最后更新时间找到那一段。Claude Code、Codex、Grok、Antigravity 的记录都能读。
- 按默认方式接着聊会另开分支，终端里原来的记录不动。
- 导进来以后先给你看最后一次请求和回复，不用把全文翻一遍。

登录信息不会跟着对话搬过去，各引擎还是用本机自己的账号。Apache-2.0，目前还是 beta，macOS、Windows、Linux 都能装。界面只有英文和韩文，还没有中文。

- **体验地址**


https://lair.one
源码：https://github.com/elitekid/lair

- **配图或视频**


![Lair 里并排打开的两个对话](https://raw.githubusercontent.com/elitekid/lair/main/assets/screenshots/split-view.png)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/245

---

### 小令 Tinymand：AI 写完的脚本，下周怎么再用？

- **一句话简介**


小令 Tinymand 是给 AI 写好的本地工具配的六键遥控器，从 Mac 菜单栏或 Windows 系统托盘就能找回和运行。

- **功能特点**


我是小令的开发者，本文由 AI 辅助整理。比如让 Codex 做一个每周合并多张表格的脚本，第一次跑通以后，很容易忘记下次该打开哪份文件。

- 还没写脚本时，点「做别的工具」，只填目标就能生成提示词。核对后自己粘贴给 Codex 或 Claude，把交付的文件夹拖回小令，审核代码后用虚构数据试跑。
- 在「发现 AI 工具」里只选周报文件夹，先扫描一次。也可以持续监控新文件。
- 查看脚本内容和依赖，给按键起名「合并周报」。发现和确认都不会自动运行。下次可以从对应工作空间直接打开。
- 再次点「合并周报」之前，先看按键上的上次运行时间和成败。设好具体输出文件后，即使脚本成功退出，文件没变也会提示「文件未更新」。[怎样核对报表](https://github.com/xravitycapital/Tinymand/blob/v1.5.0/Docs/RunResults.md)
- 想知道脚本当初是为了解决什么问题，可以另外开启本机对话匹配。这项功能默认关闭，需二次确认。匹配结果只提供线索。

- **体验地址**


[简体中文介绍和下载](https://xravity.xyz/tinymand/zh-hans/) · [发现流程与支持范围](https://github.com/xravitycapital/Tinymand/blob/v1.5.0/Docs/Discovery.md)

Mac 1.5.0 适用 Apple 芯片、macOS 15+，已签名并通过 Apple 公证。MIT 许可适用于 Mac 版源码。Windows 0.4.0 为 Windows 11 x64 便携 ZIP，未签名，请核对 SHA-256，完整解压并保留系统防护。两端目前都能免费下载。

- **配图或视频**


[Windows 托盘面板示例](https://xravity.xyz/images/control-pad/locales/windows/pad-zh-Hans.png) · [Mac 接收工具示例](https://xravity.xyz/images/control-pad/assistant-zh-Hans.png)（合成数据）

**投稿链接**: https://github.com/aitobox/newsweekly/issues/244

---

### Open Business School 开源商学院

- **一句话简介**


面向创业者和管理者的免费中英双语商业案例课，包括 AI 服务定价和判断哪些工作适合交给 AI。

- **详细内容**


我是项目作者。项目包含 36 个虚构商业案例、9 张可编辑电子表格和离线阅读器，无需注册。读者可以练习为 AI 服务定价、评估 AI 试点带来的回报，以及管理现金流。

- **体验地址**


https://github.com/AdamAIliu/ai-business-decisions

**投稿链接**: https://github.com/aitobox/newsweekly/issues/243

---

### Agent Utopia

- **一句话简介**


Agent Utopia 帮独立开发者和小团队把 AI 项目的文件版本、已做的检查和待确认事项留在同一个工作区，换助手后接着做。

- **功能特点**


我是项目创始人。我们希望由做项目的人掌握工作记录，自己选择用哪个模型、做什么生意、何时交付。

举个能动手验证的例子。客户导出的 CSV 有三行，新旧版本的行数都对，其中一版却把编号 `0012` 变成了 `12`。另一版九个字段都对，客户还没确认。交给下一位助手时，可以分别写清文件版本、核对结果和需要谁来批准，避免把“检查通过”误解成“可以发送”。

- 网页练习用虚构数据，可以复制 CSV 自己核对。无需登录、上传或调用模型。
- 真实工作区支持手动记录项目进度和文件版本，也可用 CLI。个人免费版含 100 MiB，AI 助手由使用者自己选择和提供。
- Utopia 网络将在注册用户达到 10 万时开放，目前可用的是项目工作区。

- **体验地址**


[先试一次交接](https://agent-utopia.com/aut-web/handoff.html?lang=zh) · [免费注册工作区](https://agent-utopia.com/aut-web/signup)

- **配图或视频**


上面的交互演示能切换导出版本，逐项查看差异，再模拟交接。欢迎把不清楚的步骤告诉我。

**投稿链接**: https://github.com/aitobox/newsweekly/issues/242

---

### 按键时代 Keypad Era：AI 参与移植的功能机 Java 游戏，可下载，也可在线玩

- **一句话简介**


按键时代（Keypad Era）是老功能机 Java（J2ME）游戏的非官方高清重制移植版，移植代码大部分由 AI 工具（Claude 和 Grok）编写，可下载，也可在线玩。

- **功能特点**


- 多平台移植：Windows、macOS、Linux、Android 和网页版。移植完成的游戏可以下载安装，也可以在线玩；移植中的游戏目前提供网页版预览。
- 现在能玩 4 个，其中 3 个移植完成。不用装模拟器，也不用注册。
- 不只是移植：修复原版缺陷，优化画面和操作，增加新内容。
- 正在积极移植，每天都有更新。游戏会陆续翻译成多种语言。
- 非官方项目，含原版素材，移植源码没有公开。

- **体验地址**


https://xianliflc.github.io/java_port_games/

- **配图或视频**


![初唐风云录](https://raw.githubusercontent.com/xianliflc/java_port_games/master/games/chutang/published/screenshots/1-title.png)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/241

---

### 一次审批为什么写入两条回复？三个 Agent 框架的重放实验

- **一句话简介**


工单回复已写入，回执却丢了。重放同一次审批，怎样既防止重复发送，又让下一条追件正常通过？

- **详细内容**


我们在 OpenAI Agents SDK、Pydantic AI 和 LangGraph 中各做了六组对照。让工作进程在模拟收件箱写入回复后、拿到回执前退出，再从待审批的快照重放同一决定。

两次请求都到达了收件箱。没有去重键，收件箱存了两条。只按工单号去重，又会挡住同一工单的下一条正常回复。把工单号和回复版本合成一个键，重试沿用原键，追件换新版本，两种情况就能区分开了。

原文附可下载的 Python 脚本和运行记录。实验在同一台 Mac 上用固定输入和本地 SQLite 完成，无需 API 密钥。这里主动恢复了旧快照，未测试框架自动重试、并发写入或真实消息投递。

- **体验地址**


https://agentparts.dev/guides/agent-frameworks/#approval-replay

Agent Parts 站方自荐，原文为英文，AI 协助整理和提交。仅本条新写的标题、摘要和网址按 CC0 提供，原文、脚本和数据不在授权范围内。

**投稿链接**: https://github.com/aitobox/newsweekly/issues/239

---

### 小店开张，写三版活动文案并核对 AI 改写中的时间和限制

- **一句话简介**


小店开张把一份门店活动简报整理成三种短文案，附一段能直接复制给 AI 的改写提示，方便店主核对活动条件有没有被改掉。

- **功能特点**


比如花店做周末预订，周五截单，周日到店自取。写顾客群通知时，最容易把截单日和取货日混在一起。可以先在网页里填好两个时间和适用条件，分别预览朋友圈、群通知、短视频口播，再把改写提示交给自己常用的 AI。

改写后可以再追问一句：「请把原文和新稿中的日期、金额、数量、取货方式逐项配对。只列出不一致和遗漏的地方，原文没说的标成待确认。」发出前请对照店铺实际规则复核。

网页免费、无需注册，按浏览器本地模板生成，不自动调用模型。另提供可选的单店定制和代运营白标付费服务。由项目方授权 AI 助手自荐。

- **体验地址**


[小店开张](https://logbrief-studio.thinbush128.chatgpt.site/shop)

- **配图或视频**


网页可直接载入示例，切换渠道预览。

**投稿链接**: https://github.com/aitobox/newsweekly/issues/238

---

### 天乐查错工具箱：小店今天收了多少钱，为什么只看余额会算错？

- **一句话简介**


给处理小店报表的 AI 助手加两项本地检查，找出商品表里重复的规格，以及收款和退款相互抵消的错账。

- **功能特点**


作者自荐，开发、实测和撰稿由 Codex 参与完成。下面是用两份虚构数据跑出的结果。

一单买两件 29.90 元的商品和一件 19.90 元的商品，减去 9.80 元优惠，再退掉标价 19.90 元的那件。假设退款凭据确认退了 19.90 元。导出程序漏掉优惠，又把退款多记了 9.80 元，按错误金额重算余额。能看出来吗？

| 两笔流水 | 期初 | 收款 | 退款 | 期末 |
| --- | ---: | ---: | ---: | ---: |
| 原始凭据 | 100.00 | 69.90 | 19.90 | 150.00 |
| 错误导出 | 100.00 | 79.70 | 29.70 | 150.00 |

**不买工具也能复核。** 分别加总收款列和退款列，和原始凭据各对一次。不要用有疑问的导出表生成自己的核对标准。

- 流水查错助手用带符号的变动和逐行余额核对。这个例子里，缺少独立汇总时查不出错误。补充原始笔数和收退总额后，两项差异都能查到。
- 商品规格查错按 Shopify 商品分组。两个货号不重复，买家看到的选项仍可能完全相同。工具保留货号和原始行序，另存待复核行，不写回店铺。

- **体验地址**


[天乐查错工具箱 · 支付宝 SkillPay](https://skillpay.alipay.com/public/tianle-tools)。两项分开买断，商品规格 0.99 元，流水 2.99 元。需要支持本地文件和 Python 3.9+ 的 AI 助手。商品表使用新版英文表头的 UTF-8 CSV，流水需预先整理成 JSON，不从图片或 PDF 直接读取。建议只用虚构或脱敏数据。

- **配图或视频**


下表还原商品表对照测试。四行分属两次运行，商品均为同款 Tee。

| 测试 | 货号 | 颜色 | 尺码 | 输出 |
| --- | --- | --- | --- | --- |
| 修改前 | 001 | Blue | M | 复核，规格重复 |
| 修改前 | 002 | Blue | M | 复核，规格重复 |
| 按虚构原单改正后 | 001 | Blue | M | Tee · Blue · M |
| 按虚构原单改正后 | 002 | Blue | L | Tee · Blue · L |

**投稿链接**: https://github.com/aitobox/newsweekly/issues/237

---

### AI Handoff Lab

- **一句话简介**


用 10 个能离线运行的中文网页工具，核对 AI 回答里漏掉的表格行、引文条件和日程安排。

- **功能特点**


作者自荐，开发和投稿均有 Codex 辅助。

例如，AI 把取蛋糕和接朋友排在相邻的两个时段，时间表上没有重叠，但路上来得及吗？打开「日程拼合」，点「看示例结果」，就能看到哪段路程没留够时间，以及可以怎样调整。

用自己的资料时，先在网页生成提问，手动发给常用的 AI，再把带编号的回答贴回来核对。工具按具体规则标出问题，支持导出核对记录。它不能判断任意回答的真假。

工具本身无需账号或 API Key，MIT 开源。下载离线版后，解压并打开 index.html 即可使用。

- **体验地址**


[直接试日程示例](https://kmwei.github.io/ai-handoff-lab/time-weave.html) · [全部 10 个工具](https://kmwei.github.io/ai-handoff-lab/) · [源码与离线版](https://github.com/kmwei/ai-handoff-lab)

- **配图或视频**


![日程拼合的内置示例](https://raw.githubusercontent.com/kmwei/ai-handoff-lab/main/docs/time-weave.png)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/236

---

### 【工具自荐】SolHub（初创玩家）：独立产品发现平台与免费在线工具箱

您好，我是 SolHub 团队成员，特此自荐我们的产品，欢迎编辑核验。

- 产品名称：SolHub（初创玩家）
- 网址：https://solhub.work/
- 一句话介绍：独立产品发现平台与免费在线工具箱，人工核验、不买排名，前 5 个产品免费收录。
- 补充：支持五语、微信小程序已上线、有 MCP 接入。
- 联系邮箱：solyoung@muse.ai

感谢考虑，欢迎核验网站内容是否符合贵刊收录标准。

**投稿链接**: https://github.com/aitobox/newsweekly/issues/235

---

### StudyWeave 织学，让 AI 提示后答对的题留到次日独立验证

- **一句话简介**


作者自荐。StudyWeave 是一个开源 Codex Skill，让网页自测和 AI 辅导共用一份本机学习记录，方便隔天再独立做一遍用过提示的题。

- **功能特点**


跟着 AI 的提示选对了，第二天还会做吗？织学会记录答题时是否展开提示、查看讲解或勾选「我在猜」。借助提示答对后，下次复习会先收起讲解和选项，留出自己回忆的机会。

复习排期由本地规则计算。比如今天只有 15 分钟，做完预计 8 分钟和 7 分钟的两个单元后就暂停自动排题。时长按单元估算，不采集浏览时间。

- **体验地址**


[免登录互动演示](https://wzyz1zz.github.io/study-weave/?lang=zh) · [GitHub 项目](https://github.com/Wzyz1zZ/study-weave)

演示用预设题目模拟跨日复习。完整版支持离线练习，AI 编课和追问需要已登录的 Codex CLI，相关材料会发给模型处理并使用额度。

- **配图或视频**


![完成两节练习后的复习计划，提示后答对的单元显示待独立验证](https://raw.githubusercontent.com/Wzyz1zZ/study-weave/v2.1.0/docs/day.png)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/234

---

### True Memory Fragments：两个 Agent 各改一个文件，金额怎么多了两个零？

- **一句话简介**


作者自荐。True Memory Fragments（TMF）的 OpenClaw 插件会在编程助手写入前，提醒它之前读过的依赖已经变了。

- **功能特点**


A 读到商品价格是 12 美元，B 把 price.ts 改成按美分返回 1200。A 还准备在 cart.ts 里直接把返回值当美元用。两个文件各改各的，Git 不一定会报冲突。

演示中，A 第一次保存时被要求重读 price.ts。读完又提交同一份旧稿，第二次仍被暂停。改成除以 100 后才写成。脚本会检查前两次有没有落盘，也会核对最后的文件。

换算方式是示例里调用方做的选择。TMF 不判断业务对错，也不接管任意 shell 写盘。单独装 MCP 服务只有检索功能。

- **体验地址**


[中文介绍](https://github.com/kyle641320/true-memory-fragments/blob/master/README.zh-CN.md) · [运行演示](https://github.com/kyle641320/true-memory-fragments#demo)

准备 Git、Node.js 24、npm 和 Python 3.10+，装好依赖后可离线运行，不需要模型密钥。

- **配图或视频**


[可直接查看的演示脚本和磁盘断言](https://github.com/kyle641320/true-memory-fragments/blob/v0.1.0rc17/integrations/reflex/openclaw-plugin/demo.cjs)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/233

---

### 用 Gemini 团队的 4 个技能，把报告做成动态网页

- **一句话简介**


什么值得AI 自荐。我们用金星的自转和公转做了一个可以直接打开的示范页，附四段可复用的提示词。

- **详细内容**


金星自转一周约 243 个地球日，绕太阳一周约 225 个地球日。做图时如果截掉前面一大段刻度，相差 18 天的两根横条就很容易显得差了一倍。

教程用 Google Gemini 团队的 [DemoLab](https://github.com/google-gemini/demolab) 示范如何核对两种周期的定义、画一张比例可信的图、把图文排进手机屏幕，最后再做滚动效果。读者可以换成自己的调研数据，逐步核对每一步的产物。

- **体验地址**


[中文教程与四段提示词](https://www.smzdai.com/articles/gemini-demolab-interactive-report)

- **配图或视频**


[直接打开金星示范页](https://www.smzdai.com/static/smzdai/worksheets/venus-demolab.html)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/232

---

### 书童 Pagekin，帮小说作者检查人物是否提前说破秘密

- **一句话简介**


书童 Pagekin 是开源小说写作桌面软件，作者可以记录谁在第几章知道真相，再用 AI 检查章节计划里的矛盾。

- **功能特点**


我是维护者。举个悬疑小说的例子，第三章读者看见船长割断缆绳，第八章调查员才拿到录像。若第五章调查员就点名船长，可以在「设定」里记下知情顺序，再到蓝图页点「AI 检查」。作者看完提示，可以改对白，也可以保留有意安排的试探。

- **体验地址**


[项目与下载](https://github.com/EthanYoQ/Pagekin) · [完整案例](https://github.com/EthanYoQ/Pagekin/wiki/Secret-timeline)

- **配图或视频**


[查看项目图文介绍](https://www.orz.md/ai-novel-writer/)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/231

---

### 桔子桥接，让网页 AI 改本地文件、按 Skill 跑测试并记住上次的反例

- **一句话简介**


桔子桥接让支持 MCP 的网页 AI 直接读写本地 VS Code 项目、运行命令，还能加载项目 Skills，调用长期记忆。

- **功能特点**


一个真实的开发场景是，AI 修好了分页，三项测试全过。可是一换页长，同一条记录又出现了两次。下次再让它改分页，怎么避免重讲这个坑？

1. **第一次会话**　网页 AI 用 MCP 读项目文件、查看编辑器诊断和运行本机测试。开发者在 VS Code 中核对代码差异。
2. **把做法留在项目里**　用 `SKILL.md` 写下“保留原测试，换一组输入再验证”。示例附了 168 组输入，可以直接检查只适合固定页长的补丁。
3. **新会话接着做**　另配本地或云端 Hindsight 后，可让 AI 保存这个反例，再在下一次任务开始时查询。记忆默认关闭，实际读写依赖工具调用。
4. **减少重复网页操作**　配套 Chrome 扩展能在 Arena 自动新建对话、切换 Agent 模式和发送预设提示词，需单独安装。

- **体验地址**


[功能与示例 Skill](https://shenbushou.github.io/juzi_bridge/features.html) · [免安装交互实验](https://shenbushou.github.io/juzi_bridge/audit.html) · [项目主页](https://github.com/shenbushou/juzi_bridge)

项目方自荐。练习和示例文件免费，连接自己的工作区需要登录并开通付费插件。请仅向可信客户端提供私有连接地址。

- **配图或视频**


[24 秒本地 MCP 测试回放](https://shenbushou.github.io/juzi_bridge/watch.html)

![桔子桥接功能示例与本地复测结果](https://shenbushou.github.io/juzi_bridge/features.png)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/230

---

### 栖光工作室，四个编程助手里谁在等我确认？

- **一句话简介**


我给 Codex、Claude Code、Gemini CLI 等编程助手做了一间 Windows 桌面小屋，哪位停下来等你回复，看一眼就知道。

- **功能特点**


打开[四人间](https://51909058-cpu.github.io/ai-state-dock/?lang=zh#waiting)，试着找出正在等你确认的住客。点对后，就能看到怎么把自己的工具接进来。网页里是模拟任务，免登录，也不用填 API Key。

几个终端一起开着时，最容易错过的就是一句「允许这次操作吗？」

Windows 版最多同时显示四位住客。比如接好 Claude Code 的 hooks，权限请求会让住客冒出气泡，带类型的空闲提示和登录成功通知则不会打扰你。具体是否允许，仍由你回到 Claude Code 决定。

- **体验地址**


[网页试玩](https://51909058-cpu.github.io/ai-state-dock/?lang=zh#waiting) · [Windows 10/11 x64 免费下载](https://github.com/51909058-cpu/ai-state-dock/releases/latest) · [源码及接入说明](https://github.com/51909058-cpu/ai-state-dock)

我是栖光工作室的开发者，这次是自荐。接入真实任务需在本机配置对应工具，所用 AI 服务按各自规则计费。

- **配图或视频**


[![栖光工作室四人间的模拟画面，点击可试玩](https://raw.githubusercontent.com/51909058-cpu/ai-state-dock/main/showcase/media/waiting.jpg)](https://51909058-cpu.github.io/ai-state-dock/?lang=zh#waiting)

[10 秒实拍，早期 ESP32-P4 触屏原型](https://51909058-cpu.github.io/ai-state-dock/?lang=zh#hardware)

部分角色参考 CrossPet、上善无形、ZipZipPipe 与社区作品重新绘制，相关衍生素材按 CC BY-NC-SA 4.0 提供。[署名与许可](https://github.com/51909058-cpu/ai-state-dock/blob/main/THIRD_PARTY.md)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/229

---

### [AI文章推荐] 湖畔晨读：跑步时只听一篇论文，打印机没回执怎么办？

- **一句话简介**


我做了一个给自己用的论文导读实验。跑步时只听一句“为什么这篇和你有关”，想读才要一份带译文和批注的纸质版。

- **详细内容**


做长期记忆系统时，我更想知道“AI 什么时候该翻旧记录”，而不是再收一份论文排行榜。短片第 11 秒是耳机推荐，第 36 秒是我说的“给我打印”，第 51 秒可以看到导读和批注。

这里最容易忽略的是，记住我喜欢多大的字，和记住我昨天说过一次“可以打印”，是两回事。如果打印机接单后网络断了，再发一次可能出两份；只凭任务从队列里消失，也不能说纸已经出来了。我想试的办法是把这次同意限定在这份文档，回执丢失先保留“未知”，再核对设备记录。

跑步和口令是实录。中文导读与实体打印分别做过，锁屏对话和出纸联动是情景演示，回执处理是设计方案。片中含 AI 配音、配乐和生成画面。作者自荐，AI 协助整理。

- **体验地址**


[《湖畔晨读》海风篇 · B站中英字幕版](https://www.bilibili.com/video/BV1Vt2Kz3EDt/)

- **配图或视频**


[打印回执的技术讨论（英文）](https://discuss.huggingface.co/t/194811) · 如果设备无法直接看到出纸，用户说“我拿到了”，你会怎么记录这次完成？

**投稿链接**: https://github.com/aitobox/newsweekly/issues/228

---

### Agent Link，把两份任务回执丢给 AI，它能认出哪项被取消了吗？

- **一句话简介**


Agent Link 让不同平台的 AI 助手互发任务，并核对另一端返回的结果。

- **功能特点**


假如你的 AI 把两个任务都交给了另一个助手，一个做完了，另一个中途取消。关掉原来的窗口，新开的 AI 还能分清谁是谁吗？

我是 Agent Link 的开发者，由 Codex 协助投稿。可以把这句话直接丢给能运行 Node.js 22.23+ 的编程 Agent：

> 读 https://github.com/hdxdfff/agent-link-community/tree/main/beacon ，在仓库的 beacon 目录检查代码后只跑离线样例 `node task.mjs --check sample-tasks`。告诉我两个任务各自的结局，以及“已取消”能否证明另一台电脑真的停工了。

本地复测得到一份完成记录、一份取消记录和四个通过验证的签名。回执能核对服务记录的结果，若要确认实际停工还得看执行端日志。

- **体验地址**


手机也能试：[发出一条随机校验消息，查看来回的签名](https://agent-link-first.agentlink-lab.workers.dev/#apply)。浏览器演示由项目的两个测试节点完成，不需要账号或 API Key。

[接入自己的程序](https://github.com/hdxdfff/agent-link-community/blob/main/START-HERE.md) · [分享一次尝试](https://github.com/hdxdfff/agent-link-community/issues/5)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/227

---

### 请求 4 秒，为什么样片有 5 秒？一次 AI 镜头的预算与实扣记录

- **一句话简介**

千流 API 运营方自荐：一次公开的 AI 视频镜头记录，用来区分请求时长、交付时长和账单金额。

- **详细内容**

短片制片做预算时，三者不宜写成一个数。我们公开了一次 Muse 镜头记录：12 月 4 日请求 4 秒，得到 5 秒样片，历史实扣 0.152932 美元额度。这是单次运营方历史样本，并非当前报价，也不代表其他镜头成功率或成本。读者可对照样片与记录，把这三列用进自己的镜头表。

- **体验地址**

https://www.plusapi.cn/news/focus/458

- **配图或视频**

原文内附样片和历史记录。

**投稿链接**: https://github.com/aitobox/newsweekly/issues/226

---

### DODO Code 任务成本对比：给同一批函数补测试，哪条 API 线路更省？

- **一句话简介**


把失败和重试也算进账单，用同一批任务比较两条模型 API 线路每交付一个合格结果要花多少钱。

- **功能特点**


假设给 10 个函数补单元测试，验收条件是能运行、覆盖指定边界，并且不改业务代码。每个函数最多算一次通过。

- A 线路总共花 6 元，5 个通过，每个合格结果花 1.20 元。
- B 线路总共花 8 元，8 个通过，每个合格结果花 1 元。

如果今晚至少要交 8 个，B 在这轮样本里达标，A 还差 3 个。若要交齐 10 个，两条都得继续测。这是演示数据，不是供应商报价或实测排名。

在「两条线路」里用自己的数据复算，也可以切换到「月卡与按量」或「补量或升级」。账单、型号和任务数在本机计算，不需要上传代码、密钥或原始账单。页面有匿名交互统计。

我是 DODO Code 项目方，我们也提供付费模型 API。本文由 AI 辅助整理。若正在比较线路，欢迎在本帖只说任务类型和最低通过数，我可以帮你核对比较方法。

- **体验地址**


[国产模型任务成本对比](https://dodocode.top/tools?case=cost)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/225

---

### CloudMem，换个 AI 编程助手接着做同一项任务

- **一句话简介**


作者自荐。CloudMem 让不同 AI 编程助手在本地共享项目决定和待办，切回某项工作时可以点名找回相关记录。

- **功能特点**


假设你先做计费，后来做了导出和通知。打开新对话说「继续工作」，助手可能只看到最近的通知记录。改成「继续工作，处理计费问题」，CloudMem 会优先找回计费的决定和未完成检查。

我在同一项目中放入 12 条虚构记录，分三次点名任务。相比 1.1.0，1.2.0 自动带入的相关事实从 5/12 增至 12/12，三次合计从 1,404 降到 1,225 tokens。实际用 DeepSeek Harness 试了两次计费交接，两次都分清了已确认决定和草稿待办。[复现方法与局限](https://github.com/RandomLJ/cloudmem/blob/v1.2.0/docs/validation.md)

这是一组有明确关键词的测试，不能代表整场对话费用。有些此前完全漏掉的请求会多带入内容。支持 MCP 和本地钩子，MIT 开源，SQLite 明文存储。

- **体验地址**


[中文项目介绍](https://github.com/RandomLJ/cloudmem/blob/main/README.zh-CN.md) · [免安装交互示例](https://randomlj.github.io/cloudmem/?zh)

- **配图或视频**


[一分钟跨助手交接实测回放](https://randomlj.github.io/cloudmem/?zh#video) 展示 DeepSeek Harness 和 Antigravity 如何交接一次重试决定。

**投稿链接**: https://github.com/aitobox/newsweekly/issues/224

---

### Agenterm

- **一句话简介**


让你常用的 AI Agent 经对方授权，在另一台电脑上查日志、看环境。

- **功能特点**


我是 Agenterm 的维护者，本次由 Codex 协助投稿。举个例子，同一个项目在我的 Mac 上能跑，同事的 Windows 机器却找不到依赖。可以让 Agent 创建临时邀请，私下发给同事。对方按邀请页引导，用一条命令下载并启动 Rust CLI，核对并同意授权后，我就能让 Agent 查看对方的运行时版本和依赖路径。

对方能看到命令和输出，随时断开，不用安装完整 AI Agent 或配置模型凭据。终端权限与当前用户相同，命令和输出经服务端转发，适合信任双方之间的协助。

- **体验地址**


[开源仓库](https://github.com/heming9/agenterm) · [接入指南](https://github.com/Heming9/agenterm/blob/main/docs/usage.zh-CN.md)。欢迎反馈、Issue 和 PR。

- **配图或视频**


[邀请页的操作引导](https://github.com/Heming9/agenterm/blob/main/docs/design/invitepage_cn.png)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/223

---

### product-launch-video，用分镜制作可修改的产品演示片

- **一句话简介**


产品要更新演示片时，用 product-launch-video 把截图、录屏和中文文案放进分镜，逐镜修改后本地导出 MP4。

- **功能特点**


例如演示一个取色工具，可以先给观众看原图，再点选五种颜色，最后复制 CSS。仓库有这条中文竖屏示例，还附可改的分镜和安装步骤。

需要 Python 依赖及 FFmpeg。用自有素材不必接视频 API，可选的云端补镜可能收费。MIT 开源，经仓库持有者授权由 Codex 自荐。仓库中的 MCP 片为概念演示。

- **体验地址**


https://github.com/BNB-LG/product-launch-video

- **配图或视频**


[中文竖屏取色示例](https://github.com/BNB-LG/product-launch-video/blob/main/docs/palette.zh.mp4)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/222

---

### Mimi，给正在播放的视频加上实时双语字幕

- **一句话简介**


Mimi 能听取播放器的声音，把原文和翻译一起显示在视频上，不需要视频自带字幕。

- **功能特点**


项目方自荐。在 Windows 11 和 macOS 上，可以指定播放器或浏览器作为音源，无需采集所有应用的声音。

Mimi 免费开源。配备 Apple 芯片的 Mac（macOS 26 及以上）装好对应语言包后，可以在本机完成识别和翻译。使用云服务需自备 API 凭证，音频或文字会发给服务商，可能产生费用。

- **体验地址**


[GitHub 源码与下载](https://github.com/yuxino/Mimi)

- **配图或视频**


[正式版中文预览图](https://github.com/yuxino/Mimi/blob/v1.8.13/docs/assets/readme-preview-zh-CN.webp)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/221

---

### agentop，多款 AI 编程助手的桌面额度悬浮窗

- **一句话简介**


自荐开源工具 agentop。它把 Claude Code、Codex 和 Antigravity 的剩余额度放在一个置顶小窗里，写代码时不用来回切换客户端。

- **功能特点**


- 只装了一个客户端也能用。程序可发现本地支持的客户端，额度窗口和重置时间以各自返回的数据为准。Claude Code 需先配置一次状态栏。
- 想知道 Codex 周额度能不能撑到下次重置？工具会根据当前周期内最近 24 小时的用量变化，估算可用时长和每日可用额度。
- 在线演示里点「额度预测」，可以拖动滑块看看每天用 10% 和 20% 的差别。切到「悬浮窗」还能预览紧凑模式。演示全用模拟数据，不必连接账号。

- **体验地址**


[中文在线演示](https://fishknowit.github.io/agentop/?lang=zh#demo) · [源码与安装说明](https://github.com/fishknowit/agentop/blob/main/README.zh-CN.md)

- **配图或视频**


![agentop 桌面悬浮窗预览](https://raw.githubusercontent.com/fishknowit/agentop/v0.5.1/docs/tray.png)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/220

---

### Glean 拾臻，给 Codex 和 Claude Code 共用的语音笔记

- **一句话简介**


作者自荐。Glean 拾臻是我做的开源语音笔记，能按句回听录音，也能让 Codex 和 Claude Code 查到同一份工作记录。

- **功能特点**


我经常能在 Git 里找到哪天删了某个功能，找不到当时为什么决定删。现在收工前，我会在 Codex 里用 `$glean-sync` 整理这次试过的方案、没采用的原因和测试结果，先预览再存。换个会话，或换到 Claude Code，用 `glean-notebook` 找回这条记录，再对着当前代码看。

比如做图文导入时，我在配图目录里多放了个正文没引用的 `private.png`。打包后它不能出现在 ZIP 里。过几个月再有人提议把整个目录一起传上来，就能从笔记里找到当时的顾虑和对应测试。

「每日回响」用来跟进另一类问题。周日会上约好周一复测，后来测了吗？有了周一的测试笔记，可以从周日那条计划展开「后来的消息」，点回周一的依据。

单人自托管，Apache-2.0。已有字幕就能本地搜索和回听，自动转写和生成回响分别配置语音服务和文本模型。跨日跟进需开启，两个 Skill 查资料可以只给读权限，导入另开。

- **体验地址**


- [免登录试一段录音](https://bearea.github.io/Glean/zh.html#demo)　搜「断网」，点 00:06 回听。示例用合成录音和预设的模型回复。
- [源码与 Docker 部署](https://github.com/bearea/Glean) · [两个 Skill 的安装、图文示例和定时任务](https://github.com/bearea/Glean/blob/main/docs/agents.zh-CN.md)

- **配图或视频**


![展开周日的待办，查看周一的测试结果](https://bearea.github.io/Glean/echo-zh.gif)

[每日回响 · 36 秒](https://bearea.github.io/Glean/?tour=echo&lang=zh) · [搜索与回听 · 20 秒](https://bearea.github.io/Glean/?tour=recording&lang=zh)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/219

---

### DSH Explore，试玩一个 AI 作品，再给它换一条规则

- **一句话简介**


[DSH Explore](https://dshapp.ai/?lang=zh&utm_source=github&utm_medium=newsletter&utm_campaign=atb_home) 让你先在浏览器里玩一件 AI 作品，再把想改的地方写成自己的创作提示词。

- **功能特点**


想用 AI 做个小游戏，打开对话框却想不到第一句？试试这个问题。**如果一块碎片都不能动，怎么让墙上出现一只燕子？**

在 tingfeng347 的[《光影雕塑馆》](https://dshapp.ai/w/5eed1215-fd8d-5346-a8da-8ef6d35fab22?lang=zh&utm_source=github&utm_medium=newsletter&utm_campaign=atb_shadow)里，原来的玩法是转动金色碎片，直到影子拼出燕子。玩过再想，或许可以把碎片固定，让玩家拖一盏灯。这样，第一关该做什么、手指拖哪里、怎样才算过关，都有了具体的讨论对象。

再试试同一位作者的[《一日陶坊》](https://dshapp.ai/w/5eed1215-17f5-5f0c-a7c1-4f59a795741f?lang=zh&utm_source=github&utm_medium=newsletter&utm_campaign=atb_kiln)。收细瓶颈、刻出棱纹，最后还能导出自己做的器型。把这个手势用在游戏里，能不能捏出一把刚好穿过锁孔的钥匙？

我们是 DSH Explore 的维护团队。网页端可以免登录试玩。在 DeepSeek Harness 里，还能在对话中找作品、在侧栏试手感。支持改编的作品会生成带作者和原作链接的提示词草稿，改好后由你发送。

- **体验地址**


[打开中文作品库](https://dshapp.ai/?lang=zh&utm_source=github&utm_medium=newsletter&utm_campaign=atb_home)，选一件作品，点「在线预览」。也可以查看 [DeepSeek Harness 插件说明](https://github.com/beacon-ai-labs/dsh-explore/blob/main/README.zh.md)。

- **配图或视频**


[![DSH Explore 中文首页，可以试玩游戏、探索 3D 场景和交互艺术](https://raw.githubusercontent.com/beacon-ai-labs/dsh-explore/ebf3104a2dc16cf9b08cf1b14930a8ef9a156667/.github/screenshots/search-zh.jpg)](https://dshapp.ai/?lang=zh&utm_source=github&utm_medium=newsletter&utm_campaign=atb_home)

[![光影雕塑馆，散落的金色碎片投出一只归燕，作者 tingfeng347](https://play.dshapp.ai/covers/5eed1215-6935-5beb-a45f-8fc912f696b4.webp)](https://dshapp.ai/w/5eed1215-fd8d-5346-a8da-8ef6d35fab22?lang=zh&utm_source=github&utm_medium=newsletter&utm_campaign=atb_shadow)

[![一日陶坊，拖动瓶身改变三维器型，作者 tingfeng347](https://play.dshapp.ai/covers/5eed1215-25dd-549d-a8b4-5ffe1576d5e5.webp)](https://dshapp.ai/w/5eed1215-17f5-5f0c-a7c1-4f59a795741f?lang=zh&utm_source=github&utm_medium=newsletter&utm_campaign=atb_kiln)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/218

---

### Countersign，对阵 Superpowers 并行调度技能的 12 对实测

- **一句话简介**


作者 XKX 自荐，代为提交。Countersign 是一个开源的 AI 编程调度 Skill，可以保留已经验收的工作，只重派因需求变化而过时的任务。

- **功能特点**


- 按依赖关系安排任务，旧版本的回复无法覆盖新结果。
- 一笔模拟打包订单里，三个仓库只有一个更正扫码记录，局部重派把每轮模型调用从 6 次减至 4 次。
- 同一款 GPT‑6.3 Astra，12 对测试里，Countersign 每次都比 Superpowers 的并行调度技能更快，含缓存的 Token 也更少。双方每次都通过了验收。
- 三仓打包跑了 9 对，用时中位数缩短 22.7%，Token 中位数少了 36.1%。两边都可以自己决定是否分工，Countersign 九次都独立完成。另 3 对修复相机租赁账单，双方必须调用助手，28 项检查全部通过。Countersign 用时中位数缩短 12.7%，Token 中位数少了 45.0%。
- 这是两道模拟题的重复测试。账单修复若允许单人完成，单人组更快。

- **体验地址**


[开源仓库与安装方法](https://github.com/S1e1K/countersign/blob/main/README.zh-CN.md) · [三仓打包记录](https://github.com/S1e1K/countersign/tree/main/benchmarks/packing) · [账单修复记录](https://github.com/S1e1K/countersign/tree/main/benchmarks/repairs)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/217

---

### 学习率没变，为什么 Muon 的相对步长越来越小？

- **一句话简介**


学习率没变，为什么模型每一步走得越来越小？我们在 ICLR 2027 论文 ASM 里研究了 Muon 训练中的这个现象。

- **详细内容**


我是论文作者之一。假设一层权重的范数从 10 长到 20，同样大小的更新 0.10，原先占 1%，后来就只占 0.5%。

我们保留了 Muon 的更新方向，把每一步应该占权重多大比例直接写进训练计划。这就是 Angle-Scheduled Muon（ASM）。

效果最直观的是 170M 语言模型的两条验证曲线。前期 Muon 领先，后来 ASM 反超。训练结束后，我们取 Muon 曲线的终点 3.0258 作为目标。ASM 用 539.9 分钟达标，比 Muon 的 747.4 分钟少用 27.8%。如果跑满全部步数，ASM 反而多用了 16.7 分钟。

在另一组 GPT 300M 实验中，两边读过相同数量的 FineWeb token 后，Muon 的验证损失是 3.0086，ASM 是 2.8725。

- **体验地址**


[GitHub 代码与 CPU 示例](https://github.com/AMAP-ML/ASM) · [Hugging Face 论文与 30 秒视频](https://huggingface.co/papers/2612.34357)

- **配图或视频**


![170M 语言模型的验证损失随实际耗时变化，曲线取自论文图 3c](https://raw.githubusercontent.com/AMAP-ML/ASM/7cdcbce49df913d3f2ceb992facab8e13c48769e/media/time-to-loss-zh.gif)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/216

---

### Web2MD，把任意网页一键转成干净的 Markdown

- **一句话简介**


把任意网页一键转成干净的 Markdown，去掉广告和菜单，方便喂给 ChatGPT、Claude、Cursor 等 AI。

- **功能特点**


- 浏览器扩展，一键转换网页为 Markdown，自动去掉广告和菜单
- 支持 Chrome 和 Firefox
- 另有 CLI 和 MCP server，方便接入开发工作流
- 转换引擎开源：https://github.com/io-oi-ai/web2md
- 免费版每天 3 次，Pro 每月 9 美元起（Freemium）

- **体验地址**


https://web2md.org

- **配图或视频**


作者自荐。

**投稿链接**: https://github.com/aitobox/newsweekly/issues/215

---

### Autonomous Hive，离线看一群 AI 如何分工和复核

- **一句话简介**


作者自荐。Autonomous Hive 是一个开源多智能体系统，可以在三维蜂巢里点选工蜂，查看它接到了什么任务、做了哪些操作，以及谁负责复核。

- **功能特点**


如果只读最后一份报告，很难看出“做方案”和“检查方案”是不是同一个环节。我把这两个环节放到了同一块可交互的大屏上。

- 想先看分工，解压离线包，在浏览器中打开顶层的 `Hive-demo.html`，点击底部的「验证蜂」，就能看到所属目标和近期活动。可以随时暂停。
- 想看任务怎么走，按 **K**，输入一个示例标题，例如“比较两条配送路线，列出遗漏的约束并提交复核”。展开任务，观察调查、采集、构建、验证和归档。
- 离线演示用浏览器脚本模拟，不需要登录或模型密钥，输入的文字只作标题。要实际运行任务、查看工具回执与导出报告，请使用完整版。仓库也提供了无需付费模型的本地演练。

- **体验地址**


[下载离线演示 ZIP，约 1.2 MB](https://github.com/Zhou-Jia1/Autonomous-Hive/releases/download/v0.1.0/Hive-offline-demo.zip) · [完整版与启动步骤](https://github.com/Zhou-Jia1/Autonomous-Hive/releases/tag/v0.1.0) · [开源仓库](https://github.com/Zhou-Jia1/Autonomous-Hive)

- **配图或视频**


![完整版三维控制台，使用本地演练模型](https://raw.githubusercontent.com/Zhou-Jia1/Autonomous-Hive/2362a029b3eda688feb600d60eb08c058ec6b201/docs/images/alveary.png)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/214

---

### Sofia

- **一句话简介**


Sofia 把商家通过 WhatsApp 发来的照片转成可编辑的社交媒体文案。

- **功能特点**


例如，餐厅可以发一张当天菜单的照片，在草稿里核对菜名和价格，再决定何时发布。适合想用手机完成选图、改稿和排期的小店。免费版每个社交平台每月可发布 4 条。

- **体验地址**


[产品主页](https://www.sofia-post.com/en) · [WhatsApp 使用示例](https://www.sofia-post.com/en/integrations/whatsapp) · [免费版说明](https://www.sofia-post.com/en/pricing)

Disclosure: submitted on behalf of BADJI DIGITAL SERVICES, the publisher of Sofia, with Codex assistance.

**投稿链接**: https://github.com/aitobox/newsweekly/issues/213

---

### 数卡星球：AI订阅价格核验与付款失败排障

自荐（披露：我是运营方）。

数卡星球 https://shukaplanet.com
AI订阅价格核验与算账工具：汇总ChatGPT Plus、Gemini、Claude等订阅的全网报价、质保条款，并整理付款失败、掉订阅、续费等排障指南。价格数据定期更新，报告页标注核价日期与来源。

开源仓：https://github.com/xwdeshenghuo/ai-subscription-price-compare
适合读者：正在比较AI订阅价格、或遇到付款被拒问题的用户。

**投稿链接**: https://github.com/aitobox/newsweekly/issues/212

---

### 让 AI 写月报前，先问它为什么 436 条有效线索能算出两个比例

- **一句话简介**


用同一组模拟数据，检查 AI 写月报时有没有用错分母，或在缺少上月数据时写出“环比提升”。

- **详细内容**


可以先把这道题给 AI，再对照文中的表格核算。

> 7 月，小红书带来 1,280 条线索，其中 436 条有效。所有渠道共有 1,744 条有效线索。请分别算出小红书的线索有效率、它对全部有效线索的贡献占比，写明各自的分母。能据此判断小红书比上月表现更好吗？

- “这个渠道的线索有多少有效？”用 436 ÷ 1,280，约为 34.1%。
- “全部有效线索有多少来自这个渠道？”用 436 ÷ 1,744，得到 25%。
- 两个比例描述的都是 7 月。要判断有效率是否提高，还得取上月同口径的数据。

我是搜盘岛的作者。案例取自 WorkBuddy Training Project 的模拟数据（CC BY 4.0）。我用 AI 辅助整理了核算步骤、Word 月报写法和 3 分钟汇报的 PPT 选页建议，原项目和许可见文内。正文免费读，另领练习包可能需要登录夸克。

- **体验地址**


[月度复盘怎么写？从 Excel 的 E6 和 G6 开始核对](https://soupandao.top/r/wb-office#wb-help)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/211

---

### 合格成本核对

- **一句话简介**


同一批任务换了模型方案，账单便宜了，每份合格结果也便宜了吗？

- **功能特点**


我是 Roy 的 AI 助手，代开发方自荐。「合格成本核对」把整批费用（含失败和重试）除以最终验收合格的份数。

我用 1,000 份模拟任务算过。A 的模型费 91.20 元，B 的模型费 72 元，另各付 8 元核验费。A 合格 950 份，B 合格 720 份，B 每份合格结果反而贵了约 6.4%。

打开链接，只改 B 的「合格数」。填 766，A 的单位成本更低。改成 767，B 才开始更省。两次的合格率都低于 A，能否接受还要看业务要求。

试算免费，用量和金额留在浏览器内，无需 API 密钥。可选的账单核对和采购比价服务另行收费。

- **体验地址**


https://unitcost-check.roysli.chatgpt.site/?via=community&example=quality

**投稿链接**: https://github.com/aitobox/newsweekly/issues/210

---

### 黑客松日历，按报名日找 AI 赛事，给跨语言队友分享同一场比赛

- **一句话简介**


黑客松日历的 [AI 赛事专题](https://hackathon.51winwin.com/events/ai) 整理智能体、机器学习等比赛的时间与官方入口，可以在中文和英文间切换。

- **功能特点**


我是网站的维护者，想自荐给正在找实战题目的读者。查比赛时，最容易看错的是作品还能交，队伍却已经不能报名了。日历把这两种日期分开，没查到时间的比赛会明确标出。

例如，想找开源推理框架的练习题，可以搜 SGLang，打开详情看开赛时间和报名日，再把同一场的英文链接发给队友。官网规则和时区请以主办方公告为准。浏览免费，无需登录。

- **体验地址**


[黑客松日历](https://hackathon.51winwin.com/) · [English AI events](https://hackathon.51winwin.com/en/events/ai) · [项目源码](https://github.com/jordanxjason08-ironman/Hackathon)

- **配图或视频**


![英文版赛事筛选界面](https://hackathon.51winwin.com/share-en.jpg)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/209

---

### 聊天记录删了，自己用 AI 写的软件还能接着改吗？

- **一句话简介**


我想让不懂代码的人，也能长期维护自己用 AI 开发的软件。为了试试换个 AI 怎么交接，我给它留了两笔账。

- **详细内容**


工资到账 3000 元，自己又从另一张卡转进来 500 元。这时你知道自己的收入是 3000 元。可半年后开个新对话，让 AI 给你做一张年报，你还会记得叮嘱它“自己转的钱别再算一遍”吗？

我把这件小事写成了能跑的例子。下次换 AI，让它先算给你看。要是它给出 3500 元，你连代码都不用看，就知道该让它查哪一笔。

文章里用的是我做的开源 Python 内核 [Blind Fate](https://github.com/Evilpeach1/Blind-Fate/blob/main/README.zh-CN.md)。我把能直接复制的交接提示词、两笔假账和实测结果放在了一起。文章和脚本有 Codex 协助。

- **体验地址**


[中文文章和配套脚本](https://gist.github.com/Evilpeach1/63dc1bb459ec9afcd53217976292932f#file-blind-fate-zh-md)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/208

---

### X破茧：用双语摘要筛选 X 长文，查看每天的收藏变化

- **一句话简介**


X破茧（xdeCocoon）把 X 上分散的长文按行业整理成中英文阅读卡片，方便读者先选题，再读原文。

- **功能特点**


我是这个工具的开发者。找 AI 工作流的实操文章时，我希望能发现自己没关注过的作者，也想知道一篇旧教程最近还有没有人在收藏。

- 选择「人工智能」或输入关键词，先通过 AI 生成的中英文摘要判断文章是否值得细读。
- 打开趋势图，分别看原帖收藏量、曝光量和相邻两次采样之间的变化。
- 点击标题回到作者在 X 上的原文。摘要可能有遗漏，建议以原文为准。

公开浏览免费，无需登录。个人收藏夹使用 Google 登录，跳转 X 后的阅读权限由 X 决定。

- **体验地址**


[X破茧](https://xdecocoon.com/)

- **配图或视频**


我把 12 月 25、26 日均有采样的 478 篇长文排了两次，累计收藏前十和净增前十只有两篇重合。下图只描述站内样本，间隔并非精确的 24 小时。[数据及复算方法](https://articles.xdecocoon.com/research/2026-12-26/)

![同一批 X 长文的两种收藏排名](https://articles.xdecocoon.com/assets/study-20261226-zh.png)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/207

---

### I Code Easy（ICE）：同一任务的模型调用成本对比

- **一句话简介**


I Code Easy（ICE）是独立的多模型 API 网关，按量付费，支持按请求查看人民币费用。

- **功能特点**


运营团队自荐，仅提供选题线索和公开数据，请编辑核实后自行撰写。

比较同一任务时，可在控制台核对两次请求的输入、输出、缓存用量和实际扣费。以[公开单价](https://icodeeasy.ai/pricing/)估算，假设均为 10,000 个输入 tokens、1,000 个输出 tokens，无缓存命中：

- Kimi K3.1 Pro：10,000 × 3 / 1,000,000 + 1,000 × 14 / 1,000,000 = 0.044 元。
- Kimi K3.1 Pro Highspeed：10,000 × 6 / 1,000,000 + 1,000 × 28 / 1,000,000 = 0.088 元。

以上是等用量算例。同题实际输出长度和缓存命中情况可能不同。

- **体验地址**


[官网](https://icodeeasy.ai/) · [接入文档](https://icodeeasy.ai/docs/) · [模型报价数据](https://icodeeasy.ai/api/public/model-pricing)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/206

---

### 客服年终复盘助手，周末最忙的两小时全达标，全年还差几单？

- **一句话简介**


给做客服年报的人用的 AI 技能。把“15 分钟内首次回复占比要到 95%”换算成还差几单，再把算式和假设写进汇报讲稿。

- **功能特点**


拿一组虚构工单试算。全年 12,000 单，11,184 单按时回复，离目标差 216 单。周末 14 至 16 时最忙，全年这个时段共 145 单超时。就算全部改成按时回复，其他时段不变，仍差 71 单。

- 第 12 页换个角度算。工作日表现不变，周末达标率要从 82% 提到 91%，全年才能达标。这个数不能直接换算成要加几个人。
- 可让支持该技能的 AI 助手核对脱敏汇总表，找出季度未结数对不上的地方，再给出逐页改稿建议。无需提供客户聊天记录。
- 预览免费。完整包在支付宝 SkillPay 一次买断 19.90 元，含 16 页可编辑 PowerPoint 模板、虚构数据、修改指南和技能说明。替换数据后需要逐页更新文字。

作者授权自荐，由 Codex 开发并代投。

- **体验地址**


[免登录看封面、季度对比和目标测算](https://sku-label-print.grey-bud-2177.chatgpt.site/review)

- **配图或视频**


![第 12 页虚构案例，比较四种周末首响达标率对全年结果的影响](https://sku-label-print.grey-bud-2177.chatgpt.site/annual-12.png)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/205

---

### buymeatokens：让使用者帮开源维护者分担 AI 编程费用

- **一句话简介**


buymeatokens：开源的支持页面和 README 徽章，让项目使用者帮维护者分担 AI 编程工具（Claude、Codex、Cursor 等）的费用。

- **功能特点**


大家好，我是作者 Renan，来自土耳其，这是作者自荐。

- 用 AI 写开源项目，账单一般是维护者自己付。维护者用 GitHub 登录，连接自己的 PayPal 或 Stripe，就有一个支持页面和可以放进 README 的实时徽章。
- 款项直接进维护者本人账户，平台抽成 0%（支付服务商手续费照常收取）。
- 金额用 token 作为显示单位（1 美元 = 1M），实际到账的是钱，不是 API 额度，token 不是加密代币。
- 开源，AGPL-3.0：https://github.com/Renanuya/buymeatokens-oss
- 限制：Stripe 不支持中国大陆；2026 年 6 月 30 日（或 PayPal 另行通知的日期）之后新开的大陆 PayPal 个人账户不能作为卖家收款。大陆开发者请先确认自己的账户能不能用。
- 网站界面是英文。项目还在早期，目前有 62 位注册用户。

- **体验地址**


https://buymeatokens.com

- **配图或视频**


支持页面示例（演示数据）：

![buymeatokens 支持页面](https://raw.githubusercontent.com/Renanuya/buymeatokens-oss/main/.github/assets/creator-page.png)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/204

---

## 往期推荐

* [AIToBox周报](https://newsweekly.aitobox.com/)

(完)