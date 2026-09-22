> **Annotated review: Foundational Concepts.** This independent review copy is not the official UA-AI2S course. Highlighting marks revised visible wording; **Removed** marks deleted text. Expand **Original wording / Why changed** to compare. There are 17 numbered changes on this page.
>
> For editorial review, not taking quizzes: annotations can draw attention to answer wording. Use the clean revision for uninterrupted reading.
>
> [Original snapshot](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-1%3A-Foundational-Concepts/fcc9835d10d30ab10d4502cc531cc6bd0ff5c47a) · [Clean revision](https://github.com/hagan/AI-Automation-and-Agents-v2/wiki/Module-1%3A-Foundational-Concepts/347488a71236231a8b7d144897641fbd933891c9) · [All A/B comparisons](https://github.com/hagan/AI-Automation-and-Agents-v2/wiki/Review-Preview) · [First change](#user-content-review-change-1)

## From Prompts to Pipelines: Thinking Like an Automation Designer.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/The_New_Frontier.png" width=900>

## Foundational Concepts for Module (~7 min)

Module 1 of AI Automation and Agents establishes the conceptual and practical foundation
for everything that follows in the course. Its title — From Prompts to Pipelines: Thinking Like
an Automation Designer — signals the module’s central cognitive shift: moving from viewing
AI as a conversational tool you prompt to viewing it as an autonomous agent you design
workflows for.

**Three critical takeaways define the module’s contribution to your professional
development:**

- AI agents are not chatbots. They perceive their environment, plan actions, use tools,
and observe outcomes across a structured loop — <a name="review-change-1"></a><mark>working toward a goal without a new instruction at every step, while pausing for human approval where the workflow requires it.</mark> <sup><a href="#user-content-review-note-1">Changed 1</a></sup> Understanding this distinction is a non-
negotiable prerequisite for all subsequent course modules.
- The automation landscape is a spectrum, not a binary choice. Three paradigms —
no-code, low-code, and code-first — address different user profiles, risk tolerances,
and organizational requirements. Exercising professional judgment about which
paradigm to select for a given workflow is a high-value skill.
- Your own professional practice is the course’s primary raw material. The Workflow
Audit Project you produce in this module is not a homework exercise — it is the
foundational portfolio artifact that every subsequent module will build upon. The
quality and specificity of your workflow documentation here determines the quality of
your subsequent applied work.

<a name="review-note-1"></a>
<details>
<summary>Changed 1: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>delegating nothing to chance and
nothing to the user once set in motion.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Qualifies the autonomy claim so it does not imply that agents never need human oversight.</p>
<p><strong>Review reference:</strong> <code>PUB-M1-IN-01-01</code></p>
<p><a href="#user-content-review-change-1">Back to changed passage</a></p>
</details>



By the end of this module, you will have completed your first hands-on AI agent interactions,
mapped three real workflows from your professional practice, assessed their automation
potential using a structured framework, and produced your first reflective self-assessment —
a metacognitive baseline you will revisit in Module 5 to observe your growth.

The sources assigned in Module 1 establish five interconnected conceptual
frameworks that serve as the analytical vocabulary for the entire course. Each framework
addresses a distinct dimension of the AI automation landscape: what agents are, how the tool
ecosystem is structured, what AI literacy requires of professionals, how to think computationally
about workflows, and what responsible deployment requires from the first day of practice.

### Chapter 1: Redefining Intelligence — What AI Agents Actually Are

#### i. Chapter 1 Lesson (~14 min)
<a name="review-change-2"></a><mark>People often confuse AI agents with chatbots, search engines, and rule-based scripts. That confusion can lead to unrealistic expectations and poor decisions about how to automate a task. This chapter explains the differences so you can choose suitable tools and decide where human oversight is needed.</mark> <sup><a href="#user-content-review-note-2">Changed 2</a></sup>

<a name="review-note-2"></a>
<details>
<summary>Changed 2: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>Public discourse around AI often confuses four structurally distinct entities: chatbots,
search engines, rule-based automation scripts, and AI agents. This is not a minor
terminological imprecision — it leads to fundamental errors in system design, risk assessment,
and organizational decision-making. Module 1 begins by resolving this confusion with analytical
precision.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Leads with the distinction learners need rather than a claim about the explanation’s precision.</p>
<p><strong>Review reference:</strong> <code>PUB-M1-CH1-01-01</code></p>
<p><a href="#user-content-review-change-2">Back to changed passage</a></p>
</details>



**THE FOUR-STAGE AGENT LOOP**

Wooldridge and Jennings (1995) — the foundational theoretical paper on intelligent agents —
define an agent as a computer system capable of autonomous action in an environment in
order to meet its design objectives. The critical word is 'autonomous': an agent acts without
continuous human direction. The LangChain Conceptual Guide operationalizes this definition in
contemporary practice through a four-stage agent loop:

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Four_Stage_Agent_Loop.png" width=800>

- **<a name="review-change-3"></a><mark>Perceive:</mark>** <mark>Reads the current environment state.</mark>
- **<mark>Plan:</mark>** <mark>Decides what action to take next.</mark>
- **<mark>Act:</mark>** <mark>Executes the chosen action via a tool call.</mark>
- **<mark>Observe:</mark>** <mark>Reads the tool output and updates state.</mark>

**<mark>Goal:</mark>** <mark>Check whether an invoice has already been paid.</mark>

- **<mark>Perceive:</mark>** <mark>Read the supplied invoice details.</mark>

- **<mark>Plan:</mark>** <mark>Decide to look for a matching payment.</mark>

- **<mark>Act:</mark>** <mark>Search the payment records using a tool.</mark>

- **<mark>Observe:</mark>** <mark>Read the result and use it to choose the next step.</mark> <sup><a href="#user-content-review-note-3">Changed 3</a></sup>

<a name="review-note-3"></a>
<details>
<summary>Changed 3: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Four_Stage_Agent_Loop.png" width="800"></p></blockquote>
<p><strong>Why changed</strong></p>
<p>Adds a worked example beside the existing diagram so learners can follow the agent loop in a concrete task.</p>
<p><strong>Review reference:</strong> <code>PUB-M1-CH1-02-01</code></p>
<p><a href="#user-content-review-change-3">Back to changed passage</a></p>
</details>




**FOUR PROPERTIES THAT DEFINE A TRUE AGENT (Wooldridge & Jennings, 1995)**

* **Autonomy:** The agent operates without continuous human direction. It makes decisions based
on its own internal state and goals, not external prompts at each step.
* **Reactivity:** The agent perceives its environment and responds to changes in that environment
in a timely fashion — it is not executing a fixed script.
* **Pro-activeness:** The agent does not merely react to stimuli; it exhibits goal-directed behavior,
taking initiative to achieve design objectives.
* **Social ability:** The agent can interact with other agents (and humans) using defined
communication protocols — essential for multi-agent systems introduced in Module 4.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Critical_Distinctions.png" width=800>

>[!NOTE]
> **WHY THIS MATTERS** <br>
> Every design decision in the course — from tool selection to memory architecture to
> responsible deployment — depends on whether you are working with a true agent or one of
> its lookalikes. Misclassifying a system as an 'agent' when it is a script leads to unrealistic
> expectations, inappropriate risk assessments, and flawed evaluation frameworks. Precision
> here is not pedantry; it is professional practice.

#### ii. Learning Resources

* [LangChain - What are Agents?](https://docs.langchain.com/oss/python/langchain/agents)
* Wooldridge, M., & Jennings, N. R. (1995). [Intelligent agents: Theory and practice](https://github.com/hagan/AI-Automation-and-Agents-v2/wiki/Module-1:-Intelligent-Agents-(book-summary)). The knowledge engineering review, 10(2), 115-152.
* [Video 1: "What are Agents?"](https://www.youtube.com/watch?v=F8NKVhkZZWI) - IBM Technology

[**👁️‍🗨️ Reading Guide Chapter 1 - Redefining Intelligence, what AI agents actually are**](https://github.com/hagan/AI-Automation-and-Agents-v2/wiki/Module-1.2-Addendum#reading-guide-1--chapter-1-redefining-intelligence--what-ai-agents-actually-are)

#### iii. [👁️‍🗨️ Chapter 1 Quiz](https://github.com/hagan/AI-Automation-and-Agents-v2/wiki/Module-1.2-Addendum#chapter-1-quiz--redefining-intelligence-what-ai-agents-actually-are)
***

### Chapter 2: The Automation Ecosystem — Three Paradigms, One Spectrum

#### i. Chapter 2 Lesson (~10 min)
<a name="review-change-4"></a><mark>Automation tools differ in how much technical skill they require and how much you can customize them. Choosing a tool that does not fit your workflow can waste time and money, put data at risk, or leave your team unable to maintain it.</mark> <sup><a href="#user-content-review-note-4">Changed 4</a></sup>

<a name="review-note-4"></a>
<details>
<summary>Changed 4: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>Automation tools exist on a spectrum defined by two axes: required user technical skill and system
flexibility. Understanding where each tool class sits on this spectrum — and why — is a core
professional competency. Choosing the wrong paradigm for an organizational workflow wastes
engineering resources, introduces data governance risks, or creates a system the team that built it
cannot maintain.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>States the practical comparison questions directly while preserving the automation-paradigm distinctions.</p>
<p><strong>Review reference:</strong> <code>PUB-M1-CH2-01-01</code></p>
<p><a href="#user-content-review-change-4">Back to changed passage</a></p>
</details>



### Three Automation Paradigms:
- No-code
- Low-code
- Code-first

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Automation_Tools.png" width=800>

**Two Critical Observations Emerge From The Comparison.** 

First, the paradigms are not hierarchically
ranked — no-code is not inferior to code-first; each is appropriate in different contexts. A seasoned
AI engineer who builds a no-code workflow for a repetitive administrative process is exercising
professional judgment, not laziness. 

Second, data governance is the most commonly
underweighted factor in paradigm selection. Organizations that move sensitive data
through no-code vendor servers without explicit data processing agreements may be in regulatory
violation, regardless of how elegant the workflow is.


#### ii. Learning Resources 

* Long, D., & Magerko, B. (2020, April). [What is AI literacy? Competencies and design considerations](https://dl.acm.org/doi/pdf/10.1145/3313831.3376727). In Proceedings of the 2020 CHI conference on human factors in computing systems (pp. 1-16).
* Ng, D. T. K., Leung, J. K. L., Chu, S. K. W., & Qiao, M. S. (2021). [Conceptualizing AI literacy: An exploratory review](https://www.sciencedirect.com/science/article/pii/S2666920X21000357). Computers and Education: Artificial Intelligence, 2, 100041.

[**👁️‍🗨️ Reading Guide Chapter 2 - Automation Landscape Overview**](https://github.com/hagan/AI-Automation-and-Agents-v2/wiki/Module-1.2-Addendum#reading-guide-4--chapter-2-the-automation-ecosystem--three-paradigms-one-spectrum)

#### iii. [👁️‍🗨️ Chapter 2 Quiz](https://github.com/hagan/AI-Automation-and-Agents-v2/wiki/Module-1.2-Addendum#chapter-2-quiz--the-automation-ecosystem-three-paradigms-one-spectrum)

***

### Chapter 3: AI Literacy as a New Professional Imperative

#### i Chapter 3 Lesson

Ng, Leung, Chu, and Qiao (2021) conducted an exploratory review of the AI literacy literature and
synthesized a four-pillar competency model that directly informs the design of this course.
Long and Magerko (2020) complement this with <a name="review-change-5"></a><mark>seventeen</mark> <sup><a href="#user-content-review-note-5">Changed 5</a></sup> specific AI literacy competencies,
organized into five families. Together, these frameworks articulate what it means to be literate in AI —
not merely to use AI tools, but to understand, evaluate, and create with them.

<a name="review-note-5"></a>
<details>
<summary>Changed 5: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>twenty-one</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Corrects the competency count to 17 so the lesson and guide match the cited framework.</p>
<p><strong>Review reference:</strong> <code>M1-CH3-01-T01</code></p>
<p><a href="#user-content-review-change-5">Back to changed passage</a></p>
</details>



<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Four_PIllars_AI_Literacy.png" width=800>

<a name="review-change-6"></a><mark>Long and Magerko (2020) describe AI literacy as more than knowing how to operate AI tools. It includes recognizing when a system uses AI and considering the ethical and social effects of its decisions. This course also asks you to explain AI concepts accurately to non-specialists. For example, you should be able to explain a tool’s limitations to a colleague before they rely on it. That is why the course develops technical implementation alongside communication and evidence-based reasoning.</mark> <sup><a href="#user-content-review-note-6">Changed 6</a></sup>

<a name="review-note-6"></a>
<details>
<summary>Changed 6: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>Long and Magerko (2020) add an important nuance: AI literacy is not merely technical proficiency with AI tools. It includes the capacity to recognize AI in deployed systems, understand the ethical and social implications of AI decisions, and communicate AI concepts accurately to non-specialist audiences. This breadth is why the course’s five general skills include both technical implementation and communication and evidence-based reasoning — professional AI literacy is a multi-domain competency, not a single technical credential.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Connects AI literacy to observable workplace decisions instead of repeating an abstract claim.</p>
<p><strong>Review reference:</strong> <code>M1-CH3-02-T01</code></p>
<p><a href="#user-content-review-change-6">Back to changed passage</a></p>
</details>



#### ii. Learning Resources

* Long, D., & Magerko, B. (2020, April). [What is AI literacy? Competencies and design considerations](https://dl.acm.org/doi/pdf/10.1145/3313831.3376727). In Proceedings of the 2020 CHI conference on human factors in computing systems (pp. 1-16).
* Ng, D. T. K., Leung, J. K. L., Chu, S. K. W., & Qiao, M. S. (2021). [Conceptualizing AI literacy: An exploratory review](https://www.sciencedirect.com/science/article/pii/S2666920X21000357). Computers and Education: Artificial Intelligence, 2, 100041.

[**👁️‍🗨️ Reading Guide Chapter 3 - AI Literacy**](https://github.com/hagan/AI-Automation-and-Agents-v2/wiki/Module-1.2-Addendum#reading-guide-3--chapter-3-ai-literacy-as-a-new-professional-imperative) - Ng et al. (2021): AI Literacy Framework

#### iii. [👁️‍🗨️ Chapter 3 Quiz](https://github.com/hagan/AI-Automation-and-Agents-v2/wiki/Module-1.2-Addendum#chapter-3-quiz--ai-literacy-as-a-new-professional-imperative)

***

### Chapter 4: Workflow Thinking as a Professional Competency

#### i. Chapter 4 Lesson

<a name="review-change-7"></a><mark>Jeannette Wing (2006) argues that computational thinking is a skill for everyone, like reading and arithmetic, not just for computer scientists. It includes breaking problems into smaller parts and identifying the details that matter to a solution. In this chapter, you will use the</mark> **<mark>Workflow Decomposition Framework</mark>** <mark>to map a work process. You will then use the</mark> **<mark>Two-Dimensional Automation Assessment</mark>** <mark>to consider which steps can follow clear rules and what could happen if they go wrong.</mark> <sup><a href="#user-content-review-note-7">Changed 7</a></sup>

<a name="review-note-7"></a>
<details>
<summary>Changed 7: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>Jeannette Wing's (2006) foundational essay on computational thinking argues that the ability to decompose problems, recognize patterns, and abstract processes into clear specifications is a fundamental intellectual skill, analogous to reading and arithmetic, rather than one specific to computer scientists. The following <strong>Workflow Decomposition Framework</strong> and <strong>Two-Dimensional Automation Assessment</strong> explains how one can systematically break down any multi-step professional process into its atomic components and assess it's potential for automation. (<strong>👁️‍🗨️ Removed reference to "Skill 1.2", rephrased sentence</strong>)</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Separates the rationale from the learner’s task and explains workflow decomposition in more concrete language.</p>
<p><strong>Review reference:</strong> <code>M1-CH4-01-T01</code></p>
<p><a href="#user-content-review-change-7">Back to changed passage</a></p>
</details>



**The Workflow Decomposition Framework**

<a name="review-change-8"></a><mark>Use these six components to map a workflow for automation: Trigger, Sequential Steps, Tools and Resources, Conditional Branches, Error Handling, and Output.</mark> <sup><a href="#user-content-review-note-8">Changed 8</a></sup>

<a name="review-note-8"></a>
<details>
<summary>Changed 8: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>Every workflow capable of automation can be completely specified by six components: Trigger, Sequential Steps, Tools and Resources, Conditional Branches, Error Handling, and Output.  (<strong>👁️‍🗨️ Introduced components, removed sentence The Workflow Mapping Template...</strong>)</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Presents the six components as a useful starting framework, not a complete specification for every possible workflow.</p>
<p><strong>Review reference:</strong> <code>M1-CH4-02-T01</code></p>
<p><a href="#user-content-review-change-8">Back to changed passage</a></p>
</details>



| <a name="review-change-9"></a><mark>Component</mark> | <mark>Definition</mark> | <mark>Why It Matters for Automation</mark> |
|---|---|---|
| <mark>Trigger</mark> | <mark>The specific event that starts the workflow, such as a received email, a scheduled time, a form submission, or a file upload.</mark> | <mark>An agent needs a clearly defined trigger. Otherwise, it may start at the wrong time or fail to start when needed.</mark> |
| <mark>Sequential Steps</mark> | <mark>The actions in a workflow, in order. Each step must be atomic (one distinct action) and unambiguous. The Workflow Audit Project requires at least four steps.</mark> | <mark>An agent needs a clear description of what to do at each step. Ambiguous instructions can lead it to take the wrong action.</mark> |
| <mark>Tools and Resources</mark> | <mark>The systems, files, APIs, and data sources used at each step. The names must be specific: for example, 'Google Sheets API', not 'spreadsheet'.</mark> | <mark>Specific system and resource names help the designer identify the tools and access an agent needs. A vague label such as "spreadsheet" leaves those requirements unclear.</mark> |
| <mark>Conditional Branches</mark> | <mark>Decision points where the workflow follows different paths depending on whether a condition is met. These branches use if/then logic.</mark> | <mark>Conditional branches specify which action an agent should take when a condition is met or not met. Missing branches can cause incorrect results without a warning.</mark> |
| <mark>Error Handling</mark> | <mark>The fallback logic that defines what happens when a step fails, returns unexpected output, or times out.</mark> | <mark>An agent used in day-to-day work needs a defined response to failures. Depending on the problem, it may retry a step or stop and alert a person.</mark> |
| <mark>Output</mark> | <mark>The workflow's final deliverable, with its file format, destination, recipient, and content type specified precisely.</mark> | <mark>An agent needs a clearly defined output and stopping rules (termination conditions). Without clear stopping rules, it may stop too soon or keep trying when it cannot complete the task.</mark> <sup><a href="#user-content-review-note-9">Changed 9</a></sup> |

<a name="review-note-9"></a>
<details>
<summary>Changed 9: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Workflow_Automation_Components.png" width="800"></p></blockquote>
<p><strong>Why changed</strong></p>
<p>Replaces an image-only table with selectable text and clearer component explanations. Possible failures are described as risks, not guaranteed outcomes. The separately reviewed cell wording is shown below.</p>

<details><summary>Reviewed table cell 1: M1-CH4-03-T01</summary>
<p><strong>Original wording</strong></p><blockquote><p>Agents cannot execute ambiguous instructions. Each step must be specifiable precisely enough to be delegated.</p></blockquote>
<p><strong>Revised wording</strong></p><blockquote><p>An agent needs a clear description of what to do at each step. Ambiguous instructions can lead it to take the wrong action.</p></blockquote>
<p><strong>Why changed</strong></p><p>Explains why clear steps matter without claiming that ambiguous instructions can never be executed.</p>
</details>

<details><summary>Reviewed table cell 2: M1-CH4-03-T02</summary>
<p><strong>Original wording</strong></p><blockquote><p>Tool identification directly maps to agent tool provisioning. Vague resource naming is a design error.</p></blockquote>
<p><strong>Revised wording</strong></p><blockquote><p>Specific system and resource names help the designer identify the tools and access an agent needs. A vague label such as "spreadsheet" leaves those requirements unclear.</p></blockquote>
<p><strong>Why changed</strong></p><p>Connects specific resource names to the tools and permissions the agent will need.</p>
</details>

<details><summary>Reviewed table cell 3: M1-CH4-03-T03</summary>
<p><strong>Original wording</strong></p><blockquote><p>Agents implement conditionals via routing logic. Undocumented branches produce agents that fail silently on edge cases.</p></blockquote>
<p><strong>Revised wording</strong></p><blockquote><p>Conditional branches specify which action an agent should take when a condition is met or not met. Missing branches can cause incorrect results without a warning.</p></blockquote>
<p><strong>Why changed</strong></p><p>Explains conditional branches and states missing-branch failures as a risk, not a certainty.</p>
</details>

<details><summary>Reviewed table cell 4: M1-CH4-03-T04</summary>
<p><strong>Original wording</strong></p><blockquote><p>Production agents must handle failures gracefully. Workflows without error handling are prototype-grade, not production-grade.</p></blockquote>
<p><strong>Revised wording</strong></p><blockquote><p>An agent used in day-to-day work needs a defined response to failures. Depending on the problem, it may retry a step or stop and alert a person.</p></blockquote>
<p><strong>Why changed</strong></p><p>Gives concrete failure responses rather than relying on prototype-versus-production labels.</p>
</details>

<details><summary>Reviewed table cell 5: M1-CH4-03-T05</summary>
<p><strong>Original wording</strong></p><blockquote><p>Agents need a concrete termination condition. Undefined outputs produce agents that run indefinitely or terminate prematurely.</p></blockquote>
<p><strong>Revised wording</strong></p><blockquote><p>An agent needs a clearly defined output and stopping rules (termination conditions). Without clear stopping rules, it may stop too soon or keep trying when it cannot complete the task.</p></blockquote>
<p><strong>Why changed</strong></p><p>Explains stopping rules and their purpose without guaranteeing a particular failure.</p>
</details>

<details><summary>Reviewed table cell 6: M1-CH4-03-T06</summary>
<p><strong>Original wording</strong></p><blockquote><p>The specific event that initiates the workflow — a received email, a scheduled time, a form submission, a file upload</p></blockquote>
<p><strong>Revised wording</strong></p><blockquote><p>The specific event that starts the workflow, such as a received email, a scheduled time, a form submission, or a file upload.</p></blockquote>
<p><strong>Why changed</strong></p><p>Defines a trigger directly and keeps the concrete examples.</p>
</details>

<details><summary>Reviewed table cell 7: M1-CH4-03-T07</summary>
<p><strong>Original wording</strong></p><blockquote><p>Agents must know exactly what starts them. Vague triggers produce agents that activate at the wrong time or not at all.</p></blockquote>
<p><strong>Revised wording</strong></p><blockquote><p>An agent needs a clearly defined trigger. Otherwise, it may start at the wrong time or fail to start when needed.</p></blockquote>
<p><strong>Why changed</strong></p><p>Explains why precise triggers matter without presenting incorrect activation as inevitable.</p>
</details>

<details><summary>Reviewed table cell 8: M1-CH4-03-T08</summary>
<p><strong>Original wording</strong></p><blockquote><p>The systems, files, APIs, and data sources touched at each step — named specifically (e.g., 'Google Sheets API', not 'spreadsheet')</p></blockquote>
<p><strong>Revised wording</strong></p><blockquote><p>The systems, files, APIs, and data sources used at each step. The names must be specific: for example, 'Google Sheets API', not 'spreadsheet'.</p></blockquote>
<p><strong>Why changed</strong></p><p>States the naming requirement separately from its example.</p>
</details>

<details><summary>Reviewed table cell 9: M1-CH4-03-T09</summary>
<p><strong>Original wording</strong></p><blockquote><p>Decision points where the workflow splits based on evaluated conditions — the if/then logic that real processes always contain</p></blockquote>
<p><strong>Revised wording</strong></p><blockquote><p>Decision points where the workflow follows different paths depending on whether a condition is met. These branches use if/then logic.</p></blockquote>
<p><strong>Why changed</strong></p><p>Explains branching without claiming every process must contain it.</p>
</details>

<details><summary>Reviewed table cell 10: M1-CH4-03-T10</summary>
<p><strong>Original wording</strong></p><blockquote><p>What happens when a step fails, returns unexpected output, or times out — the fallback logic</p></blockquote>
<p><strong>Revised wording</strong></p><blockquote><p>The fallback logic that defines what happens when a step fails, returns unexpected output, or times out.</p></blockquote>
<p><strong>Why changed</strong></p><p>Places the definition of fallback logic before the examples of failure.</p>
</details>

<details><summary>Reviewed table cell 11: M1-CH4-03-T11</summary>
<p><strong>Original wording</strong></p><blockquote><p>The final deliverable of the workflow — specified precisely (file format, destination, recipient, content type)</p></blockquote>
<p><strong>Revised wording</strong></p><blockquote><p>The workflow's final deliverable, with its file format, destination, recipient, and content type specified precisely.</p></blockquote>
<p><strong>Why changed</strong></p><p>States the output details directly rather than packing them into an aside.</p>
</details>

<details><summary>Reviewed table cell 12: M1-WA-03-T02</summary>
<p><strong>Original wording</strong></p><blockquote><p>The ordered set of actions the workflow executes — minimum four steps; each step must be atomic and non-ambiguous</p></blockquote>
<p><strong>Revised wording</strong></p><blockquote><p>The actions in a workflow, in order. Each step must be atomic (one distinct action) and unambiguous. The Workflow Audit Project requires at least four steps.</p></blockquote>
<p><strong>Why changed</strong></p><p>Defines atomic and unambiguous steps and labels the four-step minimum as an assignment requirement.</p>
</details>
<p><strong>Review reference:</strong> <code>M1-CH4-03-F01</code></p>
<p><a href="#user-content-review-change-9">Back to changed passage</a></p>
</details>



**The Two-Dimensional Automation Assessment Framework**

<a name="review-change-10"></a><mark>This framework assesses two independent dimensions of a workflow: how fully its steps can be specified as rules and how serious an error could be.</mark> <sup><a href="#user-content-review-note-10">Changed 10</a></sup>

<a name="review-note-10"></a>
<details>
<summary>Changed 10: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>The following automation assessment framework evaluates any workflow across two independent dimensions to produce a justified automation-potential score. (** 👁️‍🗨️ Removed reference to "Skill 1.3"**)</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Clarifies how the two ratings relate to the course’s assessment and combined score without introducing a new scoring system.</p>
<p><strong>Review reference:</strong> <code>M1-CH4-04-T01</code></p>
<p><a href="#user-content-review-change-10">Back to changed passage</a></p>
</details>



**Dimension 1 — Rule-Based Specification (1–5 scale)**

How fully can this workflow be specified as a set of rules that apply consistently, without human judgment, across all expected inputs?

- A score of 5 means every step has a deterministic rule.
- A score of 1 means every step requires human judgment that cannot be codified.
- Higher scores indicate higher automation potential.

**Dimension 2 — Consequence Severity of Errors (1–5 scale, inverse)**

If an automated step produces an incorrect output, how severe are the consequences?

- A score of 1 means errors are immediately visible, easily corrected, and costless (low severity = high automation potential).
- A score of 5 means errors are irreversible, legally significant, or harmful to people (high severity = lower automation potential regardless of rule-based specification).

**INTERPRETING THE OUTPUT**

<a name="review-change-11"></a><mark>The framework produces two ratings, which the project combines into an automation-potential score. A workflow can be highly rule-based and highly high-stakes. This combination does not rule out automation, but it mandates human-oversight checkpoints, extensive testing, and explicit approval gates before the agent takes any irreversible action.</mark> <sup><a href="#user-content-review-note-11">Changed 11</a></sup>

<a name="review-note-11"></a>
<details>
<summary>Changed 11: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>The framework produces a two-dimensional profile, not a single score. A workflow can be highly rule-based and highly high-stakes. This combination does not rule out automation, but it mandates human-oversight checkpoints, extensive testing, and explicit approval gates before the agent takes any irreversible action.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Clarifies how the two ratings relate to the course’s assessment and combined score without introducing a new scoring system.</p>
<p><strong>Review reference:</strong> <code>M1-CH4-04-T05</code></p>
<p><a href="#user-content-review-change-11">Back to changed passage</a></p>
</details>



**Shared vocabulary**

<a name="review-change-12"></a><mark>These terms will be used throughout the course:</mark>

- **<mark>Rule-based:</mark>** <mark>steps follow rules that specify what to do for the expected inputs.</mark>
- **<mark>High-stakes:</mark>** <mark>an error could have serious consequences.</mark>
- **<mark>Reversibility:</mark>** <mark>how easily an action or result can be undone or corrected.</mark>
- **<mark>Blast radius:</mark>** <mark>how far an error's effects could spread, including the people, records, and later steps affected.</mark> <sup><a href="#user-content-review-note-12">Changed 12</a></sup>

<a name="review-note-12"></a>
<details>
<summary>Changed 12: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>The vocabulary of this assessment — rule-based, high-stakes, reversibility, blast radius — will be used throughout the course.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Defines the named workflow terms where learners first need them, including reversibility and blast radius.</p>
<p><strong>Review reference:</strong> <code>M1-CH4-05-T01</code></p>
<p><a href="#user-content-review-change-12">Back to changed passage</a></p>
</details>



#### ii. Learning Resources

* Merrill, M. D. (2002). [First principles of instruction](https://link.springer.com/content/pdf/10.1007/bf02505024.pdf). Educational technology research and development, 50(3), 43-59 (**👁️‍🗨️ 👁️‍🗨️ 👁️‍🗨️ Remove this source - not related to course**)
* Wiggins, G. P., & McTighe, J. (2005). [Understanding by design](https://pdfs.semanticscholar.org/03e8/20730a873e7f44dbb1f64e4f047b9b321460.pdf). Ascd (**👁️‍🗨️ 👁️‍🗨️ 👁️‍🗨️ Remove this source - not related to course**)
* Wing, J. M. (2006). [Computational thinking](https://dl.acm.org/doi/pdf/10.1145/1118178.1118215). Communications of the ACM, 49(3), 33-35

[**👁️‍🗨️  Reading Guide Chapter 4 - Workflow thinking**](https://github.com/hagan/AI-Automation-and-Agents-v2/wiki/Module-1.2-Addendum#reading-guide-2--chapter-4-workflow-thinking-as-a-professional-competency) - Wooldridge & Jennings (1995): Intelligent Agents


#### iii. [👁️‍🗨️ Chapter 4 Quiz](https://github.com/hagan/AI-Automation-and-Agents-v2/wiki/Module-1.2-Addendum#chapter-4-quiz--workflow-thinking-as-a-professional-competency)

***

### Chapter 5: Responsible AI — From Principle to Practice, Starting Now

#### i. Chapter 5 Lesson

<a name="review-change-13"></a><mark>Module 1 treats responsible deployment as part of assessing a workflow for automation, not as a separate ethics topic. The consequence severity dimension asks how serious the harm could be if an automation makes an error. The NIST AI Risk Management Framework (2023) and the AI4People ethical principles (Floridi et al., 2018) provide the governance concepts and ethical principles we will use throughout the course.</mark> <sup><a href="#user-content-review-note-13">Changed 13</a></sup>

<a name="review-note-13"></a>
<details>
<summary>Changed 13: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>Module 1 introduces responsible deployment not as a separate ethics unit, but as an integral part of the automation assessment framework. The high-stakes dimension of the two-dimensional assessment is itself a risk management instrument. The NIST AI Risk Management Framework (2023) and the AI4People ethical principles (Floridi et al., 2018) provide the formal governance vocabulary the course will use throughout.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Introduces ethics, risk and governance through practical design decisions rather than stacked abstract descriptions.</p>
<p><strong>Review reference:</strong> <code>M1-CH5-01-T01</code></p>
<p><a href="#user-content-review-change-13">Back to changed passage</a></p>
</details>



**NIST AI RISK MANAGEMENT FRAMEWORK (2023)**

<a name="review-change-14"></a><mark>The NIST AI RMF 1.0 identifies four core functions for managing risk throughout an AI system's lifecycle: Govern, Map, Measure, and Manage. This module introduces Map: understanding where and how an AI system will be used, what risks it could create, and who could be affected. The Workflow Audit Project gives you practice with this work. You identify three workflows, assess their rule-based specification and consequence severity, and document what could happen if automation makes an error.</mark> <sup><a href="#user-content-review-note-14">Changed 14</a></sup>

<a name="review-note-14"></a>
<details>
<summary>Changed 14: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>The NIST AI RMF 1.0 identifies four core functions — Govern, Map, Measure, Manage — that organizations should enact across the AI system lifecycle. Module 1 introduces the Map function: identifying the context in which an AI system will operate, the risks it poses, and the stakeholders it affects. The Workflow Audit Project you complete in Module 1 is a foundational Map exercise: you identify three workflows, characterize their risk profiles, and document the consequences of automation errors.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains Map more concretely and distinguishes the introductory audit from a complete Map exercise.</p>
<p><strong>Review reference:</strong> <code>M1-CH5-02-T01</code></p>
<p><a href="#user-content-review-change-14">Back to changed passage</a></p>
</details>



>[!NOTE] 
> FOUNDATIONAL PRINCIPLE <br>
> 'The AI did it' is never a complete ethical or legal answer. When an AI agent takes an action
> — sends an email, modifies a file, charges a payment, contacts a person — a human being
> or organization is accountable for that action. The agent is a tool; the designer, deployer, and
> operator of that tool bear the accountability. This principle will be reinforced in every module
> and constitutes the foundational ethical commitment of the course.

Floridi et al.'s (2018) AI4People framework articulates five ethical principles for AI systems that
professional practitioners should be able to identify and apply: 
* beneficence (AI should benefit people), 
* non-maleficence (AI should not harm people), 
* autonomy (AI should preserve human agency), 
* justice (AI's benefits and risks should be equitably distributed), and 
* <a name="review-change-15"></a><mark>explicability (affected parties should be able to understand AI decisions and identify who is accountable for them).</mark> <sup><a href="#user-content-review-note-15">Changed 15</a></sup>

<a name="review-note-15"></a>
<details>
<summary>Changed 15: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><ul>
<li>explicability (AI decisions should be intelligible to affected parties).</li>
</ul></blockquote>
<p><strong>Why changed</strong></p>
<p>Includes accountability in explicability and explains the named design controls.</p>
<p><strong>Review reference:</strong> <code>M1-CH5-04-T01</code></p>
<p><a href="#user-content-review-change-15">Back to changed passage</a></p>
</details>



<a name="review-change-16"></a><mark>These principles guide design decisions for production AI systems. For example, requiring a person to approve an email before an agent sends it is an oversight mechanism that can help catch harmful errors. Other decisions concern error handling, permission scoping (limiting what the system can access or do), and audit logging (recording its actions for later review).</mark> <sup><a href="#user-content-review-note-16">Changed 16</a></sup>

<a name="review-note-16"></a>
<details>
<summary>Changed 16: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>These principles are not abstract values —
they translate directly into design decisions about oversight mechanisms, error handling,
permission scoping, and audit logging for production AI systems.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Includes accountability in explicability and explains the named design controls.</p>
<p><strong>Review reference:</strong> <code>M1-CH5-04-T02</code></p>
<p><a href="#user-content-review-change-16">Back to changed passage</a></p>
</details>





#### ii. Learning Resources

* <a name="review-change-17"></a><mark>Tabassi, E. (2023).</mark> [<mark>Artificial intelligence risk management framework (AI RMF 1.0)</mark>](https://doi.org/10.6028/NIST.AI.100-1) <mark>(NIST AI 100-1). National Institute of Standards and Technology.</mark> <sup><a href="#user-content-review-note-17">Changed 17</a></sup>
* Floridi, L., Cowls, J., Beltrametti, M., Chatila, R., Chazerand, P., Dignum, V., ... & Vayena, E. (2018). [AI4People—An ethical framework for a good AI society: Opportunities, risks, principles, and recommendations](https://link.springer.com/content/pdf/10.1007/s11023-018-9482-5.pdf). Minds and machines, 28(4), 689-707.

<a name="review-note-17"></a>
<details>
<summary>Changed 17: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><ul>
<li>AI, N. (2023). <a href="https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf?isid=enterprisehub_us&#x26;ikw=enterprisehub_us_lead%2Fhow-to-responsibly-use-ai-powered-hr-tools_textlink_https%3A%2F%2Fnvlpubs.nist.gov%2Fnistpubs%2Fai%2FNIST.AI.100-1.pdf">Artificial intelligence risk management framework (AI RMF 1.0)</a>. URL: <a href="https://nvlpubs">https://nvlpubs</a>. nist. gov/nistpubs/ai/nist. ai, 100-1.</li>
</ul></blockquote>
<p><strong>Why changed</strong></p>
<p>Repairs the author and citation formatting while preserving the formal NIST reference and DOI.</p>
<p><strong>Review reference:</strong> <code>M1-CH5-05-T01</code></p>
<p><a href="#user-content-review-change-17">Back to changed passage</a></p>
</details>



[**👁️‍🗨️ Reading Guide Chapter 5 - Responsible AI**](https://github.com/hagan/AI-Automation-and-Agents-v2/wiki/Module-1.2-Addendum#reading-guide-5--chapter-5-responsible-ai--from-principle-to-practice-starting-now)

#### iii. [👁️‍🗨️ Chapter 5 Quiz](https://github.com/hagan/AI-Automation-and-Agents-v2/wiki/Module-1.2-Addendum#chapter-5-quiz--responsible-ai-from-principle-to-practice-starting-now)

***

Created: 04/20/2026 (C. Lizarraga) <br>
Update: 07/21/2026 (M. Yung)







