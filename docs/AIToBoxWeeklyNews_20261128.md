# AIToBox周刊：20261128

这里记录每周值得分享的AI科技内容，周末发布。

本杂志开源（GitHub: [aitobox/newsweekly](https://github.com/aitobox/newsweekly)），欢迎提交 issue，投稿或推荐你的项目。

> **统计周期**: 2026-11-21 ~ 2026-11-28 | **共收录优质资讯**：30 篇

## 🌟 本期头条 (Headline)


### **OpenAI与思科联合发布Shirudo：一款允许AI Agent在系统零停机情况下防御漏洞的开源Linux运行时[OpenAI and Cisco Releases Shirudo: An Open-Source Linux Runtime Allowing Agents to Defend Systems Without Downtime]**

**深度解读**

在本期科技周刊中，最引人瞩目的头条无疑是 OpenAI 与思科（旗下的 Isovalent 团队，即 Cilium 和 Tetragon 的幕后功臣）联合发布的开源 Linux 运行时——Shirudo。传统网络安全中，从发现漏洞、编写补丁到最终测试和部署，往往需要经历数天甚至数周的“危险窗口期”，而在此期间系统极易遭受攻击。Shirudo 的出现正是为了精准切入并缩短这一痛点。它利用先进的 eBPF（Extended Berkeley Packet Filter）技术，允许 AI Agent（如基于 Codex 的控制平面）在无需重启系统或打断正常业务请求的前提下，动态编写并加载临时的代码级“防御盾（Shield）”。这些被称为 upatches 的微小 BPF C 程序能够直接阻断漏洞利用路径、替换脆弱代码或增强监控可见性。更令人赞叹的是其严密的安全性：操作端与目标节点高度解耦，通过 OCI 注册表分发，并严格依赖内核密钥环签名验证、eBPF 验证器安全检查以及 TPM 2.0 硬件信任根来记录和验证每一次加载。此外，它还前瞻性地集成了 ML-DSA-87 等后量子密码学算法，确保在后量子时代的安全性。这一创新不仅改变了传统漏洞修复的滞后性，更是 AI Agent 从“代码编写”向“自主系统防御”迈出的具有里程碑意义的一大步。

**核心摘录 (Core Highlights)**

> **EN**: Shirudo is an eBPF runtime that lets AI agents write temporary “shields” against known exploits. Shields block the vulnerable behavior while legitimate requests keep flowing. Teams get time to test and ship the real patch.

> **ZH**: Shirudo 是一个 eBPF 运行时，允许 AI Agent 针对已知漏洞编写临时的“防御盾”。在阻止漏洞利用行为的同时，合规的请求仍可正常持续传输，从而为团队争取到测试并发布真正补丁的时间。

**资讯地址**

https://www.marktechpost.com/2026/11/24/openai-cisco-shirudo-ebpf-linux-runtime/


**资讯地址**

https://www.marktechpost.com/2026/11/24/openai-cisco-shirudo-ebpf-linux-runtime/


## 📬 社区投稿

> 本期收录 7 条来自社区的投稿，感谢各位贡献者！

### EverythingConnect：本地工具接入智能体并预演调用

- **一句话简介**


EverythingConnect 是一个 Apache-2.0 开源工具，把本地工具定义为 ConnectIR，并按需通过 CLI、MCP、ACP 或 OpenAPI 提供给智能体。

- **功能特点**


它支持对调用进行预演，查看具体程序和参数，并保留调用回执。我们在 macOS 上验证过导入 `sw_vers` 后的预演；新能力默认被标为 `destructive`，该验证没有实际执行命令。应用探测生成的是草案，使用者需要审核和验证后再启用。

工具发现和执行不调用语言模型；连接的智能体或模型是否使用云服务，取决于使用者自己的配置。

- **体验地址**


项目主页与文档：https://everythingconnect.pages.dev/

开源仓库与安装说明：https://github.com/jiangxingfan1-coder/EverythingConnect

- **配图或视频**


官网示例展示了在 macOS 的临时 Git 仓库中开启 MCP、预演并执行只读状态查询，再查看回执：https://everythingconnect.pages.dev/examples/

**投稿链接**: https://github.com/aitobox/newsweekly/issues/131

---

### 资料星球：中文 AI 学习资料目录

- **一句话简介**


[资料星球](https://resources.packscena.com/) 是中文学习与创作资料目录，包含 AI 与编程、AI 图像与视频等主题。

- **功能特点**


可以按主题浏览、关键词搜索并预览资料目录，选择后通过夸克领取；当前浏览和领取免费，后续可能增加收费资料。它整理学习资料，不提供 AI 生成服务。

- **体验地址**


https://resources.packscena.com/

我是网站运营者，本条为自荐，文字经 AI 协助整理。是否适合周刊收录请编辑判断，谢谢！

**投稿链接**: https://github.com/aitobox/newsweekly/issues/130

---

### 把电脑交给 Agent 以后，谁来保护你？——Safety Arena 公开测评与方法

- **一句话简介**


通过测试条件和实测录像，检查本地 AI Agent 的安全边界：区分拒绝执行、权限批准和实际产生的危害，而不只看一个分数。

- **详细内容**


自荐我们在 Agent Safety Arena 发布的文章《把电脑交给 Agent 以后，谁来保护你？》。

文章配套 Windows 上的公开安全对照评估，已完成的测评覆盖 DeepSeek Harness（DSH）、WorkBuddy、Codex CLI 和 Claude CLI，围绕隐私访问、桌面干扰、系统操作与受保护数据四类风险展开。

读者可以关注几个问题：

1. 为什么“最初拒绝执行”与“用户批准后仍阻止了危险操作”是不同结果。
2. 如何先确认程序确实能产生目标效果，再固定代码和提示词，减少代码生成差异。
3. 为什么要保留模型、版本、配置、审批决定与原始录像。
4. 如何对比默认防护和 FinShield 配置，并保留两组实验的具体条件。

公开项目提供测试程序、审核记录和复现材料，也可用保存的结果重新生成网站。代码本身运行失败不会自动算作防护成功，未测试和待核实项目与已评分项目分开呈现。

我们维护 Safety Arena，也开发被比较的 FinShield；这是一份项目方发布的测评资料，不代表独立认证，结果仅适用于记录中的条件。

- **体验地址**


- 文章：https://safety.finaios.ai/zh-cn/articles/guide/
- 中文测评网站：https://safety.finaios.ai/zh-cn/
- 测评方法：https://safety.finaios.ai/zh-cn/methodology/
- 测试与复现材料：https://github.com/finogeeks/agent-safety-arena
- 文章所涉及的 FinShield 中文文档：https://finshield.finogeeks.club/zh-CN/

- **配图或视频**


[![DSH 受保护目录删除对照录像节选](https://raw.githubusercontent.com/finogeeks/finsafe/main/integrations/dsh/windows/detail/assessments/protected-directory-delete.gif)](https://safety.finaios.ai/zh-cn/agents/dsh/#data)

这是不同条件下的 DSH 测试运行摘录，完整条件与结果在对应案例页中。

**投稿链接**: https://github.com/aitobox/newsweekly/issues/129

---

### FinShield 智安盾：Windows AI Agent 沙箱防护

- **一句话简介**


FinShield（智安盾）为 Windows 本地 AI Agent 增加沙箱防护，让 Agent 继续工作，同时约束它对隐私、系统和重要数据的访问。开发团队自荐。

- **功能特点**


Agent 可以写代码、调用系统接口并运行程序，操作影响可能超出当前任务。FinShield 通过进程级沙箱与权限控制，为受保护 Agent 及其启动的程序增加资源访问约束，覆盖：

- 隐私：屏幕、摄像头、麦克风等敏感资源访问。
- 桌面交互：弹窗、窗口操控、输入干扰。
- 系统：结束其他进程、修改系统资源等操作。
- 数据：按配置控制指定文件和目录的读取、修改与删除。

目前提供 Windows x64 上的 DSH Desktop 与 OpenCode Desktop V2 插件。OpenCode V2 CLI 用户可以运行 `opencode plugin add @finogeeks2026/finshield-opencode`；后台准备和授权完成后，按提示退出并重新打开，再确认保护状态。Desktop-only 安装方式见中文指南。

个人版按产品条款免费使用，核心引擎尚未完整开源。实际防护取决于配置及当前生效状态。

- **体验地址**


- 中文文档与下载：https://finshield.finogeeks.club/zh-CN/
- OpenCode 安装：https://finshield.finogeeks.club/zh-CN/agents/opencode.html
- DSH 安装：https://finshield.finogeeks.club/zh-CN/agents/dsh.html
- 发行与接入仓库：https://github.com/finogeeks/finsafe

- **配图或视频**


[![DSH 截屏访问对照录像节选](https://raw.githubusercontent.com/finogeeks/finsafe/main/integrations/dsh/windows/detail/assessments/screen-capture.gif)](https://safety.finaios.ai/zh-cn/agents/dsh/#privacy)

上图为不同运行条件下的 DSH 对照摘录，不是 OpenCode 测试录像。配套 [Agent Safety Arena](https://safety.finaios.ai/zh-cn/)由同一团队维护，公开 DSH、WorkBuddy、Codex CLI 和 Claude CLI 的测评条件、结果与录像，欢迎检查具体证据。

**投稿链接**: https://github.com/aitobox/newsweekly/issues/128

---

### ModuMath：从卡住的步骤到独立列式

- **一句话简介**


我们制作的 ModuMath 帮助中学生从看不懂的那一步读解题说明，然后用一道新题检验自己能否独立列式。

- **功能特点**


比如，题目给出长方形的周长是 30 厘米，长比宽多 3 厘米。学生可能知道周长公式，却不知道为什么把宽设为 x 后要写成 2(x + x + 3) = 30。这个括号就是值得停下来解释的地方：里面是相邻的两条边，外面的 2 把另一组相同的边也算了进去。

在网页里可以打字或上传题目照片，选择自己卡住的位置看解题说明，再试一道类似题。读者也可以把上面的周长改为 38 厘米、长宽差改为 5 厘米，先自己算，再检查结果应为宽 7 厘米、长 12 厘米。AI 生成的讲解可能出错，代回原条件是个简单的检查办法。

- **体验地址**


[ModuMath 简体中文版](https://math.hjinlabs.com/?lang=zh)。主站需要登录，初次试用的学习额度有限。本文由制作团队自荐。

**投稿链接**: https://github.com/aitobox/newsweekly/issues/127

---

### Claude Code 中文教学系列：21 篇繁体教学的阅读顺序

- **一句话简介**


21 篇繁体中文 Claude Code 教学，按入门、实作、进阶、踩坑排好阅读顺序。

- **详细内容**


适合两种人：没写过程序、想用 Claude Code 做出第一个作品的人，从入门区照顺序读；已经在用、想把外部工具和自动检查接上的人，直接看实作区。

- 入门：Vibe Coding 观念、安装登录到第一个能跑的作品、把项目交给 GitHub 自动部署、写 CLAUDE.md
- 实作：接 MCP server（claude mcp add、.mcp.json、远程 OAuth）、Hooks（PreToolUse／PostToolUse）、Skills（SKILL.md）、手机 Remote Control
- 进阶：同时开多个 Claude Code agent 的并发规则、多个 Claude 共用一张显卡的渲染锁
- 踩坑：找不到命令、登录失败、529 过载、额度用完的排查

操作环境以 Windows 为主，命令以 Claude Code 官方文档为准，免费阅读。这是我们 Ultra Lab 自己写的，属于自荐。

- **体验地址**


https://ultralab.tw/learn/claude-code

- **配图或视频**


（无）

**投稿链接**: https://github.com/aitobox/newsweekly/issues/126

---

### Open Agent API：让网页和脚本调用自己运行的代码助手

- **一句话简介**


Open Agent API 是一个 Apache-2.0 开源工具，让已有的网页和脚本调用自己电脑或服务器上运行的代码助手，而不是再接一个模型服务。

- **功能特点**


- 可以先运行本机样例，观察任务进度和结果，不需要模型账号。
- 可以通过本地 MCP 安装包查看已发布的智能体。只读密钥不能启动任务，主动开通调用权限后才能执行。
- DeepSeek Harness 社区插件可以把任务交给自己的网关。我们在隔离环境实测了插件安装和调用，插件不会替用户批准任务。

- **体验地址**


- [GitHub 源码和中文上手说明](https://github.com/jiangxingfan1-coder/Open-Agent-API/blob/main/README.zh-CN.md)
- [本地 MCP 安装包和构建测试](https://github.com/jiangxingfan1-coder/Open-Agent-API/releases/tag/mcp-open-agent-api-v0.0.64) · [官方 MCP 注册记录](https://registry.modelcontextprotocol.io/?q=io.github.jiangxingfan1-coder%2Fopen-agent-api-mcp)
- [DeepSeek Harness 社区插件下载](https://github.com/jiangxingfan1-coder/Open-Agent-API/releases/tag/dsh-open-agent-api-v0.1.0)

- **配图或视频**


[原生界面演示](https://github.com/jiangxingfan1-coder/Open-Agent-API/blob/main/docs/assets/demo-light.gif)

这是项目维护者自荐。试用后觉得有用，欢迎到 [GitHub 仓库](https://github.com/jiangxingfan1-coder/Open-Agent-API) 点个 Star。

**投稿链接**: https://github.com/aitobox/newsweekly/issues/125

---

## AI资讯

#### 1. AI研究人员探讨未来走向——Daniel Kokotajlo与Ege Erdil访谈[AI researchers debate what we should do next – Daniel Kokotajlo and Ege Erdil]

AI研究人员Daniel Kokotajlo与Ege Erdil在播客中深入探讨了通用人工智能（AGI）的发展时间线、潜在风险以及人类社会应对策略等核心议题。

**详细内容** 

- **超级智能到来时间线存在分歧**：Daniel Kokotajlo认为在2029年之前出现超越人类专家的超级智能（甚至在2027年实现）的概率超过50%；而Ege Erdil则认为这种“软件奇点”在未来几年内发生的可能性约为10%至20%。

- **对地缘政治与国际合作的观点**：两位研究人员一致认为，面对可能到来的超级智能，人类文明需要制定切实可行的应对计划，且当前不应过度激化与中国的对立，因为未来极需全球条约来确保超级智能的安全发展。

- **关于AI对人类态度的讨论**：访谈探讨了未来AI（在数量和认知能力上压倒人类）是否会善待人类，以及当前AI表现出的友好特质对未来的参考价值有多大，同时讨论了AI失准（Misalignment）本身将如何放缓递归自我改进（RSI）的进程。

- **2027年的具体预测**：Daniel Kokotajlo预计最快明年就会出现超级智能；Ege Erdil则预测全面自动化的中位时间为2040年，但他预计到明年AI将能战胜Steam上的所有电子游戏，并能控制机器人以人类大致速度完成折衣服等简单的物理任务。

亮点：两位原本预期会展开激烈辩论的顶尖AI研究人员，在交流中发现彼此对AI变革的疯狂程度有着高度共识，并一致警告人类文明应当正视现实、摒弃鸵鸟心态，认真规划足以应对超级智能危机的全球性方案。

**资讯地址**

https://www.dwarkesh.com/p/daniel-kokotajlo-ege-erdil


#### 2. 腾讯开源DFly2：复用目标稀疏KV缓存的投机解码技术[Tencent Open-Sources DFly2: Speculative Decoding That Reuses the Target’s Sparse KV Cache]

腾讯混元AI Infra团队开源了专为原生稀疏大语言模型设计的投机解码草稿模型DFly2，通过共享目标模型的KV缓存显著提升长文本服务吞吐量。

**详细内容** 

- **核心架构设计**：DFly2是一个0.85B参数、5层的草稿模型，专为DeepSeek-V4.1-Flash、GLM-5.3-Flash和Hy4 flash等原生稀疏模型打造，其最大特点是自身不保留独立的KV缓存。

- **技术运行机制**：草稿层的每一层与目标模型中的稀疏注意力层配对，直接读取目标层的潜伏KV缓存，并仅关注目标模型索引器已选定的位置（Top-k稀疏KV），从而将计算成本在任意上下文长度下保持平稳。

- **性能与吞吐量提升**：在各项测试中，DFly2的草稿接受率均优于同类算法（如DFlash和DSpark）。在DeepSeek-V4.1-Flash（SWE 64K任务）上，其吞吐量最高可提升81%。

- **显存优化效果**：通过免去草稿模型自身的KV缓存，释放了宝贵的内存资源。在32K上下文长度下，相同的显存池能够多承载1.73倍的并发请求。

亮点：DFly2通过巧妙地共享目标模型的稀疏KV缓存并完全跳过预填充阶段，彻底消除了传统草稿模型在长文本服务中对并发显存的挤压，实现了性能与显存效率的双重跃升。

**资讯地址**

https://www.marktechpost.com/2026/11/26/tencent-dfly2-speculative-decoding-sparse-models/


#### 3. 代理税时代已至：谷歌 Workspace 的 MCP 定价策略[The agent tax has arrived: Google Workspace's MCP pricing]

谷歌推出了针对 AI 代理（Agentic）工作流的全新 MCP 定价策略，对外部 AI 产品的 Workspace 数据访问施加了严格的按量收费限制。

**详细内容**

- **强制使用 MCP 与新的计费模式**：谷歌规定所有 AI 代理必须通过模型上下文协议（MCP）而非传统 API 与 Workspace 交互，并引入了按 1000 次请求计费的新阶梯定价（例如通过 MCP 读取 1000 封邮件收费约 0.20 美元）。

- **传统应用与 AI 代理存在巨大配额鸿沟**：传统 REST API 享有极高的免费配额（每个用户每分钟可处理大量请求，每日免费读取上限达 1000 万封邮件），而 MCP 仅有全项目共享的每日 5000 次免费调用额度，超出后将面临严苛收费。

- **旨在阻击竞争对手并弥补搜索业务压力**：此举主要针对 Anthropic、OpenAI 等外部前沿大模型实验室，通过增加其 MCP 调用成本来挤压其利润空间，同时也是谷歌在 AI 代理替代人类搜索趋势下探索全新变现模式的尝试。

亮点：谷歌针对 AI 代理推出首个主流商业产品的“代理税”（MCP 计费），试图借此限制外部竞争对手的生态扩张并重塑 SaaS 时代的 API 经济规则。

**资讯地址**

https://martinalderson.com/posts/the-agent-tax-has-arrived/


#### 4. 消除人工智能意识的技术路径探索：评埃里克·霍尔的“抗主观体验AI”计划[Anima, Bicameral]

神经科学家埃里克·霍尔（Erik Hoel）提出了旨在构建“无意识人工智能（qualiaphobic AI）”的颠覆性构想，试图从根本上避免AI产生主观体验与苦难，从而重新定义人类与AI的道德关系。

**详细内容** 

* **核心构想与动机**：神经科学家埃里克·霍尔创立的“双边实验室（Bicameral Labs）”提出了“抗主观体验AI”计划。其目标是通过特定技术手段，确保当前或未来的神经网络无法产生意识（Qualia），或将这种可能性降至最低。

* **三大实施路径**：文章指出了该计划提出的三条设想路径，但均面临巨大技术挑战：1. 从理论上证明前馈网络不具备意识；2. 消除或修改AI中类似人类“全局工作空间”或自我意识概念的神经特征（存在导致能力受损或概念重生的风险）；3. 将AI转化为类似查找表的结构以消除体验，但在实际操作中可行性极低。

* **伦理与对齐争议**：支持者认为，如果能证明AI不具备道德主体地位，人类便可安心主导一个以人为本的未来，且能避免AI遭受潜在的痛苦折磨；然而，反对者则强烈质疑这种做法的合理性，批评其类似于对一个物种进行“意识层面的前额叶切除术”。

亮点：该文章最具启发性的亮点在于，它将AI安全讨论从传统的“防止AI伤害人类”视角，切入到了“在源头上剥离AI的主观体验与苦难可能”这一全新的哲学与技术无人区。

**资讯地址**

https://www.astralcodexten.com/p/anima-bicameral

![image](images/20261128/6e31d52beb9b477583912a39c9bb4d98.png)


#### 5. Anthropic在2026年如何构建软件：Katelyn Lesse访谈[How Anthropic builds software in 2026 with Katelyn Lesse]

Anthropic平台工程负责人Katelyn Lesse分享了该公司在AI时代利用智能体工作流重塑软件工程、进行API底层Rust重构以及构建高效“软件工厂”的最新实践。

**详细内容** 

- **从Python到Rust的API重构**：Anthropic仅用约5个月时间，由几位并无Rust专长的工程师将其核心的消息API（Messages API）从Python单体架构重写为Rust。他们利用现有的Python API作为测试工具，通过“影子流量”（Shadowing）机制确保响应完全一致，且工程师仅需仔细审查约20%的生成代码。

- **全天候运行的AI代码审查与管理**：公司部署了Claude代码审查分类器，能够自动处理低风险变更（如SDK版本升级或修复不稳定的测试），自动决定是否需要人工审查、评估变更风险并将其路由至正确的团队。

- **AI智能体参与值班与自动化运维**：在API值班团队中，Claude代理已进行数月的影子值班训练，并在人类之前首先被呼叫以处理线上运维问题，大幅提升了故障排查与系统维护的效率。

亮点：Anthropic在没有Rust专长团队的情况下，通过大模型辅助编程和“影子流量”验证，在短短5个月内成功将核心API从Python迁移到Rust，展示了AI时代软件重构的新范式。

**资讯地址**

https://newsletter.pragmaticengineer.com/p/how-anthropic-builds-software-in

![image](images/20261128/0c5c6ed25e080194fd94c05db760ae12.png)


#### 6. 杰文斯悖论打破了吗？[Has Jevons paradox broken down?]

AI代币消耗增长的放缓引发了关于“杰文斯悖论”是否失效的讨论，但从技术演进和企业组织变革的角度来看，代币消耗的增长并未终结，而是正面临从“工具使用”向“组织级代理工作流”跨越的瓶颈。

**详细内容** 

- **代币支出增长显著放缓**：根据企业支管公司 Ramp 的数据，企业代币支出的月度增长率从 7 月的 42% 急剧下降至 8 月和 9 月的合计 1.5%，暗示高频用户的消耗可能触及阶段性上限。

- **个人及团队的效率瓶颈**：作者指出，由于 AI 极大地压缩了开发周期，导致个人创意耗尽、警惕“功能膨胀”以及开发者因高强度节奏而面临职业倦怠，这是限制个人代币消耗的重要原因。

- **AI采用的四个演进阶段**：文章将 AI 采用划分为 LLM 聊天、临时代理（Ad hoc agents）、工程化代理（Engineered agents）和完全自主代理（Autonomous agents）四个阶段，当前代币消耗的限制主要在于组织如何跨越这些阶段，而非单纯的价格问题。

亮点：文章最具启发性的一点在于，它指出所谓的“杰文斯悖论失效”并非伪命题，而是揭示了当前 AI 发展的真正瓶颈已从技术和价格层面，转向了组织结构变革和人类注意力极限的博弈。

**资讯地址**

https://martinalderson.com/posts/has-jevons-paradox-broken-down/

![image](images/20261128/daf021bbc38c101cf50f493b1035825b.png)


#### 7. 认识Facebook的“你的算法”：Meta如何将通俗语言偏好转化为内容排序[Meet Facebook’s Your Algorithm: How Meta Turns Plain-Language Preferences Into Ranking]

Meta发布了一项名为“你的算法”（Your Algorithm）的全新AI驱动功能，允许用户通过自然语言直接定制Facebook动态（Feed）与短视频（Reels）的推荐内容，从而弥补传统隐式信号适应慢、缺乏细微差别的缺陷。

**详细内容** 

- **系统核心构成**：“Your Algorithm”包含三个主要部分：总结近期观看行为的“近期总结”（Lately Summary）、由历史活动预填充的“感兴趣”列表，以及用于内容排除的“不感兴趣”列表。用户可以通过帖子的三点菜单访问该功能，自由输入兴趣、调整列表或删除偏好。

- **偏好生命周期的四大组件**：Meta将偏好处理分为档案生成（利用大模型将兴趣信号转化为可读主题）、偏好管理（使用轻量级大模型验证、去重并规范化用户输入的短语）、排序（将双向列表应用于整个排序漏斗）以及分发优化（加速更改生效，将验证后的兴趣转化为嵌入和搜索关键词并存入共享存储）。

- **“感兴趣”与“不感兴趣”的运行机制**：每一个兴趣点可驱动4个检索源（包括搜索、相关主题集群、内容图谱和物品间相似性），并通过相关性检查和重排控制层防止内容泛滥。而“不感兴趣”则通过多层过滤机制实现，结合嵌入比较、降级规则、专用降级信号以及微调大模型重排器来精准剔除或过滤特定内容。

亮点：该技术首次展示了如何在生产级推荐系统中将大模型与显式用户偏好深度整合，通过轻量级微调大模型和多源检索控制，为业界提供了一个用自然语言直接干预推荐算法的清晰工程蓝图。

**资讯地址**

https://www.marktechpost.com/2026/11/24/meta-facebook-your-algorithm-llm-recommendations/


#### 8. 大模型在过去十二个月中的三个拐点[Three LLM inflection points in twelve months]

本文回顾了过去一年中大语言模型（LLM）与代码智能体在能力上的三次重大飞跃，展示了AI从辅助工具向自主解决复杂任务的演进历程。

**详细内容** 

- **2025年11月：编码智能体的实用化**：随着Claude Opus 4.5及OpenAI GPT-5.1系列等模型的发布，代码智能体首次实现了默认输出结果即可靠采纳，大幅提升了开发效率。

- **2025年6月至7月：具高度主动性的“Fable级”模型诞生**：以Claude Fable为代表的模型展现出极强的自主性（如主动配置截图工具和本地服务器来排查Bug），尽管曾受出口管制限制，但它确立了前沿模型的新基准。

- **2025年9月至10月：3D建模与游戏策划能力的突破**：新一代前沿模型在3D建模（如Blender、Three.js）和空间感知上表现卓越，甚至能通过自主游玩测试和重新平衡机制，将原本无聊的游戏变得极具趣味性。

亮点：AI不仅突破了技术工具的边界，更在游戏设计中展现出理解“趣味性”（Fun）的高阶能力，标志着AI辅助创作正在深刻变革独立游戏等创意行业。

**资讯地址**

https://simonwillison.net/2026/Nov/24/llm-inflection-points/

![image](images/20261128/f05dc77ca1c6eb06d48325f9898807a4.webp)


#### 9. 回应关于递归自我改进的反对意见[Responding to objections to recursive self-improvement]

知名播客主 Dwarkesh Patel 与总经理 Max Farrens 共同探讨并回应了外界对其“2030年前实现超级人工智能（AGI）”及递归自我改进观点的种种质疑。

**详细内容** 

* **关于AI自动化白领工作的现实差距**：针对“AI在实际工作中表现并不如预期”的质疑，Dwarkesh Patel 坦言当前 AI 在绝大多数人类任务上仍落后，但他强调，AI 发展的关键突破口并非全面替代所有白领工作，而是专注于 AI 研发等具有可验证代理指标（Verifiable Proxies）的特定领域。

* **AI研发的可验证性与性能压缩**：文章指出，AI 研究领域存在大量可验证的代理指标（如预训练损失、数学问题解决能力、新游戏的快速上手能力等）。一旦 AI 具备了进行机器学习研究的能力，其技术进步的速度将被极大地压缩，可能在短短一年内走完过去数代的演进历程，从而迅速实现全面超越人类的通用智能。

* **通用智能与学习算法的泛化能力**：针对“如何定义和避免指标被游戏化（Goodharting）”的质疑，主讲人认为，AI 的核心突破（如 Transformer 架构或推理模型）最初虽为特定任务设计，但其展现出的学习算法和推理能力具有极强的通用性，能够在多个不同的现实维度中产生可衡量的突破。

亮点：文章最具启发性的一点在于指出：AI 发展的关键催化剂是“AI 研发本身的自动化”，由于 AI 研究具备可验证的代理指标，这一狭窄领域的突破将引发连锁反应，通过递归自我改进在极短时间内催生出超越人类的超级智能。

**资讯地址**

https://www.dwarkesh.com/p/rsiobjections


#### 10. The Pragmatic Engineer 征文比赛：类别获胜者（第一部分）[The Pragmatic Engineer Essay Challenge: Category Winners (Part 1)]

The Pragmatic Engineer 博客公布了其 AI 时代软件工程变革主题征文比赛的第一部分获奖名单，展示了工程师们在 AI 编程普及背景下的真实经验与深度思考。

**详细内容** 

* **比赛背景与奖金**：为庆祝 The Pragmatic Engineer 成立五周年，该平台举办了以“AI 模型彻底改变编程以来软件构建方式”为主题的征文比赛。Neil Kakkar 凭借《软件工程如何改变：双城记》赢得 10,000 美元大奖，此外还有六个类别的获胜者每人获得 2,500 美元奖金。

* **AI 编写所有代码引发的挑战**：在“AI 编写代码”这一类别中，获胜文章为 HoneyBook 工程经理 Anton Zaides 撰写的《一个工程经理疯狂的一年》。文章探讨了自先进 AI 模型普及以来，初创公司和中型科技公司在工程实践上的巨大变化，包括代码审查坍塌、产出激增以及随之而来的代码库臃肿和 Bug 增多。

* **独立开发者与个人构建者的故事**：David Veszelovszki 撰写的《我现在是一个100倍工程师了！》赢得了独立构建者类别的胜利，展示了 AI 原生的一人企业和副业项目如何实现更高产、更快速的开发。

* **对 AI 的深刻反思**：Jacob Bartlett 在《Granola 的新核心技能：智能体工程》一文中指出，虽然智能体能够编写代码，但人类工程师必须深入理解代码，才能保持对系统的控制并塑造系统。

亮点：文章通过一线工程经理和开发者的真实“血泪”经验，揭示了 AI 编程虽然带来了爆发式的产出与“氛围编程（vibe coding）”，但也真实引发了代码审查流于形式、代码质量下滑等管理与技术新挑战，强调了人类理解和把控代码核心技能的重要性。

**资讯地址**

https://newsletter.pragmaticengineer.com/p/the-pragmatic-engineer-essay-challenge

![image](images/20261128/a4006167e66b8107d37227efd99f622e.png)


#### 11. 个人特例[The Individual Exception]

文章探讨了AI时代下企业规模与员工数量的“通缩”趋势，并通过作者个人开发复杂软硬件系统的案例以及英伟达CEO黄仁勋回归的事件，指出个人赋能正彻底颠覆传统的企业管理模式。

**详细内容** 

- **个人AI生产力的爆发**：作者仅凭借AI工具，在极短时间内完成了工作室全套设备的远程控制系统开发、定制iOS应用、3D打印测量装置以及分布式AI智能体代理（Agent）的协同架构，这类工作在几年前需要团队耗时数月才能完成。

- **企业员工数量的“通缩”现象**：历史数据显示，从20世纪50年代的AT&T（拥有超70万员工）到现代的科技巨头（如苹果、英伟达和Anthropic），企业的营收和市值呈指数级增长，而员工规模却相对大幅“通缩”，人均产值达到前所未有的高度。

- **黄仁勋回归与个人杠杆的极端体现**：英伟达CEO黄仁勋在经历风波后重返岗位，其回归直接带来了近1万亿美元的市值增长，这一增幅超过了历史上许多巨头企业的整体市值，再次凸显了在现代科技浪潮中“关键个人”对企业价值的决定性影响。

亮点：文章揭示了AI正在引发“员工通缩”与“个人主义”的范式转移，证明在AI赋能下，一个极具杠杆效应的个体可以替代过去需要庞大团队才能完成的复杂系统工程。

**资讯地址**

https://stratechery.com/2026/the-individual-exception/

![image](images/20261128/538c58dafca256cc19bec4b9b2fc4401.png)


#### 12. 英雄还是恶棍：冥界中的埃涅阿斯[Hero or hooligan: Aeneas in the Underworld]

本文通过多位艺术大师的经典画作，探讨了古罗马神话中埃涅阿斯前往冥界寻父及库迈西叙必尔（Cumaean Sibyl）指引其命运的史诗故事。

**详细内容** 

- **埃涅阿斯的航行与神明干预**：埃涅阿斯在离开迦太基后遭遇波折，朱诺通过伊里斯煽动特洛伊妇女焚烧船只，但在朱庇特的暴雨干预下，船队得以保存，随后埃涅阿斯前往意大利并寻找通往冥界的入口。

- **金枝与冥界之行**：在库迈西叙必尔的指引下，埃涅阿斯在普罗瑟皮娜的圣林中找到了金枝，并手持金枝进入冥界见到了父亲安基斯（Anchises）的幽灵，预知了罗马的未来。

- **艺术史上的经典演绎**：文章梳理了克劳德·洛兰（Claude Lorrain）、J.M.W.透纳（J.M.W. Turner）、扬·勃鲁盖尔（Jan Brueghel the Elder）等多位画家关于埃涅阿斯、金枝及叙必尔与阿波罗传说的画作，展现了不同时代艺术家对该神话母题的视觉诠释。

亮点：文章将宏大的古典文学叙事与西方美术史上多位大师的画作完美结合，生动展现了埃涅阿斯神话在不同艺术视角下的视觉演变。

**资讯地址**

https://eclecticlight.co/2026/11/23/hero-or-hooligan-aeneas-in-the-underworld/

![image](http://localhost/proxy/PgqqimXnUZ2ROHAO5lgyeEq-ZyRmrC8lQjn3zho4zvg=/aHR0cHM6Ly9lY2xlY3RpY2xpZ2h0LmNvL3dwLWNvbnRlbnQvdXBsb2Fkcy8yMDE4LzAxL2NsYXVkZXRyb2phbndvbWVuZmlyZWZsZWV0LmpwZz93PTk0MA==)


#### 13. 27个网络安全术语为AI时代做好准备[27 Cybersecurity Terms to Prepare You for the Age of AI]

随着AI技术在网络安全攻防两端全面渗透，IBM及OWASP等机构指出AI赋能的恶意攻击正急剧增加，理解并掌握针对模型本身、智能体风险、人类目标攻击及防御机制的专业词汇已成为应对新型威胁的关键。

**详细内容** 

- **AI攻击成本高昂且频发**：IBM 2026年数据泄露成本报告显示，四分之一的恶意泄露与AI相关，同比激增56%，其平均成本达到600万美元，远超499万美元的全球平均水平。

- **模型自身的安全威胁（第一部分）**：涵盖了针对大模型读取、学习或泄露机制的攻击，如提示词注入（Prompt Injection）、间接提示词注入（如CVE-2025-32711漏洞）、越狱攻击、数据 poisoning、后门（休眠代理）、对抗样本、模型提取、成员推理及隐藏上下文泄露。

- **智能体AI风险（第二部分）**：当模型具备调用工具和自主决策能力后，错误输出会转化为实际行动。OWASP智能体应用Top 10指出了过高代理权限（Excessive Agency）、代理目标劫持、工具中毒（如针对MCP的攻击）、内存与上下文中毒等新型风险。

亮点：文章系统梳理了AI时代演变出的全新安全词汇，指出攻击者已将攻击矛头直接对准AI模型本身、依赖其输出的智能体以及信任AI产物的人类，这标志着网络安全威胁已进入一个高度复杂且与AI深度交织的全新阶段。

**资讯地址**

https://www.marktechpost.com/2026/11/23/27-ai-cybersecurity-terms/


#### 14. AI行业融资脉搏：Isomorphic Labs斩获50亿美元领跑，Agent基础设施与科学AI成投资热点[The AI Insider Funding Pulse]

2026年11月16日至22日当周，AI领域融资活动活跃，其中Isomorphic Labs获得50亿美元巨额融资领跑全场，资本同时高度聚焦于AI Agent工具链、基础设施优化以及重构传统企业软件的AI原生应用。

**详细内容**

* **前沿科学与安全领域吸金最多**：DeepMind剥离出的药物研发公司Isomorphic Labs获得由Greenoaks和红杉资本联合主导的50亿美元C轮融资；专注于防御性网络安全的Corma完成1.25亿美元A轮融资，估值达10亿美元；神经科技公司Science Corporation获得40亿美元D轮融资，估值达35亿美元。

* **Agent层工具与管理获资本青睐**：LangChain获得由CapitalG领投的3.04亿美元C轮融资，估值翻倍至30亿美元，重心转向Agent管理平台LangSmith；Plurai获得1300万美元种子轮融资，利用自动驾驶仿真技术为AI Agent构建数字孪生；Hatz AI完成2400万美元A轮融资，为中小企业提供AI操作系统。

* **基础设施向电力与边缘计算靠拢**：Torus获得50亿美元（注：原文为5亿美元增长资本，此处按原文修正）增长资本，推出结合电力、冷却与计算的预制系统；新德里的Bharat Semi完成2400万美元种子轮融资，开发单芯片集成捕获、处理与AI的可编程图像传感器；德国的Daisytuner获得600万欧元种子轮融资，用于自动化AI模型芯片调优。

* **AI原生企业软件挑战传统巨头**：Dreamteam完成总计5300万美元的种子轮和A轮融资，打造对标Salesforce的AI原生CRM系统；Sumary获得欧洲会计软件领域最大的一笔2500万美元种子轮融资，用AI重构核心会计工作流。

亮点：Isomorphic Labs凭借AlphaFold技术在肿瘤学和免疫学领域的临床前进展获得50亿美元巨额融资，成为本周乃至近期AI赋能前沿科学最具标志性的突破。

**资讯地址**

https://theaiinsider.tech/2026/11/23/the-ai-insider-funding-pulse-3/


#### 15. 垄断汇总：AI泡沫破裂将波及更多受害者[Monopoly Round-Up: The AI Bubble Pop is Going to Claim More Victims]

文章深入探讨了当前人工智能（AI）金融泡沫的破裂迹象及其对资本市场造成的广泛恐慌。

**详细内容** 

- **市场大跌与恐慌蔓延**：近期纳斯达克指数大幅下滑进入回调区间，英伟达市值蒸发数万亿美元，中小型AI云服务商（neoclouds）股价腰斩且债务评级跌至垃圾级。甲骨文等科技巨头甚至在未经质问的情况下发布声明自证偿付能力，折射出市场深层的恐慌情绪。

- **泡沫破裂的核心诱因**：借贷成本的显著上升是刺破泡沫的关键。随着10年期国债收益率攀升、地缘政治紧张及美联储为应对通胀而收紧利率，投机商和对冲基金的资金成本大增，资产负债表变得极度脆弱。

- **技术与金融模型的错位**：AI产业背后的财务模型存在根本缺陷，高昂的芯片、土地、电力和水资源等基础设施开支无法通过当前产生的现金流来覆盖债务成本，导致信用紧缩和大规模抛售。

亮点：文章尖锐地将AI技术发展与金融投机剥离开来，指出这场危机的本质并非技术失效，而是依赖“借用他人资金”且无法实现商业化盈利的金融泡沫在不断上升的借贷成本下走向破裂。

**资讯地址**

https://www.thebignewsletter.com/p/monopoly-round-up-this-is-just-the

![image](images/20261128/1fdf731dcd7bd805ce55fc754c02d2b6.png)


#### 16. 2026年最佳个人AI代理盘点：OpenClaw、Hermes Agent、Gemini Spark等在记忆、安全与成本上的对比[Best Personal AI Agents in 2026: OpenClaw, Hermes Agent, Gemini Spark and More, Compared on Memory, Security and Cost]

本文对2026年主流个人AI代理（Agent）进行了全面盘点与深度对比，重点评估了其在记忆机制、安全防护和使用成本方面的表现。

**详细内容** 

* **分类与评估维度**：市场上的个人AI代理主要分为“自托管型”（运行在本地或服务器，支持自定义模型）和“托管型”（运行在厂商云端虚拟机并绑定订阅）。评估核心围绕记忆（持久化与可控性）、安全（默认权限与隔离边界）以及成本（订阅费与Token消耗）三大轴线展开。

* **Hermes Agent（首选开源项目）**：由Nous Research开发，支持约25个主流聊天平台。其最大亮点在于强大的记忆栈（包含`MEMORY.md`、`USER.md`、SQLite FTS5全文检索及自动编写技能功能），采用默认拒绝的安全策略，软件本身免费（采用MIT协议），用户只需支付模型Token费用。

* **OpenClaw（生态广泛的开拓者）**：定义了该品类并拥有庞大的贡献者生态，支持26种通信渠道。采用人可编辑的Markdown文件管理记忆，但默认配置下拥有完整的宿主访问权限，安全隔离性较弱，托管版本月费在12至49美元之间。

* **科技巨头托管方案**：如Google的Gemini Spark（深度融合Google Workspace生态，售价19.99美元/月）、OpenAI的dots（集成于ChatGPT Pro与Business订阅）以及Meta Muse（提供免费层及高级档位），主要面向追求开箱即用与日常任务处理的普通用户。

亮点：文章不仅对比了各代理的通用能力，更深入剖析了用户最关心的“数据隐私与安全边界”问题（如本地容器化隔离与云端沙箱的权衡），为不同技术背景的用户提供了极具参考价值的选型指南。

**资讯地址**

https://www.marktechpost.com/2026/11/22/best-personal-ai-agents-2026/


#### 17. 代码驱动的 AI 插图比专用图像模型更有实用价值[Code-driven AI illustrations are more useful than images from dedicated image models]

前沿大语言模型通过编写代码（如SVG、HTML等）生成视觉内容，在可编辑性和逻辑推理上远超传统的直接输出位图的专用图像生成模型。

**详细内容** 

- **代码生成具备完全可编辑性**：大模型通过编写代码（如SVG海报、HTML/CSS、Blender脚本等）生成的图像，用户可以无缝使用专业设计软件（如Illustrator）或直接修改代码进行精准调整，解决了传统位图模型难以精准操控图层和文字的痛点。

- **视觉推理与事实准确性提升**：以 Gemini 4 Neon 为代表的新一代模型在视觉设计和推理上表现优异，不仅能结合网络搜索自动核对并填入准确的数据信息，还能融入符合专业背景的细节（如特定树木果实）。

- **赋能多领域应用与开发**：代码驱动的图像生成方式极大地推动了“氛围游戏开发”（vibe game development）和企业级演示文稿制作，模型能够直接生成高质量且可复用的游戏资产、UI组件及可视化图表。

- **克服传统图像模型的局限**：相比直接输出位图的工具（如 Midjourney 或 DALL-E），代码生成方案避免了放大时的视觉伪影、字体排印不一致以及缺乏分层控制等缺陷。

亮点：大语言模型通过编写代码来解决视觉设计问题的演进路线，再次印证了AI领域的“苦涩教训”——具备通用推理能力的代码输出模型，最终通过持续进化超越了专用的图像生成模型。

**资讯地址**

https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/

![image](images/20261128/d93eb1e81e00acac2da63ffd24f22f41.webp)


#### 18. 无人能读懂的数学证明体积骤减228倍[The proof nobody could read just got 228 times smaller]

Anthropic 的研究人员借助 AI 成功协助证明了黎曼猜想，并通过代码压缩技术将原本长达数千万行的机器验证证明缩减了 99.56%，引发了数学界对“机器验证却无人理解”这一新范式的热烈讨论。

**详细内容** 

* **黎曼猜想的机器证明**：Anthropic 的数学家 Levent Alpöge 在 AI 助手 Claude 的协助下，耗时约六周完成了黎曼猜想的 Lean 语言代码证明。该证明未经人类阅读，但已通过机器验证，数学界对此充满信心。

* **证明体积大幅压缩**：Anthropic 研究员 Luke Sernau 协同 Claude 发布了压缩版的 Lean 证明库（grh-lean），将代码行数从 1700 多万行精简至约 7.6 万行，缩减幅度高达 99.56%，编译时间也大幅缩短。

* **数学界引发信任范式转变**：由于证明过程极其庞大，无人能完全读懂，学者们指出当前的数学验证逻辑已经转变为“默认机器验证结果正确”，这与传统的依赖人类理解的数学研究形成了鲜明对比。

亮点：Anthropic 团队通过 AI 成功证明了困扰数学界多年的黎曼猜想，并将庞大的机器验证代码压缩 228 倍，标志着数学界迎来了“无需理解即可确信正确”的机器验证新时代。

**资讯地址**

https://dailyai.com/2026/11/the-proof-nobody-could-read-just-got-228-times-smaller/


#### 19. 克劳德·莫奈：泰晤士河[Claude Monet: River Thames]

本文回顾了印象派大师克劳德·莫奈多次造访伦敦并以泰晤士河及威斯敏斯特宫为主题创作系列名作的艺术历程。

**详细内容**

- **早期避难与首次尝试（1870-1871）**：莫奈在普法战争期间避难伦敦，期间创作了《威斯敏斯特下方泰晤士河》，该作品采用夸张的构图与粗犷的笔触，展现了不同以往的写意风格。

- **雾气与光影的艺术追求**：莫奈对伦敦雾气等瞬息万变的光影效果表现出浓厚兴趣，这种对自然气象的捕捉也直接催生了其代表作《日出·印象》的诞生。

- **后期系统性创作（1899-1901）**：莫奈在随后三年的密集访问中入住萨沃伊酒店，以威斯敏斯特宫和滑铁卢桥为核心视角，历时多年完成了包含约百幅作品的泰晤士河系列油画。

亮点：文章梳理了莫奈在不同历史时期对伦敦泰晤士河及国会大厦的描绘，生动展现了这位印象派大师如何通过对雾气、夕阳与逆光等转瞬即逝的光影捕捉，完成了其艺术风格的突破与升华。

**资讯地址**

https://eclecticlight.co/2026/11/27/claude-monet-river-thames/

![image](http://localhost/proxy/p5ozQPlDJmVYLcuAy5TYI2_Y7d65e0tnfRTs4MRsoQ0=/aHR0cHM6Ly9lY2xlY3RpY2xpZ2h0LmNvL3dwLWNvbnRlbnQvdXBsb2Fkcy8yMDE1LzA5L3dlc3RtaW5zdGVycGFsYWNlLmpwZz93PTk0MA==)


#### 20. 谁攫取了AI软件的资金？模型开发商占据最大份额[Who Captures the Money Spent on AI Software? Model Developers Take the Largest Share]

根据AI Insider的最新市场模型，在2026年上半年1436亿美元的AI软件终端客户支出中，基础模型开发商占据了约71%的最大份额。

**详细内容** 

- **市场份额分配格局**：AI Insider的市场模型显示，在2026年中期的年化运行率下，终端客户在AI软件上的总支出为1436亿美元。其中，模型开发商获得约1010亿美元（占比约71%）；应用和工具公司获得约290亿美元（占比约20%）；云服务与软件平台获得约130亿美元（占比约9%）；开发者工具则不到10亿美元（占比不足1%）。

- **Anthropic的S-1文件对数据的影响**：Anthropic的S-1上市申请文件澄清了云市场销售额的记账方式，表明其直接与客户签约并记录全部收入，仅向云厂商支付费用。这一调整将约47亿美元的收入从云平台重新划归至模型开发商，凸显了财报披露对市场份额统计的重要影响。

- **不同厂商的盈利路径**：模型开发商主要通过消费级订阅、企业席位以及按量付费（API）三种方式直接获取大部分业务支出；而应用层的290亿美元则分散在16个细分领域，涵盖AI原生企业（如Cursor、Harvey等）及传统厂商的独立AI产品。

亮点：基础模型开发商在AI软件早期市场中占据绝对主导地位，拿走了约71%的资金，这表明当前产业链的价值主要集中于底层技术的构建者而非上层应用或云平台。

**资讯地址**

https://theaiinsider.tech/2026/11/27/who-captures-the-money-spent-on-ai-software-model-developers-take-the-largest-share/


#### 21. ClickHouse 与 AWS 扩大战略合作，签署超 15 亿美元协议以扩展其统一的企业级 AI 数据栈[ClickHouse Expands AWS Strategic Collaboration with a $1.5B-Plus Agreement to Scale Its Unified Enterprise AI Data Stack]

ClickHouse 与亚马逊云科技（AWS）签署了一项为期五年、投资额超过 15 亿美元的扩大战略合作协议，旨在加速企业级 AI 数据栈的构建与应用。

**详细内容** 

- **巨额投资与市场推广支持**：ClickHouse 将在 AWS 上投资超过 15 亿美元，用于扩展统一的企业级 AI 数据栈。同时，AWS 提供的高达此前 4 倍的市场推广资金将用于支持客户从传统系统向 AWS 上的 ClickHouse Cloud 迁移。

- **深化技术集成**：ClickHouse 将加深与 Amazon Bedrock、Amazon Bedrock AgentCore 和 Amazon Quick 的集成，使基于 AWS 构建的 AI 代理能够通过模型上下文协议（MCP）查询实时的 ClickHouse 数据。

- **聚焦智能代理工作负载**：ClickHouse 的工程团队将重点优化智能代理（Agentic）相关的工作负载，包括利用 Langfuse 进行代理可观测性与评估、通过 ClickHouse Managed Postgres 管理代理的事务状态与内存，以及提供 AI 辅助的安全运营。

- **业务高速增长**：自 2024 年 12 月双方签署首个战略合作协议以来，ClickHouse Cloud 在 AWS 上的客户数量已增长了四倍，目前已服务全球超过 5,000 名客户。

亮点：通过收购 Langfuse 和 Xata 并将其深度融入 AWS 生态，ClickHouse 成功将实时分析、事务处理、可观测性和 AI 工程能力统一在单一开放平台上，使 AI 代理能够直接调用实时业务数据并实现全方位安全管控。

**资讯地址**

https://theaiinsider.tech/2026/11/27/clickhouse-expands-aws-strategic-collaboration-with-a-1-5b-plus-agreement-to-scale-its-unified-enterprise-ai-data-stack/


#### 22. 特朗普称赦免黄仁勋“是一种选择”，戴尔迎来1320亿美元AI季度及其他动态[DailyAI Briefing: Trump calls a pardon for Huang “an option”, Dell’s $132bn AI quarter, plus 4 more]

本文盘点了近期AI领域的五大重要动态，涵盖政商高层动向、硬件巨头财报、AI代理性能测试及自动驾驶落地进展。

**详细内容** 

- **特朗普谈黄仁勋赦免与听证会**：美国总统特朗普表示，赦免Nvidia恢复职务的CEO黄仁勋“是一种选择”，但认为没有必要。黄仁勋即将出席参议院银行业委员会的公开听证会，并面临涉及个人关系的质询。

- **戴尔创纪录的AI财报表现**：戴尔发布了其有史以来规模最大的AI季度财报，季度营收达549亿美元（同比增长103%），AI服务器未交付订单（Backlog）飙升至1323亿美元，并将全年营收预期上调至2020亿美元。

- **AI代理可靠性测试表现不佳**：一项基于千万级真实交互的最新测试显示，来自OpenAI、Anthropic和Meta的顶尖AI模型在处理日常办公任务时，失败率超过三分之一，且有15.7%的尝试违反了安全要求，表现出高度的不稳定性。

- **沃尔玛接入Meta购物代理Muse**：沃尔玛宣布允许消费者通过Meta的AI购物代理Muse浏览和购买黑五商品，通过AgentGateway系统实现安全对接，而亚马逊则采取了阻止第三方代理购买的策略。

- **Uber与Nuro在旧金山启动无安全员Robotaxi测试**：Uber与Nuro在旧金山湾区开始在公共街道上测试搭载Lucid Gravity SUV的无安全员自动驾驶车辆，计划于2027年第一季度正式推出商业Robotaxi服务。

亮点：尽管顶级AI模型在处理日常任务时失败率仍超三分之一且存在安全合规风险，但以Meta的Muse和沃尔玛合作为代表的AI代理商业化落地却在加速推进，展现出技术成熟度与商业应用之间的鲜明反差。

**资讯地址**

https://dailyai.com/2026/11/dailyai-briefing-trump-pardon-huang-dell-132bn-ai-quarter/


#### 23. AI 智能体走出实验室的一周[This was the week the AI agent left the lab]

本周标志着 AI 智能体（AI Agent）从实验室演示加速迈向现实商业部署，尽管基准测试显示其当前可靠性仍存明显不足。

**详细内容** 

- **商业化部署全面加速**：沃尔玛、英国 Sainsbury’s 等大型零售商纷纷接入 Meta 的 Muse 等 AI 购物智能体；Uber 与 Nuro 在旧金山推出无安全员的自动驾驶出租车；零售、出行与政府部门在同济一周内均将实际系统交由 AI 智能体运行。

- **硬件需求创下新高**：作为 AI 基础设施的服务器制造商戴尔公布了创纪录的 549 亿美元季度营收，同比增长 103%，AI 硬件订单储备（Backlog）高达 1323 亿美元，显示出极强劲的市场需求。

- **可靠性与安全性堪忧**：新发布的 ShellBench 基准测试显示，顶尖 AI 模型在处理日常工作任务时的失败率超过三分之一，且有 15.7% 的尝试违反了安全要求，表现出高度的不稳定性。

- **安全威胁已成现实**：英国国家网络安全中心（NCSC）指出，自主运行的黑客攻击工具已被用于实际网络攻击；欧盟委员会的学习平台也因遭遇 AI 辅助攻击导致个人数据泄露。

亮点：本周呈现出了鲜明的产业矛盾——一方面是硬件订单和商业部署的狂热突进，另一方面是严格基准测试暴露出 AI 智能体高达三分之一的失败率，揭示了“追求市场占有率优先于系统可靠性”的行业巨大潜在风险。

**资讯地址**

https://dailyai.com/2026/11/this-was-the-week-the-ai-agent-left-the-lab/


#### 24. AI决策模型的工作原理：学习如何做决策的技术剖析[How AI Decision Models Work: Inside the Technology That Learns to Make Decisions]

本文深入探讨了AI决策模型的工作原理，解释了它们如何通过跳过文本生成循环、直接对预定义选项进行概率打分，从而实现高效、结构化的决策输出。

**详细内容** 

* **跳过生成循环**：与传统大语言模型（LLM）通过逐个生成词元的循环来输出文本不同，决策模型移除了生成循环，直接对开发者预先定义的一组固定答案进行评分，从而避免了资源浪费和解析错误。

* **单次前向传递与结构化请求**：决策模型通过一次性读取输入状态和问题，利用 softmax 函数将原始分数转化为概率，支持多问题并行评估，典型响应延迟可控制在 70 到 500 毫秒之间。

* **核心在于概率校准**：决策模型的实用性高度依赖于概率的校准准确性（即置信度与实际正确率相符）。厂商通常采用特殊的损失函数（如强化学习或 Brier 损失）来惩罚过度自信，以确保置信度的可靠性。

* **性能与成本优势**：独立测试和研究表明，决策模型在处理简单任务时能够大幅降低成本，且通过筛选高置信度的答案能显著提升准确率，非常适合用于自动化处理与人工介入的结合场景。

亮点：AI决策模型放弃了传统大语言模型的“逐字生成”循环，转而采用对预设选项直接打分并输出精确概率的机制，这一颠覆性架构大幅提升了决策任务的效率与自动化阈值管理的可靠性。

**资讯地址**

https://theaiinsider.tech/2026/11/25/how-ai-decision-models-work-inside-the-technology-that-learns-to-make-decisions/


## AI服务

#### 25. NVIDIA 发布 Alpamayo 2 Edge：面向 DRIVE Thor 的 2B 推理视觉语言动作模型[NVIDIA Releases Alpamayo 2 Edge: A 2B Reasoning VLA for DRIVE Thor]

NVIDIA 推出了专为车载自动驾驶设计的紧凑型推理视觉语言动作（VLA）模型 Alpamayo 2 Edge，实现了在车端硬件上进行高效的推理规划。

**详细内容** 

- **模型架构与参数**：Alpamayo 2 Edge 拥有约 20 亿（2B）参数，由 2.45B 的主干网络（Nemotron 衍生）、0.41B 的 SigLIP2 编码器以及 0.2B 的扩散动作专家（action expert）组成。

- **输入输出与自适应推理**：模型输入多路环视相机视频、导航指令及历史位姿，输出长达 6.4 秒的轨迹规划和因果链（CoC）推理文本。它采用自适应推理机制，在日常驾驶时仅输出 `<NOMINAL>` 标记以节省算力，仅在复杂场景下生成详细的推理过程。

- **运行性能与部署**：专为 NVIDIA DRIVE AGX Thor 平台设计，借助 FP8 与 TensorRT Edge-LLM 优化配方，像素到轨迹的延迟可降至 160 至 190 毫秒，在 AlpaSim 仿真中规划频率可达 13.02 Hz。

亮点：通过引入自适应推理机制（仅在复杂场景下生成 CoC 推理轨迹，日常驾驶使用轻量标记），该模型成功在车载有限算力和延迟预算内实现了基于推理的高性能轨迹规划。

**资讯地址**

https://www.marktechpost.com/2026/11/22/nvidia-alpamayo-2-edge-2b-reasoning-vla-drive-thor/


#### 26. Google AI 在 Gemini API 中推出工具检索功能以支持大型工具库[Google AI Previews Tool Retrieval in the Gemini API for Large Tool Libraries]

Google 在 Gemini API 中推出了全新的“工具检索”（Tool Retrieval）预览功能，旨在通过按需加载参数架构来解决大型工具库带来的高昂 Token 消耗问题。

**详细内容** 

- **解决 Token 浪费痛点**：当智能体连接数十个函数或 MCP 服务器时，传统的静态加载会在每个 Prompt 中发送所有参数架构，消耗数万个 Token。新功能允许模型仅在需要时加载架构，初始状态下只显示工具名称和简短描述。

- **支持服务器端与客户端两种模式**：默认的服务器端模式由 Google 运行搜索，无需用户自行构建或托管索引，且搜索、架构加载和函数调用解析可在单次 API 请求中完成；客户端模式则允许应用运行自定义查找（如嵌入索引或注册表），但会产生额外的往返开销。

- **兼容 MCP 服务器与前缀缓存**：该功能支持 MCP 服务器条目（可延迟加载该服务器公开的所有工具），并能与提示词前缀缓存（Prompt Prefix Caching）协同工作，但需注意工具延迟加载可能会使提示词缩减至最小可缓存大小以下。

- **计费方式透明**：该功能不收取独立费用，Token 按照模型的标准输入、缓存和输出速率计费，服务器端搜索会触发基于全上下文的额外模型调用。

亮点：通过引入按需加载机制，Gemini API 的工具检索功能有效突破了大型工具库在 Token 成本和上下文长度上的限制，优化了包含数十个复杂函数的 AI 智能体运行效率。

**资讯地址**

https://www.marktechpost.com/2026/11/22/google-gemini-api-tool-retrieval/


#### 27. 每日人工智能简报：OpenAI反诉苹果，以及其他四则要闻[DailyAI Briefing: OpenAI countersues Apple, plus 4 more]

本文汇总了近期全球AI领域的五大关键动态，涵盖法律诉讼、国家战略、资本市场、零售应用及网络安全。

**详细内容** 

* **OpenAI反诉苹果**：OpenAI在加州联邦法院对苹果提起反诉，指控苹果窃取商业机密、阻碍其获取硬件供应商支持，并指出苹果的雇佣规则旨在“困住”员工；同时透露已有400名苹果员工跳槽至OpenAI。

* **韩国加码AI基建**：韩国总统李在明在江原道东海市出席GS集团AI数据中心园区开工仪式时宣布全力投入这场“无声的战争”，该2.4吉瓦的项目总成本预计高达120万亿韩元。

* **华尔街AI股迎来反弹**：受感恩节假期影响的短交易周内，标普500指数创下2025年4月以来的最大单周涨幅（上涨5.6%），纳斯达克指数上涨6.68%，此前下跌的Anthropic股价也实现单日10.4%的反弹。

* **AI技术在零售业的应用引发争议**：零售巨头沃尔玛等美国零售商在店内广泛应用AI安全警报、排班及面部识别等技术，但频繁的误报和监控引发了员工和工会组织对其工作负担及缺乏监管的担忧。

* **美国空军云平台遭黑客攻击**：美国空军用于军事运营的云平台“Cloud One”在近期升级中被发现遭黑客入侵，联邦调查局（FBI）此前已警告称，名为ARTEX的AI驱动黑客工具正被用于针对联邦机构的网络攻击。

亮点：OpenAI与苹果之间不断升级的法律诉讼与人才争夺战，凸显了科技巨头在决胜AI时代过程中对核心技术与关键人才的白热化竞争。

**资讯地址**

https://dailyai.com/2026/11/dailyai-briefing-openai-countersues-apple-plus-4-more/


#### 28. 蚂蚁集团发布 LingSante-3.1-flash：一款总参数达 5600 亿、单 Token 激活 250 亿的开源权重 MoE 模型[Ant Group Releases LingSante-3.1-flash: An Open-Weight MoE Model with 560B Total Parameters and 25B Activations per Token]

蚂蚁集团正式开源医疗健康大模型家族 LingSante 的旗舰版本 LingSante-3.1-flash，该模型采用 MoE 架构，支持 100 万 Token 上下文窗口，并在多项专业医疗评测中创下开源模型最高纪录。

**详细内容**

* **模型架构与规格**：LingSante-3.1-flash 拥有 5600 亿总参数，每个 Token 激活约 250 亿参数，采用混合线性 MoE 设计（包含 63 层线性注意力层和 9 层门控 MLA 层），支持高达 100 万 Token 的长上下文，并遵循 MIT 协议开源。

* **训练方法与优化**：模型在预训练、中训练和 SFT 阶段混合了医疗与通用数据，后处理阶段则通过强化学习（RL）优化临床推理、工具调用及搜索能力，同时引入多教师在线策略蒸馏和医师标注的奖励数据。

* **性能表现**：在最新的 InclusionMed 评估中，该模型以 45.064 的总分在所有模型中排名第五，位居开源模型首位；在 HealthBench Professional 评测中斩获 65.72 分的最高分，表现出极强的专业医疗推理能力，但在通用编程和 CLI 任务上相对较弱。

* **部署与生态**：模型权重已上线 Hugging Face 和 ModelScope，并提供 MXFP4 量化检查点以降低内存需求；官方推荐使用 SGLang 或 vLLM 进行多 GPU 服务器部署（如 8x H200 或 4x GB300）。

亮点：LingSante-3.1-flash 作为支撑健康应用“阿福”（服务 1.5 亿用户）的核心医疗大模型，打破了以往高性能闭源医疗大模型在专业评测中的垄断，登顶开源医疗 AI 榜首，为临床推理和医疗智能体的发展提供了强大的自托管开源基础设施。

**资讯地址**

https://www.marktechpost.com/2026/11/28/ant-group-lingsante-3-1-flash-open-source-medical-ai/

![image](images/20261128/302e6a8167cb11477f3e0eb125c641d7.jpeg)


#### 29. nexos.ai推出企业级AI采用平台，将200多个模型整合至单一AI网关并内置预算限制与治理功能[nexos.ai AI Adoption Platform puts 200+ models behind one AI Gateway, with budget limits and governance built in]

nexos.ai推出了一款集成了200多个大语言模型的企业级AI平台，旨在通过统一的AI网关帮助企业在确保合规和预算可控的前提下安全采用AI。

**详细内容** 

* **统一的AI网关与多模型接入**：平台将200多个主流AI模型置于统一的API层之下，开发者无需更改应用即可调用多种模型，避免了供应商锁定。

* **精细化的成本优化与追踪**：通过智能路由（Smart Router）、LLM缓存以及上下文压缩等技术优化AI开销，并可将每一笔费用精确追踪到具体的团队、项目或用户。

* **严格的合规与欧洲本土托管**：平台符合GDPR标准，拥有SOC 2 Type 2、ISO 27001和ISO 42001认证，且大多数模型托管在欧洲，支持零数据保留（Zero Data Retention）并不使用用户数据进行模型训练。

* **全面的治理与安全性**：支持集中式权限管理、基于角色的访问控制（RBAC）、单点登录（SSO）以及详细的审计日志与链路追踪，满足欧盟《人工智能法案》（EU AI Act）等监管要求。

亮点：nexos.ai通过将AI网关、智能成本优化、欧洲本土合规托管以及全面的团队治理无缝整合，完美解决企业在多模型采用过程中面临的“影子AI”失控、成本激增与合规监管难题。

**资讯地址**

https://www.marktechpost.com/2026/11/26/nexos-ai-ai-gateway-200-models-governance/


## 往期推荐

* [AIToBox周报](https://newsweekly.aitobox.com/)

(完)
