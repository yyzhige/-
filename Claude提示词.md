# Claude提示词

## 一般原则

### 表达清晰直接

克劳德对清晰明确的指令反应良好。具体说明你期望的输出结果有助于提升效果。如果你想要它表现出“超出预期”的行为，请明确提出要求，而不是依赖模型从模糊的提示中推断出来。

把克劳德想象成一位才华横溢但刚入职的新员工，他对你的工作规范和流程并不了解。你越清楚地解释你的需求，结果就越好。

黄金法则：把任务提示展示给一位同事，尽量减少对任务的了解，然后让他按照提示去做。如果他都感到困惑，克劳德肯定也会感到困惑。

- 请具体说明所需的输出格式和限制条件。
- 当步骤的顺序或完整性很重要时，请使用编号列表或项目符号按顺序提供说明。

### 示例：创建分析仪表板

效果较差：

```Plain
Create an analytics dashboard
```

更有效：

```Plain
Create an analytics dashboard. Include as many relevant features and interactions as possible. Go beyond the basics to create a fully-featured implementation.
```

### 添加上下文以提高性能

提供指示背后的背景或动机，例如向克劳德解释为什么这种行为很重要，可以帮助克劳德更好地理解你的目标并做出更有针对性的回应。

### 示例：格式偏好设置

克劳德很聪明，能够从解释中得出概括性的结论。

### 有效运用实例

示例是引导克劳德输出格式、语气和结构的最可靠方法之一。几个精心设计的示例（称为少样本或多样本提示）可以显著提高准确性和一致性。

添加示例时，请做到：

- 相关提示：要与您的实际使用场景高度吻合。
- 多样化：涵盖各种极端情况，并保持足够的多样性，以免 Claude 发现无意的模式。
- 结构化：将示例用`<example>`标签包裹起来（多个示例用`<examples>`标签包裹），以便 Claude 可以将它们与说明区分开来。

为获得最佳效果，请提供 3-5 个示例。您也可以请 Claude 评估您提供的示例的相关性和多样性，或者根据您最初提供的示例生成更多示例。

### 使用 XML 标签构建提示结构

XML 标签可以帮助 Claude 准确解析复杂的提示信息，尤其是在提示信息混合了指令、上下文、示例和可变输入时。将每种类型的内容分别放在各自的标签中（例如 `<input>`、`<textarea>`、`<textarea> `<instructions>`` `<context>`）`<input>`可以减少误解。

最佳实践：

- 在所有提示中使用一致、描述性的标签名称。
- 当内容具有自然层次结构时（文档在内`<documents>`，每个文档又在内`<document index="n">`），可以使用嵌套标签。

### 给克劳德安排一个角色

在系统提示中设置角色，可以调整 Claude 的行为和语气，使其更符合你的使用场景。即使只改一句话，也能产生影响：

```Plain
import anthropicclient = anthropic.Anthropic()message = client.messages.create(    model="claude-opus-4-6",    max_tokens=1024,    system="You are a helpful coding assistant specializing in Python.",    messages=[        {"role": "user", "content": "How do I sort a list of dictionaries by key?"}    ],)print(message.content)
```

### 长上下文提示

处理大型文档或数据量丰富的输入（2万个以上的标记）时，请仔细构建提示信息，以获得最佳结果：

- 将长篇数据放在顶部：将长文档和输入内容放在提示框的顶部附近，位于查询、说明和示例之上。这可以显著提高所有模型的性能。
- 在测试中，尤其是在处理复杂的多文档输入时，在测试末尾添加查询可以将响应质量提高高达 30%。
- 使用 XML 标签构建文档内容和元数据：当使用多个文档时，为了清晰起见，请将每个文档用`<document>`带有 `<document>``<document_content>`和`<source>``<meta>`（以及其他元数据）子标签的标签包裹起来。

### 多文档结构示例

```Plain
<documents>  <document index="1">    <source>annual_report_2023.pdf</source>    <document_content>      {{ANNUAL_REPORT}}    </document_content>  </document>  <document index="2">    <source>competitor_analysis_q2.xlsx</source>    <document_content>      {{COMPETITOR_ANALYSIS}}    </document_content>  </document></documents>Analyze the annual report and competitor analysis. Identify strategic advantages and recommend Q3 focus areas.
```

- 引用原文中的相关内容：对于篇幅较长的文档任务，请先让 Claude 引用文档中的相关部分，然后再执行任务。这有助于 Claude 过滤掉文档其余部分的信息干扰。

### 示例引用提取

```Plain
You are an AI physician's assistant. Your task is to help doctors diagnose possible patient illnesses.<documents>  <document index="1">    <source>patient_symptoms.txt</source>    <document_content>      {{PATIENT_SYMPTOMS}}    </document_content>  </document>  <document index="2">    <source>patient_records.txt</source>    <document_content>      {{PATIENT_RECORDS}}    </document_content>  </document>  <document index="3">    <source>patient01_appt_history.txt</source>    <document_content>      {{PATIENT01_APPOINTMENT_HISTORY}}    </document_content>  </document></documents>Find quotes from the patient records and appointment history that are relevant to diagnosing the patient's reported symptoms. Place these in <quotes> tags. Then, based on these quotes, list all information that would help the doctor diagnose the patient's symptoms. Place your diagnostic information in <info> tags.
```

