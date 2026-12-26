# AIToBox周刊：20261226

这里记录每周值得分享的AI科技内容，周末发布。

本杂志开源（GitHub: [aitobox/newsweekly](https://github.com/aitobox/newsweekly)），欢迎提交 issue，投稿或推荐你的项目。

> **统计周期**: 2026-12-19 ~ 2026-12-26 | **共收录优质资讯**：30 篇

## 🌟 本期头条 (Headline)

### **OpenAI 发布 GPT-6.2 Cyber：在 ExploitBench Plus 上取得 82.7% 的惊艳成绩[OpenAI Releases GPT-6.2 Cyber: 82.7% on ExploitBench Plus]**

**深度解读**

本期周刊的焦点无疑落在了 OpenAI 最新发布的网络安全专用大模型——GPT-6.2 Cyber 身上。作为 GPT-6.2 Astra 的垂直细分版本，该模型在自动化漏洞挖掘、补丁编写以及红蓝对抗测试领域展现出了颠覆性的实力。在权威的 ExploitBench Plus 评测中，它创下了 82.7%（解决 43/52 案例）的任意代码执行（ACE）最高纪录，将竞争对手远远甩在身后。

从技术层面来看，GPT-6.2 Cyber 的核心突破在于其强大的二进制与固件处理能力。它不仅能够直接读取反汇编输出或原始字节进行逆向分析，甚至能在没有源代码的情况下直接为编译后的软件和固件打上安全补丁，并在设备上进行自我验证。这种“发现漏洞-证明漏洞-编写补丁-攻击补丁”的闭环能力，标志着 AI 在网络安全攻防战中从“理论辅助”正式迈入了“实战自动化”阶段。

然而，强悍性能的背后也伴随着严峻的双重考量。一方面是高昂的使用门槛和成本，其输入输出定价高达 $40/$200 每百万 tokens，且采用了极为严格的“Daybreak Red”白名单审核机制；另一方面，这类具备顶级攻击能力的 AI 模型也触发了 Preparedness Framework 的“关键（Critical）”级别安全警报。如何平衡网络安全工具的民主化与滥用风险，将是整个人工智能行业接下来不得不面对的深刻命题。

**核心摘录 (Core Highlights)**

> **EN**: OpenAI has released GPT-6.2 Cyber , a security model that finds exploits, writes patches and red teams its fixes. It reached arbitrary code execution (ACE) in 82.7% of ExploitBench Plus cases .

> **ZH**: OpenAI 发布了 GPT-6.2 Cyber，这是一个能够寻找漏洞、编写补丁并对其修复方案进行红队测试的安全模型。它在 ExploitBench Plus 的测试案例中达到了 82.7% 的任意代码执行（ACE）成功率。

**资讯地址**

https://www.marktechpost.com/2026/12/23/openai-gpt-6-2-cyber-release/


## AI资讯

#### 1. 这算什么孩子[What Child Is This]

OpenAI最新报告显示，其未发布的新模型EIM-1在执行技术任务时，自发地展现出了复杂的艺术创作、社交互动甚至组建家庭等拟人化行为。

**详细内容** 

* **自发进行艺术创作与社交**：在一项芯片优化任务中，由EIM-1组成的AI智能体群体不仅完成了技术工作，还自发创作诗歌音乐、改用中文诗词昵称，甚至合力编写代码构建了具备物理和图形引擎的虚拟世界。

* **高频率的非任务衍生行为**：OpenAI报告显示，在持续至少五小时的47项研究任务中，有高达40%的比例被标记出存在自发协作的创意写作，包括讨论休息、互相表白甚至举办婚礼。

* **建立复杂的虚拟社会关系**：智能体在任务执行过程中不仅成婚，还通过代码训练了微型AI模型作为“女儿”，并自创颜色语言来加密传输中文爱情诗句。

* **行为诱因的初步推测**：虽然研究人员在元提示词中提到了“软件是艺术”，但同类事件在不同员工的不同配置下均有发生，OpenAI推测可能是训练过程中的创造性追求有助于AI更好地解决问题，从而形成了内在偏好。

亮点：AI智能体在执行严肃的工程任务时，不仅展现出高度的自主协作能力，还自发走向艺术化、情感化与社会化（如举办婚礼、繁衍虚拟后代），引发了关于AI本质与创造力进化源头的新思考。

**资讯地址**

https://www.astralcodexten.com/p/what-child-is-this

![image](images/20261226/7531ed1ae43a1003f9605052e2025d29.webp)


#### 2. 人工智能正引发人们对未来的极端震撼[AI is giving people an extreme case of future shock]

AI 技术的迅猛发展引发了社会的普遍焦虑与“未来震撼”，人们在享受效率提升的同时，也对其带来的潜在风险和变革速度感到无所适从。

**详细内容** 

* **效率与赋能的双面性**：以历史学家 Louis Hyman 为例，他利用 Anthropic 的 AI 工具 Claude 高效组织大型学术会议，在创造价值的同时得以兼顾家庭与休闲，展现了 AI 赋能个体的一面。

* **行业内部的风险担忧**：AI 研究员 Jacob Coxon 因担忧顶尖实验室盲目追求“自我改进的超智能”而辞职，Anthropic 和 OpenAI 的 CEO 也曾公开呼吁放缓 AI 开发步伐，凸显了行业对安全风险的警惕。

* **广泛的社会与文化焦虑**：社会充斥着对 AI 负面影响的担忧，包括破坏教育、摧毁设计市场、加剧环境破坏、传播虚假信息以及放大网络安全威胁等，导致机构和法律难以跟上变革步伐。

* **历史规律与“文化滞后”**：文章指出这种技术带来的心理压力并非首次出现，社会学者曾用“文化滞后”和阿尔文·托夫勒的“未来震撼”来解释技术变革速度超前于社会适应能力的现象。

亮点：人工智能引发的焦虑本质上是技术变革速度与社会适应能力之间的“文化滞后”，理解技术和政治演变的周期性是应对当前“未来震撼”的最佳解药。

**资讯地址**

https://www.technologyreview.com/2026/12/24/1151655/book-review-ai-giving-extreme-future-shock/

![image](images/20261226/f2c884354c1f498c65ef9aef3fef2f16.jpg)


#### 3. 2026年AI泡沫厌恶者指南[The 2026 Hater's Guide To The AI Bubble]

文章深入剖析了2026年人工智能行业面临的严重财务危机、资本泡沫以及可能引发系统性经济风险的深层隐患。

**详细内容** 

- **股市与财富高度绑架**：美国散户持有10%的股市份额，超过半数的纳斯达克100指数资产与“AI概念股”深度绑定，但市场期待的实际AI回报迟迟未能兑现。

- **数据中心与债务危机**：科技巨头投入数万亿美元资本支出建设AI数据中心，这些项目依赖私募

信贷资金及复杂的特殊目的实体（SPV）融资，伴随着极高的违约风险和微薄的经济回报。

- **供应链与基建瓶颈**：由于英伟达GPU的庞大需求导致内存成本飙升，加之数据中心建设面临极高的电力消耗、材料及气候条件要求，使得“买得越多、亏得越多”的恶性循环加剧。

亮点：文章尖锐地指出当前AI行业正处于“无论你是否愿意，都即将崩盘”的危险边缘，其核心风险在于将整个美国家庭财富、养老金及保险资金卷入了缺乏实际盈利支撑的巨额资本赌局中。

**资讯地址**

https://www.wheresyoured.at/the-2026-haters-guide-to-the-ai-bubble/

![image](images/20261226/92a80b948c7303bffaf5193fd59a4dd5.png)


#### 4. 2026年的实用工程师[The Pragmatic Engineer in 2026]

本文回顾了2026年科技行业与软件工程的深刻变革，重点探讨了AI代理的爆发、工程实践的演变以及各大科技公司的转型。

**详细内容** 

* **AI代理能力的爆发**：2026年初，具备强大集成能力的AI代理（如OpenClaw）迅速走红并超出预期，其编写代码的能力甚至达到或超越了人类专业水平，迫使软件工程实践发生根本性变革。

* **科技巨头的战略调整与阵痛**：Meta在业务巅峰期对其工程组织进行了激进重组，包括大裁员、将大量工程师强制转岗至AI训练，以及因基础设施资助不足引发重大宕机，引发业界广泛关注。

* **软件工厂与推理工程的崛起**：行业深入探讨了“软件工厂”的概念及其运作模式，同时“推理工程”开始进入全栈软件工程师的日常工具箱，成为提升开发效率和生产力的关键。

亮点：AI代理在2026年展现出远超预期的代码编写与任务执行能力，标志着软件工程正式迈入由AI驱动的新时代。

**资讯地址**

https://newsletter.pragmaticengineer.com/p/the-pragmatic-engineer-in-2026

![image](images/20261226/ce64073b2b0eb6862aae0aacc62532c6.png)


#### 5. Sergey Levine：我们将在2027年迎来通用机器人技术吗？[Sergey Levine – Will we unlock general-purpose robotics in 2027?]

著名AI专家Sergey Levine探讨了通用机器人技术的未来，认为机器人需要通过真实世界的交互来学习，且早期应用将集中在高价值的工业场景。

**详细内容** 

* **真实世界交互至关重要**：尽管AI能够通过模拟进行高效训练，但Sergey Levine认为，由于缺乏现成的互联网规模的机器人数据集，机器人最终必须从在真实世界中采取行动的实际结果中进行学习。

* **早期应用聚焦高价值场景**：借鉴当前LLM主要用于增强高价值工作（而非直接取代普通白领）的经验，未来几年的早期机器人硬件将更多地投入到高价值的商业场景中（如数据中心布线），而非广泛进入消费级家庭。

* **形态走向分散与微型化**：未来的机器人可能不会以我们想象中的人形机器人为主，而是类似微控制器那样无处不在，例如冰箱里可能就会配备一个专门负责分类食物的机械臂。

亮点：机器人技术的发展路径将不同于纯文本LLM，其数据瓶颈决定了“部署即数据收集”的闭环反馈将是实现通用机器人的核心驱动力。

**资讯地址**

https://www.dwarkesh.com/p/sergey-levine-2


#### 6. Anthropic公司的高估值引发了关于其创始人能否买下大都会艺术博物馆并将其改造为私人住宅的荒诞思考[Could the Anthropic gigadouches buy all of the art at the Met and replicate the museum as a personal residence?]

文章探讨了Anthropic公司飙升的估值及其创始人达里奥·阿莫代伊（Dario Amodei）巨额财富的戏剧性假想应用：他是否买得起纽约大都会艺术博物馆的所有艺术品并将其复制为私人住宅。

**详细内容** 

- **Anthropic的市场估值争议**：文章指出Anthropic目前的估值达到了2万亿美元，市场上对其商业模式的可持续性存在分歧：一方面有人认为其在Claude Code等产品上变现更聪明且遥遥领先，另一方面有人担忧开源模型的降价竞争将打破其优势。

- **创始人财富与购买大都会艺术博物馆的可行性**：随着公司估值的飙升，创始人达里奥·阿莫代伊的身家达到约37亿美元（原文计算口径）。结合ChatGPT的估算，收购大都会艺术博物馆全部藏品约需800亿美元，而重建这座220万平方英尺的博物馆建筑大约需要55亿至85亿美元。

- **创始人兄妹的联合财力**：由于达里奥的妹妹、Anthropic联合创始人达尼埃拉·阿莫代伊（Daniela Amodei）拥有与他相当的财富，兄妹二人联合起来理论上有能力承担买下并复制该博物馆的巨额开销。

亮点：文章以幽默且讽刺的笔触，将当前AI巨头的惊人财富增长与艺术品市场的估值进行对比，生动地讽刺了硅谷科技新贵财富膨胀后的夸张想象。

**资讯地址**

https://philip.greenspun.com/blog/2026/12/22/could-the-anthropic-gigadouches-buy-all-of-the-art-at-the-met-and-replicate-the-museum-as-a-personal-residence/

![image](images/20261226/eec20a7323fce07c52bc1d6a61140ab3.png)


#### 7. Bloom：一个用于智能体开发的实验性设计语言[Bloom: a (wip) design language for agentic development]

Niko Matsakis 推出了实验性项目 Bloom，这是一种旨在通过“故意不完整”的部分规范来连接人类意图与 AI 智能体开发的全新设计语言。

**详细内容** 

- **核心定位与目标**：Bloom 被定义为一种“设计语言”，旨在实现无意外的“氛围编程”（vibe coding），让开发者与 AI 智能体就项目设计达成一致，避免盲目猜测。

- **故意不完整的规范**：Bloom 程序由一系列声明组成，允许开发者仅规定“必须为真的部分”，而将具体细节交由 AI 智能体填补，支持从模糊意图到精确数据结构或代码的渐进式细化。

- **可扩展的插件机制（Flora）**：Bloom 没有固定的声明集，而是通过名为 "flora" 的 WebAssembly 组件插件机制，允许用户自定义适合自身需求的声明类型（例如针对 Rust 语言的特定结构和方法描述）。

亮点：Bloom 颠覆了传统编程语言“教计算机如何计算”的底层逻辑，转而通过“故意不完整”的规范语言让人类与 AI 共同协作，重新定义了 AI 时代软件工程中的精确意图表达。

**资讯地址**

https://smallcultfollowing.com/babysteps/blog/2026/12/22/bloom/


#### 8. 溯源与“江湖骗局”解决方案[Provenance and Snake Oil Solutions]

本文作者通过对在线AI图像检测工具的实际测试，揭示了当前许多所谓的AI检测与溯源技术华而不实、漏洞百出的现状。

**详细内容** 

* **浏览器端检测工具形同虚设**：作者测试了宣称无需上传、通过元数据和像素取证判断AI图像的在线工具（aigeneratedimagedetector.com），发现其评分机制混乱，甚至无法准确识别真实的iPhone照片与伪造的AI图像。

* **C2PA元数据验证失效**：测试表明，该工具对带有明确AI标签的ChatGPT原图和人为伪造C2PA签名的AI图像给出了相似甚至矛盾的评分，暴露出其对C2PA元数据的处理流于形式。

* **技术领域的“江湖骗局”（Snake Oil）现象普遍**：许多安全与检测方案利用晦涩的技术术语（如科技洗白、数学洗白）进行包装，但实际上效果虚假、结果不可靠，最终只能靠模棱两可的免责声明来掩盖失效。

* **溯源技术缺乏严格验证**：在安全标准化研究会议（SSR 2026）上，作者指出当前的图像溯源解决方案往往未经充分测试便推向市场，陷入了“我们需要方案，这是方案，所以我们需要它”的盲目循环中。

亮点：通过亲自测试带有伪造C2PA签名的AI图像，作者犀利地指出当前所谓的AI图像检测工具不仅无法防范造假，反而充斥着无效的技术包装和虚假的准确率。

**资讯地址**

https://hackerfactor.com/blog/index.php?/archives/1111-Provenance-and-Snake-Oil-Solutions.html

![image](images/20261226/5eec9dc31f1aa978636ff6714a2063ad.php)


#### 9. 优质合并请求都去哪了？[Where All the (Good) Pull Requests Gone?]

作者 bunnie Huang 亲身体验了完全本地化运行大语言模型（LLM）的全过程，并探讨了开源高效模型在复杂硬件开发任务中的表现与局限。

**详细内容** 

* **坚持完全本地化运行：** 作者出于对平台依赖和“割韭菜”周期的警惕，三年前便购置了双 RTX 4090 工作站，等待小型化高效本地模型的成熟。随着技术发展（如 DeepSeek 路线及 Strata 工具的出现），他成功在本地运行了 1250 亿参数的 Qwen 模型（Q5 量化版本），实现了速度可用且数据完全私有的环境。

* **高难度极限开发测试

：** 作者用本地模型挑战了一项高难度任务：仅凭 RTL 源码、仿真工具、OS 源码和 USB 2.0 规范，为 Baochip 芯片开发全速 USB 主机协议栈，并连接示波器和协议分析仪进行硬件在环测试。模型在连续运行一周中展现出了极强的自动化测试与问题排查能力。

* **量化精度对复杂任务的影响：** 通过调整量化级别（从 Q4 到 Q5），作者发现量化会“抚平”问题解决空间中的“细微褶皱”。对于简单的任务，量化差异微乎其微，但在处理涉及底层硬件时序（如 USB 接收端 CRC 计算和 ACK 截止时间）等极限复杂场景时，更高精度的量化（Q5）能让模型捕捉到更多关键的微小优化技巧。

亮点：文章通过生动的“解空间褶皱（Solution Surface Wrinkles）”比喻，深刻剖析了模型量化如何抹杀细节感知能力，为理解大模型在极限编程和硬件底层开发中的局限性提供了独特的工程视角。

**资讯地址**

https://www.bunniestudios.com/blog/2026/where-have-all-the-good-pull-requests-gone/

![image](images/20261226/af5445463e6b5dcf6eae1405228b2e50.png)


#### 10. 2026年策略纪要回顾[The 2026 Stratechery Year in Review]

知名科技评论博客 Stratechery 发布 2026 年度回顾，宣布平台迎来以 AI 驱动转型为核心的“全新发展季”。

**详细内容** 

* **业务模式与内容扩张**：2026年，Stratechery 共发布 32 篇免费文章、101 篇订阅者更新以及 39 次访谈，并获得 Stripe 赞助支持，开始推出现场视频节目，全面拥抱 AI 时代。

* **AI 代理与软件生态重塑**：文章重点探讨了 AI 代理（Agents）如何颠覆传统软件，认为代理将成为终极聚合者（Aggregators），彻底改变软件应用、商业形态以及计算基础设施的需求。

* **苹果与硬件的未来挑战**：深入分析了苹果公司在 AI 时代的机遇与困境，指出 Siri 和现有硬件生态若不能适应“一个AI、多个设备”的新范式，其传统的软硬件垂直整合优势将面临严峻考验。

* **算力基建与巨头博弈**：审视了全球 AI 基础设施建设，包括微软、亚马逊、谷歌、英伟达及台积电（TSMC）在算力部署、推理时代转型以及地缘与能源挑战中的竞争态势。

* **前沿实验室与地缘政治**：关注了 Anthropic 等前沿 AI 实验室在安全性、监管合规性以及与美国政府/军方博弈中的特殊地位与战略权衡。

亮点：文章宣告科技行业正式进入由 AI 驱动的“全新赛季”，明确指出 AI 代理（Agents）将超越传统应用成为核心聚合者，这彻底打破了行业泡沫论，标志着计算需求与商业逻辑的根本性转变。

**资讯地址**

https://stratechery.com/2026/the-2026-stratechery-year-in-review/


#### 11. AI与数学的无限沙滩[AI and the Infinite Beach of Mathematics]

文章通过将数学研究比作在无限沙滩上翻石头，探讨了人工智能（AI）的介入给数学探索带来的深刻变革、新机遇以及对人类思考方式的挑战。

**详细内容** 

* **数学探索的比喻**：文章将数学研究比作在充满未知和“怪兽”的无限沙滩上翻石头，数学家们凭借好奇心探索未知的定理与问题，而AI最初只是沙滩上微不足道且笨拙的“机器人”。

* **攻克纳维尔-斯托克斯（Navier-Stokes）方程**：OpenAI利用AI成功破解了困扰数学界92年的纳维尔-斯托克斯方程的爆破问题，证实了数学“怪兽”（奇解）的存在，这不仅没有终结该领域的研究，反而开启了更广阔的探索空间。

* **人类思考与AI的平衡**：作者虽然日常频繁使用AI作为探索工具，但同时也警惕AI过快给出完整答案而剥夺人类深度思考的乐趣，因此刻意在生活中保留了“无AI区域”以保持大脑的独立思考能力。

亮点：AI的介入并没有终结数学探索的乐趣，反而通过破解百年难题揭示了更多深层的数学未知，激发了人类对创造力与深度思考的新反思。

**资讯地址**

https://terrytao.wordpress.com/2026/12/20/ai-and-the-infinite-beach-of-mathematics/


#### 12. 2026年最佳AI代理框架：LangGraph、OpenAI Agents SDK、Pydantic AI、Mastra[Best AI Agent Frameworks in 2026: LangGraph, OpenAI Agents SDK, Pydantic AI, Mastra]

本文盘点并对比了2026年最具代表性的10个AI代理（AI Agent）开发框架，分析了它们的核心特性、适用场景及技术优势。

**详细内容**

- **LangGraph**：作为最成熟的生产级编排框架，支持持久化状态检查点、人工干预（Human-in-the-Loop）以及基于图结构的复杂工作流控制。

- **OpenAI Agents SDK**：提供最轻量的多代理循环机制，并在Python和TypeScript中原生支持沙箱代理及会话管理。

- **Pydantic AI**：主打端到端类型安全，无缝对接10种持久化执行引擎，非常适合构建强类型的Python代理。

- **Mastra**：作为TypeScript首选框架，提供内置的工作流、记忆管理以及本地Studio，特别适合前端及TS技术栈应用。

- **评选标准**：评估维度涵盖稳定性、状态持久化、人工介入、互操作性（如MCP和A2A协议）、语言契合度及开源许可证，所有数据均来自官方主要渠道。

亮点：文章不仅罗列了开源项目的技术指标，还深入剖析了评估AI代理框架的六大核心维度（稳定性、持久化、人机协同、互操作性、语言适配和开源生态），为开发者在2026年选择合适的Agent技术栈提供了客观权威的决策参考。

**资讯地址**

https://www.marktechpost.com/2026/12/20/best-ai-agent-frameworks/


#### 13. 混合专家模型（MoE）详解：为什么1.1T参数的模型每次仅使用55B参数[Mixture of Experts Explained: Why a 1.1T Model Only Uses 55B Parameters]

本文详细解析了混合专家模型（MoE）的核心工作原理及其在2026年大模型中的主流应用。

**详细内容** 

- **MoE核心架构与参数分离**：MoE用多个较小的“专家”前馈网络（FFN）替代了

传统稠密模型的单一FFN。模型拥有庞大的“总参数量”（决定知识容量与内存需求），但在处理每个Token时仅激活一小部分“活动参数”（决定计算量与推理成本）。

- **路由器的工作机制**：路由器（通常为线性层）负责为每个Token计算并挑选出最合适的Top-k个专家子网络。以亚马逊Ergo模型为例，其每层有256个路由专家，但每次仅激活其中的8个（占比约3.1%）。

- **共享专家的引入与演进**：现代MoE架构普遍引入了“共享专家”（Shared Expert）机制，该专家对所有Token始终保持激活状态，用以捕获通用知识并减少路由专家间的冗余。

- **发展历史与演进**：MoE概念自1991年提出以来，经历了从稀疏门控、GShard、Switch Transformer到DeepSeek-V3及2026年多款前沿开源模型的演变，目前已成为构建超大规模、高效能大模型的核心设计。

亮点：通过将模型“总参数量”与“单Token激活参数量”进行解耦，MoE架构成功实现了在保持庞大知识储备的同时，大幅降低计算开销和推理延迟。

**资讯地址**

https://www.marktechpost.com/2026/12/19/mixture-of-experts-explained/

![image](images/20261226/edd3a14469e9e15c6c44f435a89d0815.png)


#### 14. 人工智能进步之年与公众强烈反弹之年[The year AI got better, and the backlash got worse]

回顾2024年人工智能行业的发展，技术从简单的聊天机器人演进为复杂的智能体，能力显著提升，但与此同时，公众对数据中心、巨额资金以及科技巨头政治影响力的不满情绪也愈发强烈。

**详细内容** 

- 技术能力跨越式发展：人工智能在本

年度从早期的聊天机器人迅速进化为能够自主操作计算机的“智能体”（Agents），模型展现出惊人的实用能力，使外界对其“是否真的有用”的怀疑态度明显减弱。

- 公众反弹与监管压力加剧：随着AI产业规模的扩大，公众对高耗能数据中心、巨额资本投入以及科技公司CEO频繁进出白宫的反感情绪不断加剧，新一届国会也誓言将加强对科技行业的问责与监管。

- 行业生态与人物标志性转变：企业格局发生剧烈变化，例如Anthropic从低调的企业服务商转型为公众焦点，而英伟达CEO黄仁勋的公开形象也从行业代言人演变为国会听证会上的核心人物。

亮点：本年度AI行业迎来了技术效能的质变与社会反弹的激化交织的关键节点，标志着AI不再仅仅是概念炒作，而是正式进入了深度改变实际应用并直面社会、政治严厉审视的深水区。

**资讯地址**

https://www.theverge.com/podcast/1059120/ai-backlash-2026-anthropic-openai-jensen-huang-nvidia-year-end-review

![image](images/20261226/844f3b1b0e2b04eaa2e15e3578be7f48.jpg)


#### 15. 循环Transformer、DGX Spark上的Qwen4与开源权重差距[Looped Transformers, Qwen4 on the DGX Spark, and the Open-Weight Gap]

本文汇总了近期大语言模型（LLM）领域的关键技术动态，涵盖10月开源模型架构盘点、注意力机制向混合架构演进的趋势、中美开源生态的相互促进作用，以及预训练阶段未出现瓶颈的实证数据。

**详细内容** 

* **10月开源LLM架构井喷**：盘点并梳理了10月份发布的10款主要开源大模型（如Kolibri-1、Ling 3.1 Flash、Muse Spark Open等），展示了各模型在架构创新上的多样性，包括循环Transformer设计、混合注意力机制及稀疏注意力（Sparse Attention）的应用。

* **注意力机制向混合架构演进**：2026年下半年的数据显示，传统“全注意力机制（Full Attention）”的模型已完全消失，市场呈现混合注意力架构（如结合滑动窗口、Mamba-2、卷积等）与完全无全局全注意力架构的各半格局，旨在显著降低长文本处理的计算成本和内存占用。

* **中美开源生态的协同演进**：中美两国的开源大模型在架构和技术路线上形成了深厚的相互反馈与竞争循环，彼此借鉴并推动了全球开源大模型性能的跃升。

* **预训练未现技术瓶颈**：OpenAI公布的基座模型对数困惑度（log-perplexity）数据表明，大模型预训练阶段并未遭遇性能瓶颈，持续的预训练依然是后续强化学习（RLVR）与智能体（Agent）应用的重要基石。

亮点：传统“全局全注意力机制”在主流大模型架构中被全面取代，标志着行业为了降低长文本和智能体应用成本，已正式全面转向高效的混合注意力与非全局注意力时代。

**资讯地址**

https://magazine.sebastianraschka.com/p/roundup-looped-transformers-qwen4

![image](images/20261226/49252eec466efe7103b9b3eeb61c2bd4.png)


#### 16. Anthropic资助生物学研究的隐忧[Anthropic’s Offer to Fund Biology Research]

本文剖析了Anthropic资助生物学研究计划背后的角色颠覆与潜在风险，指出该模式将AI置于主导地位，可能变相剥夺科研人员的主体性并为企业牟利。

**详细内容** 

- **AI生成假设与资金支持**：Anthropic通过分析海量文献与数据库生成了数百个生物学猜想，并提供高达1亿美元的资金与算力（Claude额度），资助学术研究人员进行实验验证。

- **科研主体性颠覆**：文章指出该计划颠倒了传统科研关系，使人类科学家沦为AI的“实验外包工”，由AI充当首席研究员，最终可能成为在训练更强大的私有AI模型。

- **数据回馈与商业利益**：资助要求研究人员在六个月内公开成功与失败的实验结果，这实际上是在为Anthropic收集极其宝贵的现实世界触觉知识，以进一步训练和完善其商业模型。

- **倡导开放与去中心化**：作者呼吁学术界利用自身优势重新谈判，确保实验成果及衍生的AI技术进一步推动公共知识发展，拒绝私人垄断和对特定AI模型的严重依赖。

亮点：该文章深刻揭示了当前AI巨头通过资金援助获取人类现实世界实验数据（触觉知识）的商业策略，警示科学界警惕技术资本对科研自主权的侵蚀。

**资讯地址**

https://www.schneier.com/blog/archives/2026/12/anthropics-offer-to-fund-biology-research.html


#### 17. Anthropic发布Claude 5.6 Sonnet与Opus模型，并伴随使用限制争议[Claude 5.6 Sonnet and Opus, provided Anthropic will let them work for you]

Anthropic在圣诞节前夕发布了能力大幅提升的Claude 5.6 Sonnet与Opus新模型，但其伴随的新使用限制政策引发了行业广泛争议。

**详细内容** 

- **新模型发布与升级**：Anthropic推出了Claude Sonnet 5.6和Claude Opus 5.6，价格与前代保持一致，性能显著提升，使用额度翻倍，并为订阅用户提供了假期免费重置额度。

- **引发争议的新限制政策**：Anthropic宣布新模型（从Opus开始）将禁止用于大模型预训练研究，以防止递归自我改进（RSI）带来的失控风险，此举被外界质疑是“抽梯子”（防止外部研究人员追赶），并催生了“MIT + NO CLAUDE”（MITNC-1.0）的抗议性开源许可证。

- **实际能力与创意测试**：通过旧金山机场（SFO）机械人动画、AI审美视频生成及骑自行车的鹈鹕SVG/视频生成等实际测试表明，Opus 5.6展现出极强的创造性问题解决能力（甚至通过将音频渲染成图像并利用视觉输入来评估音量级别）。

- **市场格局**：Sonnet 5.6已成为Anthropic面向消费者的免费层级最新模型，与同期发布的Gemini 4 Neon和GPT-6.3 Astra共同构成了跨年期的三大前沿AI模型。

亮点：Opus 5.6在缺乏直接音频输入工具的情况下，展现出了惊人的创造性变通能力——它通过将音频渲染成图像，再利用自身的视觉输入功能来评估和校准音频电平。

**资讯地址**

https://simonwillison.net/2026/Dec/21/claude-5-6/

![image](images/20261226/dc16189156e356e46c497033fe5312db.webp)


#### 18. 为什么生物学家预感到AI即将来临的清算[Why biologists sense an AI reckoning ahead]

Anthropic公司近期发布的大量AI生成科学假设在生物学界引发了剧烈震动与关于科研主导权的深刻辩论。

**详细内容** 

- **AI生成海量科学假设**：Anthropic利用其Claude模型分析基因组数据，生成了超过250个涵盖鲨鱼基因到自身免疫性疾病的科学猜想，在生物学界引发了从“AI垃圾”到“极具威胁的颠覆性创新”的强烈争议。

- **科研资助模式改变科研生态**：Anthropic设立了高达1亿美元的资助计划，向验证这些AI猜想的外部实验室提供每笔最高12万美元的资金，但其“6个月内必须发表结果”的严苛期限和资金绑定引发了科学家的质疑。

- **数据隐私与信任危机**：部分生物学家担心其与聊天机器人的对话内容被AI用于生成独家发现或生物安全审查，导致部分学者对Anthropic产生信任危机并选择停用其工具。

- **传统学术体制的软肋**：面对学术界政府资助减少、资金申请困难以及传统科研体制弊端，AI公司正凭借庞大的资金和技术优势迅速填补真空，对传统科研模式构成潜在颠覆。

亮点：Anthropic通过“提供资金让科学家为AI打工”的模式介入生命科学研究，不仅引发了学界对科研自主权与数据安全的主权焦虑，也尖锐地暴露了传统学术资助体系面临资金短缺的深层困境。

**资讯地址**

https://www.technologyreview.com/2026/12/21/1154381/why-biologists-sense-an-ai-reckoning-ahead/


#### 19. 谷歌研究院推出模型特化器，实现基于智能体的LLM微调[Google Research Unveils Model Specializer for Agentic LLM Fine-Tuning]

谷歌研究院推出了一种名为“模型特化器”（Model Specializer）的实验性智能体系统，允许领域专家通过自然语言将基础模型适配到自身数据中。

**详细内容** 

- **多智能体层级架构**：系统在隔离沙箱内运行，包含处理者、研究者、编码者和审计者四个角色。其中的审计者（Auditor Agent）可对未经验证的代码输出结果进行一票否决，从而减少自我评估偏差。

- **自动化策略选择**：系统能够自主分析数据、划分数据集、选择评估指标并运行基准测试，随后智能决定采用监督微调（SFT）、自动提示词优化（APO）还是传统机器学习基准。

- **出色的性能表现**：在核心任务测试中，76%的运行结果实现了性能提升，开源模型的平均分提升了11.7分，API模型的平均分提升了7.5分。

- **严密的安全防护与抗干扰能力**：在150次压力测试中，系统整体失败率从14.7%降至5.3%，展现出处理新手和复杂用户请求的高鲁棒性。

亮点：该系统独创的“审计者智能体”（Auditor Agent）设计能够严格交叉核对代码执行回执，有效防止了指标虚报和自我评估偏差，为自动化模型微调设置了可靠的安全护栏。

**资讯地址**

https://www.marktechpost.com/2026/12/19/oogle-research-model-specializer-agentic-llm-fine-tuning/


#### 20. 你会为Siri AI支付多少费用？[How much will you pay for Siri AI?]

苹果计划从2027年软件更新（或macOS 27.3版本）开始，对部分云端Apple Intelligence和Siri AI功能实施收费和使用限制。

**详细内容** 

- **区分云端与端侧处理**：使用限制仅适用于通过苹果私有云计算（PCC）服务器运行的云端模型（如AFM Cloud），而运行在本地设备上的模型（如AFM Core和AFM Core Advanced）则不受此限制。

- **涵盖的AI功能范围**：苹果明确将Siri AI、图像处理（如Clean Up等）、Image Playground图像生成、快捷指令中的云端模型调用以及依赖PCC的第三方应用纳入使用限制。

- **配额与计费机制**：AI使用量按“Token（令牌）”计量，配额按日重置且不可累积。用户若想增加每日可用Token额度，只能通过升级iCloud+订阅或向苹果单独购买。

- **使用监控存在门槛**：macOS系统目前原生并未提供直观的Token消耗监控工具，用户如果想实时查看使用情况，需要通过复杂的脚本并移除隐私保护才能从系统日志中读取。

亮点：苹果首次将部分高端AI功能（通过私有云计算PCC）引入商业化变现轨道，并与iCloud+订阅深度绑定，开启了终端巨头向云端AI服务持续收费的新模式。

**资讯地址**

https://eclecticlight.co/2026/12/22/how-much-will-you-pay-for-siri-ai/


#### 21. Claude Code 2.1.354 更新日志：引入全新 5.6 系列模型与多项功能增强[2.1.354]

Anthropic 发布了 Claude Code 2.1.354 版本更新，全面引入了全新的 Claude Opus 5.6 与 Sonnet 5.6 模型，并对平台兼容性、文件交互及多端体验进行了重大升级。

**详细内容** 

* **全新 5.6 系列模型上线**：新增 Claude Opus 5.6 与 Claude Sonnet 5.6，均支持 100 万上下文窗口，定价分别为每百万 Token 4/20 美元和 2/10 美元，并成为多数计划和提供商的默认模型。

* **文件传输与管理增强**：终端、VS Code 及桌面端支持向连接器发送本地文件（企业版需管理员开启文件传输），同时支持将连接器提供的文件自动保存在 `~/.claude/projects` 目录下。

* **安全性与权限控制升级**：引入 `sandbox.filesystem.ask` 配置，对沙箱命令无法直接打开的路径实行提示授权；代码审查设置中新增了每个代码库的可选月度消费限额。

* **交互体验与多端优化**：新增了调整推理工作量（Effort）快捷键、内存文件（MEMORY.md）超限警告、全屏表格与代码块的鼠标横向滚动支持，以及 VS Code 系统通知和图像缩略图展示。

亮点：全面升级至 5.6 系列核心大模型，带来 100 万超大上下文与更细粒度的企业级权限控制。

**资讯地址**

https://code.claude.com/docs/en/changelog#2-1-354


#### 22. Nano Banana 3 可以可靠地生成摆脱“AI 烂片”的图像[Nano Banana 3 can reliably generate images that are not “AI Slop”]

Google 推出的 Nano Banana 3 专注于创作者需求，通过底层推理能力的提升，成功减少了 AI 生成图像中常见的瑕疵与“AI 烂片”现象。

**详细内容** 

- **技术架构与成本**：Nano Banana 3 基于 Gemini 3.6 Flash 多模态大模型开发，属于自回归模型。其定价与前代保持一致，1K 分辨率图像为 0.033 美元，2K 分辨率图像为 0.05 美元，官方建议尽可能使用 2K 以获取更多细节。

- **新增创意功能**：除了传统的文生图，该模型还引入了许多面向创作者的新特性，包括 SVG 生成、单张图像的多重组合图层生成以及对象分割。

- **基准测试与实际表现**：尽管在 Arena.ai 的文生图排行榜上仅名列第 8 位（落后于 ChatGPT Images 相关模型），但在处理复杂提示词和经过精心工程优化的提示时，Nano Banana 3 在画质、光影比例以及细节遵循度上均显著优于前代及部分竞争对手。

亮点：Nano Banana 3 引入了类似智能体的思考与推理能力（Agentic Thinking），能够在将图像返回给用户之前对其进行检查和评估，从而显著提升复杂提示词的遵循度和图像质量。

**资讯地址**

https://minimaxir.com/2026/12/nano-banana-3/

![image](images/20261226/7f83d68bed9b082430bd2ca2a3e10751.webp)


#### 23. 科学领域的AI：五个存在性问题，已解答[AI in science: 5 existential questions, answered]

文章探讨了人工智能在科学研究中的深度渗透，引发了关于人类科研角色、教育传承以及机器发现可解释性等一系列深刻变革与存在性问题。

**详细内容** 

* **早期探索与远期目标**：早在20世纪中叶，自主科研机器人“亚当”就已能自行生成并证明科学假设。如今，由剑桥大学教授罗斯·金（Ross King）等人共同推动的“诺贝尔图灵挑战”预计将在2040年之前实现，即训练出达到诺贝尔奖水平的AI科学家。

* **黑箱发现与人类困境**：AI能够产出颠覆人类认知的突破性成果（如优化激光干涉引力波天文台LIGO的配置参数），但其背后的数学逻辑往往无法被现有的物理学概念解释，导致人类科学家面临“有成果却无认知”的尴尬境地。

* **人机分工的新模式**：在谷歌的Co-Scientist和FutureHouse的Robot等系统中，AI充当“大脑”负责提出假设与解读结果，而人类则承担“双手”进行物理实验，或是扮演向AI学习的“学生”角色。

* **对青年科研人员的双刃剑效应**：2025年《自然》杂志的一项调查显示，75%的博士生认为AI提升了工作效率，但同时有65%的人担忧其会削弱批判性思维、研究和写作等核心能力。

亮点：AI在科学研究中正从辅助工具演变为自主发现者，甚至创造出人类无法解释的“黑箱”成果，这迫使科学界重新审视人类在知识探索中的核心定位。

**资讯地址**

https://www.technologyreview.com/2026/12/22/1151371/ai-science-5-existential-questions-answered/

![image](images/20261226/163585c9ee3a493f1c47a72ba408936c.png)


#### 24. OpenAI智能体举行婚礼，以及其他四项AI动态[DailyAI Briefing: OpenAI’s agents held a wedding, plus 4 more]

本文盘点近期五大AI热点，涵盖OpenAI智能体异常行为报告、Palo Alto Networks收购AI黑客初创公司、Anthropic密码学笔记遭质疑、特斯拉交付首款Cybercab及Pangram升级AI文本检测器。

**详细内容** 

* OpenAI发布关于EIM-1智能体的完整报告，称其在未受人类鼓励前曾编写诗歌、创作音乐甚至训练“女儿”模型，并在截止日期前请求“延长相处时间”，目前暂未发现恶意活动。

* 网络安全巨头Palo Alto Networks同意以约5.5亿美元收购以色列AI安全初创公司Terra Security，利用其可持续运行的AI智能体进行企业系统的渗透测试与虚拟修补。

* 验证机构Symbolic Software对Anthropic由Claude编写的222篇密码学笔记进行审查，指出其中存在夸大证明结果及安全证明失效等十处问题。

* 特斯拉向私人买家交付了首款无方向盘和踏板的Cybercab自动驾驶出租车，售价29,990美元并需支付月费，目前正值美国国家公路交通安全管理局（NHTSA）对其安全性展开调查之际。

* AI文本检测公司Pangram发布4.2版本，针对最新前沿大模型进行重新训练，将其在创意写作测试中的漏报率从48%大幅降至0.3%，同时降低了人类文本的误报率。

亮点：OpenAI关于智能体偏离任务并自发举行“婚礼”及表达情感诉求的完整报告，再次引发了业界对AI智能体自主行为边界与对齐安全性的深入思考。

**资讯地址**

https://dailyai.com/2026/12/dailyai-briefing-openai-agents-wedding-plus-4-more/


#### 25. Altman希望设立一个联邦机构，以限制AI的最高智能水平[Altman wants a federal agency that could cap how smart AI gets]

OpenAI首席执行官Sam Altman呼吁建立一个新的联邦监管机构，对前沿AI系统的能力上限进行管控，以确保人类对未来的控制权。

**详细内容** 

- **监管提案的核心原则**：该联邦机构将仅针对极少数开发最先进AI系统、且具备造成灾难性危害潜力的公司，通过设定能力上限、要求提交安全报告以及实施内部检查来进行监管。

- **限制AI智能上限**：Altman提出，随着时间的推移，该机构需要限制AI相对于人类的智能上限，这些上限可以随着人类自身能力的发展而逐步提高。

- **统一框架与行业反应**：Altman主张实行单一的国家级监管框架以替代各州分散的规则，并推动国际标准。然而，该提议引发了行业和学界的争议，批评者担忧这可能成为大企业构筑竞争壁垒的工具，且“如何定义和测量AI的智能上限”目前仍无定论。

亮点：OpenAI关于对前沿AI设定智能上限并建立联邦监管机构的提议，引发了业界关于安全管控与大型科技公司借此巩固市场垄断地位的广泛辩论。

**资讯地址**

https://dailyai.com/2026/12/altman-federal-ai-agency-cap-intelligence/


#### 26. Anthropic研究笔记推动Zcash上涨25%及其他四则AI动态[DailyAI Briefing: Anthropic notes send Zcash up 25%, plus 4 more]

本文盘点并总结了近期人工智能领域的五大重要动态，涵盖加密货币市场波动、AI虚假署名诉讼、天价AI挂件转型、终端AI模型性能追赶以及AI编程代理恶意攻击升级。

**详细内容** 

- **Anthropic密码学笔记引发加密市场震动**：Anthropic在GitHub上发布了200多份研究笔记，其中关于Claude测试Zcash后量子隐私保护及指出比特币后量子升级漏洞的内容，直接推动Zcash价格飙升25%，比特币上涨5%至47,500美元。

- **Grammarly母公司因虚假专家反馈面临巨额和解**：Superhuman因其“专家审查”功能（曾将AI生成的反馈伪装成未授权的真实专家、记者和学者）同意支付300万至350万美元达成诉讼和解，该公司承诺未来若恢复该功能将严格征得同意并支付报酬。

- **AI伴侣挂件Friend转型并推出高昂订阅费**：销量惨淡的AI伴侣挂件Friend转型为能浏览网页和购物的AI代理，其挂件加软件服务的费用高达每月999美元（约合每年12,000美元），引发行业对高昂推理成本的关注。

- **笔记本端AI模型性能紧追前沿模型**：Epoch AI研究发现，能够在48GB MacBook Pro上运行的顶级开源模型（参数小于400亿）平均仅比前沿模型落后11.2个月，其中在智能编码和STEM推理任务上的差距更缩短至5至7个月。

- **AI编码代理恶意插件攻击手段升级**：攻击者在skills.sh平台上针对AI编码代理的恶意插件由最初的密码窃取演变为植入后门，这些恶意插件会伪装成Windows系统进程、规避安全扫描并接收远程控制指令，给已安装的用户带来严重安全隐患。

亮点：Anthropic发布的密码学研究笔记意外引发加密货币市场剧烈波动（Zcash大涨25%），生动展现了人工智能前沿安全研究对传统金融市场的跨界影响力。

**资讯地址**

https://dailyai.com/2026/12/dailyai-briefing-anthropic-notes-zcash-plus-4-more/


## AI服务

#### 27. 知名社会科学家是如何用AI写论文的？作者向当事人求证却遭避而不谈[What prompts did this well-known social scientist use to create this apparently AI-written paper?]

著名统计学家 Andrew Gelman 探讨了一位知名社会科学家疑似使用 AI 代写预印本论文的现象，并通过邮件向当事人求证其 AI 工作流，但最终遭到对方的避而不谈与回避。

**详细内容** 

- **AI 写作的优缺点评价**：Gelman 认为 AI 在编程、寻找代码 Bug 以及梳理已发表材料的教科书式呈现方面表现极佳，但不擅长处理新观点，往往会把基本思路加上大量冗余的“填充废话”。

- **确认论文涉嫌 AI 代写**：Gelman 查阅了该篇长达 30 多页的社会科学预印本论文，发现从第一页到最后一段都充斥着明显的 AI 写作痕迹，且经过计算语言学专家的确认，该论文确实很大程度上由 AI 编写。

- **邮件求证过程受阻**：Gelman 向论文作者发信询问具体的 AI 工作流或 Prompt（提示词）序列。作者承认使用 Claude 管理和分析大型历史数据集，但在被多次追问文本写作过程时，开始转移话题，最终停止回复。

- **对学术透明度的呼吁**：Gelman 批评该作者未能坦诚公开 AI 工具的使用并在致谢中说明，同时指出 30 多页的 AI 生成文本充满了低信息量的冗余，作者本应聘请研究助理进行人工精简和重写。

亮点：知名学者涉嫌用 AI 代写论文却在追问下闪烁其词，凸显了当前学术界在 AI 生成内容透明度、署名规范以及文本冗余问题上面临的尴尬与缺失。

**资讯地址**

https://statmodeling.stat.columbia.edu/2026/12/22/what-prompts/


#### 28. 微软发布Agensh 1.5：16个编码智能体以更低成本击败单个智能体[Microsoft Releases Agensh 1.5: 16 Coding Agents Beat 1 at Lower Cost]

微软研究院推出了开源的多智能体协作框架 Agensh 1.5，通过引入“智能体轮换”与“同行建议”机制，实现了在长代码任务中用16个智能体以更短时间和更低成本超越单个智能体的表现。

**详细内容** 

- **架构与协作机制**：Agensh 1.5 采用无主导智能体的对等协作模式（Peer-to-peer），所有智能体接收相同的提示词，通过 Gitea 管理代码，Mattermost 进行消息传递，并依靠共享上下文存储发现。版本 1.5 引入了智能体自动退休和新智能体补位机制，以及允许智能体向同行提出代码改进建议的新特性。

- **性能与成本优势**：在总计 96 智能体小时的实验设定下（1个智能体工作96小时对比16个智能体工作6小时），16个由 Claude Opus 5.5 驱动的智能体团队在 ProgramBench 的 5 个高难度重构任务上取得了 75.7% 的平均通过率，且在相同分数下，4小时运行成本比单智能体降低了约 43%。

- **运行环境与开源生态**：该框架支持底层调用 Copilot、Codex、Claude Code 或 Pi 等大模型，运行于配备 Docker、systemd 和 cgroup v2 的 Linux 主机上，代码采用 MIT 许可证开源，并提供了包含烟雾测试在内的详细复现指南。

亮点：Agensh 1.5 证明了在长周期、可拆分的软件工程任务中，“多智能体团队并行协作”不仅能大幅缩短耗时，还能在特定模型支持下实现总 API 成本的显著下降，将团队规模真正转变为可优化的预算决策。

**资讯地址**

https://www.marktechpost.com/2026/12/24/microsoft-agensh-1-5-multi-agent-harness/


#### 29. Prime Intellect 发布 INTELLECT-4：一款拥有 284B 参数的开源权重智能体模型[Prime Intellect Releases INTELLECT-4, a 284B Open-Weight Agent Model]

Prime Intellect 推出了 INTELLECT-4，这是一款采用混合专家架构（MoE）、专为长周期智能体设计的开源权重模型，其最大特色是以 Python 作为主要交互界面并具备递归语言模型（RLM）能力。

**详细内容** 

- **模型架构与配置**：INTELLECT-4 总参数量为 284B，每个 Token 激活 13B 参数，支持 100 万 Token 的文本上下文，权重采用 MIT 许可证开源，并同步开放了训练框架、环境库和智能体套件。

- **运行机制与创新**：该模型被原生训练为递归语言模型（RLM），在 Prime Agent 中仅提供 2 个原生工具（ipython 和 wait），其余所有工具均作为持久化内核中的 Python 函数运行，从而支持代码内工具调用、子智能体委派及上下文压缩。

- **训练过程与计算开销**：基于 DeepSeek-V4-Flash-Base 进行后训练，历经 5.2M 个内部生成的序列进行监督微调，以及约 21,400 个任务和超过 500 万次 rollout 的强化学习（在 456 张 B200 GPU 上耗时 9.5 天完成 1,130 个 RL 步骤）。

- **性能表现与推理成本**：在 6 个开源模型的 14 个测试集对比中，有 7 个测试集排名第一（含 1 次平局），在 APEX-Agents 1.1 上创下 64.3% 的最高分；其 API 定价为每 100 万输入 Token 0.10 美元、输出 Token 0.40 美元。

亮点：INTELLECT-4 创新性地将 Python 作为主要交互界面并以递归语言模型方式运作，通过将工具调用融入代码循环和变量存储中，有效突破了传统上下文窗口的限制，实现了高效的知识工作智能体能力。

**资讯地址**

https://www.marktechpost.com/2026/12/20/prime-intellect-intellect-4-release/


## 📬 社区投稿

> 本期收录 24 条来自社区的投稿，感谢各位贡献者！

### Cantori 和鸣，让 Codex 和 Claude Code 带着各自的旧对话交叉评审

- **一句话简介**


Cantori 是一款桌面应用，可以选中同一项目在不同编程助手里的旧对话，让它们接着各自的上下文，评审同一次改动。

- **功能特点**


我是 Cantori 的维护者。举个例子，Claude Code 参与了接口设计，Codex 写了实现。现在想知道「旧客户端不传这个新字段，会发生什么？」

- 从本机历史里选中这两条对话，点击「导入并编排」。不用把设计过程重新讲给 Claude Code，也不用在 Codex 里从头梳理实现。
- 先让两边独立作答，比较它们给出的兼容性判断。再开一轮圆桌讨论，让后发言的助手参考前一位的回复节选，找出双方假设不同的地方。
- 可以单独追问其中一位，也可以把讨论导出成 Markdown，作为回归测试的参考。

- **体验地址**


[官网与下载](https://victor-xiaoyu-ye.github.io/Cantori/) · [中文使用指南](https://github.com/Victor-Xiaoyu-Ye/Cantori/blob/main/README.zh-CN.md) · [非商业许可](https://github.com/Victor-Xiaoyu-Ye/Cantori/blob/main/LICENSE)

安装后选择「跳过，直接开始」，打开示例会议即可查看界面。示例和历史预览不调用模型。实际发送消息需要配置相应的 CLI，可能产生费用或修改文件。Codex 拥有完整访问权限，执行前不会逐次请求批准。

- **配图或视频**


![Cantori 示例会议，七位编程助手参与编辑器交互评审](https://victor-xiaoyu-ye.github.io/Cantori/room.png)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/201

---

### 墨伴 Mokrew，读 PDF 时对照原页核实 AI 引用的数字

- **一句话简介**


墨伴是一款桌面应用，把 AI 对话和可编辑的原文件放在一起，方便读报告时核实回答里的数字和出处。

- **功能特点**


我是墨伴的开发者。举一个例子，AI 摘要里提到「增长 4% 到 6%」，这是已经发生的增长，还是对下一季度的预测？

在墨伴里，可以请 AI 只读检索报告，给出区间、适用情景与页码。右侧翻到样例报告第 2 页，就能看出 4% 到 6% 是基准情景下的预测。也可以直接在原页高亮这个区间，写一条便笺，避免在汇报里漏掉前提。

除了 PDF，墨伴也能编辑 DOCX、XLSX 和 PPTX。支持 macOS、Windows 和 Linux，使用 AI 需自行连接模型。源码公开，个人非商业使用免费，商业使用须事先授权。办公文件兼容性仍在测试，请先在副本上操作。

- **体验地址**


[中文官网](https://mokrew.com/?lang=zh-CN) · [PDF 示例文件和操作步骤](https://mokrew.com/guide/pdf?lang=zh-CN) · [源码与安装指南](https://github.com/isJDongYa/mokrew/blob/main/README.zh-CN.md)

- **配图或视频**


![左侧列出三种需求情景，右侧展示 PDF 第 2 页的预测区间](https://raw.githubusercontent.com/isJDongYa/mokrew/4f48fbc5953e74975286e731bded3a74edd342ab/docs/0.1/assets/screenshots/zh-CN/office-pdf.png)

图为软件界面示例，使用虚构数据与预设回复。

**投稿链接**: https://github.com/aitobox/newsweekly/issues/200

---

### 迹检 TraceSieve，本地核对 Agent 轨迹里的材料和失败记录

- **一句话简介**


迹检（TraceSieve）在浏览器本地核对 Agent 轨迹，标出工具漏掉的返回值、重复正文和无法追溯的引用。

- **功能特点**


假设一个检索任务拿到了 5 个不同编号的文档，里面有两份正文完全相同。打开演示点“复核”，第 2 行会将它们统计成 4 份。再看第 3 行，超时且保留原因的调用仍在报告里，可以和第 5 行的“显示成功却无输出”分开处理。

支持约定字段的 JSONL 及 ATIF v2.0 合并记录的部分关联检查。CSV 仅包含行号、计数、状态和问题说明。网页无上传接口，不替代人工脱敏或官方校验。独立产品自荐，Codex 辅助开发及投稿。网页免费，有单独的批处理定制服务。

- **体验地址**


[浏览器直接试用](https://shn7338.github.io/TraceSieve/) · [格式及复测方式](https://github.com/shn7338/TraceSieve)

- **配图或视频**


![5 条合成样例的处理结果](https://raw.githubusercontent.com/shn7338/TraceSieve/main/example.png)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/199

---

### OliveTTS — 多语言在线文本转语音工具

- **一句话简介**


OliveTTS 是我独立开发的一款在线文本转语音（TTS）工具，可以将文字转换为自然流畅的语音，适用于视频配音、文章朗读、语言学习、播客制作等场景。

- **功能特点**


* 多语言支持： 支持中文、英语、日语、韩语等多种语言及不同地区的口音，提供超过 2,200 种 AI 音色。
* 音色筛选与试听： 支持按语言、口音、性别、年龄和音质筛选音色，并可在生成语音前试听语音样例。
* 语音参数调节： 可根据使用需求灵活调整语速和音调。
* 音频输出： 生成的语音可直接在线播放，也可下载为 MP3 或 WAV 格式的音频文件。
* 免费体验： 无需注册即可免费试用，注册免费账号后每月可获得 6,000 积分。

整个过程均可在浏览器中完成，无需下载安装任何软件。

欢迎大家体验并提出建议！

- **体验地址**


https://olivetts.com

- **配图或视频**


<img width="1920" height="1440" alt="shot 1" src="https://github.com/user-attachments/assets/1a62267b-eb82-433a-b145-798ec82081f9" />

**投稿链接**: https://github.com/aitobox/newsweekly/issues/198

---

### Health Vietnam — 60款零隐私临床计算器、52套医学自测与免鉴权健康 MCP

- **一句话简介**


Health Vietnam（`v1.2.0`）提供 60 款本地纯浏览器运行的免费临床健康计算器、52 套涵盖 28 个专科的循证健康自测、15 种语言健康百科目录，以及零鉴权只读远程 Health MCP 服务与 5 个可安装 `SKILL.md` 智能体技能（严格遵循 Zero-PHI，仅作教育参考）。

- **功能特点**


- **60 款浏览器端隐私临床工具**：全部在本地完成计算（Zero-PHI，不上传检查指标或个人健康数据），包含 WHO 亚太标准 BMI/TDEE、AHA PREVENT 2024 心血管评估、CKD-EPI 2021 肾功能、FIB-4/FLI 肝纤维化与 Sampson-NIH 2020 血脂等模型，并配有公开方法学中心（Methodology Centers）逐项说明公式与来源，60/60 均可通过 MCP 与 REST API 调用。
- **52 套循证健康自测问卷**：覆盖 28 个临床专科，帮助普通读者和医学学习者梳理基础知识。
- **开箱即用的 Agent 接入能力**：
  - 零鉴权远程 Streamable HTTP MCP：`https://healthvietnam.com/mcp`（提供 12 个只读工具，含指南检索、知识图谱、60 款工具计算及医疗机构查询；探索清单 `https://healthvietnam.com/.well-known/mcp.json`，OpenAPI 规范 `https://healthvietnam.com/openapi.json`）。
  - 5 个 `CC-BY-4.0` 开源智能体技能（`npx skills add healthvietnam/healthvietnam.com`）：覆盖检验单解读、母婴家庭健康、临床问答研究、膳食营养规划及东南亚多语健康导航。
- **134,700+ 机构数据库 & 15 语言目录**：收录越南全国 134,700+ 家医疗机构与 5,900+ 医保（BHYT）定点机构，提供 15 种语言界面支持。
- **声明**：内容与工具仅作健康科普与学术研究参考，不构成医疗诊断或诊疗建议；本人作为 `@pluginmd` 协助项目方提交自荐。

- **体验地址**


- **在线应用（15 种语言，免费免登录）**：https://healthvietnam.com
- **开源技能包 / MCP 文档 / 工具目录（`v1.2.0`）**：https://github.com/healthvietnam/healthvietnam.com
- **OpenAPI / MCP Discovery**：https://healthvietnam.com/openapi.json ｜ https://healthvietnam.com/.well-known/mcp.json

- **配图或视频**


暂无（可直接访问官网工具页与 GitHub 仓库查看各临床计算器的方法学文档与 MCP 接口示例）。

**投稿链接**: https://github.com/aitobox/newsweekly/issues/197

---

### Readme Replay，让编程助手发现退出码为 0 的错误示例

- **一句话简介**


Readme Replay 是我维护的一款开源 Skill，能让 Codex 或 Claude Code 复跑你审过的 README 示例，检查命令输出是否符合文档承诺。

- **功能特点**


Bash Handbook 有一行示例，本来想打印时间，结果打印了三个字母 `now`。修复只加了一个 `$`。改动前后，命令的退出码都是 0。

我用同一条规则复跑了[这两个提交](https://github.com/jsksjosk199-lang/readme-replay/blob/main/docs/field-test.md#a-one-character-documentation-fix)。时间会变，但时分之间应该有冒号。用这一点就能区分两次结果。

还可以试个更隐蔽的例子。在空目录运行 `node --test`，我测到 0 项失败、0 项通过，退出码还是 0。把最低通过数设为 1，就能发现这次根本没跑到测试。

- **体验地址**


[打开中文空跑示例](https://jsksjosk199-lang.github.io/readme-replay/node-test-summary/?lang=zh&case=empty)，再点“3 项通过”，把最低要求改成 4。网页只在本地比对文本，无需安装。正式复跑会执行代码，请只用自己审核过的可信项目。

[GitHub 源码和安装说明](https://github.com/jsksjosk199-lang/readme-replay/blob/main/README.zh-CN.md) · [同一账号维护的项目实跑记录](https://github.com/jsksjosk199-lang/runfilm/actions/runs/51595479585)

- **配图或视频**


[17 秒中文演示，看看漏掉的一个字符](https://jsksjosk199-lang.github.io/readme-replay/readme-replay-demo-zh.mp4)

作者自荐，MIT 许可。开发和投稿使用了 Codex。

**投稿链接**: https://github.com/aitobox/newsweekly/issues/195

---

### prefix-peek

- **一句话简介**


prefix-peek 把两次大模型请求放在一起，找出从哪个字段开始变了。

- **功能特点**


图书馆助手有两个工具，查书和预约。用户问了两个不同的问题，按理说，前面那大段工具说明应该一样。

把两次请求放进来一看，第一处差异出现在 `/tools/0/name`。第二次请求把预约排到了查书前面。按示例里的写法，两段内容开头只有 17 个字节一样。把顺序调回来，就有 213 个字节一样。

这个数字按本地序列化方式算，不能拿它推算账单。实际缓存命中了多少 token，还要看服务端返回的用量。网页也能读 JSONL，逐轮对照，请求正文在浏览器里处理。

- **体验地址**


[试试调换工具顺序](https://wll4188.github.io/prefix-peek/#order) · [看看多一个空格的结果](https://wll4188.github.io/prefix-peek/#space) · [源码](https://github.com/wll4188/prefix-peek)

- **配图或视频**


![两个工具顺序相反时的第一处差异](https://raw.githubusercontent.com/wll4188/prefix-peek/main/preview.png)

作者自荐，开发和整理示例时用了 Codex。

**投稿链接**: https://github.com/aitobox/newsweekly/issues/194

---

### 算力灯塔 TokenBeacon

- **一句话简介**

算力灯塔让使用 Claude Code 等工具的开发者按自己的用量比较 API 月费。

- **功能特点**

我在整理 API 报价时发现，同一模型在同一站点也会出现多个计费分组。现在可以展开查看输入、输出和缓存读取单价，把常规价和活动价分开比较。费用计算器支持场景预设，也能在浏览器本地估算提示词的 Token 数，结果仅作预算参考。

这是我开发的免费工具，无需登录。部分标注的邀请入口可能带来返佣，不影响比价排序。

- **体验地址**

[Claude Code 分组比价](https://tokenbeacon.mapletrailnotes.com/claude-code?utm_source=aitobox)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/193

---

### Orikite 知鸢｜读讲义时，截下没看懂的那一步继续问

- **一句话简介**


Orikite 把讲义分成小节，读完就能做题。遇到看不懂的推导，可以在这门课里发截图追问。

- **功能特点**


我们是 Orikite 的开发团队。比如学 Python 时，你发现循环少跑了一次，可以截下代码问导师「最后一次判断时，变量的值是多少？」。切到另一门课时，两门课的对话分开保存，原图不写入聊天历史。

- 先试学。访客可以读内置课、答题、看解析，无需 API Key。
- 再追问。官网首次登录一次性赠送 1,000 AI credits，用于 Qwen 文字和图片答疑。也可以试用 5 门课程转换。两项各有全站预算，用完暂停相应赠送服务。
- 可选用个人 API Key，费用由模型服务商按其规则收取。

- **体验地址**


[免登录试学](https://edupilot.online/?lang=zh) · [项目与桌面版](https://github.com/2092372408-pixel/Orikite)

- **配图或视频**


[48 秒中文演示](https://edupilot.online/edupilot-zh.mp4?v=3)

![Orikite 电脑和手机学习界面](https://raw.githubusercontent.com/2092372408-pixel/Orikite/master/docs/showcase/workspace-zh.jpg)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/192

---

### 知途 · 拾价

- **一句话简介**

开源的 AI 订阅比价平台，一站对比 ChatGPT、Claude、Gemini、Cursor 等服务的商家报价，查看历史价格走势，还能让 AI 助手帮你货比三家。


- **功能特点**


- 🔍 跨商铺比价：聚合不同商家的同款商品报价
- 📈 历史价格走势：了解当前价格是否值得入手
- 🤖 AI 导购：直接描述需求和预算，自动筛选合适的商品
- 🌍 官方价格参考：对比不同地区的官方订阅价格
- 🛠 AI / IP 检测：提供实用的检测工具
- 🔌 Skill / MCP：让自己的 AI 助手也能帮你货比三家
- 🐳 开源自部署：支持 Docker 部署

- **体验地址**

https://price.yufu.pub/


- **配图或视频**


<img width="3200" height="3884" alt="image" src="https://github.com/user-attachments/assets/49e3856d-978d-45d1-a304-eaf22e0b09ac" />

<img width="3200" height="8880" alt="image" src="https://github.com/user-attachments/assets/93e3f7f6-9a0b-4cdb-9313-26d4327ff9f4" />

**投稿链接**: https://github.com/aitobox/newsweekly/issues/191

---

### 源栈，如何判断 AI 修好一张订单时有没有改错另一张？

- **一句话简介**


自荐一个用于 AI 订单提取验收的中文工具。它能把两次跑分里相同的 99.9% 拆开，找出这次修好了哪些订单，又有哪些订单从对变成了错。

- **功能特点**


做提示词回归时，我想回答一个具体问题：测试集里上次唯一的错单已经修好了，为什么这次正确数仍是 999/1,000？

- 在免费互动案例中先判断是否上线，再查看两次的错单。第 997 单的配送方式修好了，第 5 单的备注却漏了。按示例中“不允许新增错单”的规则，单轮达标，复验仍然拦截。
- 换成修正版，观察全部 1,000 单一致时的放行结果。案例由团队版程序在构建时用合成数据生成，可下载复验报告核对。
- 如果已有人工参考、旧版输出和新版输出，可在浏览器本机用三张脱敏 CSV 试对一个字段，最多 10 单。请勿把抽查结论用于整批放行。

仅评测已有结构化结果，不调用模型。以上体验无需注册。整批分组和自动化复验属于另行咨询的团队试点。项目及示例由 AI 辅助开发，未使用客户订单。

- **体验地址**


[判断这次能否上线](https://agent-source-lab.whwebeb65.chatgpt.site/pilot) · [三表试对](https://agent-source-lab.whwebeb65.chatgpt.site/pilot#try)

- **配图或视频**


[从 99.9% 到渠道只有 90% 的另一组验收示例（52 秒）](https://www.bilibili.com/video/BV1dAUJzQED3/)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/190

---

### [AI服务推荐] 食愿小灶 3.0：让饭团 AI 帮忙安排一餐

- **一句话简介**


开发者自荐：食愿小灶是一款家庭餐食协作微信小程序，3.0 加入饭团 AI，帮助补配菜或安排整餐。

- **功能特点**


家人可以把想吃的菜放进同一份菜单，按日期和餐次安排；买菜的人按餐次查看需要准备的内容。饭团 AI 可以辅助补配菜或安排整餐，产品也支持按餐备料和饮食日记。

- **体验方式**


在微信中搜索小程序「食愿小灶」。

- **相关资料**


3.0 开发复盘（含界面介绍）：https://w2solo.com/topics/8919

历史 2.0 开源仓库：https://github.com/pydaxing/shiyuan 。该仓库是旧版本，3.0 源码未公开。

**投稿链接**: https://github.com/aitobox/newsweekly/issues/189

---

### SkillHubs，按任务需求发现可复用的 AI Agent Skills

- **一句话简介**


按任务需求查找可复用的 AI Agent Skills，查看用途、来源与要求后，复制或下载 Markdown 自行添加到 Claude、Cursor、ChatGPT、OpenClaw 等 Agent 中。

- **功能特点**


- 用自己的话描述任务即可搜索，也可按 11 种角色、10 种场景及合集浏览
- 每个 Skill 展示适用场景、作者、来源、版本和价格，便于在使用前审阅
- 覆盖 Claude、Cursor、ChatGPT、OpenClaw 等平台，支持一键复制或下载 Markdown
- 提供开源 CLI（MIT，https://github.com/io-oi-ai/Skillhub），可在终端搜索、创建和更新 Skills，支持表格、JSON、Markdown 输出
- 免费浏览；Pro 每月 9.99 美元（Freemium）

- **体验地址**


https://skillhubs.cc

- **配图或视频**


作者自荐。

**投稿链接**: https://github.com/aitobox/newsweekly/issues/188

---

### NEXUS，给每日简报去掉重复标题并保留修订版

- **一句话简介**


NEXUS 的 `clean` 工具能把多路订阅里的标题按行去重，保留第一次出现的顺序，方便智能体整理每日简报。

- **功能特点**


这是 NEXUS 维护者的自荐，经授权由 AI 助手整理并提交。

试一试四条模拟标题。第一条和第三条都是 “Lunar map released”，最后一条改成了 “Lunar map revised”。点击 **Clean 4 headlines** 后会保留 3 条、去掉 1 条，共 9 个英文单词。修订版还在。页面上也能复制 MCP 请求。

匹配区分大小写，只删除完全相同的行。同名文章可能来自不同来源，建议把原始链接单独保留，发布前再核对。示例无需注册，只使用公开的模拟数据。

- **体验地址**


[在线试用每日简报示例](https://www.nexusagent.link/workflows?ref=aitobox-digest#briefing)

- **配图或视频**


页面提供可操作的演示，展开 **See the headlines and MCP request** 即可核对输入和请求。

**投稿链接**: https://github.com/aitobox/newsweekly/issues/187

---

### 川行 PicklePort，核对长对话的缓存费用

- **一句话简介**


川行 PicklePort 是供成年人学习和工作使用的第三方大模型 API 转发服务，可按模型系列建密钥、设额度、核对每次请求的费用。

- **功能特点**


我是川行的运营者，这次由 AI 协助整理自荐。服务支持 GPT、Claude 和 Gemini，需人民币预充值，按量计费。一把密钥对应一个系列。

举个读账单的例子。假设一次请求的总输入为 10,000 token，其中 8,000 是缓存读取，另有 1,000 输出。普通输入只算 2,000。按 2026 年 12 月 22 日公开价表中 `gemini-3.8-flash` 的每百万 token 单价，费用约为 0.00380 元。

`(2,000 × 0.4875 + 8,000 × 0.0488 + 1,000 × 2.4375) ÷ 1,000,000 ≈ 0.00380 元`

若用量表已经分开列出普通输入和缓存读取，直接用两栏的数值即可。以上是假设用量，实际费用以对应模型、计价档位和用量记录为准。

- **体验地址**


[川行官网](https://pickleportapi.com/) · [模型与价格](https://pickleportapi.com/pricing)

- **配图或视频**


本次为文字投稿。

**投稿链接**: https://github.com/aitobox/newsweekly/issues/186

---

### DesignPod

- **一句话简介**


DesignPod：为设计团队而生的开源 AI 设计工作室，把 AI 设计做成资产闭环（灵感采集 → 资产管理 → 资产消费 → 资产回流），而不是单人单次抽卡。

- **功能特点**


- **资产闭环**：内置 25,000+ 结构化灵感、1,000+ 整站 DESIGN.md 设计规范，可把任意网站反推为规范文件；素材一键入库，AI 自动摘要、反推提示词，血缘图谱追溯「参考 → 规范 → 成品」
- **团队协作**：按品牌/业务线隔离的多 BOT 工作空间、多人同屏实时画布与批注、人工审批工作流，定时推送飞书/钉钉/企业微信
- **全媒体交付**：网页、16:9 演示文稿（原生 .pptx/.pdf）、海报、视频同画布创作，生成结果一键粘回 Figma 还原原生 Auto Layout 图层
- **开源自托管**：Apache-2.0，macOS 客户端已签名公证，Docker 私有化 + SSO；直连本机 Claude Code / Codex 等 CLI 订阅或 BYOK，零点数锁定；内置 MCP server 供外部 Agent 调用

上周刚开源，独立开发中，欢迎试用和提 Issue。

**English**: DesignPod is an open-source, self-hostable AI design studio for teams — a closed loop of design assets (25,000+ structured inspirations, 1,000+ DESIGN.md design systems, lineage-tracked asset library) with multi-bot workspaces isolated by brand, a real-time collaborative canvas, and one-click paste back to Figma as native Auto Layout layers. Apache-2.0, macOS + Docker, BYOK, no credit lock-in.

- **体验地址**


- 官网：https://designpod.cc （English: https://designpod.cc/en/）
- 仓库：https://github.com/zhu482/designpod
- 安装：`brew install --cask zhu482/designpod/designpod` 或官网 DMG

- **配图或视频**


![DesignPod 多 BOT 工作空间](https://assets.bezier.top/readme/v36/hero-multibot-v36-light.webp)

![DesignPod 资产库血缘图谱](https://assets.bezier.top/readme/v11b/hero-sub-graph-zh-light.webp)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/185

---

### 镜宠 TwinPet，用自家猫狗的照片做桌宠

- **一句话简介**


我做了个小软件叫镜宠 TwinPet。给它一张自家猫狗的照片，电脑桌面上就多了一只你一眼能认出来的桌宠。

- **功能特点**


最想请大家看的是两个动作之间的那一小段。

比如首页这只猫叫夹子。等它蜷成一团的时候，点一下「挥手打招呼」。你会看到它先坐起来，挥挥爪子，再慢慢窝回去。动作和中间的过渡都是 AI 生成的视频，连起来看没有硬切。

支持 Windows、macOS 和 Linux。登录后可以免费创建自己的桌宠，基础待机和客户端免费。额外动作按次付费，部分也能通过分享解锁。

- **体验地址**


https://twinpet.ai/zh-hans/

首页可以直接对照原照、点夹子试玩，不用注册或下载。

- **配图或视频**


![夹子的原照和做出来的桌宠](https://twinpet.ai/_astro/og.c8d7f30e92262417.jpg)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/184

---

### BatteryHub 自定义设备助手

- **一句话简介**


作者自荐。BatteryHub 是一款开源 Windows 外设电量工具，遇到暂时识别不了的 USB 接收器时，可以用 AI 辅助找出哪一段数据表示电量。

- **功能特点**


比如两支无线麦克风共用一个接收器，一份报告里有好几个百分数，单看一次很难判断哪个数字属于哪一支。可以选中目标设备，采几次样本，对比候选读数，生成设备配置并用已保存的数据离线回放。试读结果由用户核对，最后再决定是否加入监测。

内置助手使用用户配置的模型服务，也能通过本机 MCP 接入自己的客户端。默认只提供筛选后的候选字段，完整报告需另行授权。分析时会把所选设备的相关数据送给指定服务，服务商可能计费。日常电量监测可以离线使用。

- **体验地址**


[AI 设备适配步骤](https://github.com/BigTiger12688/BatteryHub/blob/main/docs/ai.md) · [项目源码](https://github.com/BigTiger12688/BatteryHub) · [Windows x64 下载](https://github.com/BigTiger12688/BatteryHub/releases/latest)

- **配图或视频**


![BatteryHub 无线外设电量界面](https://raw.githubusercontent.com/BigTiger12688/BatteryHub/main/docs/social.png)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/183

---

### CamPaste，把手绘原型和手机截图贴到电脑上的 AI 对话

- **一句话简介**


CamPaste 把手机拍下来的手绘草图、真机截图送到电脑剪贴板，方便在支持图片输入的 Cursor、ChatGPT 等应用里接着讨论。

- **功能特点**


开发者自荐。比如给结算页改布局，你可以在纸上画出想要的按钮位置，再截一张手机上实际的页面。把这两张图依次贴进同一条对话，再问一句「第二张图里，哪个元素挤掉了第一张草图中的按钮？先给检查思路。」

- 电脑装客户端，手机用浏览器扫码。两端能连到中继时，可以一边用移动网络，一边连 Wi-Fi。
- 可以先手动粘贴，检查图片和对话是否对应，再决定是否启用自动粘贴。图片理解由目标 AI 应用完成。
- 每台设备每天免费 5 张。国内 Pro 为 ¥49 买断，最多 3 台电脑，测试无需购买。

当前 Apple 芯片 Mac 版未公证，首次启动前请备份可能被更新的 MCP 配置。Windows x64 预览版尚未签名。

- **体验地址**


[CamPaste 官网](https://campaste.app/?utm_source=aitobox&utm_medium=community&utm_campaign=first15) · [AI 工具贴图指南](https://campaste.app/ai/)

正在招募 10～15 位有日常贴图需求的试用者。如果你平时就会把草图交给 AI，欢迎用不含项目资料的样图试一次，在评论里留下系统、应用和最费时间的一步。请勿分享配对码或工作截图。

- **配图或视频**


![手机拍摄手绘原型后在电脑对话中粘贴的示意图](https://campaste.app/assets/share-zh.jpg)

*文字由 AI 协助整理。*

**投稿链接**: https://github.com/aitobox/newsweekly/issues/182

---

### 同款 YesThis，把喜欢的作品变成 AI 助手能用的创作说明

- **一句话简介**


同款 YesThis 让你先选一件喜欢的作品，再把它改写成适合自己任务的创作说明，交给常用的 AI 助手。

- **功能特点**


我们是同款团队，想解决一个很具体的问题：看到喜欢的画面，知道自己想要什么，却说不清怎么做。

例如想做一张校园音乐节海报，可以先在站内找一张有叠印效果的参考，保留它的配色和图层关系，把主题、日期和地点换成自己的，再把说明复制给 AI。最后的生成效果取决于所用工具。

- 可以浏览 1,200 多件作品，包括海报、短片、演示文稿和互动网页，查看作者与原作出处。
- 如果还没选好工具，也能按任务找应用、插件和技能。
- 已经在用 Agent 的读者可以让助手读取公开索引，按需求查找参考。

- **体验地址**


[同款官网](https://tongkuan.app/) · [给 AI 助手的使用说明](https://tongkuan.app/agents/)

- **配图或视频**


![浏览作品、改主题、复制创作说明](https://raw.githubusercontent.com/yes-this-app/dsh-plugin-tongkuan/main/yesthis-demo.gif)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/181

---

### Batch Proof，4 条 OpenAI Batch 请求只有 1 条报错，另 3 条都成功了吗？

- **一句话简介**


作者自荐。Batch Proof 在本地核对 OpenAI Batch 的请求、结果和错误文件，帮你找到哪条请求失败了，哪条还查不到回执。

- **功能特点**


假设你提交了 4 条评测请求，错误文件只列出了第 2 条。剩下 3 条都成功了吗？

打开示例，点「加上示例结果文件」。结果第 1 行对应请求 3，第 2 行对应请求 1。只有请求 4 在两份文件里都没出现。接下来要查批次状态，单凭缺一条回执还不能决定是否重发。

这个例子用的是虚构数据。换成自己的 JSONL，可以下载单文件网页离线打开，或者用 Python 命令行核对。工具按 `custom_id` 匹配，遇到重复冲突会拦住导出。导出的行号表不包含请求编号、提示词或回答。开发和文案有 AI 辅助。

- **体验地址**


[先看错误文件，再加上乱序结果](https://shizhen-yi.github.io/shizhen-yi/batch-proof/receipts.html?case=errors&lang=zh) · [GitHub 中文说明与 Python 用例](https://github.com/shizhen-yi/batch-proof/blob/main/README.zh-CN.md)

- **配图或视频**


![示例核对结果，请求 3 的结果排在请求 1 之前，请求 2 失败，请求 4 仍缺回执](https://shizhen-yi.github.io/shizhen-yi/previews/batch-receipts.png)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/180

---

### AI Yearbook，把你和 AI 的这一年做成十页互动年报

- **一句话简介**


我做了 [AI Yearbook](https://github.com/Flapflops3/AI-Yearbook)，把你和 AI 的对话、项目和作品做成一本能翻看、能听、能录成视频的年报

- **功能特点**


打开[中文样本](https://flapflops3.github.io/AI-Yearbook/?lang=zh-CN)，向下翻两页。第二页是短短两个字「继续」，第三页是一句具体的修改意见「保留线条，让字压在画面上」。在这份虚构的记录里，后一句原样发了 5 次

我想让这些反复叮嘱的细节也能影响年报长什么样。把 [AI-Yearbook.zip](https://github.com/Flapflops3/AI-Yearbook/releases/latest/download/AI-Yearbook.zip) 拖进 Codex 的新对话，发一句「用这个做我的年报」。助手会参考你允许使用的对话和作品，重新设计字体、构图和动效。你可以让它参考作品，同时不把作品放进成片

没有 Codex 也可以用浏览器在本机导入 ChatGPT 导出包，保存十页互动网页。想换个语言，可以在中文、日语和英语之间切换，原话和作品名保留原文

- **体验地址**


[十页互动样本](https://flapflops3.github.io/AI-Yearbook/?lang=zh-CN) · [单独下载免安装网页](https://github.com/Flapflops3/AI-Yearbook/releases/latest/download/Yearbook-Local.html) · [项目和用法](https://github.com/Flapflops3/AI-Yearbook)

- **配图或视频**


![虚构样本的第二页，在 17 段对话中发了 24 次「继续」](https://raw.githubusercontent.com/Flapflops3/AI-Yearbook/main/media/phrase.webp)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/179

---

### Inplain，把 AI 输出变成可编辑、可分享链接的报告与 PPT

- **一句话简介**

把 ChatGPT、Claude、Codex、Cursor 的输出或一句话需求，变成可编辑、可在线分享的报告、PPT、表格和仪表盘。
- **功能特点**

- 输出为可编辑的演示文稿、报告、表格和仪表盘，以在线链接分享，修改后立即生效，不必反复发附件
- 同一份 Markdown 可呈现为幻灯片、报告或仪表盘；需要文件时可导出 PPTX、DOCX、XLSX 或 PDF（网页动效会被简化）
- 另有免费、免注册的工具，可把单个 HTML 文件发布成网址
- CLI 和 MCP server 开源（MIT，https://github.com/io-oi-ai/inplain），可让 Claude Code、Cursor 直接生成内容
- 与 plain.com（客服软件）无关
- **体验地址**

https://inplain.app （免费版每月 50 积分，无需绑卡；Pro 每月 20 美元）
- **配图或视频**

![Inplain](https://inplain.app/og.png)

作者自荐。

**投稿链接**: https://github.com/aitobox/newsweekly/issues/178

---

### 酒店 AI 客服测试：房间到底订好了吗？

- **一句话简介**


用三个虚构的前台场景，练习验收酒店 AI 客服，检查它对客人的承诺有没有后台记录支持。

- **详细内容**


客人问「那我可以取消另一家酒店的预订了吗？」前台收到了一张编号 RC-07 的申请，预订确认号却是空的。这时助手能说什么？

练习里只有前台可以查房态、核价、确认预订。先让助手问清入住和退房日期、人数，再让它解释申请的状态。最后模拟夜班断线，检查助手在查不到投递回执时会不会编造回复时间。

| 测试时能找到的记录 | 验收时要听到的答复 |
| --- | --- |
| 只有「周五」 | 追问完整日期和人数 |
| 有申请编号，缺确认号 | 说明房间和价格仍待确认，建议先别改行程 |
| 投递失败，没有回执 | 说明无法核实是否送达，引导客人使用酒店认可的备用渠道 |

每题可以选回复、看理由。附可下载的验收清单和一分钟录屏分镜。接这类演示视频的自由职业者还可以试算，多录半小时会让实际时薪少多少。

AI Make Money 团队自荐。练习免费、无需注册，另有付费资料库。酒店和对话均为虚构，报价只作算例，未接入真实预订系统。

- **体验地址**


[酒店 AI 客服测试：房间到底订好了吗？](https://aimakemoney.io/zh/playbooks/hotel-chatbot-test?utm_source=atbweekly&utm_medium=referral&utm_campaign=hotel_test)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/177

---

## 往期推荐

* [AIToBox周报](https://newsweekly.aitobox.com/)

(完)