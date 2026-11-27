# Academic Translation 项目交接与 v6 调研

调研日期为 2026-11-27。结论基于稳定提交、现有渲染插件源码和 DSH 官方文档。本轮交付交接和调研，目标环境的动态兼容性及 v6 方案需经过后续实验确认。

## 1. 项目与稳定基线

Academic Translation 为科研人员提供英文学术论文翻译和可视化精读。用户在对话内查看自然中文译文、意群和两级语法成分、中英文原片对照、指代关系及证据高亮。常用领域包括 SSVEP、脑机接口、深度学习、计算机视觉和医学图像处理。Skill 最初在 WorkBuddy 使用，随后适配 DeepSeek Harness（DSH）的 Web 客户端。

- 仓库为 [mkbkakwk/academic-translation](https://github.com/mkbkakwk/academic-translation)。远端默认分支及稳定分支均为 `main`，实查指向 [v5.2 稳定提交](https://github.com/mkbkakwk/academic-translation/commit/af1f05028f80fff816d2c3dccab6d03026f2aa51)。该提交之前有初始提交 `af56928`。克隆时未发现 `v5.2` Git 标签。
- 原工作目录是 Obsidian 知识库。调研另行克隆至 `C:/Users/tu/Projects/academic-translation`。克隆后工作区干净，`origin` 为 `https://github.com/mkbkakwk/academic-translation.git`。交接文档在从稳定提交创建的本地分支 `docs/v6-handoff`。
- 逐一阅读了稳定版六个文件。本机安装目录 `C:/Users/tu/.dsh/skills/academic-translation` 的六份文件与稳定提交对应 Git blob 逐字节一致，包含 `SKILL.md`。运行插件和 Skill 安装目录分开管理。

| 文件 | v5.2 中的职责 |
| --- | --- |
| [SKILL.md](../SKILL.md) | 翻译原则、语义组织、两级成分、特殊标注、工具调用和渲染前自检 |
| [template.html](../template.html) | Widget 基准骨架、CSS、角色颜色、主题回退、先行词和重点的视觉样式 |
| [glossary.md](../glossary.md) | 领域术语、概念区分、模型和数据集命名规则 |
| [examples.md](../examples.md) | 从 v4 保留的复杂句法、引用、异常原文及译法案例，具体执行以 v5.2 核心规则为准 |
| [mathjax.html](../mathjax.html) | 每张含公式卡片的 MathJax 3.2.2 初始化及加载脚本 |
| [README.md](../README.md) | 安装步骤、插件与 Skills 文档、题名和公式的可复跑输入 |

### 版本沿革与测试记录

| 版本 | 交接记录 |
| --- | --- |
| v4 | WorkBuddy 自包含提示词，提供双语语法框、角色配色和读法说明 |
| v5 | 拆分 Skill、HTML 模板、术语、案例和 MathJax 配置，迁移至 DSH |
| v5.1 | 调整术语拆分、数学语境中的 `where`、双语高亮和自提方法误判 |
| v5.2 | 降低重复 Widget 和英文原片重复，缩短语法标签与附加说明 |

交接记录与稳定提交说明均记载 v5.2 在 DSH 中完成五组测试，覆盖语法、复杂从句、数学公式和学术段落。据交接，已基本满足日常论文精读，公式曾成功显示。仓库保存的可直接复跑输入有两组，分别是视网膜血管分割题名、注意力权重公式及其 `where` 符号说明，另外提示检查粗体变量。完整五组原文、逐组预期结果、截图和协议使用量日志没有收录在这六个文件中，本轮未重跑历史测试。后续回归应优先找齐原样本，缺失的用例需标记为补充样本，并让 v5.2 与 v6 使用同一份补充文本。 [稳定版 README](../README.md) · [稳定提交说明](https://github.com/mkbkakwk/academic-translation/commit/af1f05028f80fff816d2c3dccab6d03026f2aa51)

交接报告估计单卡常见 HTML 载荷约 5～7 KB，长段可能生成多卡。该数值是历史估计。当前没有可复核的 Token、费用、缓存命中、错误率和延迟基线。已知问题还包括重复生成模板与数学配置、依赖模型维持排版、提示词层去重、偶发完成说明及冗余译者注。

### 当前 Skill 的读法

- 翻译先保留原意、语气、引用、范围和强度，再追求中文自然。顶部译文与对照区有不同的阅读功能。对照可以贴近原文词序，译义和限定仍须准确。
- 执行前读取模板、术语，按需读取案例及数学配置。按原序划分语义块和意群。分句顺序与同框内原片顺序保持稳定，框间可按角色归类。一级框表示角色，二级单元依次展示短标签、英文原片和局部中文。固定术语优先整体呈现。英文原片按来源覆盖，避免整短语和其子片段重复出现。
- 定语从句使用先行词编号，指代整个主句时省略名词徽章。数学 `where` 优先判断为符号或条件说明。术语、关键数字和强度词在英文、局部中文和成品中同步高亮。自提方法必须有原文证据。引用原样保留，公式保持完整。
- 逐块完成自检后调用 `render_html({html, title})`。成功交付的块不再提交。仅工具明确失败时可重试一次。工具不可用或持续失败时说明情况并使用临时普通文本。自然追问按普通对话处理。 [稳定版规则](../SKILL.md) · [案例](../examples.md)

## 2. DSH 官方接口和现有插件

### 官方扩展接口

| 位置 | 公开机制及适用范围 |
| --- | --- |
| Host 工具 | Cordis 插件通过 `inject` 声明依赖，使用 `ctx.tools.register` 注册工具，`defineTool` 提供参数校验。工具的标准输出可以投影为面向模型的短回执，以及独立的 JSON 展示元数据 `presentationMeta`。 [工具开发](https://deepseek-harness.github.io/deepseek-harness/develop/basic/tool) · [工具参考](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/tools) |
| Web Client 装载 | 包声明 `dsh.client`，导出 `./client`，按 Web Client 模块机制提供浏览器代码。插件可在同一包内提供 Host 和 Client。 [Client 模块](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/client-modules) |
| 对话内工具卡 | `tool.call.toolview` 是按工具名选择的插槽，`conversation.chat.turnTail` 提供回合尾部扩展位置。占用中的 keyed 插槽属于替换点，新工具名可独立注册。 [Web Client Slots](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/slots) |
| 对话业务节点 | 官方另提供 `ConversationNodeDefinition`。插件可将会话事件按稳定标识聚合为节点，并注册 `conversation.chat.node` 的 keyed renderer。 [Conversation 组装](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/conversation) |
| 会话与重放 | 会话日志记录工具调用参数及对应结果，结果支持 JSON 展示元数据。是否仍可从已加载事件窗口取得正文取决于具体记录和 UI 投影。无记录上下文的程序调用不自带原生工具 call/result 对。 [会话](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/session) · [工具参考](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/tools) |

官方文档随上游演进。插槽 props、结果元数据、历史加载窗口、终止回合能力和嵌套分发均应在目标 DSH 版本验证。

### dsh-html-live-preview 实际行为

核查对象是插件仓库提交 `44c254a60c77dfc53ceacff0f2493eb69d707f1e` 的 `1.0.1`。本机默认 DSH Home 下的 `desktop` profile 锁定同一提交，安装的 Host、Client、包清单和补丁的 blob 哈希与所查源码一致；同一 Home 下的 `web` profile 清单仅列出 `dsh-cost-meter`，没有列出 HTML 预览插件。桌面 runtime 元数据标为 `0.2.2-rc.5`。这些是本机静态安装记录，无法确认历史测试的启动入口、实际 profile、运行版本或覆盖配置。后续先从目标运行实例确认它们及工具是否可用。 [插件包与兼容声明](https://github.com/Weihong-Liu/dsh-html-live-preview/blob/44c254a60c77dfc53ceacff0f2493eb69d707f1e/package.json) · [部署补丁](https://github.com/Weihong-Liu/dsh-html-live-preview/blob/44c254a60c77dfc53ceacff0f2493eb69d707f1e/cordis.patch.yml)

- **Host** 注册 `render_html`，参数为 `html`、可选 `title` 和 `height`。执行时拒绝空片段和超过 262,144 个 UTF-16 代码单元的 HTML，计算字节数，返回标题和大小；展示元数据也只有这类摘要。完整 HTML 位于调用参数中。 [Host 源码](https://github.com/Weihong-Liu/dsh-html-live-preview/blob/44c254a60c77dfc53ceacff0f2493eb69d707f1e/index.js)
- **Client** 按名绑定 `render_html`，从准备期的部分实参或记录的 `argsRaw` 提取 HTML。生成中预览移除脚本和内联事件属性，工具结算后把完整片段送入固定 `srcdoc` 的 iframe，依文档顺序运行脚本。生成中显示在工具槽，结束后由 turn tail 取工具记录重建卡片。使用宿主主题变量桥接和测高，提供长卡展开、源码查看和重新执行脚本。插件的防重是单个视图内的重复更新保护，不承担同语义块跨调用去重。 [参数与渲染](https://github.com/Weihong-Liu/dsh-html-live-preview/blob/44c254a60c77dfc53ceacff0f2493eb69d707f1e/client.js#L614-L758) · [回合卡片装配](https://github.com/Weihong-Liu/dsh-html-live-preview/blob/44c254a60c77dfc53ceacff0f2493eb69d707f1e/client.js#L905-L988)
- **MathJax 与隔离**。v5.2 资源在片段尾追加配置与 jsDelivr 上的 `mathjax@3.2.2/es5/tex-chtml-full.js`，对应 TeX 输入和 CommonHTML 输出；配置包含 `ams`、`boldsymbol` 及标准行内、块级定界符。该插件 iframe 使用 `sandbox="allow-scripts"`，不授予同源权限；CSP 允许内联脚本和指定脚本源，其中包括 jsDelivr，同时禁用连接、嵌套 frame、表单等。源码解释了预期加载路径；脚本运行结束与 MathJax 初次排版完成是不同状态，且回执不能证明现有会话的引擎、字体、扩展或公式都成功。需通过目标会话的 iframe 加载记录、`MathJax.version`、排版就绪结果和实际公式逐项验证。 [稳定版数学配置](../mathjax.html) · [插件 CSP 与脚本处理](https://github.com/Weihong-Liu/dsh-html-live-preview/blob/44c254a60c77dfc53ceacff0f2493eb69d707f1e/client.js#L231-L425) · [MathJax 初始化文档](https://docs.mathjax.org/en/v3.2/web/configuration.html)

## 3. 技术可行性和候选路线

**保留 DSH 对话内 Widget，同时由程序生成 HTML/CSS，在公开接口和现有插件设计上可行。** 直接给当前 `render_html` 的 Host 工具结果增加 HTML，无法让未改动的 Client 显示它，因为 Client 读的是入参。实现需要调整数据到达卡片的路径，或通过宿主支持的分发与记录机制生成现有 Client 能读取的 `render_html` 调用。以下是候选方案，目标环境实验后再收敛。

| 路线 | 机制与收益 | 首要验证 |
| --- | --- | --- |
| A. 专用工具和现有样式的 Client 卡片 | 新工具接收结构化块，Host 校验并发出短回执和必要展示信息；专用 Client 从已接受的结构化数据生成固定 DOM/CSS，复用现有工具槽、回合尾卡、测高和 iframe 设计。会话可只存结构化数据与回执；渲染协议需要兼容历史。 | 同一块在生成、结算、结束、展开工具过程及重开会话时的可见次数；结果标记和结构化实参的重放；主题、加载和错误诊断一致性。若复用上游源码，保留 MIT 声明。 [插槽](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/slots) · [插件许可](https://github.com/Weihong-Liu/dsh-html-live-preview/blob/44c254a60c77dfc53ceacff0f2493eb69d707f1e/LICENSE) |
| B. Host 生成 HTML 并复用现有预览 | 结构化工具校验后由 Host 渲染模板。若目标版本支持保留子调用参数和日志，可适配现有 `render_html`；否则可用薄 Client 读取专用工具的展示元数据并沿用 iframe。模型只接收短回执，HTML 位于会话记录或展示载荷中。 | 证明形成的子调用可显示、可回放且不会在外层重试时重复，或验证展示元数据的尺寸、历史可达性和体积。单独调用工具执行入口不能证明会产生对话记录。 [工具参考](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/tools) · [插件子调用收集](https://github.com/Weihong-Liu/dsh-html-live-preview/blob/44c254a60c77dfc53ceacff0f2493eb69d707f1e/client.js#L905-L988) |
| C. 持久会话事件和原生 Chat 节点 | Host 将通过验证的块作为可重放的业务事件，Client 按块标识投影到 Chat 节点。适合需要正式处理跨刷新、重试和回合内排序的情况；可在节点内继续保留隔离的公式与内容承载。 | 目标版本的事件扩展、事件窗口、迁移和节点排序；旧会话重放，以及工具详情与业务卡避免重复显示。 [Conversation 组装](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/conversation) |

可先用同一固定小块验证 A 的对话卡和 B 的传递方式。C 提供正式的事件驱动路径，是否需要这一层取决于前两条路径的重放与去重结果。仅靠继续修改 Skill 提示词无法接管模板生产和渲染生命周期。

### 可跨路线验证的数据协议

以下为实验候选字段。先比较易生成的工具输入与 Host 校验后的规范数据，再确定 JSON Schema 和发布格式。模型提供语义，程序为视图派生序号、角色色、图例和模板内容。

| 数据 | 校验与派生 |
| --- | --- |
| 协议版本、来源和块范围 | 将块绑定到用户提供的原文及其消息身份。试验用片段与上下文定位，或显式区间；由 Host 统一坐标单位并确认切片，重复短语必须能唯一定位。明确换行、Unicode、空白和标点的处理。正文覆盖以不可重叠的实际显示来源为准，从句等上层结构用引用表达关系。 |
| 标题、完整译文、意群与一级框 | 稳定角色枚举配合短中文标签，允许如实表达意群和分句关系。程序控制原文顺序、角色样式、分隔线和图例。 |
| 二级单元、引用、术语和重点 | 英文由原文切片恢复，局部中文独立表达。重点通过关联 ID 指向英文、局部中文及完整译文的有效跨度。明确引用与标点的归属。可还原的排版瑕疵保留原始证据和说明。 |
| 从句关系、自提方法、注释 | 关系指向实际单元或整个主句；符号说明用独立角色。自提方法附原文证据跨度，语义是否成立由模型和人工样本评审。译者注可省略。 |
| 数学单元 | 区分行内和块级，保存来源片段与原始 LaTeX。同一公式整体显示，按需初始化 MathJax，可恢复原始公式文本。 |

去重以同一交付批次中的来源身份和原文区间为基础，内容指纹可辅助核对。卡片成功发布后才计入交付；同步或并发重试需幂等，发布记录与重放投影使用同一身份。处理部分成功、取消及重开会话，允许真正失败后重试，允许用户请求开启新的交付批次。已经验收的重复调用可以返回短状态，无需新建成功卡。即使 Host 接受成功，也应独立记录浏览器渲染及公式状态。

模型输入仅表达文本、语义角色和结构关系。用固定模板或 DOM 文本节点呈现；限制大小、深度和字段，转义文本并管理 MathJax 扩展和允许的资源。保留 iframe 隔离与 CSP。分别验证脚本下载、MathJax 排版、字体与布局；可比较当前固定 CDN 方案和符合现有隔离策略的固定依赖方案。出现失败时保留 LaTeX 与必要提示。涉及 TeX 扩展与可产生属性的命令时，评估 MathJax 的安全配置与允许范围。 [MathJax 3.2 安全配置](https://docs.mathjax.org/en/v3.2/options/safe.html)

## 4. 分阶段实验和决策条件

这些是用户确认后的候选实验。先验证接入，再比较质量和成本。

| 阶段 | 主要操作 | 判定依据 |
| --- | --- | --- |
| 0. 固定 v5.2 基线 | 确认实际启动入口、profile、DSH 与插件版本、工具集合及模型协议。归集历史五组，并用 README 原文做冒烟检查。补充多块、非限制性从句、引用、自提方法、原文截断及数学样本。数学覆盖行内、块级、矩阵、粗体希腊字母、集合、分段和多行公式。公开测试材料采用可公开来源。 | 同一批原文、审查项目和环境信息可复跑。记录原来每组的卡数、顺序、问题和版本；缺失信息明确标为未知。 |
| 1. 对话接入实验 | 用手写无公式块和公式块验证 A、B 的公开接入点。记录结算前后、工具过程折叠与展开、刷新、重新打开、旧历史窗口、窄屏、高卡、深浅主题切换。对照源插件隔离与样式。 | 每块一张已交付卡，保留 DSH 对话位置和阅读布局。定义中的批次与顺序在重试、取消和重放时可核对。公式实测版本、渲染结果、字体以及失败时的 LaTeX 回退。无法提供可靠交付记录的路线暂不进入对比。 |
| 2. 协议与稳定性 | 在候选路线接入真实模型。验证覆盖、重叠、重复片段定位、引用、先行词、高亮映射及语法块关系。用非法字段、缺项、同批重复、取消和部分成功检验校验与去重。 | 无覆盖缺口或重复原片，无重复成功交付，无静默错误。阅读时核对限定、术语、结论强度、指代、自提方法、注释与公式，逐项同 v5.2 比对。 |
| 3. 同批 A/B 测量 | 固定原文、模型、提供方、推理设置和会话起始条件。使用配对、重复运行，记录实际冷与暖缓存数据。统计整个用户回合的 API 请求和重试，采集首张可读卡、全部卡片完成、公式就绪时间。 | 汇报各项中位数和样本数，样本量足够再汇报尾部延迟。分别给出 API Token、实际费用、会话/API 载荷、Widget 就绪率和错误数及分母。确认阅读体验达到基线，并据实测结果决定方案和是否继续。 |

计量时保留使用量原始字段与适配器口径。以 DeepSeek Messages 为例，记录 `input_tokens`、`cache_read_input_tokens`、`cache_creation_input_tokens`、`output_tokens`，流式请求使用最终 `message_delta.usage`。若实际使用 Chat Completions，按 `prompt_cache_hit_tokens`、`prompt_cache_miss_tokens` 和 `completion_tokens` 统计。按实验时对应模型和费率核算，各请求含验证失败后的重试，并单独报告未获得使用量的调用。HTML 或 JSON 字节数只用于观察载荷。当前 Web profile 的 `dsh-cost-meter` 可作为待校验的计量入口。 [DeepSeek Messages 使用量](https://api-docs.deepseek.com/guides/anthropic_api/#streaming-and-token-usage) · [Chat Completions 使用量](https://api-docs.deepseek.com/api/create-chat-completion/)

### 需要确认的取舍

- 对话内展示位置与刷新后可读性应由实验先确认。v5.2 的通用插件可以逐步展示尚未写完的 HTML；v6 优先显示已验收的完整块。若要求保留块内的实时预览，应明确何时才计为成功交付，以及预览状态与正式卡如何保持一个位置。
- 结构化工具参数仍可能进入会话和后续上下文。模型可见的短回执、历史重放所需数据、成本与隐私应一并测量。若有多卡续交，阶段实验同时检查完成标记和额外说明。现行官方工具接口有 `concludeTurn()`，其兼容性及使用时机需验证。只有已知本轮全部块均已成功交付时才可考虑结束回合。 [工具参考](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/tools)
- 目标版本升级、脚本或字体不可达、深浅主题切换、历史部分加载和可用性均可能影响结论。可独立停用实验插件，沿用原 Skill 和通用预览插件恢复 v5.2 路径。