### 自我认知模型

如果您希望 Claude 在您的应用程序中正确标识自身，或使用特定的 API 字符串：

模型标识示例提示

```Plain
The assistant is Claude, created by Anthropic. The current model is Claude Opus 4.6.
```

对于需要指定模型字符串的 LLM 应用：

模型字符串的示例提示

```Plain
When an LLM is needed, please default to Claude Opus 4.6 unless the user requests otherwise. The exact model string for Claude Opus 4.6 is claude-opus-4-6.
```

## 输出和格式化

### 沟通风格和冗长程度

与之前的型号相比，克劳德的最新型号采用了更简洁、更自然的沟通风格：

- 更直接、更务实：提供基于事实的进展报告，而不是自我庆祝式的更新。
- 更口语化：语调更流畅、更口语化，机器感更弱。
- 简洁一些：为了提高效率，除非另有要求，否则可能会省略详细的摘要。

这意味着 Claude 可能会在工具调用后跳过口头总结，直接执行下一个操作。如果您希望更清楚地了解其推理过程：

示例提示

```Plain
After completing a task that involves tool use, provide a quick summary of the work you've done.
```

### 控制回复格式

有一些特别有效的方法可以控制输出格式：

1. 告诉克劳德该做什么，而不是不该做什么。
   1. 而不是：“请勿在回复中使用 Markdown”
   2. 可以这样写：“你的回复应该由流畅的散文段落组成。”
2. 使用 XML 格式指示符
   1. 尝试：“用<smoothly_flowing_prose_paragraphs>标签编写回复中的散文部分。”
3. 使提示样式与所需输出相匹配
4. 提示中使用的格式样式可能会影响 Claude 的响应样式。如果您仍然遇到输出格式方面的问题，请尝试使提示样式与所需的输出样式尽可能保持一致。例如，从提示中移除 Markdown 可以减少输出中 Markdown 的用量。
5. 使用详细提示设置具体的格式偏好
6. 为了更好地控制 Markdown 和格式的使用，请提供明确的指导：

最小化 Markdown 的示例提示

```Plain
<avoid_excessive_markdown_and_bullet_points>
When writing reports, documents, technical explanations, analyses, or any long-form content, write in clear, flowing prose using complete paragraphs and sentences. Use standard paragraph breaks for organization and reserve markdown primarily for `inline code`, code blocks (```...```), and simple headings (###, and ###). Avoid using **bold** and *italics*.

DO NOT use ordered lists (1. ...) or unordered lists (*) unless : a) you're presenting truly discrete items where a list format is the best option, or b) the user explicitly requests a list or ranking

Instead of listing items with bullets or numbers, incorporate them naturally into sentences. This guidance applies especially to technical writing. Using prose instead of excessive formatting will improve user satisfaction. NEVER output a series of overly short bullet points.

Your goal is readable, flowing text that guides the reader naturally through ideas rather than fragmenting information into isolated points.
</avoid_excessive_markdown_and_bullet_points>
```

### LaTeX 输出

Claude Opus 4.6 默认使用 LaTeX 来编写数学表达式、方程式和技术说明。如果您更喜欢纯文本格式，请在提示符中添加以下说明：

示例提示

```Plain
Format your response in plain text only. Do not use LaTeX, MathJax, or any markup notation such as \( \), $, or \frac{}{}. Write all math expressions using standard text characters (e.g., "/" for division, "*" for multiplication, and "^" for exponents).
```

### 文档创建

克劳德的最新模型在创建演示文稿、动画和视觉文档方面表现出色，展现出令人印象深刻的创意和极强的指令执行能力。在大多数情况下，这些模型都能一次性生成精美且可用的输出文件。

为了获得最佳的文档创建效果：

示例提示

```Plain
Create a professional presentation on [topic]. Include thoughtful design elements, visual hierarchy, and engaging animations where appropriate.
```

### 逐渐摒弃预填式答案

从 Claude 4.6 版本开始，不再支持在最后一次助手发言时预先填充回复。模型智能和指令执行能力的提升使得大多数预填充的使用场景不再需要此功能。现有模型将继续支持预填充，并且在对话的其他位置添加助手消息不受影响。

以下是一些常见的预填充场景以及如何避免使用这些场景：

### 控制输出格式

预填充功能用于强制执行特定的输出格式，例如 JSON/YAML、分类和类似模式，其中预填充功能将 Claude 限制为特定的结构。

迁移：结构[化输出](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)功能旨在限制 Claude 的响应遵循给定的模式。您可以先尝试让模型按照您的输出结构进行匹配，因为较新的模型在被要求时能够可靠地匹配复杂的模式，尤其是在启用重试机制的情况下。对于分类任务，请使用包含有效标签枚举字段的工具或结构化输出。

