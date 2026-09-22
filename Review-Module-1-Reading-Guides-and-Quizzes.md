> **Annotated review: Reading Guides and Quizzes.** This independent review copy is not the official UA-AI2S course. Highlighting marks revised visible wording; **Removed** marks deleted text. Expand **Original wording / Why changed** to compare. There are 158 numbered changes on this page.
>
> For editorial review, not taking quizzes: annotations can draw attention to answer wording. Use the clean revision for uninterrupted reading.
>
> [Original snapshot](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-1.2-Addendum/fcc9835d10d30ab10d4502cc531cc6bd0ff5c47a) · [Clean revision](https://github.com/hagan/AI-Automation-and-Agents-v2/wiki/Module-1.2-Addendum/347488a71236231a8b7d144897641fbd933891c9) · [All A/B comparisons](https://github.com/hagan/AI-Automation-and-Agents-v2/wiki/Review-Preview) · [First change](#user-content-review-change-1)

# A: Module 1.2 Reading Guides
## From Prompts to Pipelines: Thinking Like an Automation Designer

These reading guides are designed to accompany the assigned sources for each chapter of Module 1. Work through the guiding questions as you read — they focus your attention on the concepts the chapter lesson and quizzes will assess.

---

## Reading Guide 1 — Chapter 1: Redefining Intelligence — What AI Agents Actually Are

**Sources covered:**
- Wooldridge, M., & Jennings, N. R. (1995). Intelligent agents: Theory and practice. *The Knowledge Engineering Review, 10*(2), 115–152.
- LangChain Conceptual Guide: What are Agents?
- Video: "What are Agents?" — IBM Technology

**Estimated study time:** ~40 minutes (readings) + ~15 minutes (video)

**Chapter connection:** These three sources together bridge the foundational theoretical definition of an agent (Wooldridge & Jennings) with its contemporary engineering implementation (LangChain) and a practitioner-accessible overview (IBM video). <a name="review-change-1"></a><mark>First, find the paper’s definition of weak agency and its four properties. Use the Key Terms table as you read. Then identify those properties in the LangChain example.</mark> <sup><a href="#user-content-review-note-1">Changed 1</a></sup>

<a name="review-note-1"></a>
<details>
<summary>Changed 1: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>Read them in the order listed: theory first, then practice.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Gives learners a manageable first reading task and points them to the key-term support.</p>
<p><strong>Review reference:</strong> <code>PUB-M1-RG1-01-01</code></p>
<p><a href="#user-content-review-change-1">Back to changed passage</a></p>
</details>



---

### Overview

Wooldridge and Jennings (1995) is the canonical theoretical treatment of intelligent agents. Written before the modern deep-learning era, it nonetheless defines properties — autonomy, reactivity, pro-activeness, and social ability — that remain the standard analytical vocabulary for evaluating whether a system qualifies as a "true" agent. The LangChain Conceptual Guide operationalizes these properties for contemporary LLM-based agent systems, grounding them in the four-stage agent loop (perceive → plan → act → observe) that every automation framework in this course implements. The IBM Technology video serves as a visual synthesis of both sources, suitable for review after reading.

---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **Intelligent agent** | A computer system capable of autonomous action in an environment to meet its design objectives (Wooldridge & Jennings, 1995) |
| **Autonomy** | The agent operates without continuous human direction, making decisions from its own internal state |
| **Reactivity** | The agent perceives its environment and responds to changes in a timely fashion — it is not executing a fixed script |
| **Pro-activeness** | The agent exhibits goal-directed behavior, taking initiative rather than merely reacting to stimuli |
| **Social ability** | The agent can interact with other agents and humans using defined communication protocols |
| **Agent loop** | The four-stage cycle: Perceive → Plan → Act → Observe, which underlies every automated agent system |
| **ReAct pattern** | Reasoning and Acting — a prompting pattern in which the agent alternates between Thought, Action, and Observation steps |
| **Tool** | An external capability (API, database query, file operation) that an agent can invoke during the Act stage |
| **Environment** | The external context an agent perceives and acts upon — includes files, databases, APIs, and other agents |
| **BDI model** | Beliefs–Desires–Intentions — a theoretical model for reasoning about agent internal states (Wooldridge & Jennings) |

---

### Guiding Questions

**Section A — Wooldridge & Jennings (1995)**

1. Wooldridge and Jennings distinguish between a "weak notion" and a "strong notion" of agency. What additional properties characterize the strong notion, and why does the course adopt the weak notion as its working definition?

2. The paper defines reactivity as responding to changes "in a timely fashion." Why is the phrase "in a timely fashion" analytically significant? What would distinguish a reactive agent from one that is simply reading from a static input?

3. Pro-activeness requires that the agent take initiative to meet its design objectives, not merely respond to stimuli. Identify one scenario in an organizational workflow where this distinction would matter practically.

4. Social ability is defined as the capacity to interact using "agent communication languages." Why does this property become especially important in multi-agent systems (a topic introduced in Module 4)?

5. The authors argue that the term "agent" is overloaded — applied to systems that do not meet all four weak-notion properties. Identify two examples of systems that are commonly called "agents" in commercial contexts but would fail Wooldridge and Jennings' weak-notion criteria.

**Section B — LangChain Conceptual Guide: What are Agents?**

6. The LangChain guide describes the agent loop as: Perceive → Plan → Act → Observe. <a name="review-change-2"></a><mark>For each of the four agent properties, explain whether the invoice example demonstrates it. Point to the stage or stages that support your answer. If a property is not shown, describe what additional behavior would demonstrate it.</mark> <sup><a href="#user-content-review-note-2">Changed 2</a></sup>

7. In the LangChain framework, what distinguishes a "tool call" from an ordinary function call in a conventional program? What property of the agent determines when and whether a tool is invoked?

8. The Conceptual Guide describes the LLM as the "reasoning engine" of the agent. What specific capability of the LLM enables the Plan stage of the loop? What does this imply about the role of prompt design in agent behavior?

9. The ReAct pattern structures agent reasoning as alternating Thought → Action → Observation cycles. What would happen if the Observation stage were omitted — that is, if the agent acted but received no feedback on the result?

<a name="review-note-2"></a>
<details>
<summary>Changed 2: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>Map each stage onto one of Wooldridge and Jennings' four agent properties. Where does the mapping break down or require nuance?</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Lets learners identify evidence across stages without assuming a one-to-one match between properties and loop stages.</p>
<p><strong>Review reference:</strong> <code>PUB-M1-RG1-02-01</code></p>
<p><a href="#user-content-review-change-2">Back to changed passage</a></p>
</details>



**Section C — IBM Technology Video: "What are Agents?"**

10. <a name="review-change-3"></a><mark>Compare the video’s explanation of agents with the four properties described by Wooldridge and Jennings. Identify one point of agreement and one important difference. Explain whether that difference changes what someone should expect an agent to do. Cite the paper and a specific moment in the video.</mark> <sup><a href="#user-content-review-note-3">Changed 3</a></sup>

11. The video distinguishes agents from chatbots and from APIs. Summarize the video's explanation of each distinction in one sentence each. Then evaluate: are these distinctions sufficient for a professional making architectural decisions, or do they omit critical nuance?

<a name="review-note-3"></a>
<details>
<summary>Changed 3: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>After watching the video, identify one concept from Wooldridge &#x26; Jennings that the video explains accurately and one concept it simplifies in a way that could mislead a practitioner. Justify your assessment by citing the original paper.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Asks learners to distinguish agreement, differences in scope and possible inaccuracies using evidence from both sources.</p>
<p><strong>Review reference:</strong> <code>PUB-M1-RG1-03-01</code></p>
<p><a href="#user-content-review-change-3">Back to changed passage</a></p>
</details>



---

### Critical Thinking Prompts

- The agent loop (perceive → plan → act → observe) is structurally similar to the Plan-Do-Check-Act (PDCA) cycle used in organizational quality management. What does this structural parallel suggest about the generalizability of agent-based thinking beyond AI systems?

- A large language model without tool access cannot take actions in the world — it can only produce text. What does this imply about the relationship between LLMs and agents? Is a standalone LLM an agent by Wooldridge and Jennings' definition?

---

## Reading Guide 2 — Chapter 4: Workflow Thinking as a Professional Competency

> **<a name="review-change-4"></a><mark>Note on sequence:</mark>** <mark>Reading Guide 2 accompanies Chapter 4. It brings together Wing's (2006) essay on computational thinking and a focused re-read of Wooldridge & Jennings (1995), also used in Chapter 1. The guide connects these readings to workflow decomposition in the Workflow Audit Project.</mark> <sup><a href="#user-content-review-note-4">Changed 4</a></sup>

<a name="review-note-4"></a>
<details>
<summary>Changed 4: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p><strong>Note on sequence:</strong> Reading Guide 2 accompanies Chapter 4 content because its primary source — Wooldridge &#x26; Jennings (1995) — is shared with Chapter 1. Reading Guide 2 focuses on how that foundational theory connects to workflow decomposition and computational thinking, which are the analytical tools you will apply in the Workflow Audit Project.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains the connection to workflow mapping directly and distinguishes the course’s application from the source authors’ frameworks.</p>
<p><strong>Review reference:</strong> <code>M1-RG4-01-T01</code></p>
<p><a href="#user-content-review-change-4">Back to changed passage</a></p>
</details>



**Sources covered:**
- Wing, J. M. (2006). Computational thinking. *Communications of the ACM, 49*(3), 33–35.
- Wooldridge, M., & Jennings, N. R. (1995). *(Re-read: Sections on agent environment and agent architecture)* — Reading 2

**Estimated study time:** ~20 minutes (Wing) + ~20 minutes (targeted Wooldridge & Jennings re-read)

**<a name="review-change-5"></a><mark>Chapter connection:</mark>** <mark>Wing's essay explains why computational thinking is useful beyond programming. This chapter applies that idea to workflow decomposition. Wooldridge & Jennings describe agents that perceive and act in an environment. The course connects those ideas to workflow triggers (what starts a process) and outputs (what it produces).</mark> <sup><a href="#user-content-review-note-5">Changed 5</a></sup>

<a name="review-note-5"></a>
<details>
<summary>Changed 5: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p><strong>Chapter connection:</strong> Wing's essay provides the intellectual foundation for why systematic workflow decomposition is a generalizable cognitive skill, not merely a software engineering technique. The targeted Wooldridge &#x26; Jennings re-read anchors the theoretical notion of agent environment to the practical concept of workflow trigger and output.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains the connection to workflow mapping directly and distinguishes the course’s application from the source authors’ frameworks.</p>
<p><strong>Review reference:</strong> <code>M1-RG4-01-T02</code></p>
<p><a href="#user-content-review-change-5">Back to changed passage</a></p>
</details>



---

### Overview

<a name="review-change-6"></a><mark>The Workflow Decomposition Framework applies computational thinking to familiar work. Mapping a workflow involves breaking it into steps, finding patterns that can become reusable rules, and choosing which details to include. For example, an invoice workflow map describes how invoices arrive, how duplicates are checked, and what information goes to accounting. The framework is this course's application of ideas from Wing (2006) and Wooldridge & Jennings (1995).</mark> <sup><a href="#user-content-review-note-6">Changed 6</a></sup>

<a name="review-note-6"></a>
<details>
<summary>Changed 6: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>Jeannette Wing's 2006 essay is one of the most cited papers in computing education, arguing that computational thinking — decomposing problems, recognizing patterns, and abstracting processes into clear specifications — is a fundamental intellectual skill applicable well beyond programming. The essay's central claim directly motivates the Workflow Decomposition Framework used in Module 1: if you can specify a workflow with sufficient precision that another agent (human or AI) could execute it without ambiguity, you have demonstrated computational thinking. The Wooldridge &#x26; Jennings re-read focuses on agent environment structure, which maps directly onto the "trigger" and "output" fields of the Workflow Mapping Template.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains the connection to workflow mapping directly and distinguishes the course’s application from the source authors’ frameworks.</p>
<p><strong>Review reference:</strong> <code>M1-RG4-01-T03</code></p>
<p><a href="#user-content-review-change-6">Back to changed passage</a></p>
</details>



---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **<a name="review-change-7"></a><mark>Computational thinking</mark>** | <mark>Using ideas from computer science to solve problems, design systems, and understand human behavior (Wing, 2006). In this course, that includes breaking workflows into steps and deciding which details to include.</mark> <sup><a href="#user-content-review-note-7">Changed 7</a></sup> |
| **<a name="review-change-8"></a><mark>Decomposition</mark>** | <mark>Breaking a complex process into smaller steps that can be described separately.</mark> <sup><a href="#user-content-review-note-8">Changed 8</a></sup> |
| **<a name="review-change-9"></a><mark>Abstraction</mark>** | <mark>Leaving out irrelevant details to focus on the essential structure of a problem.</mark> <sup><a href="#user-content-review-note-9">Changed 9</a></sup> |
| **<a name="review-change-10"></a><mark>Pattern recognition</mark>** | <mark>Identifying similarities across problems so you can develop reusable rules. For example, different forms may all need a check that every required field is filled in.</mark> <sup><a href="#user-content-review-note-10">Changed 10</a></sup> |
| **<a name="review-change-11"></a><mark>Trigger</mark>** | <mark>The event or condition that starts a workflow, such as a form submission or a scheduled time.</mark> <sup><a href="#user-content-review-note-11">Changed 11</a></sup> |
| **<a name="review-change-12"></a><mark>Conditional branch</mark>** | <mark>A point where the next action depends on a condition: for example, if a form is incomplete, return it; otherwise, send it for review.</mark> <sup><a href="#user-content-review-note-12">Changed 12</a></sup> |
| **Blast radius** | The scope of downstream consequences if an automated step produces an incorrect output |
| **<a name="review-change-13"></a><mark>Rule-based specification</mark>** | <mark>A description of rules that specify what to do for each expected input or condition. These rules are deterministic: given the same inputs, they specify the same action.</mark> <sup><a href="#user-content-review-note-13">Changed 13</a></sup> |
| **Reversibility** | The degree to which the output of a workflow step can be undone or corrected after execution |
| **<a name="review-change-14"></a><mark>Automation potential</mark>** | <mark>A workflow's suitability for automation, assessed using its rule-based specification score and consequence severity score.</mark> <sup><a href="#user-content-review-note-14">Changed 14</a></sup> |

<a name="review-note-7"></a>
<details>
<summary>Changed 7: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>| <strong>Computational thinking</strong> | The thought processes involved in formulating problems and their solutions so that the solutions are representable in a form that can be effectively carried out by an information-processing agent (Wing, 2006) |</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Separates wording from Wing’s 2006 essay from later definitions and course-authored comparisons.</p>
<p><strong>Review reference:</strong> <code>M1-RG4-02-T01</code></p>
<p><a href="#user-content-review-change-7">Back to changed passage</a></p>
</details>

<a name="review-note-8"></a>
<details>
<summary>Changed 8: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>| <strong>Decomposition</strong> | Breaking a complex process into smaller, independently specifiable steps |</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Uses concrete definitions and examples without imposing a one-to-one mapping onto the agent loop.</p>
<p><strong>Review reference:</strong> <code>M1-RG4-03-T01</code></p>
<p><a href="#user-content-review-change-8">Back to changed passage</a></p>
</details>

<a name="review-note-9"></a>
<details>
<summary>Changed 9: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>| <strong>Abstraction</strong> | Suppressing irrelevant detail to expose the essential structure of a problem |</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Uses concrete definitions and examples without imposing a one-to-one mapping onto the agent loop.</p>
<p><strong>Review reference:</strong> <code>M1-RG4-03-T02</code></p>
<p><a href="#user-content-review-change-9">Back to changed passage</a></p>
</details>

<a name="review-note-10"></a>
<details>
<summary>Changed 10: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>| <strong>Pattern recognition</strong> | Identifying recurring structures across problem instances that can be generalized into reusable rules |</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Uses concrete definitions and examples without imposing a one-to-one mapping onto the agent loop.</p>
<p><strong>Review reference:</strong> <code>M1-RG4-03-T03</code></p>
<p><a href="#user-content-review-change-10">Back to changed passage</a></p>
</details>

<a name="review-note-11"></a>
<details>
<summary>Changed 11: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>| <strong>Trigger</strong> | The event or condition that initiates a workflow — maps to the agent's initial Perceive stage |</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Uses concrete definitions and examples without imposing a one-to-one mapping onto the agent loop.</p>
<p><strong>Review reference:</strong> <code>M1-RG4-03-T04</code></p>
<p><a href="#user-content-review-change-11">Back to changed passage</a></p>
</details>

<a name="review-note-12"></a>
<details>
<summary>Changed 12: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>| <strong>Conditional branch</strong> | A workflow step where the next action depends on the evaluation of a condition — maps to the Plan stage |</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Uses concrete definitions and examples without imposing a one-to-one mapping onto the agent loop.</p>
<p><strong>Review reference:</strong> <code>M1-RG4-03-T05</code></p>
<p><a href="#user-content-review-change-12">Back to changed passage</a></p>
</details>

<a name="review-note-13"></a>
<details>
<summary>Changed 13: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>| <strong>Rule-based specification</strong> | A workflow step that can be executed by applying a deterministic rule consistently across all inputs |</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Uses concrete definitions and examples without imposing a one-to-one mapping onto the agent loop.</p>
<p><strong>Review reference:</strong> <code>M1-RG4-03-T06</code></p>
<p><a href="#user-content-review-change-13">Back to changed passage</a></p>
</details>

<a name="review-note-14"></a>
<details>
<summary>Changed 14: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>| <strong>Automation potential</strong> | A two-dimensional assessment of how fully a workflow can be automated given its rule-based specification score and consequence severity score |</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Clarifies how the two ratings relate to the course’s assessment and combined score without introducing a new scoring system.</p>
<p><strong>Review reference:</strong> <code>M1-CH4-04-T11</code></p>
<p><a href="#user-content-review-change-14">Back to changed passage</a></p>
</details>



---

### Guiding Questions

**Section A — Wing (2006): Computational Thinking**

1. <a name="review-change-15"></a><mark>In a later definition, Cuny, Snyder, and Wing describe computational thinking as "the thought processes involved in formulating problems and their solutions so that the solutions are represented in a form that can be effectively carried out by an information-processing agent" (as cited in</mark> [<mark>Wing, 2010, p. 1</mark>](https://www.cs.cmu.edu/~CompThink/resources/TheLinkWing.pdf)<mark>). Why is the phrase "information-processing agent" significant for this course? What does it imply about the relationship between workflow documentation and agent design?</mark> <sup><a href="#user-content-review-note-15">Changed 15</a></sup>

2. <a name="review-change-16"></a><mark>Wing argues that computational thinking is "a fundamental skill for everyone, not just for computer scientists." What specific habits of mind does she claim constitute computational thinking? Identify three of them and explain how each applies to the task of documenting a professional workflow.</mark> <sup><a href="#user-content-review-note-16">Changed 16</a></sup>

3. <a name="review-change-17"></a><mark>Wing (2006) discusses using abstraction to manage complexity. What is the difference between appropriate abstraction and inappropriate simplification? Give one example of inappropriate simplification in a workflow specification and one example of appropriate abstraction.</mark> <sup><a href="#user-content-review-note-17">Changed 17</a></sup>

4. <a name="review-change-18"></a><mark>The essay was written in 2006, before modern LLMs. Which of Wing's claims about computational thinking appear most durable in an era where LLMs can generate code and automate reasoning tasks? Which claims, if any, require revision in light of current AI capabilities? Consider the reliability of the LLM's output and the human judgment needed to use it.</mark> <sup><a href="#user-content-review-note-18">Changed 18</a></sup>

5. <a name="review-change-19"></a><mark>Wing states that computational thinking involves "thinking recursively." A recursive process calls itself to handle a smaller version of the same task. For example, a process can list a folder's files, call itself for each subfolder, and combine the results. For a folder with no subfolders, it returns that folder's file list without another call. This is the</mark> **<mark>base case</mark>**<mark>. What would a recursive workflow structure look like, and what challenges would it pose for the Workflow Decomposition Framework used in Module 1? Consider how to represent the self-calls and the base case.</mark> <sup><a href="#user-content-review-note-19">Changed 19</a></sup>

<a name="review-note-15"></a>
<details>
<summary>Changed 15: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><ol>
<li>Wing defines computational thinking as "the thought processes involved in formulating problems and their solutions so that the solutions are representable in a form that can be effectively carried out by an information-processing agent." Why is the phrase "information-processing agent" significant for this course? What does it imply about the relationship between workflow documentation and agent design?</li>
</ol></blockquote>
<p><strong>Why changed</strong></p>
<p>Separates wording from Wing’s 2006 essay from later definitions and course-authored comparisons.</p>
<p><strong>Review reference:</strong> <code>M1-RG4-02-T02</code></p>
<p><a href="#user-content-review-change-15">Back to changed passage</a></p>
</details>

<a name="review-note-16"></a>
<details>
<summary>Changed 16: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><ol start="2">
<li>Wing argues that computational thinking is "a fundamental skill for everyone, not just computer scientists." What specific habits of mind does she claim constitute computational thinking? Identify three of them and explain how each applies to the task of documenting a professional workflow.</li>
</ol></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains why workflow documentation helps without promising dramatic improvement or inevitable failure without it. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-05-T01</code></p>
<p><a href="#user-content-review-change-16">Back to changed passage</a></p>
</details>

<a name="review-note-17"></a>
<details>
<summary>Changed 17: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><ol start="3">
<li>Wing distinguishes abstraction — "the one skill that makes computer scientists tick" — from simplification. What is the difference? Give one example of inappropriate simplification in a workflow specification and one example of appropriate abstraction.</li>
</ol></blockquote>
<p><strong>Why changed</strong></p>
<p>Separates wording from Wing’s 2006 essay from later definitions and course-authored comparisons.</p>
<p><strong>Review reference:</strong> <code>M1-RG4-02-T03</code></p>
<p><a href="#user-content-review-change-17">Back to changed passage</a></p>
</details>

<a name="review-note-18"></a>
<details>
<summary>Changed 18: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><ol start="4">
<li>The essay was written in 2006, before modern LLMs. Which of Wing's claims about computational thinking appear most durable in an era where LLMs can generate code and automate reasoning tasks? Which claims require revision in light of current AI capabilities?</li>
</ol></blockquote>
<p><strong>Why changed</strong></p>
<p>Provides reliability and human-judgment criteria for assessing what current AI capabilities do or do not change.</p>
<p><strong>Review reference:</strong> <code>M1-RG4-04-T01</code></p>
<p><a href="#user-content-review-change-18">Back to changed passage</a></p>
</details>

<a name="review-note-19"></a>
<details>
<summary>Changed 19: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><ol start="5">
<li>Wing states that computational thinking involves "thinking recursively." What would a recursive workflow structure look like, and what challenges would it pose for the Workflow Decomposition Framework used in Module 1?</li>
</ol></blockquote>
<p><strong>Why changed</strong></p>
<p>Distinguishes recursion from an ordinary feedback loop and gives a self-call/base-case example before asking learners to apply the term. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-04-T01</code></p>
<p><a href="#user-content-review-change-19">Back to changed passage</a></p>
</details>



**Section B — Wooldridge & Jennings (1995): Agent Environment (re-read)**

6. Wooldridge and Jennings classify agent environments along four dimensions: accessible vs. inaccessible, deterministic vs. non-deterministic, episodic vs. non-episodic, and static vs. dynamic. Map each dimension onto a property of a professional workflow. Which dimension most directly determines whether a workflow is rule-based in the Module 1 two-dimensional assessment?

7. The paper argues that the hardest environments for agents are those that are inaccessible, non-deterministic, non-episodic, and dynamic simultaneously. Identify one professional workflow that exhibits all four properties and explain why it would score low on the rule-based dimension of the two-dimensional assessment.

8. <a name="review-change-20"></a><mark>Wooldridge and Jennings (1995) describe agents perceiving and responding to their environment. In this course's Workflow Mapping Template, the "trigger" field identifies the event or condition that starts a workflow. Why is it important to specify the trigger precisely rather than loosely? What happens to automation reliability if the trigger condition is ambiguous?</mark> <sup><a href="#user-content-review-note-20">Changed 20</a></sup>

<a name="review-note-20"></a>
<details>
<summary>Changed 20: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><ol start="8">
<li>The "trigger" field of the Workflow Mapping Template corresponds to what Wooldridge and Jennings call the agent's initial perception of its environment. Why is it important to specify the trigger precisely rather than loosely? What happens to automation reliability if the trigger condition is ambiguous?</li>
</ol></blockquote>
<p><strong>Why changed</strong></p>
<p>Connects the source’s perception-and-response discussion to the course’s trigger field without attributing the template itself to the paper.</p>
<p><strong>Review reference:</strong> <code>M1-RG4-05-T04</code></p>
<p><a href="#user-content-review-change-20">Back to changed passage</a></p>
</details>



---

### Critical Thinking Prompts

- <a name="review-change-21"></a><mark>The Workflow Audit Project requires a workflow map that someone unfamiliar with your job can follow to produce the same output without asking for clarification. How does this requirement relate to Wing's concept of abstraction? What level of abstraction is too high, and what level is too low? Consider which details are needed to carry out the workflow and check its output, and which do not affect the result.</mark> <sup><a href="#user-content-review-note-21">Changed 21</a></sup>

- <a name="review-change-22"></a><mark>Wing (2006) describes computational thinking as a way to solve problems, not just to program computers. What does this imply about the order in which a professional should approach a new automation project? What should come before the first tool is touched?</mark> <sup><a href="#user-content-review-note-22">Changed 22</a></sup>

<a name="review-note-21"></a>
<details>
<summary>Changed 21: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><ul>
<li>The Workflow Decomposition Framework requires that a workflow be specified so completely that "another person who has never done your job could follow your workflow map as a procedure and produce the same output without asking a single clarifying question." How does this requirement relate to Wing's concept of abstraction? What level of abstraction is too high, and what level is too low?</li>
</ul></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the prompt’s reasoning task clearer while preserving the assignment’s procedural specificity requirement and distinguishing course guidance from source claims.</p>
<p><strong>Review reference:</strong> <code>M1-RG4-06-T01</code></p>
<p><a href="#user-content-review-change-21">Back to changed passage</a></p>
</details>

<a name="review-note-22"></a>
<details>
<summary>Changed 22: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><ul>
<li>Wing argues that computational thinking precedes and enables automation. If this is true, what does it imply about the order in which a professional should approach a new automation project? What should come before the first tool is touched?</li>
</ul></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the prompt’s reasoning task clearer while preserving the assignment’s procedural specificity requirement and distinguishing course guidance from source claims.</p>
<p><strong>Review reference:</strong> <code>M1-RG4-06-T02</code></p>
<p><a href="#user-content-review-change-22">Back to changed passage</a></p>
</details>



---

## Reading Guide 3 — Chapter 3: AI Literacy as a New Professional Imperative

**Sources covered:**
- Ng, D. T. K., Leung, J. K. L., Chu, S. K. W., & Qiao, M. S. (2021). Conceptualizing AI literacy: An exploratory review. *Computers and Education: Artificial Intelligence, 2*, 100041.
- Long, D., & Magerko, B. (2020, April). What is AI literacy? Competencies and design considerations. *Proceedings of the 2020 CHI Conference on Human Factors in Computing Systems* (pp. 1–16).

**Estimated study time:** ~35 minutes (Ng et al.) + ~30 minutes (Long & Magerko)

**Chapter connection:** These two papers together construct the professional competency model that underlies this course's learning objectives. Ng et al. (2021) provides the four-pillar framework; Long and Magerko (2020) provides the <a name="review-change-23"></a><mark>17-competency taxonomy</mark> <sup><a href="#user-content-review-note-23">Changed 23</a></sup>. Both papers inform the course's argument that AI literacy is a multi-domain professional imperative, not a purely technical credential.

<a name="review-note-23"></a>
<details>
<summary>Changed 23: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>21-competency taxonomy</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Corrects the competency count to 17 so the lesson and guide match the cited framework.</p>
<p><strong>Review reference:</strong> <code>M1-CH3-01-T02</code></p>
<p><a href="#user-content-review-change-23">Back to changed passage</a></p>
</details>



---

### Overview

Ng et al. (2021) conducted a systematic review of the AI literacy literature and synthesized a four-pillar model: (1) Know and understand AI, (2) Use and apply AI, (3) Evaluate and create AI, and (4) AI ethics. <a name="review-change-24"></a><mark>Ng et al. connect the first three aspects to Bloom’s taxonomy, a framework for describing levels of thinking. In this course, ethical questions should guide learning and practice from the start.</mark> <sup><a href="#user-content-review-note-24">Changed 24</a></sup> Long and Magerko (2020) complement this with <a name="review-change-25"></a><mark>seventeen</mark> <sup><a href="#user-content-review-note-25">Changed 25</a></sup> specific competencies organized into five families, grounded in empirical research and design practice. Together, these frameworks answer the question: what does it mean to be professionally literate in AI, as distinct from merely being able to use AI tools?

<a name="review-note-24"></a>
<details>
<summary>Changed 24: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>This hierarchical structure — from foundational knowledge to ethical practice — maps directly onto the five-module arc of this course.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains how the literacy areas relate without turning them into a required four-step ladder.</p>
<p><strong>Review reference:</strong> <code>M1-RG3-01-T01</code></p>
<p><a href="#user-content-review-change-24">Back to changed passage</a></p>
</details>

<a name="review-note-25"></a>
<details>
<summary>Changed 25: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>twenty-one</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Corrects the competency count to 17 so the lesson and guide match the cited framework.</p>
<p><strong>Review reference:</strong> <code>M1-CH3-01-T03</code></p>
<p><a href="#user-content-review-change-25">Back to changed passage</a></p>
</details>



---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **AI literacy** | A set of competencies that enables individuals to critically evaluate AI technologies, communicate and collaborate with AI, and use AI as a tool online, at home, and in the workplace (Long & Magerko, 2020) |
| **Four-pillar model** | <a name="review-change-26"></a><mark>Ng et al.’s four aspects: Know & Understand AI -> Use & Apply AI -> Evaluate & Create AI. AI Ethics applies throughout.</mark> <sup><a href="#user-content-review-note-26">Changed 26</a></sup> |
| **Competency family** | <a name="review-change-27"></a><mark>A group of related competencies. Long & Magerko organize their framework around five themes: What is AI?; What can AI do?; How does AI work?; How should AI be used?; How do people perceive AI?</mark> <sup><a href="#user-content-review-note-27">Changed 27</a></sup> |
| **Critical thinking about AI** | The capacity to evaluate AI systems' outputs, limitations, and societal impacts — not merely to operate them |
| **Algorithmic bias** | Systematic error in AI output that arises from biased training data, flawed design choices, or non-representative evaluation |
| **Explainability** | The degree to which an AI system's decisions can be understood and communicated to affected stakeholders |
| **Human-AI collaboration** | <a name="review-change-28"></a><mark>People and AI systems working together, with human judgment guiding how AI capabilities are used for the task.</mark> <sup><a href="#user-content-review-note-28">Changed 28</a></sup> |
| **Data literacy** | <a name="review-change-29"></a><mark>The ability to read, work with, analyze, and communicate with data. These skills support AI literacy, especially when judging the data used to train or evaluate a model.</mark> <sup><a href="#user-content-review-note-29">Changed 29</a></sup> |

<a name="review-note-26"></a>
<details>
<summary>Changed 26: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>Ng et al.'s framework: Know &#x26; Understand AI → Use &#x26; Apply AI → Evaluate &#x26; Create AI → AI Ethics</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains how the literacy areas relate without turning them into a required four-step ladder.</p>
<p><strong>Review reference:</strong> <code>M1-RG3-01-T02</code></p>
<p><a href="#user-content-review-change-26">Back to changed passage</a></p>
</details>

<a name="review-note-27"></a>
<details>
<summary>Changed 27: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>Long &#x26; Magerko's grouping of related AI literacy competencies (What is AI?, How does AI work?, How is AI used?, How should AI be used?, How do I use AI?)</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Uses the paper’s actual thematic headings so learners can find the corresponding material.</p>
<p><strong>Review reference:</strong> <code>M1-RG3-02-T01</code></p>
<p><a href="#user-content-review-change-27">Back to changed passage</a></p>
</details>

<a name="review-note-28"></a>
<details>
<summary>Changed 28: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>Working patterns in which human judgment and AI capabilities are deliberately combined to produce outcomes neither could achieve alone</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Defines collaboration without requiring a result that neither participant could achieve alone.</p>
<p><strong>Review reference:</strong> <code>M1-RG3-04-T01</code></p>
<p><a href="#user-content-review-change-28">Back to changed passage</a></p>
</details>

<a name="review-note-29"></a>
<details>
<summary>Changed 29: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>The ability to read, work with, analyze, and communicate with data — a prerequisite competency for AI literacy</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains the skill directly without implying an unexplained prerequisite.</p>
<p><strong>Review reference:</strong> <code>M1-RG3-03-T01</code></p>
<p><a href="#user-content-review-change-29">Back to changed passage</a></p>
</details>



---

### Guiding Questions

**Section A — Ng et al. (2021): Conceptualizing AI Literacy**

1. Ng et al. identify four pillars of AI literacy organized in a progression from foundational to advanced. Why does the "Know and Understand AI" pillar logically precede the "Use and Apply AI" pillar? What happens when practitioners skip the foundational pillar and go directly to tool use?

2. <a name="review-change-30"></a><mark>Using Ng et al.’s discussion of AI ethics, explain how fairness or privacy should shape both using an AI tool and evaluating its outputs. Give one workplace example.</mark> <sup><a href="#user-content-review-note-30">Changed 30</a></sup>

3. Ng et al. distinguish AI literacy from digital literacy and data literacy, arguing that AI literacy requires domain-specific competencies not captured by existing frameworks. What specific properties of AI systems necessitate a distinct literacy framework?

4. <a name="review-change-31"></a><mark>Compare AI literacy learning in K-12 education with graduate-level professional learning. Which aspects of Ng et al.’s framework would you emphasize for each group, and why? Consider learners’ prior knowledge, learning goals, and responsibilities when using AI.</mark> <sup><a href="#user-content-review-note-31">Changed 31</a></sup>

5. Ng et al. note that AI literacy research is still emerging and that the field lacks consensus on assessment instruments. What are the implications of this gap for a course that attempts to assess AI literacy competencies?

<a name="review-note-30"></a>
<details>
<summary>Changed 30: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><ol start="2">
<li>The fourth pillar — AI Ethics — is positioned at the top of the hierarchy rather than the bottom. Does this sequencing imply that ethics is addressed last in professional practice? How do the authors explain the relationship between technical literacy and ethical literacy?</li>
</ol></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains how the literacy areas relate without turning them into a required four-step ladder.</p>
<p><strong>Review reference:</strong> <code>M1-RG3-01-T03</code></p>
<p><a href="#user-content-review-change-30">Back to changed passage</a></p>
</details>

<a name="review-note-31"></a>
<details>
<summary>Changed 31: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><ol start="4">
<li>The paper identifies educational contexts ranging from K-12 to professional and workplace learning. How does the appropriate emphasis among the four pillars shift across these contexts? Which pillars are most critical for graduate-level professional learners?</li>
</ol></blockquote>
<p><strong>Why changed</strong></p>
<p>Gives the learner a task and a basis for deciding which literacy areas matter most.</p>
<p><strong>Review reference:</strong> <code>M1-RG3-05-T01</code></p>
<p><a href="#user-content-review-change-31">Back to changed passage</a></p>
</details>



**Section B — Long & Magerko (2020): What is AI Literacy?**

6. Long and Magerko identify <a name="review-change-32"></a><mark>17 AI literacy competencies</mark> <sup><a href="#user-content-review-note-32">Changed 32</a></sup> organized into five families. Which competency family most directly maps onto what this course calls "workflow thinking"? Justify your answer by citing specific competencies.

7. The paper distinguishes between competencies that involve understanding AI (conceptual) and competencies that involve using AI (operational). Why does Long and Magerko argue that both are necessary for genuine literacy, rather than operational competency alone?

8. Long and Magerko include "Recognizing AI" as a core competency — the ability to identify when and how AI is embedded in systems encountered in daily life. Why is this competency professionally significant in contexts where AI is embedded in commercial products and enterprise software?

9. <a name="review-change-33"></a><mark>Choose one of Long and Magerko’s design considerations. What does it suggest a person needs to know or be able to do to be AI literate? Explain how this differs from focusing only on how AI works or on rules for using it.</mark> <sup><a href="#user-content-review-note-33">Changed 33</a></sup>

10. Both papers were published before the widespread public availability of large language model interfaces (2022–2023). Identify two competencies from Long and Magerko's framework that have become significantly more important since then, and explain why.

<a name="review-note-32"></a>
<details>
<summary>Changed 32: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>21 AI literacy competencies</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Corrects the competency count to 17 so the lesson and guide match the cited framework.</p>
<p><strong>Review reference:</strong> <code>M1-CH3-01-T04</code></p>
<p><a href="#user-content-review-change-32">Back to changed passage</a></p>
</details>

<a name="review-note-33"></a>
<details>
<summary>Changed 33: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><ol start="9">
<li>The paper was presented at CHI (Computer-Human Interaction conference), which foregrounds design considerations. How does Long and Magerko's design orientation shape their definition of AI literacy differently from a purely technical or purely policy-oriented perspective?</li>
</ol></blockquote>
<p><strong>Why changed</strong></p>
<p>Identifies the perspectives being compared so the learner knows what to evaluate.</p>
<p><strong>Review reference:</strong> <code>M1-RG3-06-T01</code></p>
<p><a href="#user-content-review-change-33">Back to changed passage</a></p>
</details>



---

### Critical Thinking Prompts

- <a name="review-change-34"></a><mark>Using Long and Magerko’s definition of AI literacy, compare entering a formula in a spreadsheet with asking an AI tool to summarize a report. What must you check in each case? Explain how AI collaboration changes the judgments you make about accuracy and appropriate use.</mark> <sup><a href="#user-content-review-note-34">Changed 34</a></sup>

- <a name="review-change-35"></a><mark>Choose one Module 1 learning objective. Explain which aspect or aspects of Ng et al.’s framework it develops, using an action in the objective as evidence. How could an ethical concern affect that action?</mark> <sup><a href="#user-content-review-note-35">Changed 35</a></sup>

<a name="review-note-34"></a>
<details>
<summary>Changed 34: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><ul>
<li>Long and Magerko argue that AI literacy includes "the ability to communicate and collaborate effectively with AI." In what ways does this competency differ from traditional human-computer interaction skills? What new cognitive demands does it place on the professional user?</li>
</ul></blockquote>
<p><strong>Why changed</strong></p>
<p>Provides a concrete comparison for reflecting on how AI changes a task.</p>
<p><strong>Review reference:</strong> <code>M1-RG3-07-T01</code></p>
<p><a href="#user-content-review-change-34">Back to changed passage</a></p>
</details>

<a name="review-note-35"></a>
<details>
<summary>Changed 35: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><ul>
<li>Ng et al.'s four-pillar model implies a developmental progression. Based on the Module 1 learning objectives, where in that progression does this course primarily position students who are beginning Module 1?</li>
</ul></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains how the literacy areas relate without turning them into a required four-step ladder.</p>
<p><strong>Review reference:</strong> <code>M1-RG3-01-T04</code></p>
<p><a href="#user-content-review-change-35">Back to changed passage</a></p>
</details>



---

## Reading Guide 4 — Chapter 2: The Automation Ecosystem — Three Paradigms, One Spectrum

> **Note on sequence:** Reading Guide 4 accompanies Chapter 2 because Reading 4 (Automation Landscape Overview) is the primary source for this chapter. The AI literacy papers (Long & Magerko; Ng et al.) appear in the Chapter 2 resource list as contextual background for evaluating paradigm choices; they are covered in depth in Reading Guide 3.

**Sources covered:**
- Reading 4: Automation Landscape Overview *(internal course reading)*
- Long, D., & Magerko, B. (2020) and Ng et al. (2021) *(as contextual framework for paradigm evaluation — see Reading Guide 3 for full treatment)*

**Estimated study time:** ~30 minutes (Automation Landscape Overview) + ~10 minutes (review of AI literacy frameworks as evaluative lens)

**Chapter connection:** This reading establishes the structural vocabulary for the automation paradigm taxonomy that you will apply throughout the course — particularly in the Workflow Audit Project's paradigm selection step.

---

### Overview

The Automation Landscape Overview maps three paradigms — no-code, low-code, and code-first — across six comparison dimensions: technical skill requirement, system flexibility, development speed, cost at scale, data governance risk, and maintenance burden. Understanding where each paradigm sits on these dimensions, and why, is the analytical foundation for justified paradigm selection. A key course argument is that paradigm selection is a professional judgment call driven by workflow properties, not a personal preference.

<a name="review-change-36"></a><mark>Use the AI literacy frameworks (Long & Magerko; Ng et al.) to assess each option against your workflow, your team’s skills, and your organization’s requirements.</mark> <sup><a href="#user-content-review-note-36">Changed 36</a></sup>

<a name="review-note-36"></a>
<details>
<summary>Changed 36: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>The AI literacy frameworks (Long &#x26; Magerko; Ng et al.) provide the evaluative meta-lens: a professionally literate practitioner can assess the trade-offs of each paradigm relative to the workflow, the team, and the organizational context — not merely operate within one paradigm.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Replaces abstract framing with a more direct guide to the reading.</p>
<p><strong>Review reference:</strong> <code>PUB-M1-RG2-02-01</code></p>
<p><a href="#user-content-review-change-36">Back to changed passage</a></p>
</details>



---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **No-code** | Automation platforms using visual drag-and-drop interfaces requiring minimal technical skill; high accessibility, limited flexibility (e.g., n8n visual builder, Claude Cowork) |
| **Low-code** | Frameworks blending pre-built components with custom code; require moderate technical skill; significantly more flexible for multi-agent orchestration (e.g., LangChain, CrewAI) |
| **Code-first** | Fully programmatic automation built from custom Python or other languages; maximum flexibility and data governance; highest technical skill requirement (e.g., Claude Code, custom Python agents) |
| **Data governance** | The policies, controls, and accountability structures governing how data is stored, accessed, transmitted, and used within an automation system |
| **Vendor lock-in** | Dependency on a proprietary platform's architecture, data formats, or APIs that constrains migration to alternative tools |
| **Scalability** | A system's capacity to handle increasing task volume without proportional increases in cost or engineering effort |
| **Orchestration** | Coordinating multiple agents, tools, or workflow steps to execute a complex process — the domain of low-code and code-first frameworks |
| **Self-hosted** | <a name="review-change-37"></a><mark>Running an automation tool on infrastructure your organization controls, without relying on the tool provider to host it. The workflow can still use external services when needed.</mark> <sup><a href="#user-content-review-note-37">Changed 37</a></sup> |
| **Paradigm selection criteria** | The workflow and organizational properties that justify choosing one automation paradigm over another |

<a name="review-note-37"></a>
<details>
<summary>Changed 37: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>Deploying an automation tool on infrastructure controlled by the organization, eliminating third-party data transmission</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Separates control over hosting from guaranteed privacy or governance outcomes.</p>
<p><strong>Review reference:</strong> <code>PUB-M1-RG2-03-01</code></p>
<p><a href="#user-content-review-change-37">Back to changed passage</a></p>
</details>



---

### Guiding Questions

**Section A — Automation Landscape Overview**

1. The reading presents the three paradigms as positions on a single spectrum defined by two axes: required technical skill and system flexibility. Why are these two axes correlated rather than independent? Identify one scenario in which a team might need high flexibility but also has low technical skill — how should a practitioner handle this constraint?

2. Data governance is described as the most commonly underweighted factor in paradigm selection. <a name="review-change-38"></a><mark>Under what conditions could no-code automation introduce higher data governance risk than code-first automation for the same workflow? Consider where the workflow runs, which third parties receive data, and who controls access.</mark> <sup><a href="#user-content-review-note-38">Changed 38</a></sup>

3. The reading argues that no-code is not inferior to code-first — each is appropriate in different contexts. Construct one concrete example where a no-code solution is strictly preferable to a code-first solution, and justify your reasoning using at least two paradigm comparison dimensions.

4. Low-code frameworks such as LangChain and CrewAI are described as providing "better data governance by allowing organizations to self-host or integrate local models." What specific organizational conditions must be met for self-hosting to be a realistic option?

5. The reading distinguishes between the visual abstraction layer of n8n and the programmatic abstraction layer of LangChain. What does each abstraction layer make easy, and what does each abstraction layer make difficult or impossible?

6. Cost at scale is listed as a paradigm comparison dimension. <a name="review-change-39"></a><mark>How does task-based cloud pricing affect the cost of no-code automation as workflow execution volume grows? What information would you need to determine whether a low-code or code-first approach becomes less expensive, and at what volume? Include usage charges, hosting costs, and staff time for development and maintenance.</mark> <sup><a href="#user-content-review-note-39">Changed 39</a></sup>

<a name="review-note-38"></a>
<details>
<summary>Changed 38: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>Why does no-code automation introduce higher data governance risk than code-first automation, even when both accomplish the same workflow outcome?</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Asks for a supported comparison rather than requiring an unproven risk ranking.</p>
<p><strong>Review reference:</strong> <code>PUB-M1-RG2-04-01</code></p>
<p><a href="#user-content-review-change-38">Back to changed passage</a></p>
</details>

<a name="review-note-39"></a>
<details>
<summary>Changed 39: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>Explain why task-based cloud pricing models (typical of no-code platforms) become economically unfavorable at high workflow execution volumes, and at what point low-code or code-first approaches become cost-superior.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the cost comparison depend on workload and cost factors rather than an assumed universal crossover.</p>
<p><strong>Review reference:</strong> <code>PUB-M1-RG2-05-01</code></p>
<p><a href="#user-content-review-change-39">Back to changed passage</a></p>
</details>



**Section B — AI Literacy as a Lens for Paradigm Evaluation**

7. Using Long and Magerko's (2020) competency framework as a lens: which AI literacy competencies are most critical for a practitioner who must select between automation paradigms for an organizational workflow? Name at least two specific competencies and explain their relevance.

8. Ng et al.'s (2021) four-pillar model places "Evaluate and Create AI" above "Use and Apply AI." How does this hierarchy apply to paradigm selection — in what sense is selecting a paradigm an evaluative act rather than merely an operational one?

---

### Critical Thinking Prompts

- The no-code/low-code/code-first taxonomy implies that technical skill level is the primary differentiator. Is this the most important differentiator from a professional practice standpoint, or would a different primary axis (e.g., organizational risk tolerance, team size, workflow change frequency) produce a more useful taxonomy?

- An organization's automation tooling choices tend to persist longer than expected because of migration costs, team familiarity, and technical debt. What does this imply about the professional responsibility of the practitioner who makes the initial paradigm selection recommendation?

---

## Reading Guide 5 — Chapter 5: Responsible AI — From Principle to Practice, Starting Now

**Sources covered:**
- National Institute of Standards and Technology. (2023). *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*. NIST AI 100-1.
- Floridi, L., Cowls, J., Beltrametti, M., Chatila, R., et al. (2018). AI4People — An ethical framework for a good AI society: Opportunities, risks, principles, and recommendations. *Minds and Machines, 28*(4), 689–707.

**Estimated study time:** ~40 minutes (NIST AI RMF — selected sections) + ~30 minutes (Floridi et al.)

**<a name="review-change-40"></a><mark>Chapter connection:</mark>** <mark>These two sources provide the formal governance vocabulary and ethical principles that frame every subsequent design decision in the course. The NIST AI RMF is a practice-oriented risk management tool. Floridi et al. provide an ethical foundation for understanding and evaluating those practices.</mark>

**<mark>NIST AI RMF 1.0:</mark>**
- <mark>Read Section 3,</mark> *<mark>AI Risks and Trustworthiness</mark>*<mark>, in full.</mark>
- <mark>Read the introduction to Section 5,</mark> *<mark>AI RMF Core</mark>*<mark>.</mark>
- <mark>For Govern (5.1), Measure (5.3), and Manage (5.4), read the introductory text before each category table.</mark>
- <mark>Read Map (5.2) in detail, including its category and subcategory table.</mark>

**<mark>Floridi et al.:</mark>** <mark>Read the paper in full.</mark> <sup><a href="#user-content-review-note-40">Changed 40</a></sup>

<a name="review-note-40"></a>
<details>
<summary>Changed 40: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p><strong>Chapter connection:</strong> These two sources provide the formal governance vocabulary and ethical principles that frame every subsequent design decision in the course. The NIST AI RMF is a practice-oriented risk management tool; Floridi et al. is the philosophical foundation from which those practices derive. Read the NIST document by focusing on the four core functions (Govern, Map, Measure, Manage) and the Map function in detail; read Floridi et al. in full.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Clarifies the relationship between the two readings and specifies which NIST sections to read and how closely.</p>
<p><strong>Review reference:</strong> <code>M1-RG5-01-T01</code></p>
<p><a href="#user-content-review-change-40">Back to changed passage</a></p>
</details>



---

### Overview

<a name="review-change-41"></a><mark>The NIST AI Risk Management Framework (AI RMF 1.0, 2023) is a voluntary framework for managing AI risks. It describes four core functions: Govern, Map, Measure, and Manage, along with seven characteristics of trustworthy AI.</mark>

<mark>Organizations use Map to identify an AI system's context, risks, and affected stakeholders before deployment. They revisit this assessment throughout the system's lifecycle. The Workflow Audit Project applies part of Map: you document workflows and assess the consequences of automation errors.</mark> <sup><a href="#user-content-review-note-41">Changed 41</a></sup>

<a name="review-note-41"></a>
<details>
<summary>Changed 41: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>The NIST AI Risk Management Framework (AI RMF 1.0) is the current U.S. federal standard for trustworthy AI system development and deployment. It defines four core organizational functions — Govern, Map, Measure, Manage — and seven trustworthy AI characteristics. The Map function, which this module's Workflow Audit Project directly enacts, involves identifying the context, risks, and affected stakeholders of an AI system before deployment.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Clarifies the framework’s voluntary status and how the course uses the ethical principles as design guidance.</p>
<p><strong>Review reference:</strong> <code>M1-RG5-02-T01</code></p>
<p><a href="#user-content-review-change-41">Back to changed passage</a></p>
</details>



<a name="review-change-42"></a><mark>Floridi et al.'s AI4People framework draws on international AI ethics guidance to identify five principles: beneficence, non-maleficence, autonomy, justice, and explicability. In this course, we use these principles as design constraints, not just statements of intent. They guide specific architectural and governance decisions.</mark> <sup><a href="#user-content-review-note-42">Changed 42</a></sup>

<a name="review-note-42"></a>
<details>
<summary>Changed 42: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>Floridi et al.'s AI4People framework synthesizes ethical AI principles from major international policy documents into five actionable principles: beneficence, non-maleficence, autonomy, justice, and explicability. These are not aspirational values but design constraints that translate into specific architectural and governance decisions.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Clarifies the framework’s voluntary status and how the course uses the ethical principles as design guidance.</p>
<p><strong>Review reference:</strong> <code>M1-RG5-02-T02</code></p>
<p><a href="#user-content-review-change-42">Back to changed passage</a></p>
</details>



---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **AI RMF** | NIST Artificial Intelligence Risk Management Framework — a voluntary framework for managing AI-related risks across the system lifecycle |
| **Govern** | The NIST AI RMF function that establishes organizational policies, accountability structures, and culture for AI risk management |
| **<a name="review-change-43"></a><mark>Map</mark>** | <mark>The NIST AI RMF function that identifies the AI system's context, risks, stakeholders, and potential impacts before deployment. Organizations revisit this assessment throughout the system's lifecycle.</mark> <sup><a href="#user-content-review-note-43">Changed 43</a></sup> |
| **Measure** | The NIST AI RMF function that analyzes and assesses identified risks using quantitative and qualitative methods |
| **Manage** | The NIST AI RMF function that implements risk treatment plans, monitors outcomes, and responds to emerging risks |
| **<a name="review-change-44"></a><mark>Trustworthy AI</mark>** | <mark>NIST's seven characteristics: (1) valid and reliable; (2) safe; (3) secure and resilient; (4) accountable and transparent; (5) explainable and interpretable; (6) privacy-enhanced; and (7) fair with harmful bias managed</mark> <sup><a href="#user-content-review-note-44">Changed 44</a></sup> |
| **Beneficence** | AI should benefit people and society (Floridi et al.) |
| **Non-maleficence** | AI should not harm people — "do not harm" as a design constraint (Floridi et al.) |
| **Autonomy** | AI should preserve and enhance human agency, not diminish it (Floridi et al.) |
| **Justice** | AI's benefits and risks should be equitably distributed across populations (Floridi et al.) |
| **<a name="review-change-45"></a><mark>Explicability</mark>** | <mark>In Floridi et al.'s framework, affected parties should be able to understand AI decisions (intelligibility) and identify who is accountable for them (accountability).</mark> <sup><a href="#user-content-review-note-45">Changed 45</a></sup> |
| **Human-in-the-loop** | A design pattern in which a human reviews or approves an agent's proposed action before it is executed |
| **<a name="review-change-46"></a><mark>Accountability</mark>** | <mark>Being answerable for an AI system's actions and outcomes. Responsibilities depend on each person's or organization's role. Legal liability depends on the applicable law and the facts of the case.</mark> <sup><a href="#user-content-review-note-46">Changed 46</a></sup> |

<a name="review-note-43"></a>
<details>
<summary>Changed 43: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>| <strong>Map</strong> | The NIST AI RMF function that identifies the AI system's context, risks, stakeholders, and potential impacts before deployment |</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Uses the framework’s grouped terminology and clarifies the scope of the definitions.</p>
<p><strong>Review reference:</strong> <code>M1-RG5-03-T01</code></p>
<p><a href="#user-content-review-change-43">Back to changed passage</a></p>
</details>

<a name="review-note-44"></a>
<details>
<summary>Changed 44: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>| <strong>Trustworthy AI</strong> | NIST's seven characteristics: accountable, explainable, interpretable, privacy-enhanced, reliable, safe, and fair |</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Uses the framework’s grouped terminology and clarifies the scope of the definitions.</p>
<p><strong>Review reference:</strong> <code>M1-RG5-03-T02</code></p>
<p><a href="#user-content-review-change-44">Back to changed passage</a></p>
</details>

<a name="review-note-45"></a>
<details>
<summary>Changed 45: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>| <strong>Explicability</strong> | AI decisions should be intelligible to affected parties — encompasses both interpretability and accountability (Floridi et al.) |</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Uses the framework’s grouped terminology and clarifies the scope of the definitions.</p>
<p><strong>Review reference:</strong> <code>M1-RG5-03-T03</code></p>
<p><a href="#user-content-review-change-45">Back to changed passage</a></p>
</details>

<a name="review-note-46"></a>
<details>
<summary>Changed 46: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>| <strong>Accountability</strong> | The organizational and legal responsibility for an AI system's actions and outcomes |</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Uses the framework’s grouped terminology and clarifies the scope of the definitions.</p>
<p><strong>Review reference:</strong> <code>M1-RG5-03-T04</code></p>
<p><a href="#user-content-review-change-46">Back to changed passage</a></p>
</details>



---

### Guiding Questions

**Section A — NIST AI RMF 1.0 (2023)**

1. The NIST AI RMF distinguishes between four core functions: Govern, Map, Measure, Manage. These are presented as complementary and iterative, not sequential stages. What does this non-sequential structure imply about how organizations should integrate AI risk management into existing workflows?

2. <a name="review-change-47"></a><mark>The Map function involves identifying an AI system's context, risks, and affected stakeholders. How does the Module 1 Workflow Audit Project apply parts of the Map function? Identify specific workflow audit fields and explain how they relate to Map activities.</mark> <sup><a href="#user-content-review-note-47">Changed 47</a></sup>

3. The NIST AI RMF lists seven characteristics of trustworthy AI. Select three of these characteristics and explain how each translates into a specific design decision for an automated workflow (e.g., what would "reliable" require of a workflow that sends invoices to vendors?).

4. The framework is described as voluntary for most organizations. What are the practical incentives for organizations to adopt a voluntary standard, and what are the risks of non-adoption specifically in the context of deploying AI agents in business processes?

5. <a name="review-change-48"></a><mark>The NIST AI RMF was released in January 2023. Which aspects, if any, do you expect will need the most significant revision over the next five years? Base your answer on developments in AI and the risks they create. Explain whether the framework already addresses those risks and, if not, whether it needs revision or clearer guidance on applying it.</mark> <sup><a href="#user-content-review-note-48">Changed 48</a></sup>

<a name="review-note-47"></a>
<details>
<summary>Changed 47: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><ol start="2">
<li>The Map function requires practitioners to identify "the context in which an AI system will operate, the risks it poses, and the stakeholders it affects." How does the Module 1 Workflow Audit Project enact the Map function? Be specific about which workflow audit fields correspond to Map activities.</li>
</ol></blockquote>
<p><strong>Why changed</strong></p>
<p>Distinguishes a paraphrase from a quotation and the introductory audit from full Map work.</p>
<p><strong>Review reference:</strong> <code>M1-RG5-04-T01</code></p>
<p><a href="#user-content-review-change-47">Back to changed passage</a></p>
</details>

<a name="review-note-48"></a>
<details>
<summary>Changed 48: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><ol start="5">
<li>The NIST AI RMF was released in January 2023. Given the pace of AI development, what specific aspects of the framework do you anticipate will require the most significant revision in the next five years?</li>
</ol></blockquote>
<p><strong>Why changed</strong></p>
<p>Supplies a basis for evaluating durability or possible revisions instead of asking for an unsupported prediction.</p>
<p><strong>Review reference:</strong> <code>M1-RG5-05-T01</code></p>
<p><a href="#user-content-review-change-48">Back to changed passage</a></p>
</details>



**Section B — Floridi et al. (2018): AI4People**

6. <a name="review-change-49"></a><mark>Floridi et al. synthesize five ethical principles for AI. For each principle, identify the specific policy documents and ethical traditions the authors draw on. The authors build on existing ethical frameworks rather than treating AI ethics as entirely new. Why does this choice matter to how they develop their framework?</mark> <sup><a href="#user-content-review-note-49">Changed 49</a></sup>

7. <a name="review-change-50"></a><mark>Non-maleficence means "do not harm." Here, distributed causality means that harm can result from decisions and actions spread across people, organizations, and the AI system. If an AI agent's error harms a user, how should moral responsibility be assessed across the developer, the deploying organization, and the AI system itself? Distinguish causing harm from being morally responsible for it. Consider what the people and organizations involved controlled, could reasonably have known, and could have done to prevent harm.</mark> <sup><a href="#user-content-review-note-50">Changed 50</a></sup>

8. The principle of autonomy in AI4People refers to preserving human autonomy — not the autonomy of the AI system. How does this distinguish AI4People's use of "autonomy" from Wooldridge and Jennings' use of the same term? Why might this terminological overlap cause confusion in professional practice?

9. <a name="review-change-51"></a><mark>Floridi et al. describe explicability as combining intelligibility and accountability. Affected parties should be able to understand AI decisions and identify who is accountable for them. How does explicability enable the other four ethical principles? What becomes harder to assess when a system's decisions cannot be explained or it is unclear who is accountable for them?</mark> <sup><a href="#user-content-review-note-51">Changed 51</a></sup>

10. <a name="review-change-52"></a><mark>The paper was published in 2018. The AI4People project involved consultation across civil society, industry, and government. Evaluate the principle of justice as defined by Floridi et al. in light of AI developments since 2018. Examples include large language models, automated hiring tools, and predictive policing. Consider the principle's aims: correcting past injustices such as unfair discrimination, sharing AI's benefits, and preventing new harms, including damage to social support systems. Does the principle still provide useful guidance? Explain whether anything needs to be added to the principle itself or clarified in how it is applied.</mark> <sup><a href="#user-content-review-note-52">Changed 52</a></sup>

<a name="review-note-49"></a>
<details>
<summary>Changed 49: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><ol start="6">
<li>Floridi et al. synthesize five ethical principles for AI. Identify the specific policy documents and ethical traditions they draw on for each principle. Why is grounding the principles in existing ethical frameworks — rather than treating AI ethics as entirely novel — methodologically significant?</li>
</ol></blockquote>
<p><strong>Why changed</strong></p>
<p>Expresses the comparison and responsibility questions in more concrete terms without assuming human ethical decisions are simple.</p>
<p><strong>Review reference:</strong> <code>M1-RG5-06-T01</code></p>
<p><a href="#user-content-review-change-49">Back to changed passage</a></p>
</details>

<a name="review-note-50"></a>
<details>
<summary>Changed 50: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><ol start="7">
<li>The principle of non-maleficence ("do not harm") is relatively straightforward in human ethics but is complicated in AI systems by the problem of distributed causality. Explain this complication: if an AI agent makes an error that harms a user, what is the distribution of moral responsibility among the developer, the deploying organization, and the AI system itself?</li>
</ol></blockquote>
<p><strong>Why changed</strong></p>
<p>Expresses the comparison and responsibility questions in more concrete terms without assuming human ethical decisions are simple.</p>
<p><strong>Review reference:</strong> <code>M1-RG5-06-T02</code></p>
<p><a href="#user-content-review-change-50">Back to changed passage</a></p>
</details>

<a name="review-note-51"></a>
<details>
<summary>Changed 51: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><ol start="9">
<li>Floridi et al. argue that explicability — the capacity for AI decisions to be explained to affected parties — is a "meta-principle" that enables the other four principles. Why? What specifically becomes impossible if an AI system's decisions cannot be explained?</li>
</ol></blockquote>
<p><strong>Why changed</strong></p>
<p>Includes accountability and makes the scope of the explicability question more precise.</p>
<p><strong>Review reference:</strong> <code>M1-RG5-07-T01</code></p>
<p><a href="#user-content-review-change-51">Back to changed passage</a></p>
</details>

<a name="review-note-52"></a>
<details>
<summary>Changed 52: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><ol start="10">
<li>The paper was published in 2018. The AI4People project involved consultation across civil society, industry, and government. Evaluate the principle of justice as defined by Floridi et al. in light of AI developments since 2018 (e.g., large language models, automated hiring tools, predictive policing). Has the principle proven durable? What would need to be added?</li>
</ol></blockquote>
<p><strong>Why changed</strong></p>
<p>Supplies a basis for evaluating durability or possible revisions instead of asking for an unsupported prediction.</p>
<p><strong>Review reference:</strong> <code>M1-RG5-05-T02</code></p>
<p><a href="#user-content-review-change-52">Back to changed passage</a></p>
</details>



---

### Critical Thinking Prompts

- The course's foundational ethical principle is: "The AI did it is never a complete ethical or legal answer." Map this principle onto Floridi et al.'s five principles. Which principle most directly grounds this claim? Which of the NIST AI RMF's four functions most directly implements it?

- <a name="review-change-53"></a><mark>Chapter 4's two-dimensional automation assessment uses Dimension 2 (consequence severity) as a risk management tool. It asks how serious the consequences of an automation error could be. How does this put non-maleficence into practice? Is assessing consequence severity enough for an ethical assessment, or are the other four AI4People principles also needed?</mark> <sup><a href="#user-content-review-note-53">Changed 53</a></sup>

<a name="review-note-53"></a>
<details>
<summary>Changed 53: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><ul>
<li>In the two-dimensional automation assessment introduced in Chapter 4, Dimension 2 (consequence severity) functions as a risk management instrument. How does this dimension operationalize the principle of non-maleficence? Is it sufficient as an ethical instrument, or does it require supplementation by the other four AI4People principles?</li>
</ul></blockquote>
<p><strong>Why changed</strong></p>
<p>Separates the two questions and uses clearer language for the relationship between risk management and ethical principles.</p>
<p><strong>Review reference:</strong> <code>M1-RG5-08-T01</code></p>
<p><a href="#user-content-review-change-53">Back to changed passage</a></p>
</details>



****
****

# B. Module 1.2 Chapter Quizzes
## From Prompts to Pipelines: Thinking Like an Automation Designer

These quizzes are self-evaluating. For each question, select your answer, then read the feedback section immediately below. Feedback is provided for every option — including why incorrect options are wrong — so you can diagnose your reasoning, not just check your answer.

Each quiz has **5 questions**. Two attempts are permitted; your best score is retained.

---

## Chapter 1 Quiz — Redefining Intelligence: What AI Agents Actually Are

*Based on Reading Guide 1: Wooldridge & Jennings (1995), LangChain Conceptual Guide, IBM Technology Video*

---

**Question 1.** Wooldridge and Jennings (1995) define four properties that constitute a "weakly" intelligent agent. <a name="review-change-54"></a><mark>A scheduled script completes the same steps even when an input file changes or a tool reports an error. Which agent property would let it notice and respond to those changes?</mark> <sup><a href="#user-content-review-note-54">Changed 54</a></sup>

<a name="review-note-54"></a>
<details>
<summary>Changed 54: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>Which property is violated by a traditional rule-based automation script that executes a fixed sequence of steps in response to a scheduled trigger?</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the scenario’s decision basis explicit so the intended distinction does not rely on an unstated premise. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>PUB-M1-Q1-01-01</code></p>
<p><a href="#user-content-review-change-54">Back to changed passage</a></p>
</details>



A. Social ability — the script cannot interact with other agents using communication protocols.

B. Reactivity — the script does not respond to changes in its environment; it executes the same fixed sequence regardless of environmental state.

C. Pro-activeness — the script is triggered externally and therefore cannot take initiative toward its own design objectives.

D. Autonomy — the script requires continuous human scheduling to operate and cannot act independently.

> **Correct Answer: B**
>
> ✅ **B is correct.** A rule-based script follows a predetermined sequence and does not sense or respond to changes in environmental conditions — it executes the same steps whether or not the environment has changed relevantly. Wooldridge and Jennings define reactivity as the capacity to perceive the environment and respond to changes "in a timely fashion." A script that ignores environmental state violates this property, regardless of how sophisticated its fixed logic is.
>
> <a name="review-change-55"></a><mark>❌</mark> **<mark>A is incorrect.</mark>** <mark>Social ability means communicating with people or other agents. The question asks which property lets a system notice changed input or a tool error and respond. That property is reactivity (B). We are not told whether this script can communicate with anyone.</mark> <sup><a href="#user-content-review-note-55">Changed 55</a></sup>
>
> ❌ **C is partially correct but imprecise.** Pro-activeness involves goal-directed initiative, and a script does not exhibit it in the full sense. However, the more precise violation in the description is reactivity: the script does not respond to environmental changes, period. A script could theoretically be triggered by an environmental event (making it superficially reactive) while still following a fixed sequence once triggered. The question specifies a "fixed sequence regardless of state," which targets reactivity directly.
>
> ❌ **D is incorrect as the best answer.** Autonomy refers to operating without continuous human direction during execution — not merely without a human scheduling trigger. Many scripts run without human intervention once initiated. The scheduling mechanism does not itself violate autonomy; the fixed, environment-ignoring execution sequence is the more salient failure point.

<a name="review-note-55"></a>
<details>
<summary>Changed 55: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>A is incorrect.</strong> Social ability concerns the capacity to communicate with other agents using agent communication languages — a property relevant to multi-agent systems. A script's failure to exhibit social ability is a genuine limitation, but it is not the property most directly violated by the description "fixed sequence of steps." Many legitimate agents also lack social ability in the technical sense.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Aligns the explanation with the chapter’s four-property definition. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>PUB-M1-Q1-02-01</code></p>
<p><a href="#user-content-review-change-55">Back to changed passage</a></p>
</details>



---

**Question 2.** In the LangChain Conceptual Guide's four-stage agent loop, what is the primary function of the **Observe** stage?

A. To evaluate whether the agent's overall goal has been achieved and terminate the loop if so.

B. To update the agent's context window with the result of the previous action, enabling the agent to plan the next step with current information.

C. To log the agent's actions to an external audit trail for compliance and monitoring purposes.

D. To retrieve relevant background information from the agent's memory store before the next Plan stage.

> **Correct Answer: B**
>
> ✅ **B is correct.** The Observe stage feeds the result of the completed tool call or action back into the agent's context window. This updated context is what the LLM uses as input to the next Plan stage. Without Observation, the agent would plan each successive step using only its original context — it would be blind to what its prior actions actually produced, making multi-step task completion unreliable. The loop's effectiveness depends entirely on this feedback mechanism.
>
> ❌ **A is partially true but incomplete as the primary function.** Termination evaluation does occur during or after Observation — the agent determines whether the goal is met. But the primary mechanical function of the Observe stage is the context update (B), from which goal-completion evaluation derives. Describing Observation as primarily a termination check misses the broader role it plays in every iteration, not just the final one.
>
> ❌ **C is incorrect.** Audit logging is an infrastructure concern in production deployment, not a function of the Observe stage in the conceptual agent loop. The LangChain guide does not define Observe as a logging step. Logging may be implemented alongside Observation but is architecturally distinct.
>
> ❌ **D is incorrect.** Memory retrieval is architecturally associated with the Perceive stage (gathering initial context) or may occur during the Plan stage when the agent queries its memory store. The Observe stage specifically handles the return value of the action just executed — it is forward-feeding into the next cycle, not backward-looking into long-term memory.

---

**Question 3.** A product team describes their new software as an "AI agent" because it uses a large language model to answer customer service questions in a chat window. Applying Wooldridge and Jennings' framework, which statement best characterizes this system?

A. It qualifies as a full agent because it uses an LLM, which satisfies the autonomy and reactivity properties by design.

B. It likely fails the pro-activeness property: without a mechanism to initiate actions toward goals, it functions as a reactive chatbot that responds to prompts rather than pursuing objectives.

C. It qualifies as an agent if and only if it can escalate a case to a human supervisor, because that demonstrates social ability.

D. The question cannot be answered without knowing whether the LLM was fine-tuned on domain-specific data.

> **Correct Answer: B**
>
> ✅ **B is correct.** A chat interface that generates responses to user prompts satisfies reactivity (it responds to input) but does not exhibit pro-activeness — it takes no goal-directed initiative without a user prompt. It also likely lacks meaningful autonomy if it cannot take actions in the world beyond generating text. This system is accurately described as a chatbot, not an agent in the Wooldridge and Jennings sense. The commercial use of "AI agent" in product marketing is precisely the terminological overloading the authors warn against.
>
> ❌ **A is incorrect.** Using an LLM does not automatically satisfy any of the four agent properties. The LLM is a component; whether the system built around it satisfies autonomy, reactivity, pro-activeness, and social ability depends on the system's architecture, not the model it incorporates. Many LLM-based chatbots are not agents.
>
> ❌ **C is incorrect.** Social ability in the Wooldridge and Jennings framework refers to communication using defined agent communication languages in multi-agent contexts — not to the common-language notion of "social" behavior. The ability to escalate to a human might satisfy a practical requirement, but it does not constitute social ability in the technical sense, and social ability alone would not make the system a full agent.
>
> ❌ **D is incorrect.** Fine-tuning concerns the quality of the LLM's outputs, not the architectural properties that determine agent status. Whether the model is fine-tuned has no bearing on whether the surrounding system exhibits autonomy, reactivity, pro-activeness, or social ability.

---

**Question 4.** The ReAct (Reasoning and Acting) pattern structures agent reasoning as alternating Thought → Action → Observation cycles. What cognitive function does the **Thought** step perform that is not performed by a conventional function call in a deterministic program?

A. It converts natural language input into structured API parameters.

B. It selects which tool to invoke and generates the rationale for that selection based on the current context, enabling flexible, context-sensitive control flow.

C. It verifies that the previous action completed without error before proceeding to the next step.

D. It retrieves relevant examples from the agent's few-shot example library to improve output quality.

> **Correct Answer: B**
>
> ✅ **B is correct.** In a deterministic program, the control flow (which function to call next) is specified statically by the programmer. In ReAct, the Thought step uses the LLM to reason about the current situation — including the goal, prior observations, and available tools — and dynamically select the most appropriate next action. This is qualitatively different from a function call: the control flow is generated at runtime by the model's reasoning, not pre-specified by code. This is what enables agents to handle novel situations that the programmer did not anticipate.
>
> ❌ **A is incorrect.** Converting natural language to structured parameters is part of how the agent invokes a tool (a parsing or templating function), not what the Thought step does. Parameter extraction may occur as part of the Action step, but the Thought step's function is reasoning about what action to take, not formatting that action's inputs.
>
> ❌ **C is incorrect.** <a name="review-change-56"></a><mark>The Observation step provides the tool’s result, including any reported error. During the Thought step, the agent decides which tool to use next and why. C describes checking whether an action succeeded, not choosing the next action.</mark> <sup><a href="#user-content-review-note-56">Changed 56</a></sup>
>
> ❌ **D is incorrect.** Few-shot example retrieval is an optional technique for improving LLM performance but is not what defines or characterizes the Thought step in the ReAct pattern. The Thought step can operate with or without retrieved examples; its defining feature is dynamic reasoning about the current context to select the next action.

<a name="review-note-56"></a>
<details>
<summary>Changed 56: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>Error verification is a function of the Observation step — the agent reads the result of the action (including error signals) and incorporates that into its context. The Thought step precedes the action and cannot verify an action that has not yet occurred.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Addresses the timing claim actually made by the option. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>PUB-M1-Q1-03-01</code></p>
<p><a href="#user-content-review-change-56">Back to changed passage</a></p>
</details>



---

**Question 5.** A colleague argues: "We should use an AI agent for this workflow because agents are always more powerful than scripts." Which response best applies Wooldridge and Jennings' framework to evaluate this claim?

A. The colleague is correct: agents are definitionally more capable than scripts because they can use tools, while scripts cannot.

B. The claim is false: scripts are always preferable because they are deterministic and auditable, whereas agents introduce unpredictable behavior.

C. The claim is imprecise: "more powerful" depends on the workflow's environmental properties. For deterministic, fully rule-specifiable workflows, a script may be preferable; for dynamic, partially observable environments, an agent architecture is more appropriate.

D. <a name="review-change-57"></a><mark>The colleague is right for workflows with many steps: an agent’s planning ability makes it better suited to coordinating the work.</mark> <sup><a href="#user-content-review-note-57">Changed 57</a></sup>

<a name="review-note-57"></a>
<details>
<summary>Changed 57: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>The claim is correct only if the agent uses a large language model with at least 70 billion parameters, which is the threshold at which reasoning capability surpasses scripted logic.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the distractor more plausible so the question tests the intended concept rather than easy elimination. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>PUB-M1-Q1-04-01</code></p>
<p><a href="#user-content-review-change-57">Back to changed passage</a></p>
</details>



> **Correct Answer: C**
>
> ✅ **C is correct.** Wooldridge and Jennings' framework implies that agent properties — especially reactivity and pro-activeness — are most valuable in environments that are dynamic, partially observable, and non-deterministic. For workflows that are fully deterministic and can be completely specified in advance, a script is often more appropriate: it is predictable, auditable, and carries no additional overhead. This maps directly onto the Module 1 Workflow Decomposition Framework's distinction between rule-based and non-rule-based workflows. The choice between agent and script is a professional judgment, not a categorical hierarchy.
>
> ❌ **A is incorrect.** The ability to call tools is an architectural feature, not a guarantee of superiority. Scripts can also call APIs and external services. The relevant distinction is whether the system responds to environmental changes and takes goal-directed initiative — not merely whether it can invoke external functions.
>
> ❌ **B is incorrect.** This is an overcorrection. Agents are the appropriate architecture for a wide class of professionally important workflows — particularly those involving unstructured input, dynamic conditions, or multi-step reasoning that cannot be fully pre-specified. Dismissing agents in favor of scripts in all cases ignores the substantial class of problems for which scripted automation is inadequate.
>
> ❌ **D is incorrect.** <a name="review-change-58"></a><mark>A long workflow can still follow a set procedure. A script can collect figures from several spreadsheets, calculate totals, and email a monthly report using fixed rules. What matters is whether you can specify the decisions in advance, not how many steps the workflow contains.</mark> <sup><a href="#user-content-review-note-58">Changed 58</a></sup>

<a name="review-note-58"></a>
<details>
<summary>Changed 58: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>Parameter count is a proxy for model capability, not a meaningful threshold for determining when an agent architecture supersedes scripted logic. The choice of agent vs. script is determined by workflow properties (observability, determinism, goal complexity), not by the size of the underlying model. This option conflates model capability with architectural design choice.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the distractor more plausible so the question tests the intended concept rather than easy elimination. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>PUB-M1-Q1-04-02</code></p>
<p><a href="#user-content-review-change-58">Back to changed passage</a></p>
</details>



---

## Chapter 2 Quiz — The Automation Ecosystem: Three Paradigms, One Spectrum

*Based on Reading Guide 4: Automation Landscape Overview*

---

**Question 1.** An organization needs to automate a workflow in which invoice PDFs received by email are parsed, key fields are extracted, a payment authorization status is checked against an internal database, and an approval or rejection notification is sent to the submitting vendor. Which statement best justifies selecting a **low-code** framework over a no-code platform for this workflow?

A. Low-code is always more appropriate for financial workflows because financial data is too sensitive for no-code platforms.

B. The workflow requires orchestrating multiple heterogeneous systems (email, PDF parsing, internal database, notification) and conditional routing logic that exceeds what most no-code visual builders support without custom scripting.

C. Low-code frameworks cost less per execution than no-code platforms, making them economically superior for any workflow that runs more than once per day.

D. No-code platforms cannot connect to internal databases, so any workflow requiring a database lookup requires a low-code or code-first approach.

> **Correct Answer: B**
>
> ✅ **B is correct.** Low-code frameworks are appropriate when a workflow requires orchestrating multiple heterogeneous systems and applying conditional logic that cannot be expressed within the constraint model of a visual no-code builder. The invoice workflow described involves: parsing unstructured PDF content (non-trivial data extraction), querying an internal database (requiring custom API integration or direct DB connection), and routing output conditionally. These requirements push beyond what most no-code tools handle reliably without workarounds. B correctly uses workflow properties — not categorical preferences — to justify the paradigm selection.
>
> ❌ **A is incorrect.** Financial sensitivity is a data governance concern, not a paradigm selection criterion in isolation. Data governance issues affect all three paradigms differently (no-code introduces vendor server transmission risk; self-hosted low-code eliminates it), but this concern does not categorically exclude no-code — self-hosted n8n, for example, may satisfy data governance requirements for financial workflows. The paradigm choice should be grounded in the specific data handling architecture, not a blanket rule.
>
> ❌ **C is incorrect.** Cost at scale is a legitimate paradigm comparison dimension, but the breakeven point depends on execution volume, platform pricing, and maintenance costs. "More than once per day" is not a meaningful threshold. Cost is one factor in a multi-criteria paradigm selection decision, not a decision rule by itself.
>
> ❌ **D is incorrect.** Many no-code platforms do support database integrations through native connectors (e.g., n8n has PostgreSQL, MySQL, and MongoDB nodes). The limitation is not categorical exclusion from database connectivity but rather the complexity of the conditional logic and heterogeneity of the system landscape, which is captured by option B.

---

**Question 2.** A data science team at a mid-sized enterprise builds a no-code workflow using a third-party cloud automation platform to route weekly performance report data from their analytics tool to a shared Slack channel. <a name="review-change-59"></a><mark>The organization has approved Slack for sharing these reports, but it has not reviewed the automation vendor. The security team later raises a compliance concern.</mark> <sup><a href="#user-content-review-note-59">Changed 59</a></sup> What is the most likely source of that concern?

<a name="review-note-59"></a>
<details>
<summary>Changed 59: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>The security team later raises a compliance concern.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Avoids dismissing an option using a destination-related premise absent from the question. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>PUB-M1-Q2-03-01</code></p>
<p><a href="#user-content-review-change-59">Back to changed passage</a></p>
</details>



A. No-code platforms use visual builders that are not compatible with enterprise security standards.

B. The performance report data is routed through the automation vendor's cloud servers, potentially outside the organization's data processing agreements and regulatory jurisdiction.

C. Slack is an external communication platform that violates internal data residency requirements.

D. No-code workflows cannot be audited, which violates most enterprise compliance frameworks.

> **Correct Answer: B**
>
> ✅ **B is correct.** The primary data governance risk of cloud-hosted no-code platforms is that organizational data — including potentially sensitive performance metrics — is transmitted to and processed on the vendor's servers. Unless a Data Processing Agreement (DPA) is in place and the vendor's server locations comply with applicable data residency regulations (e.g., GDPR, HIPAA, SOC 2), this transmission may constitute a compliance violation. This is the most commonly underweighted factor in paradigm selection, as the Automation Landscape Overview explicitly notes.
>
> ❌ **A is incorrect.** Visual builders are interface design choices, not a security vulnerability in themselves. Enterprise-grade no-code platforms are widely used in regulated industries and are compatible with security standards — the concern is data handling, not the interface paradigm.
>
> <a name="review-change-60"></a><mark>❌</mark> **<mark>C is incorrect</mark>** <mark>in this scenario because the organization has approved Slack for sharing these reports. The data governance concern is the automation vendor’s processing of the data on its cloud servers. The organization has not yet reviewed those arrangements.</mark> <sup><a href="#user-content-review-note-60">Changed 60</a></sup>
>
> ❌ **D is incorrect.** No-code workflows can be audited — most enterprise no-code platforms provide execution logs. The auditability gap is a relative concern compared to code-first approaches (where every decision is in version-controlled code), but it is not a categorical audit impossibility. The more pressing compliance issue is data transmission, not auditability.

<a name="review-note-60"></a>
<details>
<summary>Changed 60: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>C is incorrect</strong> as the primary concern. While Slack data residency may itself be a concern in some regulated environments, the question specifies that the security team is raising a concern about the automation workflow, not the Slack destination. The critical compliance issue is the intermediate routing through the third-party automation vendor's servers, not the final destination.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Avoids dismissing an option using a destination-related premise absent from the question. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>PUB-M1-Q2-03-02</code></p>
<p><a href="#user-content-review-change-60">Back to changed passage</a></p>
</details>



---

**Question 3.** The Automation Landscape Overview states that "the paradigms are not hierarchically ranked." What is the most rigorous professional interpretation of this claim?

A. The three paradigms are equivalent in capability, so practitioners should choose based solely on personal preference.

B. Paradigm selection should be determined by matching the workflow's technical requirements, organizational context, and data governance constraints to the paradigm's comparison profile — not by treating code-first as the "gold standard."

C. No-code tools have become as capable as code-first approaches due to recent platform improvements, eliminating the historical capability gap.

D. Organizations should maintain proficiency in all three paradigms simultaneously to remain flexible, regardless of the specific requirements of any given workflow.

> **Correct Answer: B**
>
> ✅ **B is correct.** The claim that paradigms are not hierarchically ranked means that professional judgment — informed by workflow properties, team capabilities, and organizational context — determines the appropriate paradigm. A seasoned AI engineer who selects a no-code tool for a repetitive, low-complexity administrative workflow is not compromising quality; they are demonstrating appropriate tool selection. The reverse is equally true: deploying a code-first custom agent for a simple notification workflow that n8n would handle reliably is engineering overreach. The paradigm taxonomy is a decision framework, not a capability hierarchy.
>
> ❌ **A is incorrect.** The claim does not mean the paradigms are equivalent in capability — they clearly differ across the six comparison dimensions. "Not hierarchically ranked" refers to the absence of a universal superiority ordering, not to the absence of meaningful capability differences. Personal preference is an inappropriate primary selection criterion.
>
> ❌ **C is incorrect.** Recent platform improvements in no-code tools have expanded their capabilities, but the structural trade-offs described in the overview remain: no-code tools still sacrifice flexibility for accessibility, still carry higher data governance risk in cloud-hosted deployments, and still become cost-inefficient at high execution volumes relative to code-first alternatives. The capability gap has narrowed in some dimensions but has not been eliminated.
>
> ❌ **D is incorrect.** Organizational capability investment is a relevant workforce development consideration, but it does not follow from the "not hierarchically ranked" claim. The point of the claim is about selection criteria for specific workflows, not about team capability breadth. Additionally, maintaining proficiency in all paradigms simultaneously is a resource-intensive aspiration that most organizations calibrate based on their actual workflow portfolio.

---

**Question 4.** An independent researcher with strong Python skills wants to build an automated literature review workflow that fetches papers from multiple academic APIs, extracts key concepts using an LLM, and writes structured summaries to a local database. Which paradigm is most appropriate, and why?

A. No-code, because the researcher does not need the full flexibility of code-first for what is essentially a data pipeline.

B. Low-code (e.g., LangChain), because it provides LLM integration abstractions while allowing custom Python for the API calls and database writes, matching the researcher's skill level and workflow complexity.

C. Code-first (custom Python agents), because data governance requires that all data remain local, which eliminates cloud-hosted no-code options, and the multi-API orchestration exceeds what low-code frameworks support.

D. No-code (n8n), because the researcher can use n8n's HTTP Request node to call any academic API without writing Python.

> **Correct Answer: B**
>
> ✅ **B is correct.** Low-code frameworks like LangChain are specifically designed for workflows that combine LLM reasoning with tool integration (API calls, database operations) and require moderate to complex orchestration. The researcher's Python proficiency means the low-code barrier is manageable, and the workflow — multi-API retrieval, LLM extraction, structured output — is a canonical LLM-agent orchestration task. LangChain provides purpose-built abstractions (tool decorators, chain composition, LLM bindings) that reduce engineering effort compared to building from scratch in pure Python while retaining full control over data handling.
>
> ❌ **A is incorrect.** A no-code platform would likely struggle with the multi-API orchestration, custom LLM prompt engineering, and structured database writes required here. Additionally, cloud-hosted no-code platforms introduce data governance risk for academic data that may be unpublished or proprietary. The researcher's Python skills make low-code or code-first viable and preferable.
>
> ❌ **C is incorrect as the best answer.** Data governance (local data requirement) is a valid concern, but it does not categorically require code-first — low-code frameworks like LangChain can be run entirely locally (with Ollama for the LLM, for instance). The claim that "multi-API orchestration exceeds what low-code frameworks support" is factually incorrect: multi-API orchestration is precisely what LangChain and similar frameworks are designed for. Code-first is a valid option but not required given the available low-code alternatives.
>
> ❌ **D is incorrect.** While n8n's HTTP Request node can call any API, building LLM-extraction logic with structured prompt management, dynamic concept extraction, and conditional output routing within n8n's visual builder would require extensive workarounds. For a researcher with strong Python skills, this approach sacrifices capability without gaining accessibility — the primary benefit of no-code.

---

**Question 5.** According to the Automation Landscape Overview, what is the primary technical reason that code-first automation provides "absolute data governance" in a way that no-code platforms cannot guarantee?

A. Code-first automation uses encryption algorithms that no-code platforms do not support.

B. Code-first automation can be deployed on private infrastructure with local models, ensuring that data never leaves the organization's controlled environment.

C. Code-first automation is subject to stricter regulatory oversight, which forces developers to implement data governance controls.

D. Code-first automation produces human-readable code that can be independently audited, whereas no-code platform logic is proprietary and cannot be inspected.

> **Correct Answer: B**
>
> ✅ **B is correct.** The data governance advantage of code-first automation is architectural: the entire system — including the AI model, the orchestration logic, and the data processing — can be deployed on the organization's private infrastructure. When a local open-weight model (e.g., via Ollama) handles LLM inference and all computation runs on privately controlled servers, data never transits to third-party vendor systems. This is categorically different from a cloud-hosted no-code platform, where the vendor processes the data by design. No encryption scheme can eliminate the governance risk of third-party data processing, because the third party possesses the decrypted data during processing.
>
> ❌ **A is incorrect.** Encryption is a data protection technique available to all paradigms, not a code-first exclusive. Cloud-hosted no-code platforms also use TLS encryption in transit and encryption at rest. The governance issue is not about encryption but about who controls the computational environment where data is processed.
>
> ❌ **C is incorrect.** Code-first automation is not subject to categorically different regulatory oversight than no-code automation. Regulatory requirements apply to the data and the business process, not the tooling paradigm. If anything, the regulatory burden of demonstrating compliance may be higher for code-first because the organization owns the full system and cannot rely on vendor compliance certifications.
>
> ❌ **D is partially true but not the primary reason for "absolute data governance."** Auditability through human-readable code is a genuine advantage of code-first automation for compliance purposes, but it addresses transparency, not data residency. An auditable system can still transmit data to third-party servers. The governance advantage identified in the Automation Landscape Overview is specifically about data residency and computational control, not code readability.

---

## Chapter 3 Quiz — AI Literacy as a New Professional Imperative

*Based on Reading Guide 3: Ng et al. (2021) and Long & Magerko (2020)*

---

**<a name="review-change-61"></a><mark>Question 1.</mark>** <mark>Which statement best explains why Ng et al. (2021) treat knowing and understanding AI as a foundation for using, evaluating, and creating with it?</mark> <sup><a href="#user-content-review-note-61">Changed 61</a></sup>

<a name="review-note-61"></a>
<details>
<summary>Changed 61: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p><strong>Question 1.</strong> Ng et al.'s (2021) four-pillar AI literacy model places "Know and Understand AI" as the foundational pillar. Which statement best explains why this ordering is not merely pedagogical convenience but reflects a structural dependency?</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains the relationship among the literacy areas without assuming a fixed prerequisite ladder. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-01-T01</code></p>
<p><a href="#user-content-review-change-61">Back to changed passage</a></p>
</details>



<a name="review-change-62"></a><mark>A. Learning AI terminology helps people follow instructions and communicate with others who use the same tools.</mark> <sup><a href="#user-content-review-note-62">Changed 62</a></sup>

<a name="review-note-62"></a>
<details>
<summary>Changed 62: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>A. Students must pass a knowledge test before being permitted access to AI tools, which requires foundational knowledge to precede applied skills.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains the relationship among the literacy areas without assuming a fixed prerequisite ladder. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-01-T02</code></p>
<p><a href="#user-content-review-change-62">Back to changed passage</a></p>
</details>



<a name="review-change-63"></a><mark>B. Understanding AI’s capabilities and limits supports choosing appropriate uses, evaluating results, and creating AI-based solutions.</mark> <sup><a href="#user-content-review-note-63">Changed 63</a></sup>

<a name="review-note-63"></a>
<details>
<summary>Changed 63: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>B. Evaluating and creating AI systems presupposes the ability to use and apply them, which in turn presupposes conceptual knowledge of what AI is and how it functions — each pillar depends on the prior one being in place.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains the relationship among the literacy areas without assuming a fixed prerequisite ladder. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-01-T03</code></p>
<p><a href="#user-content-review-change-63">Back to changed passage</a></p>
</details>



<a name="review-change-64"></a><mark>C. Studying AI concepts first builds confidence because conceptual material is easier to learn than practical skills.</mark> <sup><a href="#user-content-review-note-64">Changed 64</a></sup>

<a name="review-note-64"></a>
<details>
<summary>Changed 64: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>C. Foundational knowledge is quickest to teach, so it is placed first to build early learner confidence before introducing more challenging applied skills.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains the relationship among the literacy areas without assuming a fixed prerequisite ladder. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-01-T04</code></p>
<p><a href="#user-content-review-change-64">Back to changed passage</a></p>
</details>



<a name="review-change-65"></a><mark>D. Starting with common concepts makes courses easier to organize and learners’ progress easier to compare.</mark> <sup><a href="#user-content-review-note-65">Changed 65</a></sup>

<a name="review-note-65"></a>
<details>
<summary>Changed 65: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>D. Regulatory compliance requirements mandate that practitioners demonstrate conceptual AI knowledge before deploying AI systems in organizational contexts.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains the relationship among the literacy areas without assuming a fixed prerequisite ladder. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-01-T05</code></p>
<p><a href="#user-content-review-change-65">Back to changed passage</a></p>
</details>



> **Correct Answer: B**
>
> <a name="review-change-66"></a><mark>✅</mark> **<mark>B is correct.</mark>** <mark>Using, evaluating, and creating with AI draw on understanding what it can and cannot do. For example, an AI summary may omit important details. Understanding that limitation helps you decide when to use summaries, check them against the source, and build review into an AI workflow. This relationship does not make ethics a final stage.</mark> <sup><a href="#user-content-review-note-66">Changed 66</a></sup>
>
> <a name="review-change-67"></a><mark>❌</mark> **<mark>A is incorrect.</mark>** <mark>Knowing the terminology can help people follow instructions and communicate. That is a useful benefit, but it does not explain how understanding AI supports evaluating results or creating AI-based solutions.</mark> <sup><a href="#user-content-review-note-67">Changed 67</a></sup>
>
> <a name="review-change-68"></a><mark>❌</mark> **<mark>C is incorrect.</mark>** <mark>The framework connects skills by how they build on one another, not by how easy the material is to learn. Conceptual topics are not necessarily easier than hands-on activities.</mark> <sup><a href="#user-content-review-note-68">Changed 68</a></sup>
>
> <a name="review-change-69"></a><mark>❌</mark> **<mark>D is incorrect.</mark>** <mark>A shared starting point may help instructors organize a course and compare progress. That explains a teaching benefit, not why using, evaluating, and creating with AI draw on conceptual understanding.</mark> <sup><a href="#user-content-review-note-69">Changed 69</a></sup>

<a name="review-note-66"></a>
<details>
<summary>Changed 66: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>✅ <strong>B is correct.</strong> Ng et al.'s sequencing reflects a genuine epistemic dependency: you cannot reliably evaluate or critique an AI system if you have no understanding of how it works; you cannot use an AI tool appropriately if you do not understand what it is capable of and where it fails. The hierarchy is not an arbitrary pedagogical sequence but a dependency structure — the higher pillars presuppose the lower ones. This is why practitioners who skip foundational understanding and go directly to tool use often exhibit characteristic failure patterns: they over-trust outputs, fail to recognize errors, and cannot adapt when tools behave unexpectedly.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains the relationship among the literacy areas without assuming a fixed prerequisite ladder. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-01-T06</code></p>
<p><a href="#user-content-review-change-66">Back to changed passage</a></p>
</details>

<a name="review-note-67"></a>
<details>
<summary>Changed 67: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>A is incorrect.</strong> Ng et al.'s framework is an analytical model of AI literacy competencies, not a gatekeeping policy. The paper does not recommend barring learners from tools until they pass knowledge assessments; it describes the competency dependencies that educators and practitioners should recognize in designing instruction and professional development.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains the relationship among the literacy areas without assuming a fixed prerequisite ladder. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-01-T07</code></p>
<p><a href="#user-content-review-change-67">Back to changed passage</a></p>
</details>

<a name="review-note-68"></a>
<details>
<summary>Changed 68: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>C is incorrect.</strong> Ease of teaching is not the organizational principle behind Ng et al.'s hierarchy. Foundational knowledge (the AI landscape, how models are trained, what ML algorithms do) is not necessarily easier to teach than applied skills — in some contexts, hands-on tool use is more accessible as a starting point. The sequencing reflects competency dependencies, not instructional difficulty.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains the relationship among the literacy areas without assuming a fixed prerequisite ladder. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-01-T08</code></p>
<p><a href="#user-content-review-change-68">Back to changed passage</a></p>
</details>

<a name="review-note-69"></a>
<details>
<summary>Changed 69: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>D is incorrect.</strong> Regulatory compliance requirements for AI practitioners vary widely by jurisdiction, industry, and application domain. Ng et al. do not ground their framework in regulatory mandates; they ground it in a systematic literature review of what competencies practitioners actually need to engage with AI effectively and responsibly.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains the relationship among the literacy areas without assuming a fixed prerequisite ladder. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-01-T09</code></p>
<p><a href="#user-content-review-change-69">Back to changed passage</a></p>
</details>



---

**<a name="review-change-70"></a><mark>Question 2.</mark>** <mark>Long and Magerko (2020) identify “Recognizing AI” as a core AI literacy competency. In a graduate professional context, which option best explains its value across workplace systems?</mark> <sup><a href="#user-content-review-note-70">Changed 70</a></sup>

<a name="review-note-70"></a>
<details>
<summary>Changed 70: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p><strong>Question 2.</strong> Long and Magerko (2020) identify "Recognizing AI" as a core AI literacy competency. In a graduate professional context, what is the primary professional significance of this competency?</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the professional use and limits of recognizing AI more explicit. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-02-T01</code></p>
<p><a href="#user-content-review-change-70">Back to changed passage</a></p>
</details>



<a name="review-change-71"></a><mark>A. It helps researchers examine how authors used AI in a publication and consider the implications for academic integrity.</mark> <sup><a href="#user-content-review-note-71">Changed 71</a></sup>

<a name="review-note-71"></a>
<details>
<summary>Changed 71: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>A. It enables practitioners to identify AI-generated content in research publications, protecting academic integrity.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the professional use and limits of recognizing AI more explicit. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-02-T02</code></p>
<p><a href="#user-content-review-change-71">Back to changed passage</a></p>
</details>



B. It enables practitioners to make informed decisions about data handling, accountability, and oversight in systems where AI components may not be visible or explicitly disclosed.

<a name="review-change-72"></a><mark>C. It helps customer-service teams tell customers when they are interacting with an AI system rather than a human worker.</mark> <sup><a href="#user-content-review-note-72">Changed 72</a></sup>

<a name="review-note-72"></a>
<details>
<summary>Changed 72: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>C. It enables practitioners to distinguish AI systems from human workers in automated customer service contexts, satisfying disclosure requirements.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the professional use and limits of recognizing AI more explicit. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-02-T03</code></p>
<p><a href="#user-content-review-change-72">Back to changed passage</a></p>
</details>



D. It enables practitioners to avoid using AI tools that have not been certified by institutional review processes.

> **Correct Answer: B**
>
> <a name="review-change-73"></a><mark>✅</mark> **<mark>B is correct.</mark>** <mark>AI can be built into familiar workplace software without being obvious. Recognizing its role helps staff check what data it uses and who reviews its outputs. For example, if an AI-generated schedule overlooks an employee’s availability, staff need to know who can correct it. Recognition alone does not show that a system is reliable or approved.</mark> <sup><a href="#user-content-review-note-73">Changed 73</a></sup>
>
> <a name="review-change-74"></a><mark>❌</mark> **<mark>A is incorrect.</mark>** <mark>This is a relevant research application, but B explains the broader role of recognition in workplace oversight. Recognition does not by itself prove that a particular text was AI-generated.</mark> <sup><a href="#user-content-review-note-74">Changed 74</a></sup>
>
> <a name="review-change-75"></a><mark>❌</mark> **<mark>C is incorrect.</mark>** <mark>This is one customer-service application. B explains why recognition matters across systems, including those that do not use a conversational interface.</mark> <sup><a href="#user-content-review-note-75">Changed 75</a></sup>
>
> <a name="review-change-76"></a><mark>❌</mark> **<mark>D is incorrect.</mark>** <mark>Recognizing AI does not establish whether a tool has passed an institutional review. That requires checking the organization’s approval information.</mark> <sup><a href="#user-content-review-note-76">Changed 76</a></sup>

<a name="review-note-73"></a>
<details>
<summary>Changed 73: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>✅ <strong>B is correct.</strong> In professional contexts, AI is frequently embedded in enterprise software, productivity tools, and analytical platforms without explicit disclosure. A practitioner who cannot recognize when AI is making decisions — about credit risk, content moderation, scheduling, or resource allocation — cannot exercise appropriate oversight, assign accountability, or assess the reliability of system outputs. Long and Magerko's "Recognizing AI" competency is professionally significant precisely because AI is pervasive but often invisible, and the consequences of treating AI-generated outputs as if they were rule-based or human-generated outputs can be severe.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the professional use and limits of recognizing AI more explicit. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-02-T04</code></p>
<p><a href="#user-content-review-change-73">Back to changed passage</a></p>
</details>

<a name="review-note-74"></a>
<details>
<summary>Changed 74: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>A is incorrect.</strong> Identifying AI-generated content in publications is a specific application of the competency, not its primary professional significance at the graduate level. Academic integrity applications are real but narrow relative to the systemic organizational significance of recognizing AI decision-making in enterprise and professional contexts.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the professional use and limits of recognizing AI more explicit. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-02-T05</code></p>
<p><a href="#user-content-review-change-74">Back to changed passage</a></p>
</details>

<a name="review-note-75"></a>
<details>
<summary>Changed 75: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>C is incorrect.</strong> Disclosure requirements in customer service are a specific regulatory context (primarily consumer protection regulation). The competency has far broader significance across organizational decision-making contexts where no disclosure requirement exists but where AI is making consequential decisions.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the professional use and limits of recognizing AI more explicit. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-02-T06</code></p>
<p><a href="#user-content-review-change-75">Back to changed passage</a></p>
</details>

<a name="review-note-76"></a>
<details>
<summary>Changed 76: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>D is incorrect.</strong> Institutional review processes for AI tools vary widely and are not a focus of Long and Magerko's framework. The "Recognizing AI" competency is about perceptual and analytical literacy — identifying AI components in systems — not about navigating certification procedures.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the professional use and limits of recognizing AI more explicit. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-02-T07</code></p>
<p><a href="#user-content-review-change-76">Back to changed passage</a></p>
</details>



---

**<a name="review-change-77"></a><mark>Question 3.</mark>** <mark>Ng et al. (2021) and Long & Magerko (2020) describe AI literacy as more than technical skill. Which example best shows that broader literacy?</mark> <sup><a href="#user-content-review-note-77">Changed 77</a></sup>

<a name="review-note-77"></a>
<details>
<summary>Changed 77: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p><strong>Question 3.</strong> Both Ng et al. (2021) and Long &#x26; Magerko (2020) argue that AI literacy is not reducible to technical proficiency with AI tools. Which of the following competency descriptions best illustrates the dimension of AI literacy that cannot be reduced to technical skill?</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the ethical-judgment distinction easier to follow without treating technical work and ethical understanding as unrelated. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-03-T01</code></p>
<p><a href="#user-content-review-change-77">Back to changed passage</a></p>
</details>



<a name="review-change-78"></a><mark>A. The ability to write a Python function that sends a request to a large language model and processes its response.</mark> <sup><a href="#user-content-review-note-78">Changed 78</a></sup>

<a name="review-note-78"></a>
<details>
<summary>Changed 78: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>A. The ability to write a Python function that calls an LLM API and parses the JSON response.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the ethical-judgment distinction easier to follow without treating technical work and ethical understanding as unrelated. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-03-T02</code></p>
<p><a href="#user-content-review-change-78">Back to changed passage</a></p>
</details>



<a name="review-change-79"></a><mark>B. The ability to fine-tune a pre-trained language model using examples from a particular field.</mark> <sup><a href="#user-content-review-note-79">Changed 79</a></sup>

<a name="review-note-79"></a>
<details>
<summary>Changed 79: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>B. The ability to fine-tune a pre-trained language model on a domain-specific dataset using transfer learning.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the ethical-judgment distinction easier to follow without treating technical work and ethical understanding as unrelated. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-03-T03</code></p>
<p><a href="#user-content-review-change-79">Back to changed passage</a></p>
</details>



<a name="review-change-80"></a><mark>C. The ability to identify which groups a proposed AI hiring-screening system is most likely to harm and explain why this is a matter of justice.</mark> <sup><a href="#user-content-review-note-80">Changed 80</a></sup>

<a name="review-note-80"></a>
<details>
<summary>Changed 80: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>C. The ability to identify the populations most likely to be adversely affected by a proposed AI-based hiring screening system and articulate why those effects constitute a justice concern.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the ethical-judgment distinction easier to follow without treating technical work and ethical understanding as unrelated. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-03-T04</code></p>
<p><a href="#user-content-review-change-80">Back to changed passage</a></p>
</details>



<a name="review-change-81"></a><mark>D. The ability to configure an n8n workflow that uses AI to identify an email’s purpose and route it.</mark> <sup><a href="#user-content-review-note-81">Changed 81</a></sup>

<a name="review-note-81"></a>
<details>
<summary>Changed 81: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>D. The ability to configure an n8n workflow to route incoming emails based on NLP-classified intent labels.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the ethical-judgment distinction easier to follow without treating technical work and ethical understanding as unrelated. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-03-T05</code></p>
<p><a href="#user-content-review-change-81">Back to changed passage</a></p>
</details>



> **Correct Answer: C**
>
> <a name="review-change-82"></a><mark>✅</mark> **<mark>C is correct.</mark>** <mark>This is sociotechnical literacy: understanding both how a system works and how it affects people. In hiring, that includes asking which groups could be disadvantaged, whose interests shape the system, and whether it reinforces existing inequalities. These questions connect with Long and Magerko’s discussion of ethics and Ng et al.’s AI Ethics aspect. Technical skills can help investigate the effects, but judging whether they are fair also requires ethical reasoning.</mark> <sup><a href="#user-content-review-note-82">Changed 82</a></sup>
>
> <a name="review-change-83"></a><mark>❌</mark> **<mark>A is incorrect.</mark>** <mark>This option describes writing code to request and process a model’s response. It does not describe judging the consequences of using that response.</mark> <sup><a href="#user-content-review-note-83">Changed 83</a></sup>
>
> <a name="review-change-84"></a><mark>❌</mark> **<mark>B is incorrect.</mark>** <mark>This option describes adapting a model for a particular field. It does not describe checking whether the adaptation introduces or increases bias, or judging who could be harmed.</mark> <sup><a href="#user-content-review-note-84">Changed 84</a></sup>
>
> <a name="review-change-85"></a><mark>❌</mark> **<mark>D is incorrect.</mark>** <mark>This option describes configuring email routing, not judging its effects on people. For example, could routing errors cause some people’s requests to be overlooked?</mark> <sup><a href="#user-content-review-note-85">Changed 85</a></sup>

<a name="review-note-82"></a>
<details>
<summary>Changed 82: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>✅ <strong>C is correct.</strong> Identifying affected populations and articulating their concerns as justice issues requires sociotechnical literacy — understanding both how the system works technically and how it interacts with social structures, power asymmetries, and historical inequities. This competency draws on Long and Magerko's ethical and societal understanding family and Ng et al.'s AI Ethics pillar. It cannot be reduced to programming skill or tool operation because it requires the practitioner to reason about social consequences, not just technical function. This is precisely the dimension of AI literacy both papers argue is distinct from and irreducible to technical competency.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the ethical-judgment distinction easier to follow without treating technical work and ethical understanding as unrelated. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-03-T06</code></p>
<p><a href="#user-content-review-change-82">Back to changed passage</a></p>
</details>

<a name="review-note-83"></a>
<details>
<summary>Changed 83: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>A is incorrect.</strong> This is a purely technical skill — API integration and data parsing — with no AI literacy dimension that goes beyond coding competency. It corresponds to the "Use and Apply" pillar, not the ethical or critical evaluation pillars.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the ethical-judgment distinction easier to follow without treating technical work and ethical understanding as unrelated. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-03-T07</code></p>
<p><a href="#user-content-review-change-83">Back to changed passage</a></p>
</details>

<a name="review-note-84"></a>
<details>
<summary>Changed 84: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>B is incorrect.</strong> Fine-tuning is a sophisticated technical skill, but it remains within the technical dimension of AI literacy. Understanding that fine-tuning can introduce or amplify biases would be a non-technical dimension, but the competency as stated ("the ability to fine-tune") is entirely technical.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the ethical-judgment distinction easier to follow without treating technical work and ethical understanding as unrelated. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-03-T08</code></p>
<p><a href="#user-content-review-change-84">Back to changed passage</a></p>
</details>

<a name="review-note-85"></a>
<details>
<summary>Changed 85: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>D is incorrect.</strong> Configuring an n8n workflow is an applied tool-use competency — important, but technical in nature. Whether the NLP classification is appropriate for the use case, whether it introduces bias in email routing, or who is affected if it fails are the non-technical literacy dimensions; the configuration itself is not.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the ethical-judgment distinction easier to follow without treating technical work and ethical understanding as unrelated. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-03-T09</code></p>
<p><a href="#user-content-review-change-85">Back to changed passage</a></p>
</details>



---

**<a name="review-change-86"></a><mark>Question 4.</mark>** <mark>Apply Ng et al.’s (2021) AI literacy framework to a system that learns from data. Which feature most directly calls for AI-specific understanding alongside digital literacy and data literacy?</mark> <sup><a href="#user-content-review-note-86">Changed 86</a></sup>

<a name="review-note-86"></a>
<details>
<summary>Changed 86: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p><strong>Question 4.</strong> Ng et al. (2021) distinguish AI literacy from digital literacy and data literacy, arguing that AI-specific competencies are not captured by existing frameworks. Which property of AI systems most directly necessitates a distinct literacy framework?</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Qualifies claims about learned and probabilistic behavior instead of treating them as universal properties of all AI. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-04-T01</code></p>
<p><a href="#user-content-review-change-86">Back to changed passage</a></p>
</details>



A. AI systems are more expensive to operate than traditional software, requiring practitioners to understand cost-benefit analysis in a new domain.

<a name="review-change-87"></a><mark>B. The system’s outputs depend on patterns learned from training data. Users need to judge how reliable those outputs are, especially with unfamiliar tasks or data.</mark> <sup><a href="#user-content-review-note-87">Changed 87</a></sup>

<a name="review-note-87"></a>
<details>
<summary>Changed 87: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>B. AI systems make probabilistic, context-sensitive inferences rather than executing deterministic rules, which means that understanding their behavior requires reasoning about uncertainty, training distributions, and failure modes that do not exist in traditional software.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Qualifies claims about learned and probabilistic behavior instead of treating them as universal properties of all AI. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-04-T02</code></p>
<p><a href="#user-content-review-change-87">Back to changed passage</a></p>
</details>



C. AI systems are developed by specialized research teams whose internal methods are not accessible to ordinary practitioners, requiring a specific literacy for interfacing with vendor products.

D. AI systems are regulated differently than traditional software, necessitating a separate compliance literacy framework.

> **Correct Answer: B**
>
> <a name="review-change-88"></a><mark>✅</mark> **<mark>B is correct.</mark>** <mark>A model trained to sort one department’s requests may struggle with another department’s terminology. The training distribution describes the kinds of examples the model learns from and how common they are. When workplace data differs substantially from those examples, the model may make more errors. Users need to check how well it performs on the tasks and data they actually have.</mark> <sup><a href="#user-content-review-note-88">Changed 88</a></sup>
>
> <a name="review-change-89"></a><mark>❌</mark> **<mark>A is incorrect.</mark>** <mark>Cost-benefit analysis matters when adopting any technology. A higher operating cost would not explain why users need to understand how a model learns from data.</mark> <sup><a href="#user-content-review-note-89">Changed 89</a></sup>
>
> <a name="review-change-90"></a><mark>❌</mark> **<mark>C is incorrect.</mark>** <mark>Limited access to a vendor’s methods is not unique to AI. Even when a model’s methods are public, users still need to understand the limits of what it learned.</mark> <sup><a href="#user-content-review-note-90">Changed 90</a></sup>
>
> <a name="review-change-91"></a><mark>❌</mark> **<mark>D is incorrect.</mark>** <mark>Regulations can affect how AI is used, but they do not explain the learned behavior described in B. The NIST AI RMF, introduced in Chapter 5, is a voluntary framework for managing AI risks, not a regulation.</mark> <sup><a href="#user-content-review-note-91">Changed 91</a></sup>

<a name="review-note-88"></a>
<details>
<summary>Changed 88: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>✅ <strong>B is correct.</strong> The fundamental property that distinguishes AI systems from traditional software — and that necessitates a distinct literacy — is their probabilistic, learned behavior. Traditional software executes deterministic rules that can be read and predicted from the code. AI systems (particularly ML-based systems) generate outputs from statistical patterns in training data; their behavior is not directly readable from their parameters, may vary with context, and can fail in ways that have no analogue in rule-based systems (e.g., distributional shift, hallucination, adversarial vulnerability). Understanding these failure modes, reasoning about uncertainty in outputs, and evaluating whether a model's training distribution matches the deployment context are competencies that digital literacy and data literacy frameworks did not anticipate.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Qualifies claims about learned and probabilistic behavior instead of treating them as universal properties of all AI. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-04-T03</code></p>
<p><a href="#user-content-review-change-88">Back to changed passage</a></p>
</details>

<a name="review-note-89"></a>
<details>
<summary>Changed 89: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>A is incorrect.</strong> Cost considerations are a practical matter for any technology adoption decision. They may require economic literacy but do not constitute a distinct literacy framework. Moreover, cost understanding is not what Ng et al. identify as the basis for AI literacy's distinctiveness.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Qualifies claims about learned and probabilistic behavior instead of treating them as universal properties of all AI. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-04-T04</code></p>
<p><a href="#user-content-review-change-89">Back to changed passage</a></p>
</details>

<a name="review-note-90"></a>
<details>
<summary>Changed 90: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>C is incorrect.</strong> Vendor opacity is a real challenge, but it characterizes many commercial software categories (enterprise ERP systems, for example) — it is not unique to AI. The distinctiveness of AI literacy derives from the nature of learned, probabilistic systems, not from the organizational opacity of AI vendors.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Qualifies claims about learned and probabilistic behavior instead of treating them as universal properties of all AI. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-04-T05</code></p>
<p><a href="#user-content-review-change-90">Back to changed passage</a></p>
</details>

<a name="review-note-91"></a>
<details>
<summary>Changed 91: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>D is incorrect.</strong> Regulatory compliance is domain- and jurisdiction-specific and does not constitute an AI-specific literacy framework. The NIST AI RMF (Chapter 5) addresses AI governance, but this is a compliance instrument, not what Ng et al. identify as the basis for AI literacy's distinctiveness from digital and data literacy.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Describes the NIST AI RMF as a risk-management framework rather than a compliance instrument.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-05-T01</code></p>
<p><a href="#user-content-review-change-91">Back to changed passage</a></p>
</details>



---

**<a name="review-change-92"></a><mark>Question 5.</mark>** <mark>Long and Magerko (2020) include the ability to “communicate and collaborate effectively with AI” in their definition of AI literacy. How does this differ from prompting an LLM effectively?</mark> <sup><a href="#user-content-review-note-92">Changed 92</a></sup>

<a name="review-note-92"></a>
<details>
<summary>Changed 92: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p><strong>Question 5.</strong> Long and Magerko (2020) define AI literacy as including "the ability to communicate and collaborate effectively with AI." How does this competency differ from the ability to prompt an LLM effectively?</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Separates the cited definition from the course’s applications and clarifies what learners can examine about an AI system. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-06-T06</code></p>
<p><a href="#user-content-review-change-92">Back to changed passage</a></p>
</details>



A. It does not differ — effective prompting is the operational definition of communicating with AI.

<a name="review-change-93"></a><mark>B. Effective prompting is one part of AI collaboration. Broader skills include understanding a tool’s capabilities and limits, checking its outputs and any explanations, and deciding when not to use it. They also include communicating AI-generated results accurately to non-specialists.</mark> <sup><a href="#user-content-review-note-93">Changed 93</a></sup>

<a name="review-note-93"></a>
<details>
<summary>Changed 93: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>B. Effective prompting is one technical implementation of communication with AI; the broader competency also includes understanding the model's reasoning process, calibrating trust in outputs, recognizing when AI collaboration is inappropriate, and communicating AI-generated results accurately to non-specialist audiences.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Separates the cited definition from the course’s applications and clarifies what learners can examine about an AI system. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-06-T01</code></p>
<p><a href="#user-content-review-change-93">Back to changed passage</a></p>
</details>



C. Communicating with AI refers specifically to using natural language APIs, whereas prompting is a technique applied to chat interfaces — they address different technical contexts.

D. The ability to communicate with AI is a metacognitive competency about understanding one's own thought processes when using AI tools, rather than the interpersonal communication skills implied by the word "communicate."

> **Correct Answer: B**
>
> <a name="review-change-94"></a><mark>✅</mark> **<mark>B is correct.</mark>** <mark>Long and Magerko describe AI literacy as including both collaboration and critical evaluation. In this course, that means judging whether AI is suitable for a task, checking results, and explaining their limitations to others. For example, a clear prompt may produce a policy summary that leaves out an important exception. You need to compare the summary with the policy before passing it on. An AI-generated explanation does not replace that check.</mark> <sup><a href="#user-content-review-note-94">Changed 94</a></sup>
>
> <a name="review-change-95"></a><mark>❌</mark> **<mark>A is incorrect.</mark>** <mark>Prompting is part of communication with AI, not the whole competency. Clear instructions alone do not establish whether an answer is accurate or whether AI is suitable for the task.</mark> <sup><a href="#user-content-review-note-95">Changed 95</a></sup>
>
> <a name="review-change-96"></a><mark>❌</mark> **<mark>C is incorrect.</mark>** <mark>You can send prompts through either a chat interface or an API. The broader competency concerns how you use and evaluate the results, not which interface carries the prompt.</mark> <sup><a href="#user-content-review-note-96">Changed 96</a></sup>
>
> <a name="review-change-97"></a><mark>❌</mark> **<mark>D is incorrect.</mark>** <mark>Metacognition means reflecting on your own thinking. That can help when using AI, but D leaves out the broader skills in B, including evaluating outputs and communicating results to others.</mark> <sup><a href="#user-content-review-note-97">Changed 97</a></sup>

<a name="review-note-94"></a>
<details>
<summary>Changed 94: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>✅ <strong>B is correct.</strong> Long and Magerko's competency encompasses a multi-layered set of practices. Effective prompting — crafting inputs that reliably elicit the desired output — is one technical skill within this competency. But communication and collaboration with AI also requires: understanding why the model responds as it does (interpretability literacy), knowing when to trust versus verify outputs (epistemic calibration), recognizing use cases where AI collaboration introduces risk rather than value (critical evaluation), and translating AI-generated insights accurately to stakeholders who did not participate in the AI interaction (communication to non-specialists). These dimensions go well beyond prompt engineering.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Separates the cited definition from the course’s applications and clarifies what learners can examine about an AI system. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-06-T02</code></p>
<p><a href="#user-content-review-change-94">Back to changed passage</a></p>
</details>

<a name="review-note-95"></a>
<details>
<summary>Changed 95: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>A is incorrect.</strong> Reducing "communicate and collaborate with AI" to prompting skill conflates a technical sub-skill with the full competency. Long and Magerko explicitly include critical evaluation, societal awareness, and communication to non-specialists as components of AI literacy — dimensions that cannot be captured by prompt engineering ability alone.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Separates the cited definition from the course’s applications and clarifies what learners can examine about an AI system. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-06-T03</code></p>
<p><a href="#user-content-review-change-95">Back to changed passage</a></p>
</details>

<a name="review-note-96"></a>
<details>
<summary>Changed 96: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>C is incorrect.</strong> Long and Magerko do not draw a technical distinction between natural language APIs and chat interfaces in defining this competency. The distinction between prompting and communication is conceptual — about depth and breadth of competency — not a matter of which technical interface is used.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Separates the cited definition from the course’s applications and clarifies what learners can examine about an AI system. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-06-T04</code></p>
<p><a href="#user-content-review-change-96">Back to changed passage</a></p>
</details>

<a name="review-note-97"></a>
<details>
<summary>Changed 97: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>D is incorrect.</strong> While metacognitive awareness is a valuable professional competency, Long and Magerko's "communicate and collaborate with AI" is not defined primarily as metacognitive. It includes outward-facing communication skills (explaining AI results to stakeholders) and practical collaboration patterns with AI systems — it is not primarily an introspective competency.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Separates the cited definition from the course’s applications and clarifies what learners can examine about an AI system. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q3-06-T05</code></p>
<p><a href="#user-content-review-change-97">Back to changed passage</a></p>
</details>



---

## Chapter 4 Quiz — Workflow Thinking as a Professional Competency

*Based on Reading Guide 2: Wing (2006) and Wooldridge & Jennings (1995)*

---

**<a name="review-change-98"></a><mark>Question 1.</mark>** <mark>Jeannette Wing (2006) discusses abstraction as part of computational thinking. In the Module 1 Workflow Decomposition Framework, which activity best demonstrates abstraction?</mark> <sup><a href="#user-content-review-note-98">Changed 98</a></sup>

<a name="review-note-98"></a>
<details>
<summary>Changed 98: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p><strong>Question 1.</strong> Jeannette Wing (2006) argues that abstraction is the most important cognitive skill in computational thinking. In the context of the Module 1 Workflow Decomposition Framework, which activity best demonstrates abstraction as Wing defines it?</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Removes unsupported source wording and explains the abstraction distinction more directly. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-01-T01</code></p>
<p><a href="#user-content-review-change-98">Back to changed passage</a></p>
</details>



A. Listing every click and keyboard shortcut required to complete a workflow step, so that the specification is unambiguous.

B. Identifying the logical input, transformation, and output of each workflow step while omitting implementation-specific details that would change if the tool were replaced.

<a name="review-change-99"></a><mark>C. Drawing a flowchart of all decision points in the workflow using BPMN (Business Process Model and Notation).</mark> <sup><a href="#user-content-review-note-99">Changed 99</a></sup>

<a name="review-note-99"></a>
<details>
<summary>Changed 99: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>C. Drawing a visual flowchart of all decision points in the workflow using standardized BPMN notation.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Removes unsupported source wording and explains the abstraction distinction more directly. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-01-T02</code></p>
<p><a href="#user-content-review-change-99">Back to changed passage</a></p>
</details>



<a name="review-change-100"></a><mark>D. Timing each workflow step to establish a baseline for measuring automation's return on investment (ROI).</mark> <sup><a href="#user-content-review-note-100">Changed 100</a></sup>

<a name="review-note-100"></a>
<details>
<summary>Changed 100: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>D. Timing each step of the workflow to establish a quantitative baseline for measuring automation ROI.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Removes unsupported source wording and explains the abstraction distinction more directly. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-01-T03</code></p>
<p><a href="#user-content-review-change-100">Back to changed passage</a></p>
</details>



> **Correct Answer: B**
>
> <a name="review-change-101"></a><mark>✅</mark> **<mark>B is correct.</mark>** <mark>Wing (2006) discusses abstraction as a way to focus on relevant aspects of a problem. B identifies a step's input, what the step does, and its output without tying that logic to a particular tool. For example, checking invoice numbers for duplicates describes the task without specifying which spreadsheet buttons to click. The task's logic can stay the same even when the tool-specific instructions change.</mark> <sup><a href="#user-content-review-note-101">Changed 101</a></sup>
>
> <a name="review-change-102"></a><mark>❌</mark> **<mark>A is incorrect.</mark>** <mark>Click-by-click instructions describe how to use a particular tool. They can help someone carry out the task, but may need updating if the interface or tool changes. B is a better example of abstraction because it separates the step's logic from those tool-specific instructions.</mark> <sup><a href="#user-content-review-note-102">Changed 102</a></sup>
>
> <a name="review-change-103"></a><mark>❌</mark> **<mark>C is incorrect.</mark>** <mark>BPMN is a standard for modeling business processes. A BPMN diagram can express abstraction, but using the notation alone does not show which details are essential. B is the better answer because it explicitly separates a step's logic from tool-specific details.</mark> <sup><a href="#user-content-review-note-103">Changed 103</a></sup>
>
> <a name="review-change-104"></a><mark>❌</mark> **<mark>D is incorrect.</mark>** <mark>Timing steps provides a baseline for assessing automation's return on investment (ROI). Timing alone does not identify a step's essential logic. B demonstrates abstraction by separating that logic from tool-specific details.</mark> <sup><a href="#user-content-review-note-104">Changed 104</a></sup>

<a name="review-note-101"></a>
<details>
<summary>Changed 101: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>✅ <strong>B is correct.</strong> Wing defines abstraction as "suppressing irrelevant detail to expose the essential structure of a problem." In workflow decomposition, this means specifying what a step does (its logical function: what goes in, what happens, what comes out) independently of how it is currently implemented (which application, which button, which keyboard shortcut). A specification that abstracts appropriately remains valid even if the underlying tool changes, and it communicates the step's function clearly to a system — human or AI — that might implement it differently. This is what makes a workflow specification generalizable.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Removes unsupported source wording and explains the abstraction distinction more directly. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-01-T04</code></p>
<p><a href="#user-content-review-change-101">Back to changed passage</a></p>
</details>

<a name="review-note-102"></a>
<details>
<summary>Changed 102: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>A is incorrect.</strong> Listing every click and keyboard shortcut is the opposite of abstraction — it is maximal concreteness at the implementation level. While such specificity might be appropriate for a narrow training document, it produces a workflow specification that is brittle (any interface change breaks it) and non-transferable (it cannot guide an agent using a different tool to accomplish the same step).</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Removes unsupported source wording and explains the abstraction distinction more directly. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-01-T05</code></p>
<p><a href="#user-content-review-change-102">Back to changed passage</a></p>
</details>

<a name="review-note-103"></a>
<details>
<summary>Changed 103: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>C is incorrect.</strong> BPMN flowcharting is a useful visualization and formalization tool, but drawing a flowchart is not itself abstraction in Wing's sense. The quality of the abstraction depends on what level of detail is included in the flowchart, not on the notation used.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Removes unsupported source wording and explains the abstraction distinction more directly. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-01-T06</code></p>
<p><a href="#user-content-review-change-103">Back to changed passage</a></p>
</details>

<a name="review-note-104"></a>
<details>
<summary>Changed 104: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>D is incorrect.</strong> Timing steps is a measurement activity that produces quantitative data for ROI analysis — it is relevant to the automation assessment but is not an instance of abstraction. Abstraction is a cognitive process of structural reasoning, not measurement.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Removes unsupported source wording and explains the abstraction distinction more directly. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-01-T07</code></p>
<p><a href="#user-content-review-change-104">Back to changed passage</a></p>
</details>



---

**<a name="review-change-105"></a><mark>Question 2.</mark>** <mark>In the Module 1 Two-Dimensional Automation Assessment Framework, a workflow step scores</mark> **<mark>5 on Dimension 1 (Rule-Based Specification)</mark>**<mark>. What does this score mean? What does it tell you about the step's contribution to automation potential?</mark> <sup><a href="#user-content-review-note-105">Changed 105</a></sup>

<a name="review-note-105"></a>
<details>
<summary>Changed 105: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p><strong>Question 2.</strong> In the Module 1 Two-Dimensional Automation Assessment Framework, a workflow step is scored <strong>5 on Dimension 1 (Rule-Based Specification)</strong>. What does this score mean, and what does it imply for that step's contribution to the overall automation potential?</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Clarifies what a rule-based rating means and avoids treating specified rules as a guarantee of reliable execution. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-02-T01</code></p>
<p><a href="#user-content-review-change-105">Back to changed passage</a></p>
</details>



<a name="review-change-106"></a><mark>A. The step can be specified by deterministic rules for every expected input. The rules specify the same action for the same input, without case-by-case human judgment. This maximizes the step's contribution to automation potential on Dimension 1.</mark> <sup><a href="#user-content-review-note-106">Changed 106</a></sup>

<a name="review-note-106"></a>
<details>
<summary>Changed 106: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>A. The step is fully deterministic: every valid input maps to a single correct output by a rule that applies consistently without human judgment. This maximizes the step's contribution to automation potential.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Clarifies what a rule-based rating means and avoids treating specified rules as a guarantee of reliable execution. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-02-T02</code></p>
<p><a href="#user-content-review-change-106">Back to changed passage</a></p>
</details>



<a name="review-change-107"></a><mark>B. The step follows rules for most expected inputs, but some still require case-by-case human judgment. This gives the step the highest contribution to automation potential on Dimension 1 because most inputs are covered.</mark> <sup><a href="#user-content-review-note-107">Changed 107</a></sup>

<a name="review-note-107"></a>
<details>
<summary>Changed 107: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>B. The step is highly complex and requires five distinct sub-steps, each of which must be handled separately by the automation framework.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Clarifies what a rule-based rating means and avoids treating specified rules as a guarantee of reliable execution. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-02-T03</code></p>
<p><a href="#user-content-review-change-107">Back to changed passage</a></p>
</details>



<a name="review-change-108"></a><mark>C. The score indicates high consequence severity: an error could cause serious harm or be irreversible. These consequences reduce the step's contribution to automation potential.</mark> <sup><a href="#user-content-review-note-108">Changed 108</a></sup>

<a name="review-note-108"></a>
<details>
<summary>Changed 108: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>C. The step has been implemented successfully in five previous automation projects and is therefore low-risk to automate.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Clarifies what a rule-based rating means and avoids treating specified rules as a guarantee of reliable execution. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-02-T04</code></p>
<p><a href="#user-content-review-change-108">Back to changed passage</a></p>
</details>



<a name="review-change-109"></a><mark>D. The score indicates that the step is repetitive and time-consuming. This gives it the highest contribution to automation potential on Dimension 1 because automation could reduce staff workload.</mark> <sup><a href="#user-content-review-note-109">Changed 109</a></sup>

<a name="review-note-109"></a>
<details>
<summary>Changed 109: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>D. The step affects five or more downstream steps, making it a high-leverage point in the workflow architecture.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Clarifies what a rule-based rating means and avoids treating specified rules as a guarantee of reliable execution. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-02-T05</code></p>
<p><a href="#user-content-review-change-109">Back to changed passage</a></p>
</details>



> **Correct Answer: A**
>
> <a name="review-change-110"></a><mark>✅</mark> **<mark>A is correct.</mark>** <mark>A score of 5 means the step can be specified by deterministic rules for every expected input, without case-by-case human judgment. This is the highest contribution to automation potential on Dimension 1. For example, checking whether an invoice number appears more than once in column A uses the same yes/no rule each time. The rating does not guarantee that the automation will work correctly or that errors would be harmless.</mark> <sup><a href="#user-content-review-note-110">Changed 110</a></sup>
>
> <a name="review-change-111"></a><mark>❌</mark> **<mark>B is incorrect.</mark>** <mark>A score of 5 means deterministic rules can specify what to do for every expected input, not just most. B still requires case-by-case human judgment for some expected inputs, so it does not qualify for the highest rating on Dimension 1.</mark> <sup><a href="#user-content-review-note-111">Changed 111</a></sup>
>
> <a name="review-change-112"></a><mark>❌</mark> **<mark>C is incorrect.</mark>** <mark>C describes Consequence Severity (Dimension 2), not Rule-Based Specification (Dimension 1). A fully rule-based step can still have severe consequences if it goes wrong, but its Dimension 1 score does not tell us how serious an error would be.</mark> <sup><a href="#user-content-review-note-112">Changed 112</a></sup>
>
> <a name="review-change-113"></a><mark>❌</mark> **<mark>D is incorrect.</mark>** <mark>Repetition and time spent can make a step worth examining for automation. Dimension 1 measures how fully the step can be specified by rules, not how much staff time automation might save.</mark> <sup><a href="#user-content-review-note-113">Changed 113</a></sup>

<a name="review-note-110"></a>
<details>
<summary>Changed 110: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>✅ <strong>A is correct.</strong> Dimension 1 scores measure how fully a step can be specified as a deterministic rule applicable consistently across all inputs. A score of 5 means the step requires zero human judgment — every valid input maps to a single, unambiguous correct output through a rule the agent can execute reliably. This is the highest possible contribution to automation potential on Dimension 1. For example, "check whether invoice number appears more than once in column A" is fully rule-based: the answer is binary (yes/no) and applies the same logic regardless of the invoice's content.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Clarifies what a rule-based rating means and avoids treating specified rules as a guarantee of reliable execution. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-02-T06</code></p>
<p><a href="#user-content-review-change-110">Back to changed passage</a></p>
</details>

<a name="review-note-111"></a>
<details>
<summary>Changed 111: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>B is incorrect.</strong> The Dimension 1 scale measures judgment-vs.-rule specification, not step complexity or sub-step count. A step with five sub-steps could score anywhere on the 1–5 scale, depending on how rule-specifiable those sub-steps are.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Clarifies what a rule-based rating means and avoids treating specified rules as a guarantee of reliable execution. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-02-T07</code></p>
<p><a href="#user-content-review-change-111">Back to changed passage</a></p>
</details>

<a name="review-note-112"></a>
<details>
<summary>Changed 112: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>C is incorrect.</strong> Dimension 1 is a structural assessment of the step's specification properties, not a historical record of past automation attempts. Prior successful implementations are useful empirical evidence but do not define the scale.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Clarifies what a rule-based rating means and avoids treating specified rules as a guarantee of reliable execution. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-02-T08</code></p>
<p><a href="#user-content-review-change-112">Back to changed passage</a></p>
</details>

<a name="review-note-113"></a>
<details>
<summary>Changed 113: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>D is incorrect.</strong> The number of downstream steps affected by a given step describes its blast radius — a concept related to Dimension 2 (Consequence Severity), not Dimension 1. The dimensions measure independent properties and should not be conflated.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Clarifies what a rule-based rating means and avoids treating specified rules as a guarantee of reliable execution. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-02-T09</code></p>
<p><a href="#user-content-review-change-113">Back to changed passage</a></p>
</details>



---

**<a name="review-change-114"></a><mark>Question 3.</mark>** <mark>A workflow scores</mark> **<mark>5 on Dimension 1 (Rule-Based Specification)</mark>** <mark>and</mark> **<mark>5 on Dimension 2 (Consequence Severity)</mark>**<mark>. What does the Two-Dimensional Assessment Framework require for this workflow?</mark> <sup><a href="#user-content-review-note-114">Changed 114</a></sup>

<a name="review-note-114"></a>
<details>
<summary>Changed 114: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p><strong>Question 3.</strong> A workflow has the following profile: Dimension 1 (Rule-Based) = 5, Dimension 2 (Consequence Severity) = 5. What does the Two-Dimensional Assessment Framework prescribe for this workflow?</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Treats the two ratings as an initial assessment, not proof of feasibility, and clarifies the role of safeguards and redesign. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-03-T01</code></p>
<p><a href="#user-content-review-change-114">Back to changed passage</a></p>
</details>



<a name="review-change-115"></a><mark>A. High consequence severity always rules out automation, regardless of how rule-based the workflow is.</mark> <sup><a href="#user-content-review-note-115">Changed 115</a></sup>

<a name="review-note-115"></a>
<details>
<summary>Changed 115: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>A. Full automation is contraindicated: high consequence severity always rules out automation regardless of how rule-based the workflow is.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Treats the two ratings as an initial assessment, not proof of feasibility, and clarifies the role of safeguards and redesign. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-03-T02</code></p>
<p><a href="#user-content-review-change-115">Back to changed passage</a></p>
</details>



B. The workflow can be automated immediately because the high rule-based score eliminates the risk implied by the high consequence severity.

<a name="review-change-116"></a><mark>C. Automation may be feasible, but it requires human-oversight checkpoints, extensive testing, and explicit approval gates before any irreversible action is taken.</mark> <sup><a href="#user-content-review-note-116">Changed 116</a></sup>

<a name="review-note-116"></a>
<details>
<summary>Changed 116: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>C. Automation is feasible but requires human-oversight checkpoints, extensive testing, and explicit approval gates before any irreversible action is taken.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Treats the two ratings as an initial assessment, not proof of feasibility, and clarifies the role of safeguards and redesign. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-03-T03</code></p>
<p><a href="#user-content-review-change-116">Back to changed passage</a></p>
</details>



D. The workflow should be redesigned to reduce consequence severity before any automation decision is made.

> **Correct Answer: C**
>
> <a name="review-change-117"></a><mark>✅</mark> **<mark>C is correct.</mark>** <mark>The framework produces a two-dimensional profile, not a single go/no-go score. The steps can be specified by rules, but errors could still have serious consequences. Automation is not ruled out, but it requires human-oversight checkpoints, extensive testing, and explicit approval gates before any irreversible action. Ongoing monitoring is also needed to detect problems during use. The ratings alone do not establish that an implementation is feasible or ready to use.</mark> <sup><a href="#user-content-review-note-117">Changed 117</a></sup>
>
> <a name="review-change-118"></a><mark>❌</mark> **<mark>A is incorrect.</mark>** <mark>The framework does not treat high consequence severity as an automatic ban on automation. Instead, it requires human-oversight checkpoints, extensive testing, and explicit approval gates before any irreversible action.</mark> <sup><a href="#user-content-review-note-118">Changed 118</a></sup>
>
> <a name="review-change-119"></a><mark>❌</mark> **<mark>B is incorrect.</mark>** <mark>Having a rule for every step does not guarantee correct results. For example, an incorrect recipient address could cause an automation to send a confidential document to the wrong person. Consequence Severity measures how serious an error would be, not how likely it is. A high Rule-Based Specification score therefore does not cancel the high severity rating or justify immediate automation.</mark> <sup><a href="#user-content-review-note-119">Changed 119</a></sup>
>
> <a name="review-change-120"></a><mark>❌</mark> **<mark>D is incorrect.</mark>** <mark>Redesign may help reduce consequence severity, but these ratings alone do not show that it should come before any automation decision. C states the framework's required safeguards: human-oversight checkpoints, extensive testing, and explicit approval gates before any irreversible action. Redesign can be considered alongside these safeguards.</mark> <sup><a href="#user-content-review-note-120">Changed 120</a></sup>

<a name="review-note-117"></a>
<details>
<summary>Changed 117: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>✅ <strong>C is correct.</strong> The framework produces a two-dimensional profile, not a single go/no-go score. A workflow that is fully rule-based (5) and high-stakes (5) is technically automatable — the steps can be specified precisely — but the severity of errors mandates human oversight. This combination calls for approval gates before irreversible actions, extensive adversarial testing, and monitoring infrastructure. The framework does not categorically prohibit automation in high-stakes domains; it mandates that the risk profile be addressed architecturally through oversight mechanisms.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Treats the two ratings as an initial assessment, not proof of feasibility, and clarifies the role of safeguards and redesign. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-03-T04</code></p>
<p><a href="#user-content-review-change-117">Back to changed passage</a></p>
</details>

<a name="review-note-118"></a>
<details>
<summary>Changed 118: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>A is incorrect.</strong> The framework does not contain a categorical "always" prohibition on automating high-consequence workflows. Many high-stakes workflows — medical record routing, financial transaction processing, legal document filing — are automated in practice, precisely because they are also highly rule-based. The key is appropriate risk controls.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Treats the two ratings as an initial assessment, not proof of feasibility, and clarifies the role of safeguards and redesign. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-03-T05</code></p>
<p><a href="#user-content-review-change-118">Back to changed passage</a></p>
</details>

<a name="review-note-119"></a>
<details>
<summary>Changed 119: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>B is incorrect.</strong> A high rule-based score does not eliminate consequence severity risk. Automated systems can fail in ways that a rule-based specification does not anticipate (data corruption, edge cases, infrastructure failure). High rule-based specification reduces the probability of certain failure modes; high consequence severity means that when failures do occur, their impact is severe. Both dimensions matter independently.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Treats the two ratings as an initial assessment, not proof of feasibility, and clarifies the role of safeguards and redesign. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-03-T06</code></p>
<p><a href="#user-content-review-change-119">Back to changed passage</a></p>
</details>

<a name="review-note-120"></a>
<details>
<summary>Changed 120: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>D is incorrect.</strong> Recommending workflow redesign to reduce consequence severity may be appropriate in some contexts, but the framework does not prescribe redesign as the default response to a high-severity score. Many workflows cannot have their consequence severity reduced — sending an email to a client is inherently a non-trivial action. The framework's response to this combination is human oversight, not redesign.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Treats the two ratings as an initial assessment, not proof of feasibility, and clarifies the role of safeguards and redesign. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-03-T07</code></p>
<p><a href="#user-content-review-change-120">Back to changed passage</a></p>
</details>



---

**Question 4.** Wing (2006) states that computational thinking involves "thinking recursively." In the context of the Workflow Decomposition Framework, which scenario best illustrates recursive workflow structure?

<a name="review-change-121"></a><mark>A. A process lists a folder's files, calls itself for each subfolder, and combines the results. For a folder with no subfolders, it returns that folder's file list without another call.</mark> <sup><a href="#user-content-review-note-121">Changed 121</a></sup>

<a name="review-note-121"></a>
<details>
<summary>Changed 121: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>A. A workflow that loops through all items in a list and applies the same processing steps to each item, where each item's output feeds back as a potential trigger for the same loop.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Distinguishes recursion from an ordinary feedback loop and gives a self-call/base-case example before asking learners to apply the term. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-04-T02</code></p>
<p><a href="#user-content-review-change-121">Back to changed passage</a></p>
</details>



<a name="review-change-122"></a><mark>B. A process uses a loop to apply the same steps to each file in a fixed list, stopping when every file has been processed.</mark> <sup><a href="#user-content-review-note-122">Changed 122</a></sup>

<a name="review-note-122"></a>
<details>
<summary>Changed 122: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>B. A workflow with more than five sequential steps, where later steps depend on the outputs of earlier steps.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Distinguishes recursion from an ordinary feedback loop and gives a self-call/base-case example before asking learners to apply the term. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-04-T03</code></p>
<p><a href="#user-content-review-change-122">Back to changed passage</a></p>
</details>



C. A workflow that must be re-run manually if it produces an error, because automation failure returns control to the human operator.

D. A workflow in which the same tool (e.g., an LLM) is used at multiple steps for different purposes.

> **Correct Answer: A**
>
> <a name="review-change-123"></a><mark>✅</mark> **<mark>A is correct.</mark>** <mark>The process calls itself for each subfolder to carry out a smaller version of the same task. This is the</mark> **<mark>recursive case</mark>**<mark>. A folder with no subfolders is the</mark> **<mark>base case</mark>**<mark>: that call returns its file list without calling itself again. The number of calls depends on the folder structure. In the Workflow Decomposition Framework, the specification needs to show both cases and how the returned file lists are combined.</mark> <sup><a href="#user-content-review-note-123">Changed 123</a></sup>
>
> <a name="review-change-124"></a><mark>❌</mark> **<mark>B is incorrect.</mark>** <mark>B describes</mark> **<mark>iteration</mark>**<mark>: a loop repeats the same steps for each file in a fixed list. A stopping condition alone does not make a process recursive. Unlike A, B does not describe the process calling itself.</mark> <sup><a href="#user-content-review-note-124">Changed 124</a></sup>
>
> <a name="review-change-125"></a><mark>❌</mark> **<mark>C is incorrect.</mark>** <mark>Here, a person starts a new run of the workflow after an error. This is</mark> **<mark>human-in-the-loop</mark>** <mark>error recovery, not a case of the workflow calling itself.</mark> <sup><a href="#user-content-review-note-125">Changed 125</a></sup>
>
> <a name="review-change-126"></a><mark>❌</mark> **<mark>D is incorrect.</mark>** <mark>Using the same tool at multiple steps is tool reuse, not recursive structure. D does not describe a process calling itself.</mark> <sup><a href="#user-content-review-note-126">Changed 126</a></sup>

<a name="review-note-123"></a>
<details>
<summary>Changed 123: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>✅ <strong>A is correct.</strong> Recursive workflow structure means a workflow (or a component of it) calls itself — or an instance of the same process is applied to its own output. The scenario described — a loop that processes each item in a list, where processed outputs may feed back as inputs to the same loop — is a canonical recursive pattern. This structure poses specific challenges for the Workflow Decomposition Framework because the number of loop iterations may be indeterminate at design time, and the workflow specification must account for both the base case (list exhausted, no error) and the recursive case (item processed, next item triggered).</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Distinguishes recursion from an ordinary feedback loop and gives a self-call/base-case example before asking learners to apply the term. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-04-T04</code></p>
<p><a href="#user-content-review-change-123">Back to changed passage</a></p>
</details>

<a name="review-note-124"></a>
<details>
<summary>Changed 124: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>B is incorrect.</strong> Sequential dependencies (later steps depending on earlier outputs) describe a directed acyclic workflow, not a recursive one. Sequencing is a universal property of multi-step workflows; recursion specifically involves a structure calling back to itself or applying the same process to its own output.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Distinguishes recursion from an ordinary feedback loop and gives a self-call/base-case example before asking learners to apply the term. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-04-T05</code></p>
<p><a href="#user-content-review-change-124">Back to changed passage</a></p>
</details>

<a name="review-note-125"></a>
<details>
<summary>Changed 125: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>C is incorrect.</strong> Manual re-run after failure describes a human-in-the-loop error recovery pattern, not recursion. The workflow does not call itself; a human initiates a new execution. Recursion requires the structure to self-reference within the same execution context.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Distinguishes recursion from an ordinary feedback loop and gives a self-call/base-case example before asking learners to apply the term. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-04-T06</code></p>
<p><a href="#user-content-review-change-125">Back to changed passage</a></p>
</details>

<a name="review-note-126"></a>
<details>
<summary>Changed 126: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>D is incorrect.</strong> Using the same tool at multiple steps is tool reuse, not recursive structure. The workflow steps remain sequential; there is no self-referential call pattern.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Distinguishes recursion from an ordinary feedback loop and gives a self-call/base-case example before asking learners to apply the term. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-04-T07</code></p>
<p><a href="#user-content-review-change-126">Back to changed passage</a></p>
</details>



---

**<a name="review-change-127"></a><mark>Question 5.</mark>** <mark>According to Wing (2006), computational thinking is "a fundamental skill for everyone, not just for computer scientists." A professional will commission automated workflows and be one of their main users, but does not plan to write code. What does Wing's claim most directly imply for this professional?</mark> <sup><a href="#user-content-review-note-127">Changed 127</a></sup>

<a name="review-note-127"></a>
<details>
<summary>Changed 127: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p><strong>Question 5.</strong> According to Wing (2006), computational thinking is "a fundamental skill for everyone, not just computer scientists." What is the most direct implication of this claim for a professional who does not intend to write code but will be a primary user and commissioner of automated workflows?</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains why workflow documentation helps without promising dramatic improvement or inevitable failure without it. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-05-T02</code></p>
<p><a href="#user-content-review-change-127">Back to changed passage</a></p>
</details>



A. Non-technical professionals do not need computational thinking skills because they can rely on AI engineers to translate their requirements into technical specifications.

B. Non-technical professionals must learn to program in at least one language to participate meaningfully in automation design.

<a name="review-change-128"></a><mark>C. Non-technical professionals can contribute to automation design by decomposing their own workflows into precise, unambiguous specifications, even when technical implementers write the code.</mark> <sup><a href="#user-content-review-note-128">Changed 128</a></sup>

<a name="review-note-128"></a>
<details>
<summary>Changed 128: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>C. Non-technical professionals who can decompose their own workflows into precise, unambiguous specifications will produce dramatically better automation outcomes than those who delegate specification entirely to technical implementers.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains why workflow documentation helps without promising dramatic improvement or inevitable failure without it. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-05-T05</code></p>
<p><a href="#user-content-review-change-128">Back to changed passage</a></p>
</details>



<a name="review-change-129"></a><mark>D. Non-technical professionals should define only the desired business outcome and leave the workflow's steps and decision rules entirely to technical implementers.</mark> <sup><a href="#user-content-review-note-129">Changed 129</a></sup>

<a name="review-note-129"></a>
<details>
<summary>Changed 129: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>D. Non-technical professionals should focus exclusively on the business outcome layer (what the workflow should achieve) and avoid engaging with the technical implementation layer.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains why workflow documentation helps without promising dramatic improvement or inevitable failure without it. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-05-T06</code></p>
<p><a href="#user-content-review-change-129">Back to changed passage</a></p>
</details>



> **Correct Answer: C**
>
> <a name="review-change-130"></a><mark>✅</mark> **<mark>C is correct.</mark>** <mark>Wing's claim applies to professionals who commission automated workflows, not just those who build them. Decomposition, abstraction, and pattern recognition help professionals turn knowledge of their work into precise, unambiguous specifications. Those specifications guide what an implementer, human or AI, builds. For example, an invoice-review specification should state what counts as a duplicate and what to do when information is missing. If these rules are unclear, an automation can follow the wrong process, creating rework and undermining trust. The Workflow Audit Project in Module 1 is designed to develop this capability.</mark> <sup><a href="#user-content-review-note-130">Changed 130</a></sup>
>
> <a name="review-change-131"></a><mark>❌</mark> **<mark>A is incorrect.</mark>** <mark>Wing's claim still applies when an engineer translates requirements into technical specifications. Professionals need computational thinking to make their domain knowledge explicit: how the work is done, including its rules and exceptions. Decomposition helps them turn that knowledge into clear steps and decision rules. Without that input, an implementer may build on assumptions that do not match the actual workflow.</mark> <sup><a href="#user-content-review-note-131">Changed 131</a></sup>
>
> <a name="review-change-132"></a><mark>❌</mark> **<mark>B is incorrect.</mark>** <mark>Wing distinguishes computational thinking from programming. Professionals can use decomposition, abstraction, pattern recognition, and algorithmic thinking to describe a workflow without writing code. B incorrectly makes programming a requirement for meaningful participation in automation design.</mark> <sup><a href="#user-content-review-note-132">Changed 132</a></sup>
>
> <a name="review-change-133"></a><mark>❌</mark> **<mark>D is incorrect.</mark>** <mark>Stating only the desired business outcome does not specify the workflow's steps and decision rules. For example, "automate my invoice review process" leaves important questions unanswered. It does not define a valid invoice, explain what happens when a field is missing, or say what counts as a duplicate. Wing's claim implies that professionals should help specify this logic, even when technical implementers write the code.</mark> <sup><a href="#user-content-review-note-133">Changed 133</a></sup>

<a name="review-note-130"></a>
<details>
<summary>Changed 130: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>✅ <strong>C is correct.</strong> Wing's claim implies that the cognitive skills underlying automation — decomposition, abstraction, pattern recognition — are valuable to anyone who interacts with computational systems, including those who commission rather than build them. In practice, the quality of an automated workflow is heavily determined by the quality of the specification provided to the implementer (human or AI). A professional who can decompose their own workflows precisely produces specifications that result in automations that actually match the intended process; one who cannot produces vague requirements that lead to mismatches, rework, and trust failures. The Workflow Audit Project in Module 1 is explicitly designed to develop this capability.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains why workflow documentation helps without promising dramatic improvement or inevitable failure without it. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-05-T07</code></p>
<p><a href="#user-content-review-change-130">Back to changed passage</a></p>
</details>

<a name="review-note-131"></a>
<details>
<summary>Changed 131: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>A is incorrect.</strong> Delegating specification entirely to technical implementers systematically produces automations that do not match real workflows, because the practitioner possesses domain knowledge that the engineer lacks and cannot reliably infer. Wing's claim directly challenges the premise that non-technical users can simply "tell the engineer what they want" without engaging in the decomposition process themselves.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains why workflow documentation helps without promising dramatic improvement or inevitable failure without it. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-05-T08</code></p>
<p><a href="#user-content-review-change-131">Back to changed passage</a></p>
</details>

<a name="review-note-132"></a>
<details>
<summary>Changed 132: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>B is incorrect.</strong> Wing explicitly argues that computational thinking is not equivalent to computer programming. The skills she identifies — decomposition, abstraction, pattern recognition, algorithmic thinking — can be exercised and applied without writing code. Requiring programming proficiency would contradict the paper's core argument.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains why workflow documentation helps without promising dramatic improvement or inevitable failure without it. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-05-T09</code></p>
<p><a href="#user-content-review-change-132">Back to changed passage</a></p>
</details>

<a name="review-note-133"></a>
<details>
<summary>Changed 133: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>D is incorrect.</strong> Focusing exclusively on business outcomes while ignoring implementation logic produces specifications with insufficient precision. An outcome-only specification ("automate my invoice review process") leaves critical questions unanswered: what constitutes a valid invoice, what happens when a field is missing, what counts as a duplicate. Wing's framework implies that the professional should engage with the logical structure of the process — not its implementation code, but its decomposed specification.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains why workflow documentation helps without promising dramatic improvement or inevitable failure without it. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q4-05-T10</code></p>
<p><a href="#user-content-review-change-133">Back to changed passage</a></p>
</details>



---

## Chapter 5 Quiz — Responsible AI: From Principle to Practice, Starting Now

*Based on Reading Guide 5: NIST AI RMF 1.0 (2023) and Floridi et al. (2018)*

---

**Question 1.** The NIST AI Risk Management Framework defines four core functions: Govern, Map, Measure, Manage. Which function does the Module 1 Workflow Audit Project most directly enact, and why?

A. Govern — because producing the Workflow Audit requires students to establish their personal accountability framework for AI use.

B. Measure — because the two-dimensional automation assessment produces quantitative scores that characterize workflow risk.

<a name="review-change-134"></a><mark>C. Map — because the Workflow Audit examines the context, risk profiles, and stakeholder impacts of specific workflows being considered for AI automation before deployment decisions.</mark> <sup><a href="#user-content-review-note-134">Changed 134</a></sup>

<a name="review-note-134"></a>
<details>
<summary>Changed 134: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>C. Map — because the Workflow Audit identifies the context, risk profiles, and stakeholder impacts of specific AI-candidate workflows before any deployment decision is made.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Distinguishes the framework functions without limiting Manage to deployment or Govern to large organizations. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q5-01-T01</code></p>
<p><a href="#user-content-review-change-134">Back to changed passage</a></p>
</details>



D. Manage — because completing the Workflow Audit is itself a management action that controls which workflows are considered for automation.

> **Correct Answer: C**
>
> <a name="review-change-135"></a><mark>✅</mark> **<mark>C is correct.</mark>** <mark>Map builds an understanding of an AI system's context, risks, and potential impacts on stakeholders. In the Workflow Audit, you describe three real workflows, assess their rule-based specification and consequence severity, and document possible consequences of automation errors, including who could be affected. This is a foundational Map exercise, not a complete application of the function. The mapping and assessment inform the project's later tool recommendation and any future implementation.</mark>
>
> <mark>The ratings overlap with Measure, but Map best fits the project's focus on understanding candidate workflows and their risks. Map informs Measure and Manage. All four functions are connected and iterative, not a fixed sequence. Organizations revisit Map as systems and their contexts change.</mark> <sup><a href="#user-content-review-note-135">Changed 135</a></sup>
>
> <a name="review-change-136"></a><mark>❌</mark> **<mark>A is incorrect.</mark>** <mark>Govern covers organizational policies, accountability structures, and a culture of managing AI risk. Individuals help carry out this work. Personal accountability is a course value, but the Workflow Audit does not ask you to establish the personal accountability framework described in A. It asks you to describe workflows and assess automation risks, which makes Map the better match.</mark> <sup><a href="#user-content-review-note-136">Changed 136</a></sup>
>
> <a name="review-change-137"></a><mark>❌</mark> **<mark>B is partially correct but is the weaker answer.</mark>** <mark>Measure analyzes and assesses identified risks using quantitative or qualitative methods and metrics. The project's scores overlap with that work. But the question asks about the project as a whole. Its main focus is describing candidate workflows, establishing their context, and identifying potential risks and stakeholder impacts, which makes Map the better answer. Map helps determine what to measure. Results from Measure can lead you to revisit Map, so the functions are iterative rather than a fixed sequence.</mark> <sup><a href="#user-content-review-note-137">Changed 137</a></sup>
>
> <a name="review-change-138"></a><mark>❌</mark> **<mark>D is not the best answer.</mark>** <mark>Manage includes deciding how to respond to risks, implementing risk-treatment plans, and monitoring outcomes. It also includes deciding whether development or deployment should proceed, so it is not limited to deployed systems. Calling the audit a "management action" is too general to justify D. The audit can inform management decisions, but its main focus is understanding candidate workflows, their context, and their risks. That makes Map the better answer.</mark> <sup><a href="#user-content-review-note-138">Changed 138</a></sup>

<a name="review-note-135"></a>
<details>
<summary>Changed 135: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>✅ <strong>C is correct.</strong> The NIST AI RMF defines the Map function as identifying the context in which an AI system will operate, the risks it poses, and the stakeholders it affects — prior to deployment. The Workflow Audit Project does precisely this: students identify three real workflows, characterize their properties (rule-based specification, consequence severity, affected parties), and document the potential consequences of automation errors. This is a foundational Map exercise: establishing situational awareness about the risk landscape before any tool is selected or automation is built. The Measure and Manage functions follow from Map, but they presuppose it.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Distinguishes the framework functions without limiting Manage to deployment or Govern to large organizations. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q5-01-T02</code></p>
<p><a href="#user-content-review-change-135">Back to changed passage</a></p>
</details>

<a name="review-note-136"></a>
<details>
<summary>Changed 136: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>A is incorrect.</strong> The Govern function in the NIST AI RMF refers to organizational-level policies, accountability structures, and culture-setting activities — it is an enterprise governance function, not an individual student activity. While personal accountability is a course value, the Workflow Audit does not constitute governance in the NIST sense.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Distinguishes the framework functions without limiting Manage to deployment or Govern to large organizations. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q5-01-T03</code></p>
<p><a href="#user-content-review-change-136">Back to changed passage</a></p>
</details>

<a name="review-note-137"></a>
<details>
<summary>Changed 137: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>B is partially correct but is the weaker answer.</strong> The two-dimensional automation assessment does produce scores that characterize risk properties, which is a Measure-like activity. However, Measure in the NIST framework specifically refers to analyzing and assessing identified risks using defined metrics — it presupposes that the Map function has already identified what to measure. The Workflow Audit's primary function is identification and contextualization (Map), not quantitative risk assessment (Measure), even though scoring is part of it.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Distinguishes the framework functions without limiting Manage to deployment or Govern to large organizations. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q5-01-T04</code></p>
<p><a href="#user-content-review-change-137">Back to changed passage</a></p>
</details>

<a name="review-note-138"></a>
<details>
<summary>Changed 138: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>D is incorrect.</strong> The Manage function involves implementing risk treatment plans and monitoring outcomes for deployed AI systems. The Workflow Audit occurs at the pre-deployment stage — no AI system has been deployed yet at this point. Managing implies an ongoing operational relationship with a deployed system, which is not what the Workflow Audit represents.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Distinguishes the framework functions without limiting Manage to deployment or Govern to large organizations. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q5-01-T05</code></p>
<p><a href="#user-content-review-change-138">Back to changed passage</a></p>
</details>



---

**<a name="review-change-139"></a><mark>Question 2.</mark>** <mark>In Floridi et al.'s (2018) AI4People framework, explicability combines intelligibility and accountability. Which statement best explains how explicability enables the other four ethical principles?</mark> <sup><a href="#user-content-review-note-139">Changed 139</a></sup>

<a name="review-note-139"></a>
<details>
<summary>Changed 139: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p><strong>Question 2.</strong> Floridi et al.'s (2018) AI4People framework presents explicability as a "meta-principle" that enables the other four ethical principles. Which of the following best explains this claim?</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains the roles of understanding and accountability without an absolute impossibility claim. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q5-02-T01</code></p>
<p><a href="#user-content-review-change-139">Back to changed passage</a></p>
</details>



A. Explicability is more important than the other four principles and should be prioritized when they conflict.

<a name="review-change-140"></a><mark>B. Understanding a system's decisions and identifying who is accountable enable people to assess whether it is beneficial, non-harmful, autonomy-preserving, and just.</mark> <sup><a href="#user-content-review-note-140">Changed 140</a></sup>

<a name="review-note-140"></a>
<details>
<summary>Changed 140: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>B. Without the ability to understand why an AI system produced a given output, it is impossible to assess whether the system is beneficial, non-harmful, autonomy-preserving, or just — making explicability a prerequisite for evaluating all other principles.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains the roles of understanding and accountability without an absolute impossibility claim. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q5-02-T02</code></p>
<p><a href="#user-content-review-change-140">Back to changed passage</a></p>
</details>



C. Explicability is a legal requirement in most jurisdictions that governs AI deployment, making it the foundational compliance concern from which other requirements follow.

D. Explicability is the principle most requested by end users of AI systems, so satisfying it first increases user acceptance of AI and thereby enables the other principles to be implemented.

> **Correct Answer: B**
>
> <a name="review-change-141"></a><mark>✅</mark> **<mark>B is correct.</mark>** <mark>Floridi et al. describe explicability as combining intelligibility and accountability. Understanding a system's decisions enables people to assess its benefits (beneficence) and harms (non-maleficence). It also helps them assess whether the system preserves human choice (autonomy) and distributes benefits and harms fairly (justice). Accountability means the people and organizations developing and deploying the system must answer for its consequences.</mark>
>
> <mark>Explicability enables evaluation of the other principles; it does not override them. A harmful outcome may be visible before its cause is understood. Understanding why it happened and who is accountable helps people investigate and address it.</mark> <sup><a href="#user-content-review-note-141">Changed 141</a></sup>
>
> <a name="review-change-142"></a><mark>❌</mark> **<mark>A is incorrect.</mark>** <mark>Floridi et al. describe explicability as enabling the other principles. That does not mean it takes priority when they conflict. Even when a decision is understandable and someone is accountable for it, the decision can still cause harm or be unfair.</mark> <sup><a href="#user-content-review-note-142">Changed 142</a></sup>
>
> <a name="review-change-143"></a><mark>❌</mark> **<mark>C is incorrect.</mark>** <mark>C treats explicability as a legal requirement from which other requirements follow. Floridi et al.'s argument is philosophical and ethical: intelligibility and accountability enable people to evaluate the other four principles. This enabling role does not depend on explicability's legal status.</mark> <sup><a href="#user-content-review-note-143">Changed 143</a></sup>
>
> <a name="review-change-144"></a><mark>❌</mark> **<mark>D is incorrect.</mark>** <mark>D bases explicability's enabling role on user demand and acceptance. Floridi et al. instead argue that intelligibility and accountability enable people to evaluate the other four principles. A system can be popular and still cause harm or treat people unfairly.</mark> <sup><a href="#user-content-review-note-144">Changed 144</a></sup>

<a name="review-note-141"></a>
<details>
<summary>Changed 141: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>✅ <strong>B is correct.</strong> Floridi et al. argue that explicability functions as a meta-principle because it is an enabling condition for evaluating all other principles. If you cannot understand why an AI system made a decision, you cannot determine whether that decision was beneficial (beneficence), whether it caused harm (non-maleficence), whether it preserved human choice (autonomy), or whether its effects were equitably distributed (justice). Explicability is not more ethically important than the others — it is epistemically prior: you must be able to understand a system's behavior before you can evaluate it against any ethical criterion.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains the roles of understanding and accountability without an absolute impossibility claim. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q5-02-T03</code></p>
<p><a href="#user-content-review-change-141">Back to changed passage</a></p>
</details>

<a name="review-note-142"></a>
<details>
<summary>Changed 142: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>A is incorrect.</strong> Floridi et al. do not establish a priority ranking among the five principles in general. Describing explicability as a "meta-principle" does not mean it overrides others in cases of conflict — it means it enables evaluation of the others. The paper treats the five principles as complementary, not hierarchical.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains the roles of understanding and accountability without an absolute impossibility claim. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q5-02-T04</code></p>
<p><a href="#user-content-review-change-142">Back to changed passage</a></p>
</details>

<a name="review-note-143"></a>
<details>
<summary>Changed 143: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>C is incorrect.</strong> Floridi et al.'s argument for explicability as a meta-principle is philosophical and ethical, not legal. While the EU AI Act and GDPR include explainability requirements, the AI4People paper's argument does not rest on regulatory precedent — it rests on the epistemic claim that evaluation requires understanding.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains the roles of understanding and accountability without an absolute impossibility claim. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q5-02-T05</code></p>
<p><a href="#user-content-review-change-143">Back to changed passage</a></p>
</details>

<a name="review-note-144"></a>
<details>
<summary>Changed 144: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>D is incorrect.</strong> User acceptance and demand are empirical facts about stakeholder preferences, not the basis for Floridi et al.'s philosophical claim. The meta-principle argument is epistemological — about what is necessary to know whether a system is ethical — not sociological — about what users want.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Explains the roles of understanding and accountability without an absolute impossibility claim. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q5-02-T06</code></p>
<p><a href="#user-content-review-change-144">Back to changed passage</a></p>
</details>



---

**Question 3.** An AI agent is deployed to process loan applications and automatically rejects applications from applicants whose addresses fall in specific postal codes. The system was not deliberately designed to discriminate by geography, but the historical training data reflects discriminatory lending patterns. Which Floridi et al. principle is most directly violated, and what is the most appropriate design response?

A. Non-maleficence is violated. The appropriate response is to shut down the system immediately until the training data is replaced.

<a name="review-change-145"></a><mark>B. Justice is violated because the system reinforces historical discrimination in who receives credit and who is rejected. The response should address ongoing harm, audit the training data and decisions, and use fairness metrics to check for unequal effects across groups. Human review should include affected applications, not only those near the approval cutoff.</mark> <sup><a href="#user-content-review-note-145">Changed 145</a></sup>

<a name="review-note-145"></a>
<details>
<summary>Changed 145: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>B. Justice is violated, because the benefits (access to credit) and risks (rejection) are being distributed in a way that reflects and reinforces historical inequity. The appropriate design response includes auditing training data for discriminatory patterns, implementing post-hoc fairness metrics, and establishing human review for boundary cases.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Clarifies the fairness concerns and possible responses without assuming facts the scenario does not supply. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q5-03-T01</code></p>
<p><a href="#user-content-review-change-145">Back to changed passage</a></p>
</details>



C. Autonomy is violated, because applicants cannot appeal the automated decision or choose a human reviewer.

D. Beneficence is violated, because the system is not producing net benefit to society. The appropriate response is to add a human loan officer to review all decisions.

> **Correct Answer: B**
>
> <a name="review-change-146"></a><mark>✅</mark> **<mark>B is correct.</mark>** <mark>Justice concerns how benefits and risks are distributed. Here, access to credit reflects historical discrimination rather than creditworthiness, even though the designers did not intend to discriminate. Postal codes can indirectly reflect race, so the audit should check which groups are disadvantaged.</mark>
>
> <mark>The response should address ongoing harm and audit the training data and decisions. Fairness metrics help compare outcomes across groups. Disparate impact testing examines whether a seemingly neutral rule disproportionately harms a protected group. Explainability tools help identify which inputs drive rejections. Human-in-the-loop review should include affected applications, not only those near the approval cutoff. Pausing automated rejections may be necessary while the discriminatory behavior is investigated and corrected.</mark>
>
> <mark>These steps support non-maleficence (reducing harm) and explicability (understanding decisions and identifying who is accountable).</mark> <sup><a href="#user-content-review-note-146">Changed 146</a></sup>
>
> <a name="review-change-147"></a><mark>❌</mark> **<mark>A is not the best answer.</mark>** <mark>Non-maleficence means AI should not harm people, so discriminatory rejections violate it too. Pausing automated rejections may be necessary to prevent further harm. But replacing training data alone does not show that the discriminatory pattern has been corrected. Justice is the more direct answer because the scenario concerns unfair access to credit across groups.</mark> <sup><a href="#user-content-review-note-147">Changed 147</a></sup>
>
> <a name="review-change-148"></a><mark>❌</mark> **<mark>C is not the best answer.</mark>** <mark>Autonomy concerns human choice and control over decisions. Being unable to appeal or choose human review could raise autonomy concerns, but the scenario does not say whether those options are available. The stated problem is discriminatory access to credit, which most directly concerns justice.</mark> <sup><a href="#user-content-review-note-148">Changed 148</a></sup>
>
> <a name="review-change-149"></a><mark>❌</mark> **<mark>D is not the best answer.</mark>** <mark>Beneficence means AI should benefit people and society. Justice more directly addresses the unfair distribution of access to credit in this scenario. A human loan officer may help, but adding a reviewer does not by itself correct biased training data or ensure fair decisions. Reviewers can also repeat discriminatory patterns.</mark> <sup><a href="#user-content-review-note-149">Changed 149</a></sup>

<a name="review-note-146"></a>
<details>
<summary>Changed 146: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>✅ <strong>B is correct.</strong> The scenario describes a classic algorithmic fairness violation — historically biased training data producing disparate impact by geography (which often correlates with race or ethnicity). This most directly implicates the justice principle: the system distributes a significant benefit (credit access) and risk (rejection) in a pattern that reflects historical inequity rather than creditworthiness. The appropriate response is multi-layered: retrospective data audit, fairness metrics applied at evaluation time (e.g., disparate impact testing), explainability tools to surface which features drive rejections, and human-in-the-loop review for cases near the decision boundary. This response also engages non-maleficence (reducing harm) and explicability (understanding what drives decisions), illustrating the principles' interconnection.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Clarifies the fairness concerns and possible responses without assuming facts the scenario does not supply. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q5-03-T02</code></p>
<p><a href="#user-content-review-change-146">Back to changed passage</a></p>
</details>

<a name="review-note-147"></a>
<details>
<summary>Changed 147: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>A is incorrect</strong> as the best answer, though non-maleficence is also implicated. Non-maleficence — AI should not harm people — is violated when discriminatory rejections harm applicants. However, immediate shutdown is not the only available response, and the scenario most precisely fits the justice principle because the harm is distributional: it systematically disadvantages specific populations, not just individual applicants. The justice principle is the more precisely targeted diagnosis.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Clarifies the fairness concerns and possible responses without assuming facts the scenario does not supply. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q5-03-T03</code></p>
<p><a href="#user-content-review-change-147">Back to changed passage</a></p>
</details>

<a name="review-note-148"></a>
<details>
<summary>Changed 148: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>C is incorrect</strong> as the primary violation, though autonomy may also be implicated. Autonomy is most relevant when AI systems constrain human choice or agency. The absence of an appeals process is an autonomy concern, but the primary harm in the scenario is distributional — systematic group-level disadvantage — which is the domain of justice.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Clarifies the fairness concerns and possible responses without assuming facts the scenario does not supply. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q5-03-T04</code></p>
<p><a href="#user-content-review-change-148">Back to changed passage</a></p>
</details>

<a name="review-note-149"></a>
<details>
<summary>Changed 149: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>D is incorrect</strong> as the primary violation, though beneficence is relevant. Adding a human reviewer is a plausible partial mitigation, but it does not address the systemic data problem, and it may simply move the discriminatory pattern to human decision-making rather than eliminating it. The diagnosis of "beneficence violation" and the remedy of "add a human" are both underpowered for the distributional injustice the scenario describes.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Clarifies the fairness concerns and possible responses without assuming facts the scenario does not supply. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q5-03-T05</code></p>
<p><a href="#user-content-review-change-149">Back to changed passage</a></p>
</details>



---

**Question 4.** The course establishes the following foundational principle: "The AI did it is never a complete ethical or legal answer." Which of the following scenarios most precisely illustrates the professional accountability implication of this principle?

A. An AI agent autonomously sends a legally binding contract amendment to a client without human review. When the amendment contains an error that causes financial loss, the deploying organization bears accountability for the agent's action.

B. An AI model produces an incorrect medical diagnosis that a physician relies on without verification. The AI developer is solely responsible for the medical error.

C. An AI writing tool generates a plagiarized passage that a student submits as their own work. The AI provider is responsible for the academic integrity violation.

D. An AI agent recommends a suboptimal investment strategy. Because the recommendation was clearly labeled as AI-generated, the organization bears no liability.

> **Correct Answer: A**
>
> ✅ **A is correct.** This scenario precisely illustrates the accountability principle: an agent took an autonomous action with real-world legal and financial consequences, and the deploying organization — which chose to deploy an agent with permission to send binding documents without human review — bears accountability for the result. The agent is a tool; the design decision to give it that permission scope, without a human approval gate, is a decision made by humans who are accountable for its consequences. This directly instantiates the principle: "The agent is a tool; the designer, deployer, and operator bear the accountability."
>
> ❌ **B is incorrect** as the best illustration. Physician reliance on an AI diagnostic tool is a shared accountability situation: the AI developer bears responsibility for the accuracy and disclosed limitations of the tool; the physician bears professional responsibility for the clinical decision, which includes verifying AI recommendations. Describing the AI developer as "solely responsible" misrepresents the distributed accountability structure the course principle addresses.
>
> ❌ **C is incorrect.** The student who submits plagiarized work bears primary accountability for the academic integrity violation, regardless of how the text was generated. The AI provider may bear some responsibility for generating the content without appropriate safeguards, but the course principle most precisely applies to organizations deploying agents with action authority — not to AI tool providers whose tools are misused by users.
>
> ❌ **D is incorrect.** Labeling a recommendation as "AI-generated" reduces — but does not eliminate — organizational liability. Disclosure is a necessary component of explainability (Floridi et al.) and transparency, but it does not transfer full responsibility to the user. Organizations that deploy AI recommendation systems in financial contexts remain subject to fiduciary and regulatory obligations regardless of disclosure labels.

---

**<a name="review-change-150"></a><mark>Question 5.</mark>** <mark>The NIST AI RMF identifies seven characteristics of trustworthy AI. A team is deploying an automated workflow that selects prospective clients, generates personalized outreach emails, and sends them on the organization's behalf. It handles personal contact data. Which combination of characteristics most directly addresses fair recipient selection, personal-data use, and responsibility for the messages, and why?</mark> <sup><a href="#user-content-review-note-150">Changed 150</a></sup>

<a name="review-note-150"></a>
<details>
<summary>Changed 150: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p><strong>Question 5.</strong> The NIST AI RMF identifies seven characteristics of trustworthy AI. A team is deploying an automated workflow that generates and sends personalized outreach emails to prospective clients. Which combination of trustworthy AI characteristics is most critical to address in this deployment, and why?</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the scenario’s concerns explicit and distinguishes the relevant trustworthiness characteristics more precisely. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q5-05-T01</code></p>
<p><a href="#user-content-review-change-150">Back to changed passage</a></p>
</details>



<a name="review-change-151"></a><mark>A. Valid and reliable; explainable and interpretable — because the workflow should generate and send emails consistently as intended. People should understand how it works and what its outputs mean in context.</mark> <sup><a href="#user-content-review-note-151">Changed 151</a></sup>

<a name="review-note-151"></a>
<details>
<summary>Changed 151: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>A. Reliable and Explainable — because the emails must be sent consistently without downtime and the system must be able to explain why each email was generated.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the scenario’s concerns explicit and distinguishes the relevant trustworthiness characteristics more precisely. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q5-05-T02</code></p>
<p><a href="#user-content-review-change-151">Back to changed passage</a></p>
</details>



<a name="review-change-152"></a><mark>B. Accountable and transparent; privacy-enhanced; fair with harmful bias managed — because the organization remains responsible for emails sent on its behalf. Using personal contact data raises privacy concerns, and recipient selection could unfairly exclude or over-target particular groups.</mark> <sup><a href="#user-content-review-note-152">Changed 152</a></sup>

<a name="review-note-152"></a>
<details>
<summary>Changed 152: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>B. Accountable, Privacy-Enhanced, and Fair — because the system makes autonomous decisions about which individuals to contact (raising fairness concerns), handles personal contact data (raising privacy concerns), and takes real-world actions on behalf of the organization (requiring clear accountability for those communications).</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the scenario’s concerns explicit and distinguishes the relevant trustworthiness characteristics more precisely. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q5-05-T03</code></p>
<p><a href="#user-content-review-change-152">Back to changed passage</a></p>
</details>



<a name="review-change-153"></a><mark>C. Safe; explainable and interpretable — because the workflow should avoid causing harm through its emails. People should understand how it works and what its outputs mean in context.</mark> <sup><a href="#user-content-review-note-153">Changed 153</a></sup>

<a name="review-note-153"></a>
<details>
<summary>Changed 153: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>C. Safe and Interpretable — because automated email sending could cause system crashes and the email content must be readable by recipients.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the scenario’s concerns explicit and distinguishes the relevant trustworthiness characteristics more precisely. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q5-05-T04</code></p>
<p><a href="#user-content-review-change-153">Back to changed passage</a></p>
</details>



<a name="review-change-154"></a><mark>D. Secure and resilient; valid and reliable — because the workflow should prevent unauthorized access and recover from disruptions. It should generate and send emails consistently as intended.</mark> <sup><a href="#user-content-review-note-154">Changed 154</a></sup>

<a name="review-note-154"></a>
<details>
<summary>Changed 154: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>D. Secure and Reliable — because the email delivery infrastructure must be protected from unauthorized access and must operate without failure.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the scenario’s concerns explicit and distinguishes the relevant trustworthiness characteristics more precisely. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q5-05-T05</code></p>
<p><a href="#user-content-review-change-154">Back to changed passage</a></p>
</details>



> **Correct Answer: B**
>
> <a name="review-change-155"></a><mark>✅</mark> **<mark>B is correct.</mark>** <mark>Its three characteristic groups address the concerns named in the question:</mark>
>
> - **<mark>Fairness:</mark>** <mark>Recipient selection could unfairly exclude or over-target particular groups. If the workflow uses machine-learning scores, those scores may reflect demographic biases.</mark>
>
> - **<mark>Privacy:</mark>** <mark>The workflow processes personal contact data. Data-protection laws such as the EU's General Data Protection Regulation (GDPR) or California Consumer Privacy Act (CCPA) may apply, depending on the organization and its activities.</mark>
>
> - **<mark>Accountability and transparency:</mark>** <mark>The organization, not the AI, remains accountable for misleading, incorrect, or inappropriate emails sent on its behalf. Information about recipient selection and sent messages supports transparency and review.</mark>
>
> <mark>The other characteristics still matter. A, C, and D do not address all three stated concerns as directly as B.</mark> <sup><a href="#user-content-review-note-155">Changed 155</a></sup>
>
> <a name="review-change-156"></a><mark>❌</mark> **<mark>A is not the best answer.</mark>** <mark>Validity and reliability concern whether the workflow fulfills its intended purpose and performs consistently, not just whether it stays online. Explainability and interpretability help people understand how it selects recipients and generates messages, and what its outputs mean in context.</mark>
>
> <mark>That understanding can support fairness and accountability checks. But it does not by itself ensure fair selection, protect personal data, or establish responsibility for messages. B addresses these three concerns more directly.</mark> <sup><a href="#user-content-review-note-156">Changed 156</a></sup>
>
> <a name="review-change-157"></a><mark>❌</mark> **<mark>C is not the best answer.</mark>** <mark>Safety includes preventing harm caused by the workflow's emails. Explainability helps people understand how the workflow works. Interpretability concerns what its outputs mean in context, not simply whether the emails are easy to read.</mark>
>
> <mark>These characteristics can help the team assess risks, but they do not replace attention to fair recipient selection, personal-data use, and responsibility for messages. B addresses those three concerns more directly.</mark> <sup><a href="#user-content-review-note-157">Changed 157</a></sup>
>
> <a name="review-change-158"></a><mark>❌</mark> **<mark>D is not the best answer.</mark>** <mark>Security helps prevent unauthorized access, while resilience helps the workflow recover from disruptions. Validity and reliability concern whether it fulfills its intended purpose and performs consistently.</mark>
>
> <mark>These characteristics are important, including for protecting contact data. But a secure, reliable workflow could still use that data inappropriately or select recipients unfairly. These characteristics also do not establish who is responsible for its messages. B addresses those concerns more directly.</mark> <sup><a href="#user-content-review-note-158">Changed 158</a></sup>

<a name="review-note-155"></a>
<details>
<summary>Changed 155: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>✅ <strong>B is correct.</strong> An automated outreach system raises a specific and interrelated set of trustworthy AI concerns. Fairness: if the system selects which individuals to contact based on ML-driven scoring, the selection algorithm may reflect demographic biases that systematically exclude or over-target specific populations. Privacy: the system processes personal contact information — in many jurisdictions this triggers GDPR, CCPA, or similar data protection obligations. Accountability: every email sent by the agent is an organizational communication — if the content is misleading, incorrect, or inappropriate, the organization is accountable for it, not the AI. These three characteristics are most directly implicated by this specific deployment profile.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the scenario’s concerns explicit and distinguishes the relevant trustworthiness characteristics more precisely. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q5-05-T06</code></p>
<p><a href="#user-content-review-change-155">Back to changed passage</a></p>
</details>

<a name="review-note-156"></a>
<details>
<summary>Changed 156: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>A is incorrect</strong> as the best answer. Reliability (uptime) and explainability are both relevant in any AI deployment, but they are not the most precisely critical characteristics for this scenario. Explainability in the NIST sense goes beyond being able to generate email content — it includes accounting for why specific recipients were selected and why specific messages were composed, which connects to the fairness and accountability concerns in option B.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the scenario’s concerns explicit and distinguishes the relevant trustworthiness characteristics more precisely. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q5-05-T07</code></p>
<p><a href="#user-content-review-change-156">Back to changed passage</a></p>
</details>

<a name="review-note-157"></a>
<details>
<summary>Changed 157: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>C is incorrect.</strong> "Safe" in the NIST AI RMF refers to preventing unintended harm to people, not to system crashes — though reliability concerns overlap. "Interpretable" in NIST refers to the ability to understand how a model arrived at its outputs, not simply to whether the email text is readable. More importantly, this pair does not address the most salient concerns raised by autonomous outreach: privacy and fairness.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the scenario’s concerns explicit and distinguishes the relevant trustworthiness characteristics more precisely. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q5-05-T08</code></p>
<p><a href="#user-content-review-change-157">Back to changed passage</a></p>
</details>

<a name="review-note-158"></a>
<details>
<summary>Changed 158: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><blockquote>
<p>❌ <strong>D is incorrect</strong> as the best answer. Security (protecting the system from unauthorized access) and reliability (consistent operation) are baseline infrastructure concerns for all deployed systems, not characteristics that are specifically elevated by the autonomous outreach use case. The characteristics that are specifically heightened by this application — personal data handling, autonomous contact decisions, organizational accountability for communications — are privacy, fairness, and accountability.</p>
</blockquote></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the scenario’s concerns explicit and distinguishes the relevant trustworthiness characteristics more precisely. The answer key is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-Q5-05-T09</code></p>
<p><a href="#user-content-review-change-158">Back to changed passage</a></p>
</details>



---


**Created: 07/23/2026 (C. Lizárraga)*
