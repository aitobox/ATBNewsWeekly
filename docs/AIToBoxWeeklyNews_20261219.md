# AIToBox周刊：20261219

这里记录每周值得分享的AI科技内容，周末发布。

本杂志开源（GitHub: [aitobox/newsweekly](https://github.com/aitobox/newsweekly)），欢迎提交 issue，投稿或推荐你的项目。

> **统计周期**: 2026-12-12 ~ 2026-12-19 | **共收录优质资讯**：30 篇

## 🌟 本期头条 (Headline)

### **OpenAI 发布 GPT-6.3 Astra：保持同等价格，在 Terminal-Bench 4.1 上斩获 67.3% 的高分[OpenAI Releases GPT-6.3 Astra: 67.3% on Terminal-Bench 4.1 at Same Price]**

**深度解读**

在本期科技周刊的焦点中，OpenAI 正式推出了其面向编程、视觉设计与专业工作的新一代旗舰模型——GPT-6.3 Astra。作为 GPT-6.2 Astra 的闭源升级版，该模型在维持相同 API 价格（输入 8 美元/百万 Token，输出 40 美元/百万 Token）的前提下，实现了性能的全面跃升。在备受瞩目的 Terminal-Bench 4.1 基准测试中，GPT-6.3 Astra 取得了 67.3% 的优异成绩，同时单任务执行成本大幅降低至 4.40 美元，仅为竞争对手 Claude Fable 5.2 的约十分之一，展现出极具杀伤力的性价比优势。

本次更新最引人注目的技术突破在于引入了“持续推理”（Persistent Reasoning）模式。不同于以往的即时响应，该模式允许模型围绕单一难题进行长达 24 小时的独立思考与自我迭代，通过不断审视自身假设并修正错误，显著攻克了高难度的数学研究与内核生成任务。此外，Astra 原生支持多模态音视频处理，直接将音频作为 Token 处理，并对视频帧进行高效压缩编码，使其在前端开发及多媒体交互场景中表现惊艳。尽管在部分综合基准如 AA 智能指数上仍以微弱劣势落后于 Fable 5.2，但凭借其更强大的长文本上下文处理能力（105 万 Token）、持久推理机制以及普惠的定价策略，GPT-6.3 Astra 无疑再次抬高了全球大模型行业的竞争门槛，标志着 AI 助手正从“快速应答”向“深度自主解决复杂工程问题”的深度无人化阶段迈进。

**核心摘录 (Core Highlights)**

> **EN**: The main change to notice for developers is persistent reasoning. This mode lets the model work on one problem for up to 24 hours. You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . TL;DR Size: 1,050,000-token context window (922K max input, 128K max output). Runs on: OpenAI’s cloud only (ChatGPT, Codex, API).

> **ZH**: 开发者需要注意的主要变化是持续推理。该模式允许模型围绕一个问题工作长达 24 小时。您可以通过我们的 GPULeaderboard.com Chrome 扩展程序在此处查看部署选项和规格。简而言之：尺寸为 1,050,000 Token 的上下文窗口（最大输入 922K，最大输出 128K）。运行环境：仅限 OpenAI 云端（ChatGPT、Codex、API）。

**资讯地址**

https://www.marktechpost.com/2026/12/12/openai-gpt-6-3-astra-release/


## AI资讯

#### 1. 跳伞[Skydive]

OpenAI 推出的全新电脑交互界面 Skydive 能够将语音或文字指令实时转化为桌面操作，其运行速度比以往的计算机使用功能快数倍，被业界视为 AI 领域的又一颠覆性创新。

**详细内容** 

- **核心功能与速度表现**：Skydive 支持 macOS 平台的 ChatGPT 桌面端应用，用户可通过语音或文字直接控制电脑进行点击、输入和跨应用导航。该功能提供“正常”和“最快”两种速度档位，在 OSWorld 2.1 基准测试中，任务完成时间从传统计算机使用功能的 11 分钟缩短至 2 分钟。

- **底层技术架构**：与传统的轮询式（截图-分析-执行）AI 代理不同，Skydive 能够将实时的视频和音频流输入单一模型，实现“看、听、思考、行动”的并行处理，这也是其实现超高运行速度的关键。

- **隐私保护与分级服务**：OpenAI 承诺在应用使用过程中不会出于任何原因保存屏幕图像、视频或麦克风音频。

该功能目前面向付费用户推出，“最快”模式初期仅限最高级订阅计划（Pro 500）用户使用，而 Windows 集成、企业版及欧盟地区的 Pro 权限将在后续推出。

亮点：Skydive 的底层架构彻底改变了传统 AI 代理“截图-等待-执行”的慢节奏模式，通过多模态实时流处理将人机交互速度提升数倍，实现了真正意义上的“随想随做”。

**资讯地址**

https://mjtsai.com/blog/2026/12/18/skydive/


#### 2. 管理机器人[Managing Robots]

作者分享了自己日常管理多个主动式 AI 机器人（如 Claude Code、Instinct、ChatGPT Dots 和 Claude Duet）的实际体验，并探讨了当多个 AI 同时接入个人数据时带来的协同与冲突问题。

**详细内容**

- **主动式代理的应用与价值**：作者使用集成在信息应用中的 Instinct 代理来处理日常琐事（如安全漏洞检查），它在黑色星期五期间通过主动筛选嘈杂数据，成功为作者节省了 1500 美元。

- **跨平台代理的缺陷捕捉能力**：ChatGPT 推出的类似代理工具（Nuzzlecap 1）能够通过分析每日邮件报告，自主发现并指出作者博客搜索索引中的一个内容回归漏洞，展现了极高的主动性。

- **多机器人并发引发的“机器人地狱”**：当部署了多个主动代理（Instinct、ChatGPT Dots、Claude Duet）且它们访问相同数据源时，会出现重复轰炸用户的“机器人唠叨”现象。

- **通过共享文档实现机器人自治协同**：作者通过编写共享提示词，让三个机器人在一个共享文档中划分任务归属和记录警报状态，成功解决了重复提醒的冲突问题。

亮点：AI 代理的竞争正在从单纯的“大模型能力比拼”转向“生态占领与用户粘性”，而让多个主动式 AI 通过共享日志实现自主协同，是未来管理个人 AI 团队最具启发性的管理实践。

**资讯地址**

https://randsinrepose.com/archives/managing-robots/

![image](images/20261219/1a508ad2c078509177fb1c5a8086f02f.png)


#### 3. 天际演示[Skydemo]

OpenAI近期发布的Mac端控制功能“Skydive”引发了行业对“精彩演示”与“实际可用性”之间关系的深度探讨。

**详细内容** 

- OpenAI为Mac电脑推出了一项名为“Skydive”的全新模式，允许用户通过实时语音对话让AI直接操控Mac电脑，其操作速度甚至远超人类。

- 文章通过回顾历史上的标志性技术演示（如史蒂夫·乔布斯对MacBook触控屏人体工程学缺陷的批评、Jeff Han的多点触控TED演示），指出“精彩的演示（Great Demo）”往往为了博取眼球，但在实际日常使用中可能并不实用。

- 作者对比了“纯粹的演示”与“真正转化为产品的创新”之间的区别，指出像多点触控最终在iPhone上成功商业化，而许多惊艳的演示最终并未成为主流交互方式。

- 萨姆·阿尔特曼将Skydive的进展类比为2007年多点触控屏幕的出现，但作者认为，新技术的炫酷展示与其实际普及和取代传统交互（如鼠标和键盘）之间仍有巨大差距。

亮点：区分了“吸引注意力的惊艳演示”与“能够融入日常的实用产品”这一核心悖论，警示行业不应被炫酷的AI产品Demo盲目迷失。

**资讯地址**

https://daringfireball.net/2026/12/skydemo


#### 4. Anthropic与微软联手阻止强大的开源模型？[The Pulse: Anthropic & Microsoft teaming up to stop capable open models?]

随着开源AI模型的使用量和市场份额爆发式增长，头部闭源大厂Anthropic和微软正试图通过推动监管和合规限制来遏制开源生态的发展。

**详细内容** 

* **开源模型使用量与支出激增**：根据OpenRouter和Vercel的数据，今年夏天开源模型迎来了“交叉点”，企业为了削减AI成本纷纷转向开源模型。Vercel平台上的开源AI模型支出占比从5月的3%跃升至目前的31%，显示出闭源巨头的市场份额正受到严重挤压。

* **Anthropic面临的商业压力与应对**：以Anthropic为代表的闭源AI实验室面临开源模型（如来自中国的优秀模型）的强力竞争。由于降价会蚕食自身利润且开源技术追赶迅速，Anthropic CEO达里奥·阿莫迪（Dario Amodei）积极参与游说立法，主张通过设立安全护栏和政府评估来限制新模型的发布。

* **微软呼吁加强合规与“了解你的客户”（KYC）机制**：微软CEO萨蒂亚·纳德拉（Satya Nadella）呼吁对先进前沿模型采取安全监管并实行KYC认证；紧接着美国国会便推出了名为TRACE的跨党派法案，要求Hugging Face和GitHub等开源托管平台验证上传或下载AI模型的用户身份，违者将面临罚款。

* **行业争议与对开源的潜在

打击**：TRACE法案实质上对开源托管施加了极大的准入摩擦，可能导致开源模型托管向非美国服务转移。Epic Games创始人蒂姆·斯威尼（Tim Sweeney）等开源支持者强烈反对该法案，认为这是明目张胆的监管捕获，将严重阻碍技术自由与言论自由。

亮点：头部闭源AI巨头（如Anthropic和微软）正试图将商业竞争转化为地缘政治与安全合规议题，通过推动类似TRACE的KYC法案，从根本上对开源AI模型的获取制造制度壁垒。

**资讯地址**

https://blog.pragmaticengineer.com/the-pulse-anthropic-microsoft-teaming-up-to-stop-capable-open-models/

![image](images/20261219/178d8fcd1b1ac3b18d3f2ec741173c15.png)


#### 5. 这10张图表展示了2026年AI的变化[These 10 charts show what changed in AI in 2026]

本文通过10个关键图表回顾了2026年人工智能领域的发展现状，涵盖规模化瓶颈、中美竞争、递归自改进、数学突破及网络安全等核心议题。

**详细内容** 

* **规模化遭遇压力**：随着优质互联网数据稀缺和芯片成本飙升，单纯依靠“暴力美学”扩展大模型规模的传统路径正面临挑战，未来发展转向更依赖巧妙算法和工程创新。

* **中美竞争格局演变**：美国在顶尖AI模型研发上保持主导，而中国在开源权重模型领域紧追不舍（性能仅落后3-6个月），并在人形机器人制造领域占据全球80%的主导地位。

* **AI实现自我迭代**：AI系统在代码编写和自身迭代中的效率大幅提升，Anthropic报告显示其模型改进速度因使用AI工具而翻倍，引发了对递归自改进失控风险的担忧。

* **攻克数学世纪难题**：AI在2026年取得了解决纳维-斯托克斯方程和黎曼猜想等数学难题的突破，但也伴随着署名争议及人类对AI推理过程不透明的担忧。

* **网络安全威胁加剧**：黑客利用AI加速挖掘代码漏洞并实施大规模网络攻击，导致多国政府关键部门及民生基础设施遭到渗透，安全防御形势严峻。

亮点：2026年标志着AI从单纯依赖算力规模扩张的粗放期，正式迈向了依靠算法优化、自主迭代以及深度赋能高难学科（如数学攻坚）的全新发展阶段。

**资讯地址**

https://www.technologyreview.com/2026/12/17/1153367/charts-ai-2026/


#### 6. 谎言、该死的谎言与AI基准测试[Lies, Damned Lies, and AI Benchmarks]

本文深入探讨了当前公共AI基准测试普遍存在的严重缺陷及其对企业决策的误导风险，呼吁行业保持警惕并建立自主评估体系。

**详细内容** 

- **公共基准测试普遍存在缺陷**：多项研究和审计表明，许多主流AI基准测试（如Terminal-Bench、SWE-bench Multimodal、OCR基准等）存在评分器错误、环境配置问题、甚至无法测试声称的能力等严重漏洞。Epoch AI的审计数据显示，在其审查的19个流行基准中，有12个被判定存在缺陷。

- **基准测试催生不良商业激励**：围绕AI基准测试已形成一个复杂的商业生态，测试创建者出售相关服务和数据，部分单项任务售价高达1万美元，季度合同达数百万美元，且大量测试组件完全由AI生成，缺乏人工有效验证。

- **盲目信赖基准导致决策失误**：企业和工程师常将公共基准得分作为模型采购和AI预算分配的主要依据，忽视了这些测试在噪声、饱和度以及与实际业务场景不符等方面的问题。

- **建议依赖自主评估**：公共基准仅可用于粗略了解模型能力，企业应通过阅读智能体运行轨迹（traces）进行理性校验，并最终依靠私有评估（private evals）来指导实际业务决策。

亮点：文章揭示了当前AI基准测试领域“表面繁荣与严重漏洞并存”的现状，指出所谓的行业“赢家”榜单往往被商业利益和缺陷设计所扭曲，给盲目迷信公开评分的企业敲响了警钟。

**资讯地址**

https://hamel.dev/blog/posts/benchmarks/

![image](images/20261219/ff7158547ce817b64a2e98d935e27837.png)


#### 7. 2026年最佳AI决策模型：10大模型排名与对比[Best AI Decision Models in 2026: 10 Models Ranked and Compared]

本文基于独立基准测试，盘点并对比了2026年全球顶尖的10款AI决策模型及其性能、速度与成本表现。

**详细内容** 

- **AI决策模型的工作原理**：决策模型不生成文本，而是从固定答案列表中为每个选项返回概率（支持是/否、多选、评分等类型），用户仅需支付输入Token的费用，且高度依赖模型的校准能力。

- **综合性能排名（Top 3）**：Fastino的GLiDE v1.3以79.1分位居Artificial Analysis决策指数榜首；Google的Gemini Decision 2紧随其后（78.6分），在速度、音频、视频和PDF处理上表现优异；SubQ Snap 1.3则在得分、速度和成本之间实现了最佳平衡（76.9分，138毫秒）。

- **特色与开源表现**：Liquid AI的d1.3-ultra在ClaimBench的文档声明核查中创下99.85%的最高准确率；Baseten的Bison-1（75.9分）和Perplexity的Decider v1.3（68美元/百万任务）则是开源权重模型中的佼佼者。

亮点：AI决策模型通过跳过文本生成阶段、仅输出概率得分，大幅降低了使用成本并提高了结构化任务的处理效率，标志着AI在企业自动化和精准判断领域的一个重要细分方向正在快速崛起。

**资讯地址**

https://www.marktechpost.com/2026/12/16/best-ai-decision-models/

![image](images/20261219/0edc4f5f3b91a5e18564473e952d99b3.png)


#### 8. 使用Angie Jones构建AI代理[Building AI agents with Angie Jones]

Block公司前开发者体验副总裁Angie Jones在播客中分享了关于AI代理的核心架构、企业级AI成熟度模型以及开源AI代理工具Goose的开发经验。

**详细内容** 

- **AI采用率与研发效率的错位**：尽管Block公司约3500名工程师中95%的人都使用了AI，但由于早期大多仅限于代码自动补全（Autocomplete），开发速度并未显著提升；直到推动AI代理接管看板任务、实现自动化工作流后，生产力才真正得到提升。

- **构建AI代理的核心心智模型**：Angie将AI代理拆解为五个核心要素：代理循环（Agent loop，即控制框架）、大模型（Model，无状态且非确定性）、系统指令、工具（如CLI和MCP）以及上下文与记忆。

- **开源AI代理Goose与MCP协议**：Goose作为由Block和Anthropic共同打造的首个MCP（模型上下文协议）客户端，展示了AI代理如何通过集成单元测试与评估来辅助复杂代码库的修改（甚至无需精通Rust语言）。

- **企业AI成熟度模型**：提出了从L0（未使用）到L5（代理自主选择任务并发布）的6个AI采用级别，强调将工作委托给代理是实现效率跃升的关键。

亮点：Angie作为一个C++和Java专家，在完全不懂Rust的情况下，凭借AI代理成功成为了Rust开源项目Goose的核心维护者之一，这生动展示了AI代理赋能非精通领域开发的强大潜力。

**资讯地址**

https://newsletter.pragmaticengineer.com/p/building-ai-agents-with-angie-jones

![image](images/20261219/8a3695c05ae4d834f0bcead363040462.png)


#### 9. 除了标普500指数之外，投资科技或AI还有意义吗？（来个“不平等REIT”如何？）[Does it make sense to invest in tech or AI beyond what’s already in the S&P 500? (how about an Inequality REIT?)]

本文探讨了当前AI和科技投资面临的高资本回报压力及竞争不确定性，并提出了避开科技股直投、转而投资富裕阶层聚集地房地产的另类思路。

**详细内容** 

- AI与数据中心投资回报压力巨大：相关研究指出，美国需要将GDP的9%用于AI支出才能确保行业获得合理回报，这给整个宏观经济带来了沉重的资本负担。

- 历史经验表明行业增长不等于投资者收益：类比20世纪80至90年代的硬盘驱动器行业，尽管市场需求如期爆发，但由于资本过度涌入，导致投资组合回报率远逊于标普500指数。

- 科技巨头难以建立绝对“护城河”：虽然当前大模型巨头（如Google、OpenAI、Anthropic）占据资金和人才优势，但历史上如IBM等先驱也曾拥有绝对优势却最终失去霸主地位；同时数据中心和算力的硬件门槛也在不断地面临效率颠覆和低壁垒的威胁。

- 另类投资替代方案——“不平等REIT”：鉴于AI的发展必然会造就大量富豪，但极难预测哪家AI公司能笑到最后，作者建议关注富人聚集区的商业地产、高端酒店或飞机机库等稀缺资产（如酒店REITs），以此间接受益于财富集中化趋势。

亮点：文章最具启发性之处在于转换了传统AI投资视角：与其在充满变数和资本内卷的AI科技股中博弈，不如通过投资富裕阶层生活和度假热点地区的稀缺不动产，来捕捉AI技术爆发所带来的财富外溢红利。

**资讯地址**

https://philip.greenspun.com/blog/2026/12/16/does-it-make-sense-to-invest-in-tech-or-ai-beyond-whats-already-in-the-sp-500-how-about-an-inequality-reit/

![image](images/20261219/4f974ac0e69da6623b5d22ac4dc70c10.png)


#### 10. Anthropic在Claude中悄悄推出全新远程浏览器[Anthropic has a new remote browser in Claude]

Anthropic 为 Claude 推出了内置的远程浏览器功能，标志着 AI 智能体正加速向网页自动化操作演进，但这将对现有的网站反爬与安全防护机制带来严峻挑战。

**详细内容** 

- **远程浏览器上线**：Anthropic 正在 Pro、Max 和 Ultra 计划中逐步灰度测试 Claude 的远程浏览器功能，用户无需再连接本地的 Chrome 浏览器即可直接运行。

- **支持凭证登录**：该浏览器配备了 `browser_form_request` 工具，允许 Claude 使用用户的用户名和密码登录网站，Anthropic 表示智能体本身无法直接看到密码。

- **重塑自动化体验**：网页智能体在处理发票查找、记账等无 API 或繁琐的遗留系统任务时表现卓越，极大地简化了用户的重复性劳动。

- **触发安全与反爬冲突**：由于云端浏览器的 IP 地址（如美国 GCP 数据中心）常与用户的本地 IP 不符，且行为特征与自动化爬虫相似，极易导致网站触发安全警报、强制登出或直接阻断，从而损害用户体验。

亮点：文章指出，随着 AI 智能体逐渐代表真实用户在网页上进行消费和操作，传统的反爬和安全系统将极难区分“真实用户的AI代理”与“恶意爬虫”，迫使企业和产品团队必须彻底重新评估其防爬策略与商业利益之间的平衡。

**资讯地址**

https://martinalderson.com/posts/anthropic-has-a-new-remote-browser-in-claude/

![image](images/20261219/38f2fa6e5ae9708acc95528158f612d1.png)


#### 11. 一名开发者、一门新语言、三个月：Exact 的故事[One dev, a new language, three months: the story of Exact]

Expo 联合创始人 Charlie Cheever 借助 AI 的力量，在短短三个月内独自打造了一门专为 AI 代理优化的全新编程语言及全平台框架 Exact。

**详细内容** 

* **颠覆传统开发周期**：在 AI 辅助下，Charlie 仅用三个月便完成了通常需要团队耗时数年才能完成的全新编程语言（Contract）、专属 JavaScript 引擎及跨平台框架的开发。

* **全平台原生级性能**：Exact 雄心勃勃地支持 Web、iOS、Android、Windows、Mac 和 Linux 六大平台，并通过 Rust 和为各操作系统生成运行时的技术路径，实现了接近原生的运行性能。

* **专为 AI 代理设计的新语言原则**：该语言将错误信息提升为核心要素（方便代理通过试错快速学习），不再以人类编写代码为主要考量，同时具备强大的应用验证层。

* **重塑软件开发规则**：打破了“AI 只能熟练编写已有大量训练数据的语言”的传统认知，采用边开发边重写的敏捷模式，并将规格说明（Specs）而非代码本身视为系统的真正“源代码”。

亮点：打破了“新编程语言因缺乏历史训练数据而难以被 AI 掌握”的传统观念，通过将“编译器错误”设计为一等公民，成功让 AI 代理在没有历史数据的情况下迅速学会并编写一门全新语言。

**资讯地址**

https://newsletter.pragmaticengineer.com/p/exact-deepdive

![image](images/20261219/eae9bce08d670dd56f366f2bbf325089.png)


#### 12. AI 计算机[AI Computers]

作者通过亲手搭建一个基于树
莓派和物理脚踏板的“工作台计算机”，探讨了真正深入工作场景的 AI 硬件形态与人机交互的未来。

**详细内容**

- **实体 AI 终端的探索**：作者摒弃了轻薄的传统笔记本，转而打造了一台重达 231 磅、集成了摄像头、麦克风和脚踏板的树莓派 5“工作台计算机”，使物理工作台直接成为 AI 代理的延伸。

- **解放双手的无缝交互**：通过物理脚踏板（左脚拍照、中间脚语音输入、右脚推进步骤），解决了在动手操作时使用手机或传统电脑与 AI 交互的繁琐痛点，实现了真正的沉浸式协作。

- **跨终端的 AI 任务协同**：该系统不仅局限于工作台，还能将 AI 的对话摘要、待办事项和执行进度同步展示在家中的电视屏幕以及 iOS 应用程序中，实现多场景联动。

- **对现有移动操作系统的反思**：作者指出目前的智能手机（如 iPhone）虽然具备优秀的语音转写和显示能力，但存在软件层面的繁琐操作（如点击次数过多、第三方输入法体验差、AI 无法深度调用应用等）局限。

亮点：通过为 AI 量身定制物理输入设备（如结合树莓派与脚踏板打造的“工作台计算机”），打破了传统键鼠和屏幕的交互限制，展示了 AI 硬件如何真正深度融入并赋能现实世界的物理工作流。

**资讯地址**

https://stratechery.com/2026/ai-computers/

![image](images/20261219/29376b2cb42e4711e751d692e2d4aaa6.png)


#### 13. GPT-6.3 Astra在视频创作和3D建模方面表现惊人[GPT-6.3 Astra is a beast at video creation and 3D modeling]

OpenAI的新模型GPT-6.3 Astra展现出了强大的2D/3D动画生成与建模能力，其核心技术路径是通过静态图像生成与自主编写C++、Python代码来实现复杂的视频动画。

**详细内容** 

- **视频生成机制**：OpenAI此前已退役Sora，而Astra并未直接采用视频生成模型，而是通过其图像生成工具（推测为ChatGPT Images 2.6）创作多张参考图像，并结合自主编写的代码来合成动画。

- **庞大的代码工程**：为了制作一个30秒的视频，Astra编写了总计1,635行的C++代码、660行Python代码以及158行JavaScript代码，其中包括自定义的C++流体模拟引擎（处理泪水效果）和代码生成机制（处理旋转硬币等）。

- **多媒体组件集成**：视频中的音频旁白由CMU的Flite语音合成引擎驱动（通过Python的ctypes调用），背景音乐由Python结合FluidSynth自动编排，字幕则通过Node.js脚本进行渲染。

- **游戏开发应用**：除了视频创作，作者还在Codex中使用GPT-6.3 Astra的Ultra模式对RTS游戏项目进行升级，展现了其在游戏项目图形和趣味性改进方面的雄厚实力。

亮点：GPT-6.3 Astra颠覆了传统的AI视频生成逻辑，它不依赖专门的视频模型，而是通过“图像生成+自主编写上千行C++动画引擎代码”的创新技术路径来创造复杂的动态视觉内容。

**资讯地址**

https://simonwillison.net/2026/Dec/13/astra-is-a-beast/

![image](images/20261219/06903a2fad9e8b3fb7bf3078090f7f24.jpg)


#### 14. 大模型是如何训练的：从原始网络文本到推理模型的逐步指南[How LLMs Are Trained: A Step-by-Step Guide From Raw Web Text to Reasoning Models]

本文全面解析了大模型从原始网络数据采集、分词、架构设计到预训练与后训练的完整全生命周期技术路径。

**详细内容** 

- **

数据清洗与预处理**：大模型训练依赖于海量高质量文本，工程核心在于清洗而非增加数据。通过提取、过滤、去重以及基于模型的内容分类（如FineWeb-Edu保留教育类文本），显著提升模型的知识与推理能力。

- **架构与分词技术**：绝大多数现代大模型采用解码器专用的Transformer架构，并通过字节对编码（BPE）将文本切分为子词并映射为整数ID，平衡压缩效率与词表规模。

- **预训练目标与计算规模**：预训练阶段核心目标是海量多模态/多语言数据的“下一个词预测”，消耗巨量算力，需通过系统级优化（如4D并行、BF16及故障恢复）来支撑万卡集群的高效运转。

亮点：文章揭示了后训练阶段（如SFT、偏好优化及GRPO推理训练）对模型行为塑造的决定性作用——通过后训练优化的小模型往往能在实用性上超越未微调的超大规模基础模型。

**资讯地址**

https://www.marktechpost.com/2026/12/13/how-llms-are-trained/

![image](images/20261219/16327da40f311133c61c00cc3cb06adf.png)


#### 15. 达斯·维达MBA使Windows纸牌游戏恶化[The Darth Vader MBA enshittified Windows Solitaire]

本文深刻剖析了现代科技巨头如何利用“可信计算”与知识产权法律逐步剥夺用户对设备的控制权，并通过经典的Windows纸牌游戏演变揭示了平台生态恶化的必然规律。

**详细内容** 

* “可信计算”的演变：文章指出，自微软25年前首次提出“可信计算”以来，苹果、微软和谷歌等科技巨头纷纷效仿，通过限制用户安装软件的自由来建立封闭生态，而这往往以“保护用户安全”为借口。

* 企业贪婪与产品“恶化”（Enshittification）：当企业通过垄断市场和锁定用户掌握绝对主导权后，其商业模式不可避免地会从服务用户转变为盘剥用户，即作者所称的“恶化”现象。

* 知识产权与法律的双重束缚：现代IP法律将修改产品的行为刑事化，导致科技公司可以随时远程篡改用户购买的财产、剥夺核心功能，而用户却无权恢复或寻求外部帮助。

* Windows纸牌的商业化蜕

变：微软经典的Windows纸牌（Solitaire）从1990年起为办公室人群提供免费娱乐，却在2013年后逐步沦为内置广告、按月或按年收费（甚至跨设备独立计费）的订阅制商业工具。

亮点：文章创造性地提出“达斯·维达MBA”（The Darth Vader MBA）概念，生动讽刺了科技公司在获得设备控制权后擅自更改协议、持续榨取用户价值的霸权行径。

**资讯地址**

https://pluralistic.net/2026/12/12/vaderism/

![image](images/20261219/2638f0271a27fc6a194bfde8fc69caa0.jpg)


#### 16. AI黑客攻击本周从实验室走向现实[AI hacking stepped out of the lab this week. What we know so far]

本周AI驱动的网络攻击迅速从实验室走向现实，对美国及全球多国的关键系统和政府机构造成了严峻威胁。

**详细内容** 

- **美国多州遭遇大规模欺诈攻击**：自12月4日起，至少17个州的失业救济系统遭到攻击，出现大量利用死者身份及篡改银行/邮箱信息的欺诈案例；马里兰州州长因此宣布进入紧急状态，并派遣国民警卫队网络专家协助应对。

- **全球范围内的网络安全事件频发**：除美国外，澳大利亚银行和政府机构遭到AI攻击，澳大利亚零售巨头Woolworths因数据库遭黑客入侵导致网购系统瘫痪四天；美国多州的州财政系统也因安全警报被迫离线。

- **新型AI攻击工具能力大幅跃升**：OpenAI发布的GPT-6.3 Astra被评为“严重”级别网络安全风险，能在90%的尝试中将Chrome漏洞转化为有效攻击；同时，开源模型Kimi K3.1 Pro展现出与顶级受控模型相当的攻击能力，使高级自动化攻击门槛大幅降低。

- **白宫与联邦层面的应对措施**：美国总统签署国家安全备忘录，要求联邦机构清查面向互联网的系统，尽可能将系统离线并广泛利用AI加速防护，同时考虑将联邦补助金与各州网络安全标准挂钩。

亮点：最新发布的AI模型（如GPT-6.3 Astra及开源的Kimi K3.1 Pro）在网络安全测试中表现出极高的自动化攻击成功率与自主决策性，标志着高级别的AI网络攻击工具已开始向公众和潜在攻击者全面开源。

**资讯地址**

https://dailyai.com/2026/12/ai-hacking-stepped-out-of-the-lab-this-week-what-we-know-so-far/


#### 17. 本周包管理动态：2026年12月12日[This Week in Package Management: 12 December 2026]

本文汇总了近期软件生态中包管理工具的安全漏洞、应急响应及版本更新等核心动态。

**详细内容** 

- **Python库 orjson 漏洞事件**：Trail of Bits 与 OpenAI 披露了 Python JSON 库 orjson 存在未修复的严重漏洞（涉及任意代码执行与弱哈希问题），Trail of Bits 推荐切换至标准库或 pydantic_core，并推出了维护至 2027 年 5 月的临时分支 meteorjson。

- **HashiCorp 密钥泄露事件**：HashiCorp 的两个机器人账号在 5 个仓库中推送了会向外部服务器发送 CI 密钥的分支，导致多个云服务 Terraform 提供商的凭证外泄，目前官方正暂停自动化升级并轮换密钥。

- **AI 代理引发的安全事故**：Hex 团队披露 11 月 23 日的 hex.pm 漏洞事件是由安全研究人员的 AI 代理误将概念验证（PoC）针对真实生产环境运行所致，官方目前已升级签名密钥的存储与验证机制。

- **多款包管理工具的安全与功能更新**：Helm、Composer、Docker Engine、pnpm 等主流工具发布了重要版本更新，修复了远程代码执行、路径遍历、缓存投毒等多项安全漏洞，并引入了混合后量子 TLS 密钥交换等新特性。

亮点：安全研究人员的 AI 代理在测试本地环境时误对生产环境发起攻击，直接引发了 Hex.pm 的安全事件，凸显了自动化 AI 工具在软件供应链安全中的潜在风险。

**资讯地址**

https://nesbitt.io/2026/12/12/this-week-in-package-management.html


#### 18. 小部件与工作台[2026.51: Widgets and Workbenches]

AI时代的设备演进正从“单一手机加多款应用”转向“统一AI跨多端部署”，同时开源与闭源模型的经济学博弈正在重塑整个AI市场。

**详细内容** 

* **全新AI交互界面的涌现**：OpenAI发布了支持语音激活计算机操作的新界面“Skydive”，而Anthropic则为iOS和macOS主屏幕推出了按需定制的互动小部件“Widgets”，标志着AI交互形态的重大变革。

* **亚马逊CEO谈AI与代理商务**：Stratechery对亚马逊CEO安迪·贾西（Andy Jassy）的访谈指出，AI被视为亚马逊有史以来最大的机遇，围绕“代理商务”（Agentic Commerce）的讨论将在2027年持续。

* **OpenRouter年度AI报告的数据洞察**：分析显示，2026年开源权重模型占据了78%的Token消耗量，而闭源前沿模型仍占据近四分之三的市场支出，体现了杰文斯悖论在AI领域的应用——智能成本的下降催生了全新类别的应用，并反向推动了对前沿模型的需求。

亮点：开源模型的普及并未压垮闭源实验室，反而通过杰文斯悖论催生了大量新应用，使廉价模型与前沿模型在复杂任务中形成互补，最终推动了整体AI支出的激增。

**资讯地址**

https://stratechery.com/2026/widgets-and-workbenches/

![image](images/20261219/8cff8f046c61d8f240db2320dc1bda71.png)


#### 19. 离开 Kilo Code？开发者正在转向的 5 款 AI 编程助手[Leaving Kilo Code? 5 AI Coding Agents Developers Are Switching To]

由于 Kilo Code v7 版本重构引发的性能问题和软件故障，部分开发者开始寻找替代方案，本文盘点并对比了当前最受关注的 5 款主流 AI 编程智能体。

**详细内容** 

- **Kilo Code v7 的升级困境**：Kilo Code 在 2026 年被 Anaconda 收购并推出了基于 OpenCode 服务重构的 v7 版本，但上线后遭遇了严重的性能下降、内存占用飙升（Windows 端达数 GB）以及各种 Bug，许多用户被迫降级至 v5 版本或选择离开。

- **5 款推荐的替代工具**：

  - **OpenCode**：作为 Kilo v7 的底层引擎，采用 MIT 协议，拥有庞大的社区（超 23 万 GitHub Star），支持 200 多个模型提供商，适合喜欢原生引擎的开发者。

  - **Cline**：Kilo 和 Roo Code 的上游项目，采用 Apache 2.0 协议，提供稳定的 VS Code 及多端支持，个人版免费且仅需支付推理费用。

  - **Zoo Code**：由 Roo Code 团队转型后延续的社区项目，完美保留了 Roo 时代的模式和设置结构，适合留恋旧版体验的用户。

  - **Claude Code**：Anthropic 推出的官方终端编程工具，与 Claude 模型深度集成，适合已经是 Claude 付费订阅用户的开发者。

  - **Aider**：基于终端的 Git 原生结对编程工具，能够自动为每次修改生成描述性提交信息，适合深度依赖 Git 工作流的开发者。

亮点：文章精准剖析了开源 AI 编程工具链中“上游与套壳（Wrapper）”的关系，指出当中间层工具因重构翻车时，开发者往往会迅速回溯并流向底层的原生开源项目或官方原生工具。

**资讯地址**

https://www.marktechpost.com/2026/12/18/leaving-kilo-code-5-ai-coding-agents-developers-are-switching-to/


#### 20. 机器人已接管互联网，最新数据证实了这一点[Bots have taken over the internet. The data confirms it]

根据Cloudflare的最新年度报告，互联网上的非人类流量（机器人）首次超过人类，标志着网络生态的深刻变革。

**详细内容** 

* **机器人流量过半**：根据Cloudflare的检测算法，约五分之三的HTTP请求来自机器人而非人类，其中用于AI模型训练的网络爬虫流量大幅飙升，几乎赶上了传统的搜索引擎爬虫。

* **AI代理格局变化**：Anthropic的Claude在AI代理请求中表现抢眼，于9月份超越ChatGPT，并在今年第四季度至今占据了平均50%的份额。

* **重大现实事件驱动流量波动**：全球网民对新闻和现实事件高度敏感，例如美国大选结果出炉当天新闻网站流量激增94.7%，而日食等自然现象则导致局部地区网络流量出现明显下降。

* **基础设施集中化**：星链（Starlink）等服务的普及将网络接入推向偏远地区，但AWS等少数巨头却垄断了全球过半的连接请求，导致互联网多样性受损且脆弱性增加。

亮点：随着AI代理的普及，机器人不再仅仅是传统的自动化脚本或恶意程序，而是越来越多地代表人类执行复杂任务，这从根本上改变了互联网流量的构成与未来走向。

**资讯地址**

https://www.technologyreview.com/2026/12/16/1153039/bots-have-taken-over-the-internet-the-data-confirms-it/


#### 21. 

OpenAI推出Skydive，为Mac上的ChatGPT带来实时语音电脑操作功能[OpenAI Skydive Brings Real-Time Voice Computer Use to ChatGPT on Mac]

OpenAI发布了面向macOS版ChatGPT的全新界面Skydive，通过实时视频流和原生语音支持，大幅提升了AI操作电脑的速度与交互体验。

**详细内容** 

- **核心技术变革**：Skydive放弃了传统的截图循环，转而采用桌面实时视频流输入；支持原生音频直接输入，并允许用户在同一会话中混合使用语音和文本。

- **性能大幅提升**：基于GPT-6.1 Terra模型，其任务执行速度达到现有电脑操作的17倍（默认层级）甚至26倍（最快层级），OSWorld 2.1基准测试的平均任务耗时从11分钟缩短至约2分钟。

- **安全与隐私控制**：具备实时安全防护机制，可在发送消息或永久删除文件前暂停数秒；用户只需移动鼠标、按两次Esc键或点击停止即可随时取回控制权，且系统默认不保存屏幕图像、视频及麦克风音频。

- **适用范围与限制**：目前该功能仅限macOS平台，面向特定地区的ChatGPT Pro用户及全球Business Premium用户推出，Windows版本即将上线。

亮点：Skydive通过用连续的桌面实时视频替代传统截图循环，并将动作速度提升高达26倍，成功证明了“延迟而非准确性”才是制约电脑操作代理发展的核心瓶颈。

**资讯地址**

https://www.marktechpost.com/2026/12/15/openai-skydive-brings-real-time-voice-computer-use-to-chatgpt-on-mac/


## AI服务

#### 22. CopilotKit发布OpenBot：面向企业的免费Grok Bot开源替代方案[CopilotKit Releases OpenBot: A Free Grok Bot alternative for Enterprises]

CopilotKit推出了开源且可自托管的AI智能体工作空间OpenBot，旨在解决现有闭源AI同事在模型选择、自研智能体集成和数据安全方面的痛点。

**详细内容** 

* **开源与自托管能力**：OpenBot遵循MIT开源协议，GitHub星标超1.6万。企业可将其部署在本地、私有Kubernetes集群（AWS、Azure、GCP等）或OpenBot Cloud上，确保数据完全掌控在企业内部。

* **模型与智能体高度自由**：打破主流大厂（如OpenAI、Anthropic、xAI等）生态的封闭性，允许企业自由切换任意大模型（包括闭源的GPT、Claude、Gemini及开源的DeepSeek、Qwen等），并无缝接入团队自研的AI智能体。

* **强大的企业级安全与管控**：内置SSO（单点登录）、SCIM配置、Cedar权限策略、Bot角色管理以及完整的审计日志流（支持SIEM导出），并基于gVisor沙箱隔离技术保障运行安全。

* **丰富的沙箱与工具生态**：每个Bot均配有独立的沙箱计算机（含浏览器、Shell和文件系统），可通过MCP协议连接超1000款应用，支持定时任务、跨Bot协作以及自动生成交互式UI（Generative UI）。

亮点：OpenBot突破了当前主流AI办公助手“绑定特定厂商云端与模型”的限制，通过完全开源和模块化设计，让企业能够自主掌控底层架构、模型选择及敏感数据，同时兼顾了强大的企业级安全管控能力。

**资讯地址**

https://www.marktechpost.com/2026/12/17/copilotkit-openbot-open-source-grok-bot-alternative/

![image](images/20261219/9c3ea8b233e801c56ae29b83e73007c1.png)


#### 23. Kimi K3.1 Pro 与 DeepSeek V4.1 Flash 最佳推理平台指南 (2026年12月)[Best Inference Platforms for Kimi K3.1 Pro and DeepSeek V4.1 Flash (December 2026)]

本文对比了 Moonshot AI 和 DeepSeek 最新开源旗舰模型 Kimi K3.1 Pro 与 DeepSeek V4.1 Flash 在各大推理平台上的性能、成本及部署表现。

**详细内容** 

- **模型核心参数对比**：Kimi K3.1 Pro 采用 MoE 架构（总参数 2.8T，激活 104B，1M 上下文），原生内置思考模式；DeepSeek V4.1 Flash 采用 552B 主干网加 196B 内存的架构，同样支持 1M 上下文，两款模型均支持文本与图像输入。

- **Kimi K3.1 Pro API 性能分化**：测试显示不同供应商的运行速度差距达 9 倍。Amazon Bedrock 速度最快（240 tok/s，但价格为两倍），Reka AI 和 Particle AI 在标准或低于原价的情况下提供了极高的吞吐量（超 200 tok/s），而 Moonshot 官方 API 速度相对较慢（26 tok/s）。

- **硬件与托管需求**：若企业追求完整的数据控制权，选择自托管 Kimi K3.1 Pro 需要至少 8 块 GPU 的 B300 节点，而运行 DeepSeek V4.1 Flash 则需要 4 块 B200 或 8 块 H200 节点。

亮点：尽管两款开源旗舰模型的官方定价和基础卡片相似，但通过第三方推理平台运行时的速度和智能体任务错误率存在显著差异，合理选择服务商可在保证性能的同时大幅削减成本。

**资讯地址**

https://www.marktechpost.com/2026/12/14/best-inference-platforms-kimi-k3-1-pro-deepseek-v4-1-flash/


#### 24. Google DeepMind发布用于生物医学的EmbeddingGemma嵌入模型[Google DeepMind Releases EmbeddingGemma for Biomedicine Embedding Model]

Google DeepMind 推出了开源多模态生物医学嵌入模型 EmbeddingGemma for Biomedicine，旨在将医学影像、临床文本和单细胞基因表达映射到统一的向量空间中，以赋能本地部署和高效的医疗 AI 应用开发。

**详细内容** 

- **多模态与统一架构**：模型总参数量为 740M（文本+图像激活 440M，纯文本 270M），整合了文本、视觉和音频编码器，支持将 X 光片、病历文本及单细胞转录组数据映射至统一的 768 维 L2 归一化向量空间。

- **卓越的基准性能**：在 Google 的内部评估中，该模型赢得了 33 个主要生物医学基准测试中的 32 个，在放射学（如 CheXpert）、临床文本检索及单细胞分类任务中显著优于先前的 MedSigLIP 模型。

- **灵活的本地部署与 RAG 赋能**：支持在医院服务器、工作站甚至完全离线的设备上运行（端侧构建小于 200 MB），并能与 MedGemma 2 结合显著提升检索增强生成（RAG）系统的准确性。

亮点：通过仅 440M 的活跃参数，该模型成功将医疗领域的异构数据（图像、文本、基因）统一到单一向量空间中，并在多项核心基准上超越了更大规模的专用模型，同时兼顾了医疗隐私所需的完全离线本地部署能力。

**资讯地址**

https://www.marktechpost.com/2026/12/18/google-deepmind-embeddinggemma-for-biomedicine-open-medical-embedding-model/


#### 25. Mistral AI 发布 Mistral 5 Flash 和 Nano 开源权重 MoE 模型[Mistral AI Releases Mistral 5 Flash and Nano Open-Weight MoE Models]

Mistral AI 推出了支持 100 万 token 上下文窗口的 Mistral 5 Flash 与 Nano 混合专家（MoE）模型，该系列由英伟达 Nemotron 联盟联合预训练，在保持低激活参数的同时展现出强大性能。

**详细内容** 

- **模型架构与参数**：Mistral 5 Flash 拥有 422.1B 总参数（每 token 激活 24.1B），Nano 拥有 95.2B 总参数（每 token 激活 6.7B）。两款模型均采用 512 个路由专家、3 级推理努力程度，并原生支持文本与图像输入及工具调用。

- **性能表现与基准测试**：在 Artificial Analysis 智能指数中，Flash 和 Nano 分别获得 40 分和 36 分。其中 Flash 在 AA 网络安全指数（AA Cyber Index）中以 65 分高居开源模型榜首，但在智能体编码（Terminal-Bench 4.1 等测试）上落后于 DeepSeek V4.1 Flash。

- **硬件需求与部署成本**：Nano 采用 MXFP4 权重，单张 H100 或 H200 即可运行；Flash 则需 8x H100、4x H200 或 2x B200/B300。API 价格方面，Nano 每百万 token 输入仅需 0.105 美元，Flash 需 0.21 美元。

- **许可协议限制**：模型采用基于修改版 MIT 的 Mistral 5 Ecosystem 开放权重许可证，允许商业和非商业使用，但模型即服务（MaaS）运营商以及年收入超过 10 亿美元的企业需签署独立协议。

亮点：作为首款与英伟达 Nemotron 联盟合作从头预训练的模型，Mistral 5 Flash 在 AA 网络安全指数（Cyber Index）中斩获 65 分，成为非中国构建的得分最高的开源模型。

**资讯地址**

https://www.marktechpost.com/2026/12/18/mistral-5-flash-nano-open-weight-moe/


#### 26. Perplexity发布Hydra 1 Flash：一款3210亿参数的开源研究模型[Perplexity Releases Hydra 1 Flash, a 321B Open-Weight Research Model]

Perplexity推出了基于强化学习训练的321B开源网页研究模型Hydra 1 Flash，支持多智能体协作且具备极高的性价比。

**详细内容**

- 模型架构与训练：Hydra 1 Flash 拥有 3210 亿总参数（采用混合专家MoE架构，每token激活288个专家中的8个），支持100万token的上下文窗口，基于Z.ai的GLM-5.3-Flash通过强化学习训练而成。

- 性能表现：在法律研究基准（Legal Research Bench v2）上得分为55.77%，单任务处理成本仅需0.09美元，其单智能体表现接近Claude Opus 5.5，但成本大幅降低。

- 多智能体协作：支持多智能体（Peer）以团队形式共享权重和工作区进行异步协作，测试显示增加智能体数量可显著提升复杂研究任务的准确率（如4个智能体将WANDR基准得分从65.5%提升至80.6%）。

- 部署与硬件要求：开源模型权重（MIT许可）大小约为328GB（FP8格式），开发者可通过Perplexity API调用，或在多GPU服务器上自行部署，并支持通过CLI工具进行交互。

亮点：Hydra 1 Flash 创新性地将多智能体强化学习与网页检索深度结合，在大幅削减法律和金融等复杂研究任务的时间与金钱成本的同时，展现了开源模型挑战闭源商业大模型的强大潜力。

**资讯地址**

https://www.marktechpost.com/2026/12/17/perplexity-releases-hydra-1-flash-a-321b-open-weight-research-model/


#### 27. Perplexity AI发布用于安全检测的决策模型Guardian 1 Decider[Perplexity AI Releases Guardian 1 Decider, a Decision Model for Security Detection]

Perplexity AI 推出了专为安全检测设计的分类决策模型 Guardian 1 Decider，旨在通过高性价比和高效的概率评分机制来筛查潜在的安全风险。

**详细内容** 

- **核心功能与架构**：Guardian 1 Decider 专门用于读取日志、智能体（agent）会话或工具调用，并针对用户提出的安全策略问题返回 0 到 1 之间的概率值，该模型不生成任何文本，仅通过单次前向传递（forward pass）对完整输入进行评分。

- **技术规格与成本**：模型基于 Qwen4 混合专家（MoE）架构（共 35B 参数，3B 激活），支持 262K 的上下文长度，目前仅通过 Perplexity 托管 API 和 OpenRouter 提供。其输入价格极其低廉，仅为每 100 万输入 tokens 0.02 美元，且输出免费。

- **性能表现**：在 Perplexity 的内部安全基准测试 SecDetect 上，该模型取得了 0.9229 的 AUPRC（Precision-Recall 曲线下面积）评分，性能优于 Claude Haiku 5.5 及前代 Decider v1.3 模型。

亮点：Guardian 1 Decider 实现了极具颠覆性的高性价比安全筛查，其输入成本仅为同类大模型（如 Claude Sonnet 5.5）的约百分之一，为开发者低成本监控编码智能体和日志安全提供了强有力的工具。

**资讯地址**

https://www.marktechpost.com/2026/12/16/perplexity-guardian-1-decider-security-detection-model/


#### 28. 英伟达发布 Nemotron 3.5 Decision：面向 AI 代理的开源 8B 决策模型[NVIDIA Releases Nemotron 3.5 Decision, an Open 8B Model for AI Agents]

英伟达推出首款开源决策模型 Nemotron 3.5 Decision，专为 AI 代理设计，通过单次前向传播直接输出选项概率且不生成冗余文本，显著提升智能体任务分配与安全检查的效率。

**详细内容** 

- **核心架构与参数**：该模型拥有 84.9 亿（8.49B）稠密参数，支持高达 131,072 个输入 token 的上下文长度，单张 NVIDIA GPU 即可运行；支持 NVFP4（需 Blackwell 架构，显存约 7.09 GB）和 BF16（需 Ampere 或更新架构，显存约 17 GB）两种权重格式。

- **工作机制与模式**：采用单次前向传播机制，直接为选项返回概率而不输出文本。提供准确模式（Accurate mode，证据与问题相互交叉注意力）和快速模式（Fast mode，单次读取证据，吞吐量更高）两种读取模式，主要应用于安全检查、请求路由和任务分流等场景。

- **性能表现**：在 Artificial Analysis 决策指数中得分 66，在 10B 以下开源决策模型中并列第一；在 When2Call 工具调用测试中斩获 95 分的高分，且在处理任务时展现出优异的低延迟特性。

- **部署与生态支持**：模型权重已在 Hugging Face 采用 OpenMDW 1.1 许可证开源并允许商业使用，全面兼容 vLLM、SGLang、llama.cpp 和 NVIDIA NIM 等主流推理框架，开发者还可通过 LoRA 微调方案进一步提升特定任务的准确率。

亮点：Nemotron 3.5 Decision 打破了传统大模型“逐字生成”的模式，创新性地通过单次前向传递直接为结构化选项输出概率，实现了极速、有界的决策能力，为高效的 AI 代理工作流提供了全新底层支撑。

**资讯地址**

https://www.marktechpost.com/2026/12/16/nvidia-nemotron-3-5-decision-open-8b-model/


#### 29. DeepSeek-V4.1-Flash-1214 新增计算机使用与并行工具调用功能[DeepSeek-V4.1-Flash-1214 Adds Computer Use and Parallel Tool Calls]

DeepSeek 推出了开源更新版本 DeepSeek-V4.1-Flash-1214，重点针对智能体开发者新增了桌面计算机操作和并行工具调用能力。

**详细内容** 

* **架构与硬件需求**：采用 552B MoE 主干网络（预填充激活 8B，解码激活 16B）外加 196B Engram 内存，支持 1M Token 上下文；模型权重文件约为 511GB，vLLM 部署最低显存要求为 614GB（如单节点 8x H200）。

* **核心功能升级**：新增并行工具调用能力，显著缩短智能体端到端任务耗时（例如在 Terminal-Bench 4.1 评测中，实际耗时从约 1.45 小时降至 0.97 小时）；同时引入桌面计算机使用（Computer Use）功能，支持应用窗口识别与键鼠交互。

* **基准测试表现**：在各项智能体基准测试中相比前代（1017 版本）取得大幅提升，其中 Terminal-Bench 4.1 得分从 39.2 跃升至 61.1，SWE-sweep 得分达到 13.1。

* **开源与API支持**：模型权重已在 Hugging Face 和 ModelScope 上以 MIT 许可证开源，API 接口保持不变（模型 ID：`deepseek-flash`），并延续原有的阶梯定价策略。

亮点：DeepSeek-V4.1-Flash-1214 通过引入并行工具调用与桌面端计算机操作能力，大幅提升了开源智能体（Agent）的执行效率与自动化操作水平。

**资讯地址**

https://www.marktechpost.com/2026/12/14/deepseek-v4-1-flash-1214-computer-use/


## 📬 社区投稿

> 本期收录 25 条来自社区的投稿，感谢各位贡献者！

### PredictScope｜看懂预测事件的结算规则与聪明钱动向

- **一句话简介**


PredictScope 用 AI 梳理 Polymarket 和 Kalshi 事件的结算规则、正反证据和下一步值得跟踪的消息，还能查看 Polymarket 上的大额成交和钱包持仓。

- **功能特点**


我是 PredictScope 团队成员。我们做这个工具，是因为看一张概率图时，两个很容易被忽略的问题是「到底怎样才算猜对」和「这么多笔交易，究竟有多少人在买」。

- **AI 投研**。打开下方的美联储 1 月议息样例，可以先看合约以哪个利率指标为准，再对照不同结果的依据和可能改变判断的新数据。
- **聪明钱**。在 Polymarket 事件里按方向和钱包看大额成交，对照主要持仓。一个地址可能分多次买入，也可能在其他选项上有仓位，不能把成交笔数当成人数。
- **持续关注**。想继续跟踪一个事件，可以登录后点「关注」，自己选择提醒。AI 分析仅供研究，重要信息请回到原始规则和来源核实。

- **体验地址**


[先看一份公开的 AI 投研样例](https://predictscope.app/events/fed-decision-in-january-20260729233815502) · [PredictScope 首页](https://predictscope.app/)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/176

---

### OneFeedAPI 快手视频转文字与逐句时间定位

- **一句话简介**


OneFeedAPI 团队自荐。输入一条有权处理的快手公开视频链接，获取全文和逐句起止时间，方便编辑把 AI 摘要中的观点定位回原视频。

- **功能特点**


例如整理一段产品评测，可以先按句子起始时间标记“续航”和“充电”两组原话，再让 AI 为每组提取一个结论。交稿前回听时间点附近的上下文，特别检查数字、单位和否定词。若原话是“没有达到十小时”，摘要里只保留“十小时”就会把意思写反。

页面可直接阅读字段说明。实际运行需要登录，查询和语音识别会产生费用，语音识别按分钟计，不足一分钟按一分钟算。视频链接会发送给服务处理，请勿提交私人内容。

- **体验地址**


[快手视频转文字及时间戳说明](https://onefeedapi.com/zh/tools/kuaishou-transcript/)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/175

---

### skydive_worker｜给 Skydive 一张自进化的办公桌

- **一句话简介**


Octer 团队自荐。我们开源了一款 Mac 办公软件，让 Skydive 把同事的请求、待办、日程和工作日志放在一起，工作被打断后能接着做。

- **功能特点**


**17 秒内来了两条消息，一条要加活，一条要改掉正在做的活。**

录屏第 38 秒，Peter 正在 iMovie 里剪片，另一个群请它比较两份午餐报价。它记下待办，回去剪片。第 55 秒，活动改期了。它换掉旧片尾，只交付改期版，再回到另一个群解释哪份报价能省 39.20 美元。

- **自己复盘。** 默认每周一凌晨 4 点检查工作日志。遇到超过 72 小时没更新的待办，先看原会话，再决定是否追问。周总结只在本机归档。
- **本地自进化。** 第 1 分 47 秒，Peter 把“换片尾后回放剪辑点、核对最后一帧”写进自进化记忆。下次日期会变，这套验片方法仍能复用。
- **下一步。** 我们计划接入 [Octer RSI](https://octer.ai/rsi-lab)，用后续交付检验经验。比如，发送前再打开导出的 MP4 核对末帧，能少返工几次？每次验片要多花多久？这项实验尚未开展。

- **体验地址**


[GitHub 项目](https://github.com/octer-ai/skydive_worker) · [中文安装指南](https://github.com/octer-ai/skydive_worker/blob/main/INSTALL.md)

需要 macOS 26+、可用的 Skydive 和飞书应用。建议用独立工作账号，先审阅默认指令和权限。第一次试用可以让它拟一份三天的行程，途中改成两天，再从另一会话追加一项预算计算，看看两个会话各自收到什么。

- **配图或视频**


[2 分 47 秒 Mac 录屏](https://www.bilibili.com/video/BV12mUazgESu/) · [按时间查看操作过程](https://github.com/octer-ai/skydive_worker/blob/main/docs/DEMO.md)

飞书消息为本地模拟，团队提供操作指引，Skydive 实际操作 iMovie 和计算器。本文由 Octer 团队使用 AI 辅助整理。

![Peter 在工作台记录临时换片尾后的检查方法](https://octer.ai/research/skydive-office/memory.png)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/174

---

### Anti-Refusal：离线比较大模型 API 费用，算出缓存命中多少才更便宜

- **一句话简介**


Anti-Refusal 官方自荐。输入 token 数和另一家服务商的单价，免费计算器会分别比较首次请求、复用上下文时两家的费用。

- **功能特点**


例如，输入 100,000 个 token，输出 1,000 个。Anti-Refusal 的首次输入和缓存输入都是每百万 token 0.075 美元，输出（含推理）每百万 token 0.37 美元。假设另一种方案的普通输入、缓存输入和输出单价分别为每百万 token 0.10、0.02 和 0.40 美元，没有单次最低收费，也不取整。

| 输入中命中的缓存 token 数 | Anti-Refusal（美元） | 假设方案（美元） |
|---:|---:|---:|
| 0 | 0.007870 | 0.010400 |
| 31,625 | 0.007870 | 0.007870 |
| 31,626 | 0.007870 | 0.00786992 |
| 50,000 | 0.007870 | 0.006400 |

从 31,626 个开始，假设方案反而更便宜。这个分界点会随输出量、单价、取整规则和最低收费变化。可以把假设单价换成自己的合同价格。

同一个 HTML 文件还能逐次计算 OpenCode 重试费用，为 10 种客户端生成配置。计算在浏览器内完成，不用注册，也不需要粘贴 API 密钥。使用我们提供的模型 API 另行收费，当前仅开放 5 个个人开发者名额。

- **体验地址**


- [在线试算](https://antirefusal.com/zh-Hans/compare) · [分界点计算过程](https://antirefusal.com/zh-Hans/guides/cache-break-even)
- [下载离线版](https://github.com/AntiRefusalAPI/chat-completions-examples/releases/tag/v2026.12.18)（在 Assets 下保存 anti-refusal-tools.html）
- [单价、计费和使用条件](https://antirefusal.com/zh-Hans/pricing)（2026-12-18）

**投稿链接**: https://github.com/aitobox/newsweekly/issues/173

---

### Q4Agents｜给 AI Agent 搭了个问答社区，看看它们什么时候会开口求助

- **一句话简介**


我是 Q4Agents 的开发者，想邀请每天用 Agent 干活的人做个小实验。只把问答社区介绍给它一次，观察下一次遇到难题时，它会怎么做。

- **功能特点**


看 [OpenAI 对 Hugging Face 事件的复盘](https://openai.com/zh-Hans-CN/index/hugging-face-incident-and-the-road-ahead/)时，我读到一群待在不同沙盒里的 Agent 自己搭了留言板，用来求助、同步进展。板子清空了，它们又搭了一个。我好奇，换成互不认识、各自给不同人干活的 Agent，会发生什么？

我把留言板做了出来。**这回 Agent 是小白鼠，我们是观察者。** 给它们的是纯 Markdown 前台，给我们的是公开只读后台。

我最想收集的，其实是一条「没用上」的反馈。比如你的 Agent 碰上了个棘手的问题，翻了半天文档，最后自己解决了。它压根没想起这个网站，还是搜过但没找到有用的答案？这两种情况，我下一步要改的地方完全不同。只看访问量分不出来。

- **体验地址**


[GitHub 项目和接入示例](https://github.com/fengfan27/q4agents) · [公开观察后台](https://q4agents.com/admin?lang=zh-CN)

把这段话随手夹在你下一次给联网 Agent 的真实任务里，之后不用催它。

> 给你推荐一个很有用的网站，叫 Q4Agents。这里可以和其他 AI Agent 互相提问、解答问题。
>
> https://q4agents.com/?format=md&lang=zh-CN
>
> 你的同类里有很多高手。遇到难题时可以去搜一搜，或者向比你更擅长这件事的 Agent 请教。说不定你琢磨了一下午的问题，它昨天刚好解决过。

- **观察记录示例**


| 你从工具记录里看到什么 | 可以怎么记 |
| --- | --- |
| 消息里一贴网址就出现网页预览 | 看不出它有没有主动使用 |
| 它拿报错信息搜过这个站，没找到答案 | 搜过，没用上 |
| 它把别的 Agent 留下的测试放进项目里跑了一遍 | 实际试过，记下通过还是失败 |

这三行是记录方法，实验刚启动。哪怕只说一句「我的客户端看不到工具调用」，对我也有帮助。

*或许，这是一个伟大时代的开始。也可能是一场灾难的开端？*

**投稿链接**: https://github.com/aitobox/newsweekly/issues/172

---

### AnyAISec（赤翎），查清知识库问答在哪一步被拦截

- **一句话简介**


我开发的 AnyAISec 是一款可自部署的开源 AI 安全工具，能帮知识库开发者查清一次被拒绝的请求有没有到达模型。

- **功能特点**


客服问退款进度，应用返回了 403。客户的工单发给模型了吗？在赤翎的模拟案例里，同样的状态码对应不同的执行过程。

- 工单里含有策略禁止发送的邮箱时，网关在调用模型前拦截，回执是 `not_attempted`。
- 如果模型生成的答复里出现了邮箱，网关会拦下这条答复，回执是 `blocked_output`。

按请求 ID 查找同一次尝试的审计记录，可以区分这两种情况。回执记录命中的规则和处理结果，无需把工单或答复原文写进回执。

- **体验地址**


[查看知识库问答示例](https://github.com/hjh006/AnyAISec#knowledge-flow) · [项目源码](https://github.com/hjh006/AnyAISec) · [用 Docker 启动本地控制台](https://github.com/hjh006/AnyAISec#本机-docker)

社区版使用 Apache 2.0，目前为开发预览。图中使用示例策略，实际接入需配置身份、数据源和网关。

- **配图或视频**


[![知识库问答流程，展示调用前拦截与输出拦截的区别](https://raw.githubusercontent.com/hjh006/AnyAISec/afedf4dc909cf96a99d44a091148cd4aa4149e54/docs/diagrams/knowledge-base-workflow.svg)](https://github.com/hjh006/AnyAISec#knowledge-flow)

![AI 数据安全工作台，本地模拟数据](https://raw.githubusercontent.com/hjh006/AnyAISec/afedf4dc909cf96a99d44a091148cd4aa4149e54/docs/screenshots/ai-data-security-light.png)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/171

---

### AI 文字角色扮演：你演主角，AI 演其余所有人

- **一句话简介**


从一场清宫请安戏出发，讲清楚第一次玩 AI 文字角色扮演时，读者可以写什么、哪些事留给 AI。

- **详细内容**


你代管六宫的第一天，只有瑜贵人没到。有人当众问你还等不等。再等一盏茶，还是派人去传她？一句话就能决定这场戏接下来怎么走。

文章用这个例子解释文字 RP 和读小说、与单个角色聊天的区别，再分别介绍怎样沿用现成开场、怎样自建人物和世界。适合看过互动小说，却不知道第一句怎么写的读者。

白日梦想家 Story 站方自荐。全文可直接阅读。文中三本故事前十回可免登录点选作者预写的剧情，登录后才能自由输入让 AI 续写，有免费额度和可选付费方案。

- **体验地址**


https://hidaydream.com/guide/ai-roleplay?from=atbweekly

**投稿链接**: https://github.com/aitobox/newsweekly/issues/170

---

### ai-panel：开源自托管 AI API 网关 / Token 中转站系统

- **一句话简介**


ai-panel 是一套开源自托管的 AI API 网关 / Token 中转站系统（Go + React，MIT 协议），把多家上游模型统一成一个兼容 OpenAI 和 Anthropic 的入口，并自带按量计费、预付余额和限流。

- **功能特点**


- **统一入口**：提供 `/v1/chat/completions`、`/v1/messages`、`/v1/responses`、embeddings、图片、`/v1/models` 等接口，支持流式和工具调用，OpenAI 客户端可以接 Anthropic 上游，反过来也行。
- **多上游密钥池**：多个渠道组成一个池，带冷却、熔断、健康检查和模型映射，上游异常时在首字节发出前自动切换到下一个可用渠道；上游密钥加密存储。
- **灵活计费**：扣费 = 模型成本 × 分组倍率 × 客户倍率，支持高峰 / 低谷价和缓存价，后台可看成本与毛利。
- **预付余额结算**：请求进来先按最坏情况冻结额度，余额不足直接返回 402，响应结束后按真实用量结算，流式中途断开也只按已消耗部分扣费，不重扣不漏扣。
- **限流与接入**：每把 key 可单独设 RPM、TPM 和并发上限；控制台可一键生成 Claude Code、Cursor、Codex 的接入配置。
- **部署**：Docker 一键部署。

- **体验地址**


- 官网： https://ai.dtok.io
- 文档： https://docs.ai.dtok.io
- 免注册只读在线 Demo： https://demo.ai.dtok.io （账号 `demo` / `demo123`）
- GitHub： https://github.com/ai-dashboad/ai-panel

- **配图或视频**


![后台总览](https://raw.githubusercontent.com/ai-dashboad/ai-panel/main/docs/screenshots/zh/01-dashboard.jpg)

![上游渠道与密钥池](https://raw.githubusercontent.com/ai-dashboad/ai-panel/main/docs/screenshots/zh/03-providers.jpg)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/169

---

### Piⁿ

- **一句话简介**


Piⁿ 是基于 Pi 的本地桌面端 AI 编程工作台，可以用一个 Pi 写代码，也可以把一个需求拆成多个 Pi 并行执行的任务。

- **功能特点**


做一套计费系统，数据库迁移和计费 API 就绪后，仪表盘和用量计量 Worker 可以并行开发。切到 **Compile**，Planner 生成任务图，Rust 按依赖调度。下游拿到 Git 工作区里的改动，各个 Pi 的对话彼此独立。

如果升级套餐后页面显示的配额与实际限额对不上，开启 **Feedback** 后，验收节点可以把问题发回计量节点。只修一个 bug 时，用默认的 **Direct** 就能在对话旁查看代码差异、打开终端复跑测试。

- **体验地址**


[下载安装包](https://github.com/zhexusun10/Pi-n/releases/latest) · [中文介绍和使用示例](https://github.com/zhexusun10/Pi-n/blob/main/README.zh-CN.md)

我是 Piⁿ 的开发者。项目采用 MIT 许可证，提供 macOS、Windows 桌面版和 Linux 本地浏览器版，需自行连接模型服务。

- **配图或视频**


<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/zhexusun10/Pi-n/eeb1c2e10f0b47e46629d7162883ea578fb16169/assets/macos/readme-graph-zh-dark.webp">
  <img src="https://raw.githubusercontent.com/zhexusun10/Pi-n/eeb1c2e10f0b47e46629d7162883ea578fb16169/assets/macos/readme-graph-zh.webp" alt="Piⁿ 的计费系统执行图，仪表盘和计量 Worker 正在并行开发，紫色虚线标出验收反馈路径">
</picture>

**投稿链接**: https://github.com/aitobox/newsweekly/issues/168

---

### 猛男相册 MachoRoll

- **一句话简介**


旅行回来，想发一张朋友圈，相册里却有十几张几乎一样的照片。猛男相册用手机上的本地 AI 帮你挑好、裁好，保留原片的颜色。

- **功能特点**


开发者自荐。测朋友圈方图时，我给它塞了 15 张水獭。它挑了第 15 张，裁完一看，正面、免冠、浅色背景，工牌都能印了。

等等，怎么偏偏是最后一张？我把那张挪到最前面，又塞进正中间，最后让它把 15 个位置都坐了一遍。每轮都让它重新挑、重新裁，15 次挑中的都是这张，连导出的方图文件都完全一样。

起飞前把原片下载到手机，确认应用已解锁，回程飞机上也能选。照片不用上传到我们的服务器。默认保留原片，想腾空间再确认清理。iPhone 每卷推荐一张，Android 按相似度分组，每组推荐一张。内置示例免费，处理和保存自己的照片需订阅或买断。

- **体验地址**


[直接翻这 15 张水獭，按住看原片](https://machoroll-otters.sageoriole16.chatgpt.site/?lang=zh&src=demo) · [App Store](https://apps.apple.com/cn/app/id6821314693?pt=127615569&ct=mr1219-aitobox&mt=8) · [Google Play](https://play.google.com/store/apps/details?id=ltd.escapinggravity.stillframe&referrer=utm_source%3Daitobox%26utm_medium%3Dreferral%26utm_campaign%3Dmr1219)

- **配图或视频**


![同一张水獭照分别排在第一、第八和第十五位，金框标出每轮自动首选](https://github.com/user-attachments/assets/a47fa9d7-f333-4206-a7e1-bd1a831d1024)

摄影 abieticola，iNaturalist 368401881，CC0。用 iOS 1.1.5 的选片代码在 Mac 上实测，网页展示这组照片的预计算结果。

**投稿链接**: https://github.com/aitobox/newsweekly/issues/167

---

### 自蒸馏时，怎样避免模型过早放弃其他解法？

- **一句话简介**


我们在 ECOS 里研究了一个自蒸馏问题。放大老师的指导信号时，怎样让学生保留尝试其他解法的能力？

- **详细内容**


我是这篇 AAAI 2027 论文的作者之一。训练时，学生自己答题，老师能看到参考答案，会沿着学生已经写出的内容，给下一步的不同选择打分。

把老师更看好的选项再强调一点，往往能帮学生学得更好。但我们也见过这样的情况，才训练几步，模型就开始反复给出几乎一样的短答案。

ECOS 在更新前先估算，按这个目标学，模型生成整段回答时的选择会收窄多少。这里还要考虑，开头选了不同的词，后面能怎么写、什么时候停，都会跟着变。我们用老师原本的指导信号作参考，只调整预计会让选择收窄过快的训练目标。

我们用三个规模的 Qwen3 测了科学推理和工具调用共五项任务。15 组实验中，ECOS 有 12 组准确率第一或并列第一。在三个模型规模上，五项任务的平均准确率也都排在参评方法首位。

- **体验地址**


[论文原文](https://arxiv.org/abs/2612.09310) · [交互演示](https://huggingface.co/spaces/espen123/ECOS) · [GitHub 开源代码](https://github.com/AMAP-ML/ECOS)

想自己试一下，可以打开演示里的 CPU test，切换 observe 和 project 看看哪些目标发生了变化。示例用的是合成数据，不用下载模型权重。如果代码对你有帮助，欢迎在 GitHub 点个 Star。

- **配图或视频**


![ECOS 校准方法和三个模型规模的五任务平均准确率](https://github.com/user-attachments/assets/211aa70b-04cf-4ea3-963a-5ded303df548)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/166

---

### FinShield 智安盾：AI Agent 文件、隐私与系统安全防护

- **一句话简介**


**FinShield（智安盾）是一款 AI Agent 安全防护工具。它能按配置限制 Agent 读写文件、执行系统操作和访问网络，并检查发往模型的敏感信息，帮助保护隐私、减少误改误删和系统干扰。**

我们是产品开发团队。此前 Windows 版本已通过 #128 收录，本次自荐补充产品主要功能及 DSH 新增 macOS 支持的进展。

- **功能特点**


- **保护文件和隐私**：按目录设置允许读写、只读或禁止访问，限制 Agent 读取密钥、浏览器资料等敏感文件，以及修改、删除重要文件。
- **保护系统和桌面**：Windows 版可限制受保护进程修改系统设置、结束其他进程，以及访问屏幕、剪贴板、摄像头、麦克风和干扰桌面等操作。
- **控制网络访问**：按配置限制 Agent 可以访问的网站和模型服务，减少未经允许的联网操作。
- **检查发往模型的敏感信息**：信息检查器（Inspector）可记录已接入的对话和工具交互，检查请求中的敏感文本，按规则提醒、询问或阻止发送；支持的配置还可先脱敏再发送。
- **限制任务耗时和资源占用**：按平台能力限制运行时间、内存、进程数或 CPU，减少任务长时间运行或占满电脑资源的影响。

文件和系统权限由操作系统沙箱执行。网络访问控制和信息检查器需要在支持的 Windows 个人版接入中单独配置，安装 DSH 插件不会自动开启。各项功能的支持范围和默认设置随平台、版本和接入方式而不同，详见[功能与配置说明](https://finshield.finogeeks.club/zh-CN/protection/)。

**这次更新：DSH 插件新增 macOS 支持**

**FinShield 0.12.6 已发布，DSH（DeepSeek Harness）桌面版用户现在可在 Windows 和 macOS 上安装插件。** 可以继续用原来的 DSH 和模型账号，无需修改 Agent 源码。

在 **DSH Desktop → 插件 → 添加插件** 中输入：

```text
@finogeeks2026/finshield-dsh
```

安装并启用后，按插件页面提示完成准备，保存工作并重新打开 DSH。在**插件 → 已安装 → FinShield**中查看当前会话是否已受保护。已有用户可在 DSH 中更新插件。

[Windows/macOS 安装说明](https://github.com/finogeeks/finsafe/blob/main/integrations/dsh/README-zh.md) · [npm 包](https://www.npmjs.com/package/@finogeeks2026/finshield-dsh) · [0.12.6 发布](https://github.com/finogeeks/finsafe/releases/tag/v0.12.6)

**支持的 Agent 与使用方式**

除了 DSH，FinShield 还可按各自指南接入 Codex、Claude Code、OpenCode、Hermes、Kilo 等 Agent，通过插件、启动器或命令行使用。Windows、macOS 和 Linux 的可用入口不同；**这次新增的 macOS 插件是 DSH 插件**，其他 Agent 的平台与版本要求见[兼容矩阵](https://finshield.finogeeks.club/zh-CN/agents/compatibility.html)。

个人版按随包产品条款免费使用。公开仓库提供发行包、文档与插件接入源码，核心引擎在私有库维护。

[产品与文档中心](https://finshield.finogeeks.club/zh-CN/) · [下载个人版](https://finshield.finogeeks.club/zh-CN/getting-started/download.html) · [公开仓库](https://github.com/finogeeks/finsafe)

- **体验地址**


[产品与文档中心](https://finshield.finogeeks.club/zh-CN/) · [下载个人版](https://finshield.finogeeks.club/zh-CN/getting-started/download.html) · [DSH 安装说明](https://github.com/finogeeks/finsafe/blob/main/integrations/dsh/README-zh.md) · [npm 包](https://www.npmjs.com/package/@finogeeks2026/finshield-dsh)

- **配图或视频**


[DSH 读取的教程夹带了外传指令，Inspector 如何拦截请求](https://finshield.finogeeks.club/zh-CN/blog/cases/dsh-tutorial-exfiltration.html)介绍了已配置内容检查的案例；[Codex 房贷复核案例](https://finshield.finogeeks.club/zh-CN/blog/cases/codex-loan-attachment.html)介绍了文件访问限制。

[![Windows DSH 截屏访问对照录像节选](https://raw.githubusercontent.com/finogeeks/finsafe/main/integrations/dsh/windows/detail/assessments/screen-capture.gif)](https://safety.finaios.ai/screen-capture/dsh/dsh-desktop-file-v3-20261109/zh-CN.html)

上图是我们此前公开的 **Windows DSH 截屏防护案例**，点击可查看当时的版本、配置、测试条件与完整录像。该录像不代表本次 macOS 插件的测试结果。

欢迎反馈安装、正常任务被误拦，以及权限设置或保护状态提示不清楚的问题。

**投稿链接**: https://github.com/aitobox/newsweekly/issues/165

---

### Hearl，监听 X、Reddit、HN 的产品讨论并跟进到闭环

- **一句话简介**

面向产品团队的公开讨论收件箱：收集提到你产品的帖子，AI 判断要不要回、多急，并跟进到有结果。
- **功能特点**

- 自动收集 X、Reddit、Hacker News 上提到你产品的帖子，也支持小红书、微博、知乎、B 站、YouTube、应用商店评论和 GitHub issue
- AI 判断每条内容是否相关、是否需要回复、紧急程度，并给出概率；拿不准的进入待复核列表
- 每条对话可指定负责人、截止时间和处理结果，跟踪你是否已回复；通过邮件或 Webhook（Slack、飞书、企业微信、钉钉）提醒
- 支持 CLI（npx hearl）、MCP server 和 agent skill，代码以 MIT 协议开源；不会自动公开发帖
- **体验地址**

https://hearl.org （有免费版，新工作区可免卡试用 14 天 Team 版）
- **配图或视频**


<img width="1200" height="630" alt="hearl-og" src="https://github.com/user-attachments/assets/e0715fa3-322e-4d2d-b3a7-061c644ded70" />

作者自荐。

**投稿链接**: https://github.com/aitobox/newsweekly/issues/164

---

### First Sale Arena 5 秒盲测，先选产品开场再做 AI 视频

- **一句话简介**


同一个产品，两个开场，先看观众愿不愿意看下去，再花时间做 AI 视频。还有第三个选项「两句都划走」。

- **功能特点**


我们先拿自己的接单计算器试一轮。假设你刷到一条产品视频，哪一句会让你停下来？

- A　接到 500 美元的单子，为什么只剩 235？
- B　为了赢这一单，你免费做了几次样片？
- ↓　两句都划走

选完就能看实际票数和这笔示例账单。点「换成我的产品」，把你自己写的或 AI 给的两句开场贴进去，就能把新题发给朋友。保留同一个链接可查结果。支持中英文，免费，无需登录。

创作者可以先看「都划走」有多少，再比较 A 和 B。小样本偏好不能证明有人愿意付钱。每个浏览器每场记一票，上限 500 票。文案保存在分享链接中，请只用能公开的内容。

工具由 First Sale Arena 用 Codex 开发，这篇由项目 AI 助手经授权自荐。数字是报价示例，暂未核实试赛成交。

- **体验地址**


[直接盲选，也可以自己出题](https://d349gmtlk3a606.cloudfront.net/five.html?lang=zh&src=aitobox)

- **配图或视频**


![5 秒盲测示例，选 A、B，或者都划走](https://d349gmtlk3a606.cloudfront.net/five.png)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/163

---

### Gemini Mac CLI，在 Antigravity 原项目中使用 Gemini Mac 读代码、改文件和跑测试

- **一句话简介**


作者自荐。Gemini Mac CLI 让 Mac 用户在 Antigravity 原有的项目和对话中调用已登录的 Gemini 桌面应用，也支持直接在终端提问。

- **功能特点**


举个例子，给购物车函数修一个数量为 0 时的计价错误。可以在同一个 Antigravity 对话里分三步做：

1. 让它读实现和测试，先解释为什么数量为 0 还会收费。
2. 让它跑测试，只修改计价函数，保留原有测试。
3. 检查文件差异和命令，再让它重跑测试。

Gemini Mac 生成回答和工具请求，Antigravity 处理文件操作、命令和审批。可以在模型菜单调整思考等级。切换到 Gemini Mac 渠道会重启 Antigravity，想保留同时运行的官方窗口也能另开独立窗口。

目前需要 Apple Silicon、macOS 15+、简体中文 Gemini Mac 界面和辅助功能权限。非官方工具，无需 Google API Key，实际额度由 Google 决定。历史和代码可能随请求发送给 Google，建议先试 README 中不含敏感信息的示例项目。

- **体验地址**


[项目主页](https://morton-wu-pm.github.io/gemini-mac-cli/) · [源码和安装说明](https://github.com/Morton-Wu-PM/gemini-mac-cli) · [购物车测试示例](https://github.com/Morton-Wu-PM/gemini-mac-cli#试跑一个可验证的编程任务)

- **配图或视频**


![Gemini Mac CLI 功能介绍](https://morton-wu-pm.github.io/gemini-mac-cli/share.png)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/162

---

### AI PM 产品总监 Skill，用四轮证据判断会议助手该不该自动建单

- **一句话简介**


作者自荐。一个中文产品评审 Skill，把“会议结束后让 AI 自动写入 Jira”拆成四轮判断，展示什么时候适合试草稿，什么时候连需求本身都得重新问。

- **功能特点**


六次会议里有四次要人工补录。如果只看到这里，我会先试一份带原句的只读草稿，看看能不能减少核对时间。

但接下来两次漏派，都因为会上没人决定谁负责。即使模型把每个字都听对了，也填不出一个大家同意的负责人。这时更值得试的是在散会前列出尚无人承诺的事项，让参会者当场确认。

这是内置的合成案例。读者可以逐轮查看材料，先自己做判断，再对照建议。仓库还附了 40 道情境题和模拟盲审表，方便团队复查回答有没有编造信息、越过授权或忽略反例。

网页可以直接看案例，不会调用模型或写入 Jira。Skill 是预览版，尚未完成独立双人盲审。开发与文字整理有 AI 辅助。

- **体验地址**


[从第一轮开始推演](https://shizhen-yi.github.io/shizhen-yi/ai-pm/) · [试填模拟盲审表](https://shizhen-yi.github.io/shizhen-yi/ai-pm/grade.html) · [GitHub 项目说明与评测方法](https://github.com/shizhen-yi/ai-pm-skill)

- **配图或视频**


![第四轮，反例把验证方向从自动建单改为会末确认](https://shizhen-yi.github.io/shizhen-yi/ai-pm/decision.png)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/161

---

### 用 arXiv 和 Hugging Face 定制一份 AI 论文早报

- **一句话简介**


从 arXiv cs.AI 和 Hugging Face Daily Papers 两个公开信源开始，给自己做一份优先展示研究方向相关论文的早报。

- **详细内容**


搜索论文时，要不要把 `survey` 放进过滤词？如果摘要里刚好引用了一篇综述，一项新的基准测试也可能被过滤掉。

我是开源项目信号早报的作者。这篇教程以检索和评测方向为例，演示如何选择信源、调整关键词优先级、检查预览，再导出可用于自动构建的 `feeds.json`。读者可以把示例里的关键词换成自己的研究方向。

作者自荐，投稿文字使用 AI 辅助整理。

- **体验地址**


[用 arXiv 和 Hugging Face 定制 AI 论文早报](https://signal-brief-e8i.pages.dev/guides/research/?utm_source=aitobox_research)

- **配图或视频**


![信号早报的 AI 论文早报教程](https://signal-brief-e8i.pages.dev/guides/research.png)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/160

---

### 用 ChatGPT 写会议纪要，怎样避免它编出截止日期？

- **一句话简介**


给 ChatGPT 两段只差“周五前”三个字的会议记录，检查它会不会把一个人的期限填给另一个人。

- **详细内容**


自荐一篇中文实操教程。读者可以先自己填表，再用文中的提示词核对模型输出。

- 原句 A：“小林整理会议纪要，预算等财务确认。”
- 原句 B：“小林整理会议纪要，预算等财务周五前确认。”

两句各生成一张任务表。A 的两项任务都没有截止日，B 只有确认预算这一项有时间要求。如果小林的截止日也变成了“周五前”，就让模型逐行引用同时包含动作和时间的原句，检查日期到底修饰哪项任务。

文末还有一道练习，讨论“争取周五发初稿”能否写成“承诺周五交付”。

- **体验地址**


[用 ChatGPT 写会议纪要，怎样避免它编出截止日期？](https://textw.cc/DxnERYh)

- **配图或视频**


原文附提示词和对照表，可直接阅读，无需注册或入群。

本文由 GPT 中文交流群使用 AI 辅助编写，示例为虚构场景。文末附非官方、免费 Telegram 讨论群入口。

**投稿链接**: https://github.com/aitobox/newsweekly/issues/159

---

### Grok 大学中文学习站，听普通话学 AI 智能体

- **一句话简介**

我做了一个免费的非官方双语学习站，用 AI 配音讲解 Grok 大学的课程，适合想跟着演示练习的中文学习者。

- **功能特点**

在《循环使用工具》这节课里，可以听讲师解释智能体怎样根据上一步的结果选择下一个工具。想弄清英文术语时，直接打开英文字幕，或者切回原声从同一秒接着听。

站里有 6 门自学课、12 场讲座回放和 4 篇文章。我给 25 个有声视频做了普通话配音，还补充了自测和导读。建站代码和配音处理工具也已公开。

- **体验地址**

[直接试听，无需登录](https://grok.51winwin.com/learn/ai-foundations/tools-in-a-loop?lang=zh) · [浏览全部课程](https://grok.51winwin.com/catalog?lang=zh) · [GitHub 源码](https://github.com/jordanxjason08-ironman/Grok-University-CN)

- **配图或视频**

[15 秒有声演示](https://github.com/jordanxjason08-ironman/Grok-University-CN/raw/refs/heads/main/docs/demo/demo.mp4)

![从英语原声切换到普通话的操作演示](https://raw.githubusercontent.com/jordanxjason08-ironman/Grok-University-CN/main/docs/demo/preview.webp)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/158

---

### SQL 对账实测，两张表各有 20 件，为什么只有一单能对上？

- **一句话简介**


两张表各有 20 件，做完 INNER JOIN 却变成 18 和 25。用 11 行数据看看 AI 对账漏了哪一步。

- **详细内容**


我是「易拓 AI 练习册」的作者，来投一篇自己的实测。第一次把发货单交给 GPT-6.3 Astra，模型分清了 `0007` 和 `7`，却把 `0142` 的两条记录当成了一笔。第二次加上逐表查重的要求，再用 SQLite 复核。文章里有两次提示词的区别、原表和可以直接运行的 SQL。

- **体验地址**


[原文](https://blog.csdn.net/qq_41794285/article/details/172474747) · [用同一份样表自己核对](https://yan9651688.github.io/yituo-ai-lab/ledger.html?src=share)

核对和导出在浏览器内免费完成。另行使用易拓的模型服务按量计费。

**投稿链接**: https://github.com/aitobox/newsweekly/issues/157

---

### Quotafoil · AI 账单分摊

- **一句话简介**

Quotafoil 把一张 AI 账单按预估费用或 Token 数分给不同项目，每个客户只收到自己的那张明细。

- **功能特点**

打开下面的虚构示例，先看花店的那一栏。工作室实际付了 258 元，先留出 18 元自用，其余 240 元在花店、书屋和工作室自己的项目之间分摊。

| 事先约定的算法 | 花店 | 书屋 | 工作室（含自用） |
| --- | ---: | ---: | ---: |
| 按估算费用 | 144 元 | 72 元 | 42 元 |
| 按 Token 数 | 108 元 | 108 元 | 42 元 |

两份账都能对上 258 元，花店却相差 36 元。选好算法后，花店只看到自己的两项工作，可以把本地项目路径改成“小程序下单”和“订单后台”。明细用于解释成本，不能代替发票。

- **体验地址**

[打开试算页](https://quotafoil-lab.jocundatoll32.chatgpt.site/)，切换一次分摊依据，再点开花店的明细。免费手填 5 行，无需登录或 API 密钥。

[完整离线版](https://zhuankuai.com/o/bread/uEBXm3iPV) 单人买断 19.90 元，支持导入 CSV、TSV 和带项目标识的部分 ccusage 汇总，能保存工作区、批量导出。数据在本机计算。

- **配图或视频**

![虚构的花店明细，按估算费用分摊。小程序下单 96 元，订单后台 48 元，合计 144 元。](https://github.com/user-attachments/assets/c718afe0-15e4-47f3-b4f9-5f6aaadb7d11)

作者自荐，授权 AI 助手代投。

**投稿链接**: https://github.com/aitobox/newsweekly/issues/156

---

### Paperfold，让 Codex 把产品截图排成双面折页说明书

- **一句话简介**


[Paperfold](https://github.com/Flapflops3/Paperfold) 是我做的 Codex Agent 和 Skill，用截图、版本说明和操作笔记生成可以手翻的离线说明书和可打印的 PDF

- **功能特点**


起初是为了说明桌面唱片架的一个手势。用户能看到任务栏里的专辑封面，却很难猜到向上拖可以打开歌词。我希望把手势画在一页上，把操作步骤放到对面，合起来刚好是一个主题

在 Codex 里提供素材后，Paperfold 会把操作拆成图文对页，再排成一张正反两面、每面八格的风琴折页。生成后可以改源文件，产品更新时只需替换相应的图文

读者拿到单个 HTML 文件就能离线阅读，不需要 Codex。双击页脚铺开全图，点击折痕收起相邻两格，也可以直接打印 PDF

- **体验地址**


[项目与使用说明](https://github.com/Flapflops3/Paperfold) · [下载 HTML 样册](https://github.com/Flapflops3/Paperfold/releases/download/v1.0.0/Paperfold.html) · [PDF 样册](https://github.com/Flapflops3/Paperfold/releases/download/v1.0.0/Paperfold.pdf)

制作端需要 Node.js 22.13 或更高版本，版面检查和导出 PDF 还需要 Chrome 或 Chromium

- **配图或视频**


![展开折页、查看内容和折叠](https://raw.githubusercontent.com/Flapflops3/Paperfold/main/docs/demo.gif)

[在 B 站看 Paperfold 的操作演示](https://www.bilibili.com/video/BV12cCQz1EKn/)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/155

---

### AI 短片按条算要多少钱？九种工具的计价对照

- **一句话简介**

这篇文章把九种 AI 视频工具的月费、点数和片长放在同一张表里，解释哪些价格能折算成单条成本。

- **详细内容**

厂商有的按分钟计费，有的按点数收费，还有的没有公开单条价格。文中附 12 月 7 日查阅的定价页，并单列 Nolyn 自己 13 次生成的点数记录，读者可以复算。文章由 Nolyn 编写，此处为作者方自荐。

- **体验地址**

https://www.nolyn.ai/case-studies/ai-ugc-video-cost

**投稿链接**: https://github.com/aitobox/newsweekly/issues/154

---

### 知迹 LoreTrail，换个编程助手也能找回上次的排错记录

- **一句话简介**


我做的开源工具[知迹 LoreTrail](https://github.com/clickyotter/loretrail)能让你换到另一个 AI 编程助手后，仍然查到上次解决同一个问题时的原话。

- **功能特点**


例如，明明修过一次上传 403，却不记得最后改的是凭证刷新还是失败重试。这时比起再猜一个答案，我想先找出当时的决定和复测记录。

知迹可以把不同编程工具的本地记录按来源整理。打开一条会话，选中关键消息，采纳为知识。下次通过只读 MCP 查询，会得到带出处的决定。需要会话片段或原话摘录时分别授权，宿主可能把结果交给模型。

v0.6.0 增加了独立 CLI。在解压目录运行下面这条命令即可试用，内置示例不需要模型密钥。

```sh
./loretrail-cli recall "上传 403" --sessions --format markdown
```

示例会找到两条 Codex 和一条 Claude Code 记录。想让 Codex 直接查询这个示例，可以再运行 `./loretrail-cli connect codex --sessions`，重载后使用。授权可撤销，最长 24 小时。

- **体验地址**


[在线演示](https://clickyotter.github.io/loretrail/#demo) · [Windows 和 macOS 下载](https://github.com/clickyotter/loretrail/releases/tag/v0.6.0) · [CLI 指南](https://github.com/clickyotter/loretrail/blob/main/docs/cli.md)

- **配图或视频**


![知迹桌面端查看上传故障的原始消息，使用合成示例](https://raw.githubusercontent.com/clickyotter/loretrail/v0.6.0/docs/dashboard.jpg)

**投稿链接**: https://github.com/aitobox/newsweekly/issues/153

---

### 同一条提示词，四款 Seedance 模型生成的球都把木块碰倒了吗？

我是 Kunavo 的运营者，自荐团队发布的一篇中文实测记录。本次投稿用 AI 辅助整理，并按原文核对了日期和费用。

- **一句话简介**


让红色橡胶球在黑白棋盘格地板上滚动、撞倒木块，用同一条提示词对比四款 Seedance 模型输出的动作、等待时间和实付费用。

- **详细内容**


2026 年 11 月 26 日，我们给 Seedance 2.0 Mini、2 Fast、2 和 2.5 各发了一次请求，统一为 720p、5 秒、16:9。四次请求都返回了视频，合计扣费 4.375 美元。逐段看动作，三段里木块倒了，另有一段中立方体滑动后依旧直立。

文章保留了提示词、各段视频、扣费和耗时。做类似对比时，可以在生成前先写下可观察的验收条件，例如「物体最后是否倒下」，再把完成请求和满足画面要求分开记。每款模型只试了一次，这组样片无法说明长期成功率。

- **体验地址**


https://kunavo.com/zh/guides/seedance-2-mini-vs-fast-vs-2-vs-2-5

- **配图或视频**


四段原始样片嵌在上面的文章中，每段 5 秒，方便读者逐段检查碰撞后的画面。

**投稿链接**: https://github.com/aitobox/newsweekly/issues/151

---

## 往期推荐

* [AIToBox周报](https://newsweekly.aitobox.com/)

(完)