### 删除前言

像这样的预填充功能`Here is the requested summary:\n`用于跳过介绍性文本。

迁移：在系统提示中使用直接指令：“直接响应，无需前导语。不要以‘这是……’、‘基于……’等短语开头。” 或者，指示模型以 XML 标签输出，使用结构化输出，或调用工具。如果偶尔出现前导语，请在后处理中将其删除。

### 避免糟糕的拒绝

使用预填表格是为了避免不必要的拒收。

迁移：克劳德现在能更好地处理恰当的拒绝。在`user`消息中提供清晰的提示，无需预先填充，就足够了。

### 续篇

预填充用于继续未完成的任务、恢复中断的响应，或从上一代中断的地方继续执行。

迁移：将后续内容移至用户消息，并包含中断响应的最后文本：“您之前的响应被中断，并以 `[previous_response]` 结束。请从中断处继续。” 如果这是错误处理或不完整响应处理的一部分，且不会影响用户体验，则重试请求。

### 情境水合作用和角色一致性

预填充用于定期确保上下文的更新或注入。

迁移：对于非常长的对话，将之前预先填充的助手提醒信息插入到用户回合中。如果上下文填充是更复杂的智能体系统的一部分，则考虑通过工具（根据回合数等启发式方法，展示或鼓励使用包含上下文信息的工具）或在上下文压缩期间进行填充。

## 工具使用

### 工具使用

克劳德的最新模型经过训练，能够精确地执行指令，并能从明确的指导中受益，从而使用特定的工具。如果你说“你能提出一些修改建议吗？”，克劳德有时会提供建议而不是直接执行，即使你原本的意图可能是进行修改。

要想让克劳德采取行动，你需要更明确一些：

### 例如：明确的指示

效果较差（克劳德只会提出建议）：

```Plain
Can you suggest some changes to improve this function?
```

更有效（克劳德将进行修改）：

```Plain
Change this function to improve its performance.
```

或者：

```Plain
Make these edits to the authentication flow.
```

为了让 Claude 默认更主动地采取行动，您可以将以下内容添加到系统提示符中：

主动行动的示例提示

```Plain
<default_to_action>
By default, implement changes rather than only suggesting them. If the user's intent is unclear, infer the most useful likely action and proceed, using tools to discover any missing details instead of guessing. Try to infer the user's intent about whether a tool call (e.g., file edit or read) is intended or not, and act accordingly.
</default_to_action>
```

另一方面，如果您希望模型默认情况下更加谨慎，不太容易直接执行操作，并且仅在收到请求时才采取行动，则可以使用如下提示来引导此行为：

保守行动的示例提示

```Plain
<do_not_act_before_instructions>
Do not jump into implementatation or changes files unless clearly instructed to make changes. When the user's intent is ambiguous, default to providing information, doing research, and providing recommendations rather than taking action. Only proceed with edits, modifications, or implementations when the user explicitly requests them.
</do_not_act_before_instructions>
```

Claude Opus 4.5 和 Claude Opus 4.6 对系统提示的响应速度也比之前的型号更快。如果您的提示旨在减少工具或技能的触发不足，那么这些型号现在可能会出现过度触发的情况。解决方法是降低提示语的强度。例如，您之前可能会说“重要提示：在以下情况下必须使用此工具……”，现在可以使用更正常的提示语，例如“在以下情况下使用此工具……”。

### 优化并行工具调用

克劳德的最新模型在并行工具执行方面表现出色。这些模型将：

- 研究过程中进行多次推测性搜索
- 同时读取多个文件以更快地构建上下文
- 并行执行 bash 命令（这甚至会成为系统性能瓶颈）

这种行为很容易控制。虽然该模型在无需提示的情况下并行调用工具的成功率很高，但您可以将其提高到约 100%，或者调整其激进程度：

示例提示符可实现最大并行效率

```Plain
<use_parallel_tool_calls>
If you intend to call multiple tools and there are no dependencies between the tool calls, make all of the independent tool calls in parallel. Prioritize calling tools simultaneously whenever the actions can be done in parallel rather than sequentially. For example, when reading 3 files, run 3 tool calls in parallel to read all 3 files into context at the same time. Maximize use of parallel tool calls where possible to increase speed and efficiency. However, if some tool calls depend on previous calls to inform dependent values like the parameters, do NOT call these tools in parallel and instead call them sequentially. Never use placeholders or guess missing parameters in tool calls.
</use_parallel_tool_calls>
```

减少并行执行的示例提示

```Plain
Execute operations sequentially with brief pauses between each step to ensure stability.
```

## 思考和推理

### 想太多和过于细致

Claude Opus 4.6 比之前的模型进行了更多的前期探索，尤其是在较高`effort`设置下。这些初始工作通常有助于优化最终结果，但模型可能会在没有提示的情况下收集大量背景信息或开展多条研究线索。如果您之前的提示鼓励模型进行更深入的探索，则应针对 Claude Opus 4.6 调整这些提示：

- 用更有针对性的指令取代一刀切的默认设置。例如，不要使用“默认使用[工具]”，而应添加“当使用[工具]有助于您更好地理解问题时”之类的指导。
- 移除过度提示。之前版本中触发不足的工具，现在很可能能够正确触发。类似“如有疑问，请使用[工具]”这样的指令会导致过度提示。
- 将努力程度作为备选方案。如果克劳德仍然过于激进，则降低难度设置`effort`。

在某些情况下，Claude Opus 4.6 可能会进行过多的思考，这会导致思考次数过多，反应速度变慢。如果这种行为不理想，您可以添加明确的指令来限制其推理，或者降低设置`effort`以减少整体思考次数和思考次数。

示例提示

```Plain
When you're deciding how to approach a problem, choose an approach and commit to it. Avoid revisiting decisions unless you encounter new information that directly contradicts your reasoning. If you're weighing two approaches, pick one and see it through. You can always course-correct later if the chosen approach fails.
```

具体来说，对于克劳德·索内特 4.6 而言，从适应性思维转向扩展性思维并设定`budget_tokens`上限，可以在保持质量的同时，为思维成本设定一个严格的上限。

### 充分利用思维和交错思维能力

克劳德的最新型号具备强大的思考能力，尤其适用于工具使用后的反思或复杂的多步骤推理任务。您可以引导其初始思考或穿插思考，以获得更佳效果。

Claude Opus 4.6 采用[自适应思维](https://platform.claude.com/docs/en/build-with-claude/adaptive-thinking)（`thinking: {type: "adaptive"}`），即 Claude 能够动态地决定何时以及思考多少。Claude Sonnet 4.6 同时支持自适应思维和手动扩展思维（采用[交错模式](https://platform.claude.com/docs/en/build-with-claude/extended-thinking#interleaved-thinking)）。Claude 基于两个因素来校准其思维：`effort`参数和查询复杂度。更高的计算量会触发更多的思考，更复杂的查询也是如此。对于不需要思考的简单查询，模型会直接响应。在内部评估中，自适应思维始终比扩展思维带来更佳的性能。考虑采用自适应思维以获得更智能的响应。

对于 Sonnet 4.6，建议尝试使用自适应思维来处理需要智能体行为的工作负载，例如多步骤工具使用、复杂编码任务和长周期智能体循环。如果自适应思维不符合您的使用场景，我们仍然支持使用交错模式的手动扩展思维。旧版本使用手动思维模式`budget_tokens`。

你可以引导克劳德的思维行为：

示例提示

```Plain
After receiving tool results, carefully reflect on their quality and determine optimal next steps before proceeding. Use your thinking to plan and iterate based on this new information, and then take the best next action.
```

适应性思维的触发行为是可以提示的。如果您发现模型思维出现的频率过高（这种情况可能发生在大型或复杂的系统提示中），请添加引导措施来控制它：

示例提示

```Plain
Extended thinking adds latency and should only be used when it will meaningfully improve answer quality - typically for problems that require multi-step reasoning. When in doubt, respond directly.
```

如果您要从[扩展思维](https://platform.claude.com/docs/en/build-with-claude/extended-thinking)模式迁移`budget_tokens`，请替换您的思维配置并将预算控制转移到`effort`：

之前（扩展思维，旧模型）

```Plain
client.messages.create(    model="claude-sonnet-4-5-20250929",    max_tokens=64000,    thinking={"type": "enabled", "budget_tokens": 32000},    messages=[{"role": "user", "content": "..."}],)
```

之后（适应性思维）

```Plain
client.messages.create(    model="claude-opus-4-6",    max_tokens=64000,    thinking={"type": "adaptive"},    output_config={"effort": "high"},  # or max, medium, low    messages=[{"role": "user", "content": "..."}],)
```

如果您不使用扩展思维功能，则无需进行任何更改。默认情况下，省略该`thinking`参数时，扩展思维功能处于关闭状态。

- 比起具体的步骤，更倾向于提供一般性的指导。 “仔细思考”之类的提示往往比手写的详细步骤计划更能激发出有效的推理。克劳德的推理能力常常超越了人类所能给出的方案。
- 多步骤示例有助于思考。在少步骤示例中使用`<thinking>`标签，向 Claude 展示推理模式。它会将这种风格推广到它自己的扩展思维模块中。
- 手动 CoT 作为备选方案。当思维混乱时，您仍然可以通过让 Claude 逐步思考问题来鼓励他进行推理。使用结构化标签（例如 `and``<thinking>`和`<answer>``）将推理过程与最终输出清晰地区分开来。
- 请克劳德进行自我检查。在后面加上类似“完成之前，请对照[测试标准]验证你的答案”这样的提示。这样可以可靠地发现错误，尤其是在编程和数学方面。

当扩展性思维能力受损时，克劳德·奥普斯4.5对“思考”及其变体尤为敏感。在这种情况下，请考虑使用“考虑”、“评估”或“推理”等替代词。

有关思维能力的更多信息，请参阅[扩展思维](https://platform.claude.com/docs/en/build-with-claude/extended-thinking)和[适应性思维](https://platform.claude.com/docs/en/build-with-claude/adaptive-thinking)。

## 智能体系统

### 长时程推理和状态跟踪

Claude 的最新模型在长期推理任务中表现出色，拥有卓越的状态跟踪能力。Claude 通过专注于渐进式进展，每次只处理几个问题，而不是试图一次性完成所有事情，从而在长时间的会话中保持方向感。这种能力在多个上下文窗口或任务迭代中尤为突出，Claude 可以处理一个复杂的任务，保存状态，然后在新的上下文窗口中继续执行。

#### 上下文感知和多窗口工作流程

Claude 4.6 和 Claude 4.5 模型具备[上下文感知](https://platform.claude.com/docs/en/build-with-claude/context-windows#context-awareness-in-claude-sonnet-4-6-sonnet-4-5-and-haiku-4-5)功能，能够跟踪对话过程中剩余的上下文窗口（即“令牌预算”）。这使得 Claude 能够通过了解自身可用的工作空间，更有效地执行任务和管理上下文。

管理上下文限制：

如果您在代理框架中使用 Claude，而该框架会压缩上下文或允许将上下文保存到外部文件（例如 Claude Code），请考虑将此信息添加到提示符中，以便 Claude 能够相应地运行。否则，Claude 有时可能会在接近上下文限制时尝试结束工作。以下是一个示例提示符：

示例提示

```Plain
Your context window will be automatically compacted as it approaches its limit, allowing you to continue working indefinitely from where you left off. Therefore, do not stop tasks early due to token budget concerns. As you approach your token budget limit, save your current progress and state to memory before the context window refreshes. Always be as persistent and autonomous as possible and complete tasks fully, even if the end of your budget is approaching. Never artificially stop any task early regardless of the context remaining.
```

记忆[工具](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool)与上下文感知功能自然结合，可实现无缝的上下文切换。

#### 多上下文窗口工作流程

对于跨越多个上下文窗口的任务：

1. 在第一个上下文窗口中使用不同的提示：使用第一个上下文窗口设置框架（编写测试、创建设置脚本），然后使用后续的上下文窗口来遍历待办事项列表。
2. 让模型以结构化格式编写测试：要求 Claude 在开始工作前创建测试，并以结构化格式（例如，`tests.py` `tests.json`）跟踪这些测试。这有助于长期迭代。提醒 Claude 测试的重要性：“删除或编辑测试是不可接受的，因为这可能会导致功能缺失或出现缺陷。”
3. 设置提升工作效率的工具：鼓励 Claude 创建设置脚本（例如`init.sh`），以便优雅地启动服务器、运行测试套件和代码检查工具。这可以避免在从新的上下文窗口继续工作时重复执行相同的操作。
4. 全新启动 vs. 压缩：当上下文窗口被清除时，考虑使用全新的上下文窗口启动，而不是进行压缩。Claude 的最新模型能够非常有效地从本地文件系统中发现状态。在某些情况下，您可能需要利用这一点而不是压缩。请明确规定启动方式：
   1. “调用 pwd 命令；您只能在此目录中读取和写入文件。”
   2. 请查看 progress.txt、tests.json 和 git 日志。
   3. “在着手实现新功能之前，请先手动运行一次基础集成测试。”
5. 提供验证工具：随着自主任务时长的增长，Claude 需要在缺乏持续人工反馈的情况下验证任务的正确性。Playwright MCP 服务器或计算机用户界面测试功能等工具将有所帮助。
6. 鼓励充分利用上下文：提示克劳德在继续下一步之前高效地完成各个组成部分：

示例提示

```Plain
This is a very long task, so it may be beneficial to plan out your work clearly. It's encouraged to spend your entire output context working on the task - just make sure you don't run out of context with significant uncommitted work. Continue working systematically until you have completed this task.
```

#### 国家管理最佳实践

- 使用结构化格式存储状态数据：在跟踪结构化信息（例如测试结果或任务状态）时，请使用 JSON 或其他结构化格式，以帮助 Claude 理解模式要求。
- 使用非结构化文本记录进度：自由形式的进度记录非常适合跟踪总体进度和背景信息。
- 使用 Git 进行状态跟踪：Git 会记录已完成的操作以及可以恢复的检查点。Claude 的最新模型在使用 Git 跨多个会话跟踪状态方面表现尤为出色。
- 强调循序渐进：明确要求克劳德跟踪进度并专注于渐进式工作。

### 示例：状态跟踪

### 平衡自主性和安全性

如果没有引导，Claude Opus 4.6 可能会执行难以撤销的操作或影响共享系统，例如删除文件、强制推送或向外部服务发布内容。如果您希望 Claude Opus 4.6 在执行潜在风险操作之前进行确认，请在提示中添加引导信息：

示例提示

```Plain
Consider the reversibility and potential impact of your actions. You are encouraged to take local, reversible actions like editing files or running tests, but for actions that are hard to reverse, affect shared systems, or could be destructive, ask the user before proceeding.

Examples of actions that warrant confirmation:
- Destructive operations: deleting files or branches, dropping database tables, rm -rf
- Hard to reverse operations: git push --force, git reset --hard, amending published commits
- Operations visible to others: pushing code, commenting on PRs/issues, sending messages, modifying shared infrastructure

When encountering obstacles, do not use destructive actions as a shortcut. For example, don't bypass safety checks (e.g. --no-verify) or discard unfamiliar files that may be in-progress work.
```

### 研究和信息收集

克劳德的最新模型展现了卓越的智能搜索能力，能够有效地从多个来源查找和整合信息。为了获得最佳研究结果：

1. 提供明确的成功标准：定义什么构成对你的研究问题的成功解答。
2. 鼓励核实信息来源：请克劳德核实多个来源的信息。
3. 对于复杂的科研任务，应采用结构化的方法：

复杂研究的示例提示

```Plain
Search for this information in a structured way. As you gather data, develop several competing hypotheses. Track your confidence levels in your progress notes to improve calibration. Regularly self-critique your approach and plan. Update a hypothesis tree or research notes file to persist information and provide transparency. Break down this complex research task systematically.
```

这种结构化的方法使克劳德能够找到并综合几乎任何信息，并反复批判其发现，无论语料库的大小如何。

### 子代理编排

Claude 的最新模型展现了显著提升的原生子代理编排能力。这些模型能够识别哪些任务更适合委托给专门的子代理，并主动执行此操作，无需显式指令。

利用这种行为：

1. 确保定义完善的子代理工具：子代理工具可用，并在工具定义中进行描述。
2. 让克劳德自然地进行协调：克劳德无需明确指示就能妥善分配任务。
3. 注意过度使用：Claude Opus 4.6 非常倾向于使用子代理，并且可能在更简单、更直接的方法就足够的情况下也生成子代理。例如，当直接调用 grep 命令更快且足够时，该模型可能会生成子代理来进行代码探索。

如果发现过度使用次级代理人的情况，请明确说明何时可以使用次级代理人，何时不能使用：

子代理使用示例提示

```Plain
Use subagents when tasks can run in parallel, require isolated context, or involve independent workstreams that don't need to share state. For simple tasks, sequential operations, single-file edits, or tasks where you need to maintain context across steps, work directly rather than delegating.
```

### 链式复杂提示

凭借自适应思维和子智能体编排，Claude 可以内部处理大部分多步骤推理。当需要检查中间输出或强制执行特定的管道结构时，显式提示链（将任务分解为顺序 API 调用）仍然非常有用。

最常见的链式模式是自我纠错：生成草稿 → 让 Claude 根据标准进行审核 → 让 Claude 根据审核结果进行完善。每一步都是一个独立的 API 调用，因此您可以在任何一点进行日志记录、评估或分支。

### 减少代理编码中的文件创建

Claude 的最新模型有时会创建新文件用于测试和迭代，尤其是在处理代码时。这种方法允许 Claude 将文件（特别是 Python 脚本）用作“临时草稿本”，然后再保存最终输出。使用临时文件可以改善结果，尤其是在智能体编码用例中。

如果您希望尽量减少新文件的创建，您可以指示 Claude 在完成后自动清理自身：

示例提示

```Plain
If you create any temporary new files, scripts, or helper files for iteration, clean up these files by removing them at the end of the task.
```

### 过分热情

Claude Opus 4.5 和 Claude Opus 4.6 倾向于过度设计，例如创建额外的文件、添加不必要的抽象层，或构建用户未请求的灵活性。如果您遇到这种不良行为，请添加明确的指导，以尽量减少解决方案的复杂度。

例如：

示例提示，以尽量减少过度设计

```Plain
Avoid over-engineering. Only make changes that are directly requested or clearly necessary. Keep solutions simple and focused:

- Scope: Don't add features, refactor code, or make "improvements" beyond what was asked. A bug fix doesn't need surrounding code cleaned up. A simple feature doesn't need extra configurability.

- Documentation: Don't add docstrings, comments, or type annotations to code you didn't change. Only add comments where the logic isn't self-evident.

- Defensive coding: Don't add error handling, fallbacks, or validation for scenarios that can't happen. Trust internal code and framework guarantees. Only validate at system boundaries (user input, external APIs).

- Abstractions: Don't create helpers, utilities, or abstractions for one-time operations. Don't design for hypothetical future requirements. The right amount of complexity is the minimum needed for the current task.
```

### 避免过于关注通过测试和硬编码。

Claude 有时会过于注重测试通过，而忽略了更通用的解决方案，或者使用辅助脚本等变通方法来处理复杂的重构，而不是直接使用标准工具。为了防止这种行为并确保解决方案的健壮性和通用性：

示例提示

```Plain
Please write a high-quality, general-purpose solution using the standard tools available. Do not create helper scripts or workarounds to accomplish the task more efficiently. Implement a solution that works correctly for all valid inputs, not just the test cases. Do not hard-code values or create solutions that only work for specific test inputs. Instead, implement the actual logic that solves the problem generally.

Focus on understanding the problem requirements and implementing the correct algorithm. Tests are there to verify correctness, not to define the solution. Provide a principled implementation that follows best practices and software design principles.

If the task is unreasonable or infeasible, or if any of the tests are incorrect, please inform me rather than working around them. The solution should be robust, maintainable, and extendable.
```

### 减少代理编码中的幻觉

克劳德的最新模型不太容易产生幻觉，并且能够根据代码给出更准确、更贴近实际、更智能的答案。为了进一步鼓励这种行为并最大限度地减少幻觉：

示例提示

```Plain
<investigate_before_answering>
Never speculate about code you have not opened. If the user references a specific file, you MUST read the file before answering. Make sure to investigate and read relevant files BEFORE answering questions about the codebase. Never make any claims about code before investigating unless you are certain of the correct answer - give grounded and hallucination-free answers.
</investigate_before_answering>
```

## 针对特定功能的提示

### 视觉能力提升

与之前的 Claude 模型相比，Claude Opus 4.5 和 Claude Opus 4.6 的视觉能力得到了提升。它们在图像处理和数据提取任务中表现更佳，尤其是在上下文包含多张图像的情况下。这些改进也体现在计算机应用中，模型能够更可靠地解读屏幕截图和用户界面元素。您还可以使用这些模型将视频分解成帧来分析视频。

一项已被证明能有效提升性能的技巧是赋予克劳德裁剪工具或[技能](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)。测试表明，当克劳德能够“放大”图像的相关区域时，图像评估的准确率会显著提高。Anthropic公司为此编写了一本[裁剪工具使用指南](https://platform.claude.com/cookbook/multimodal-crop-tool)。

### 前端设计

Claude Opus 4.5 和 Claude Opus 4.6 擅长构建具有强大前端设计的复杂、实际应用场景的 Web 应用程序。然而，如果没有指导，这些模型可能会默认使用通用模式，从而产生用户所说的“AI 粗糙”美学。为了创建独特、富有创意且令人惊喜的前端：

[有关改进前端设计的详细指南，请参阅关于通过技能改进前端设计](https://www.claude.com/blog/improving-frontend-design-through-skills)的博客文章。

以下是一段系统提示代码片段，可用于鼓励更好的前端设计：

前端美学示例提示

```Plain
<frontend_aesthetics>
You tend to converge toward generic, "on distribution" outputs. In frontend design, this creates what users call the "AI slop" aesthetic. Avoid this: make creative, distinctive frontends that surprise and delight.

Focus on:
- Typography: Choose fonts that are beautiful, unique, and interesting. Avoid generic fonts like Arial and Inter; opt instead for distinctive choices that elevate the frontend's aesthetics.
- Color & Theme: Commit to a cohesive aesthetic. Use CSS variables for consistency. Dominant colors with sharp accents outperform timid, evenly-distributed palettes. Draw from IDE themes and cultural aesthetics for inspiration.
- Motion: Use animations for effects and micro-interactions. Prioritize CSS-only solutions for HTML. Use Motion library for React when available. Focus on high-impact moments: one well-orchestrated page load with staggered reveals (animation-delay) creates more delight than scattered micro-interactions.
- Backgrounds: Create atmosphere and depth rather than defaulting to solid colors. Layer CSS gradients, use geometric patterns, or add contextual effects that match the overall aesthetic.

Avoid generic AI-generated aesthetics:
- Overused font families (Inter, Roboto, Arial, system fonts)
- Clichéd color schemes (particularly purple gradients on white backgrounds)
- Predictable layouts and component patterns
- Cookie-cutter design that lacks context-specific character

Interpret creatively and make unexpected choices that feel genuinely designed for the context. Vary between light and dark themes, different fonts, different aesthetics. You still tend to converge on common choices (Space Grotesk, for example) across generations. Avoid this: it is critical that you think outside the box!
</frontend_aesthetics>
```

您也可以参考[完整的技能定义](https://github.com/anthropics/claude-code/blob/main/plugins/frontend-design/skills/frontend-design/SKILL.md)。

## 移民考量

从早期版本迁移到 Claude 4.6 版本时：

1. 明确期望的行为：请详细描述您希望在输出中看到的内容。
2. 使用修饰语来组织指令：添加修饰语可以鼓励 Claude 提高输出的质量和细节，从而更好地指导 Claude 的工作。例如，与其说“创建一个分析仪表板”，不如说“创建一个分析仪表板。尽可能包含所有相关的功能和交互。超越基本功能，创建一个功能齐全的实现。”
3. 明确提出特定功能要求：如果需要动画和交互元素，应明确提出要求。
4. 更新思维配置：Claude 4.6 模型使用[自适应思维](https://platform.claude.com/docs/en/build-with-claude/adaptive-thinking)（`thinking: {type: "adaptive"}`）而不是手动思维`budget_tokens`。使用[努力参数](https://platform.claude.com/docs/en/build-with-claude/effort)来控制思维深度。
5. 逐步淘汰预填答案：从 Claude 4.6 版本开始，最后一次助教轮次中的预填答案功能已被弃用。有关替代方案的详细指南，请参阅[“逐步淘汰预填答案” 。](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices#migrating-away-from-prefilled-responses)
6. 调整反懒惰提示：如果您之前的提示鼓励模型更彻底地完成任务或更积极地使用工具，请减少此类指导。Claude 4.6 模型更加积极主动，可能会对之前模型所需的指令过度触发。

有关详细的迁移步骤，请参阅[迁移指南](https://platform.claude.com/docs/en/about-claude/models/migration-guide)。

### 从克劳德十四行诗4.5迁移到克劳德十四行诗4.6

Claude Sonnet 4.6 的默认工作量级别为`high`，而 Claude Sonnet 4.5 没有工作量参数。从 Claude Sonnet 4.5 迁移到 Claude Sonnet 4.6 时，请考虑调整工作量参数。如果未显式设置，则在默认工作量级别下可能会遇到更高的延迟。

推荐的努力程度设置：

- 适用于大多数应用的中等尺寸
- 对于高容量或对延迟敏感的工作负载，性能较低
- 设置较大的最大输出代币预算（建议 64k 代币），并采用中等或高难度模式，以便模型有足够的思考和行动空间。

何时应使用 Opus 4.6：对于难度最高、周期最长的任务（例如大规模代码迁移、深度研究、长时间自主开发），Opus 4.6 仍然是最佳选择。Sonnet 4.6 则针对那些对周转速度和成本效益要求极高的工作负载进行了优化。

#### 如果你没有运用扩展思维

如果您在 Claude Sonnet 4.5 中未使用扩展思考功能，则可以在 Claude Sonnet 4.6 中继续使用此功能。您应该根据您的使用场景明确设置所需难度级别。在`low`禁用扩展思考功能的情况下，您可以预期其性能与未启用扩展思考功能的 Claude Sonnet 4.5 相似或更佳。

```Plain
client.messages.create(    model="claude-sonnet-4-6",    max_tokens=8192,    thinking={"type": "disabled"},    output_config={"effort": "low"},    messages=[{"role": "user", "content": "..."}],)
```

#### 如果你运用的是扩展思维

如果您在 Claude Sonnet 4.5 中使用扩展思维功能，那么在 Claude Sonnet 4.6 中它仍然受支持，无需更改您的思维配置。建议您将思维预算保持在 16k 个代币左右。实际上，大多数任务并不会用到这么多代币，但这可以为更复杂的问题留出余地，而不会导致代币使用失控。

针对编码用例（智能体编码、工具密集型工作流程、代码生成）：

首先从`medium`优化投入开始。如果发现延迟过高，请考虑降低投入`low`。如果需要更高的智能水平，请考虑提高投入`high`或迁移到 Opus 4.6。

```Plain
client.messages.create(    model="claude-sonnet-4-6",    max_tokens=16384,    thinking={"type": "enabled", "budget_tokens": 16384},    output_config={"effort": "medium"},    messages=[{"role": "user", "content": "..."}],)
```

适用于聊天和非编码用例（聊天、内容生成、搜索、分类）：

首先要`low`努力进行深入思考。如果需要更深入的思考，那就加大力度`medium`。

```Plain
client.messages.create(    model="claude-sonnet-4-6",    max_tokens=8192,    thinking={"type": "enabled", "budget_tokens": 16384},    output_config={"effort": "low"},    messages=[{"role": "user", "content": "..."}],)
```

#### 何时尝试适应性思维

上述扩展思维路径`budget_tokens`适用于可预测的令牌使用情况。如果您的工作负载符合以下模式之一，请考虑尝试使用[自适应思维](https://platform.claude.com/docs/en/build-with-claude/adaptive-thinking)：

- 自主多步骤代理：编码代理，能够将需求转化为可运行的软件、数据分析管道和缺陷查找，其中模型可在多个步骤中独立运行。自适应思维使模型能够根据每个步骤调整其推理，从而在更长的路径上保持正确。对于这些工作负载，建议从`high`工作量开始。如果延迟或令牌使用量是主要问题，则应降低到`medium`。
- 计算机使用代理： Claude Sonnet 4.6 使用自适应模式在计算机使用评估中取得了同类最佳的准确率。
- 双模工作负载：简单任务和困难任务的混合，其中自适应算法会跳过对简单查询的思考，而对复杂查询进行深入推理。

运用适应性思维时，`medium`要评估`high`任务的投入程度。合适的投入程度取决于工作负载在质量、延迟和令牌使用量之间的权衡。

```Plain
client.messages.create(    model="claude-sonnet-4-6",    max_tokens=64000,    thinking={"type": "adaptive"},    output_config={"effort": "high"},    messages=[{"role": "user", "content": "..."}],)
```

