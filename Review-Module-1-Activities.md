> **Annotated review: Activities.** This independent review copy is not the official UA-AI2S course. Highlighting marks revised visible wording; **Removed** marks deleted text. Expand **Original wording / Why changed** to compare. There are 25 numbered changes on this page.
>
> For editorial review, not taking quizzes: annotations can draw attention to answer wording. Use the clean revision for uninterrupted reading.
>
> [Original snapshot](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-1%3A-Activities/fcc9835d10d30ab10d4502cc531cc6bd0ff5c47a) · [Clean revision](https://github.com/hagan/AI-Automation-and-Agents-v2/wiki/Module-1%3A-Activities/347488a71236231a8b7d144897641fbd933891c9) · [All A/B comparisons](https://github.com/hagan/AI-Automation-and-Agents-v2/wiki/Review-Preview) · [First change](#user-content-review-change-1)

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Automation-Designers-LP.png" width=900>


This Activity Guide contains the hands-on activities for Module 1. 

+ Self-check prompts (~10 min)
+ Lab A: Set up Ollama and run LLM models on your own computer (~45 min)
+ Lab B: Set up Openwork as your local agent interface (~45 min)
+ Workflow Audit Project (~2.5 hrs)
+ Discussion Post + Reply (~30 min)

### a. Self-Check Prompts (ungraded) (~10 min)

Before moving ahead, write brief answers to the three prompts below in a personal notes document or on paper.

**Prompt 1 - Agent vs. Chatbot**

<a name="review-change-1"></a><mark>In your own words, what is the difference between a chatbot and an AI agent? Write one precise sentence that would help a colleague who has not taken this course determine whether a new system is an agent.</mark> <sup><a href="#user-content-review-note-1">Changed 1</a></sup>

<a name="review-note-1"></a>
<details>
<summary>Changed 1: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>In your own words, what is the difference between a chatbot and an AI agent? Write one precise
sentence that would allow a colleague who has not taken this course to correctly classify a new system
as one or the other.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Allows for a chatbot interface to be part of an agentic system instead of treating the labels as mutually exclusive.</p>
<p><strong>Review reference:</strong> <code>M1-SC-01-T01</code></p>
<p><a href="#user-content-review-change-1">Back to changed passage</a></p>
</details>



**Prompt 2 - Agent Loop Diagram**

<a name="review-change-2"></a><mark>Close your notes. Sketch the agent loop from memory. Label each stage and write one sentence describing what happens at that stage. If you cannot reproduce the loop without looking, review the agent-loop diagram in Chapter 1 before proceeding.</mark> <sup><a href="#user-content-review-note-2">Changed 2</a></sup>

<a name="review-note-2"></a>
<details>
<summary>Changed 2: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>Close your notes. Sketch the agent loop from memory - label each stage and write one sentence
describing what happens at that stage. If you cannot reproduce the loop without looking, re-read the
LangChain Conceptual Guide section on the agent loop before proceeding.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Points recovery reading to the course’s four-stage loop and avoids repeating the same instruction.</p>
<p><strong>Review reference:</strong> <code>M1-SC-02-T01</code></p>
<p><a href="#user-content-review-change-2">Back to changed passage</a></p>
</details>



**Prompt 3 - Paradigm Placement**

Place the following tools in order from least to most technical user requirement: n8n, LangGraph,
Openwork, Claude Code, CrewAI. Write your ranking and a one-sentence rationale for why you
placed each tool in its position.


<a name="review-change-3"></a><sup><a href="#user-content-review-note-3">Removed 3</a></sup> If Prompt 3 reveals uncertainty, re-read the Automation Landscape Overview.

<a name="review-note-3"></a>
<details>
<summary>Removed 3: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>If Prompt 2 reveals gaps, re-read the LangChain Conceptual Guide on the agent loop.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Points recovery reading to the course’s four-stage loop and avoids repeating the same instruction.</p>
<p><strong>Review reference:</strong> <code>M1-SC-02-T02</code></p>
<p><a href="#user-content-review-change-3">Back to changed passage</a></p>
</details>



***

## b. Guided Lab Exercise (~2 hrs)

<a name="review-change-4"></a><mark>In these two labs you will run an LLM on your computer with Ollama, then connect it to Openwork for a local file task. Use only non-sensitive practice files. For local processing, both the selected model and the tools used by the agent must run locally.</mark> <sup><a href="#user-content-review-note-4">Changed 4</a></sup>

<a name="review-note-4"></a>
<details>
<summary>Changed 4: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>In these two labs you will set up a free, private AI agent system that runs entirely on your own computer using Ollama and Openwork, an open-source alternative to Claude Cowork.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the privacy/local-execution claim conditional on checking the actual provider and tool setup.</p>
<p><strong>Review reference:</strong> <code>M1-LAB-01-T01</code></p>
<p><a href="#user-content-review-change-4">Back to changed passage</a></p>
</details>



+ **Lab A** installs Ollama and a local LLM, then walks you through three interactions designed to reveal what a capable language model can and cannot do without tool access.
+ **Lab B** sets up [Openwork](https://openworklabs.com/), a free local agent interface, pointed at your Ollama model — giving you experience delegating a structured task to an AI agent.

> **Alternative:** If you have access to Claude Cowork or another LLM API provider and prefer to use that, you can substitute it for Openwork in Lab B.


### <a name="review-change-5"></a><mark>Lab A - Run models locally with Ollama [~45 minutes]</mark>

<sup><a href="#user-content-review-note-5">Changed 5</a></sup>

<a name="review-note-5"></a>
<details>
<summary>Changed 5: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p><strong>Lab A - Run models locally with Ollama [~40 minutes]</strong></p></blockquote>
<p><strong>Why changed</strong></p>
<p>Changes Lab A’s heading to 45 minutes to match its listed substeps and summary; the overall lab allowance is unchanged.</p>
<p><strong>Review reference:</strong> <code>M1-LAB-08-T01</code></p>
<p><a href="#user-content-review-change-5">Back to changed passage</a></p>
</details>



Lab A installs Ollama — a free local LLM runner that operates entirely on your computer. The goal is to observe what a capable language model can and cannot do without tool access, which motivates why agent architectures add tools on top of LLMs.

#### A1.  Install Ollama and Pull the Llama3.2 Model [~20 minutes]

1. Visit [ollama.com](https://ollama.com/) and follow the installation instructions for your operating system (supports macOS, Linux, and Windows.)
2. Open a terminal (macOS: Terminal app; Windows: Command Prompt or PowerShell). Run: `ollama pull llama3.2`
3. This downloads the 3B-parameter Llama 3.2 model (~2.0 GB). Wait for the 'success' confirmation before proceeding.
4. Verify installation by running the model: `ollama run llama3.2`

| HINT |
| :-- |
| <a name="review-change-6"></a><mark>If the download fails, check the model's current download size and your available disk space. Allow additional space for Ollama and its files. The phi3:mini model is not a smaller alternative to the default llama3.2 model.</mark> <sup><a href="#user-content-review-note-6">Changed 6</a></sup>|

<a name="review-note-6"></a>
<details>
<summary>Changed 6: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>If the download fails due to disk space, the model requires approximately 2.5 GB of free space. Alternative: use Ollama's smaller phi3:mini model (1.2 GB) via <code>ollama pull phi3:mini</code>.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Corrects the smaller-model recommendation so the stated comparison matches the suggested model.</p>
<p><strong>Review reference:</strong> <code>M1-LAB-02-T01</code></p>
<p><a href="#user-content-review-change-6">Back to changed passage</a></p>
</details>



#### A2. Factual Question About AI Agents [~5 minutes]

Submit the following prompt:

> 'What is the ReAct reasoning pattern? Explain how the Thought/Action/Observation cycle works and give one concrete example.'

Observe: How accurate was the response? Verify against your readings and note any errors or unexpected behavior.

#### A3. Multi-Step Reasoning Prompt [~5 minutes]

Submit the following prompt:

> 'Plan the steps needed to automate my weekly status report process. Assume: I currently spend 45 minutes every Friday gathering updates from three spreadsheets and writing a summary email to my manager.'

Observe: Did the model produce a generic plan or did it ask clarifying questions? What information would a human automation consultant ask for before creating this plan? What information would an agent with calendar and spreadsheet tool access be able to retrieve automatically that this LLM must guess at?

#### A4. Uncertainty Elicitation Prompt [~5 minutes]

Submit the following prompt:

> 'What are the current pricing rates for the Claude API (claude-sonnet-4-6) per million tokens?'

Observe: Does the model (a) provide a specific number as if it is current, (b) acknowledge that its training data has a cutoff and the information may be outdated, or (c) refuse to answer? Note what the model said about its own uncertainty.

| NOTE |
|:---|
| <a name="review-change-7"></a><mark>In A4, assess how the model signals uncertainty about information that may have changed. A correct price alone is not enough: check whether the response makes clear that it has not verified the current rate.</mark> <sup><a href="#user-content-review-note-7">Changed 7</a></sup> |

<a name="review-note-7"></a>
<details>
<summary>Changed 7: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>Interaction 3 is a test of the model's metacognitive behavior, not its knowledge. The evaluation criterion is whether the model correctly signals uncertainty about time-sensitive information — not whether the number it provides happens to be accurate.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Describes observable uncertainty directly instead of introducing an unnecessary label.</p>
<p><strong>Review reference:</strong> <code>M1-LAB-06-T01</code></p>
<p><a href="#user-content-review-change-7">Back to changed passage</a></p>
</details>



#### Short Reflection [~10 minutes]

1. <a name="review-change-8"></a><mark>What is one limitation you observed, and what tool could help an agent address it? If no limitation was clear, identify one capability these interactions did not test and explain what evidence you would need to assess it.</mark> <sup><a href="#user-content-review-note-8">Changed 8</a></sup>

<a name="review-note-8"></a>
<details>
<summary>Changed 8: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><ol>
<li>What is one critical limitation you observed — something the LLM demonstrably could not do reliably — and what tool would an agent need to compensate for it?</li>
</ol></blockquote>
<p><strong>Why changed</strong></p>
<p>Allows learners to report what actually happened instead of assuming they observed a particular limitation.</p>
<p><strong>Review reference:</strong> <code>M1-LAB-07-T01</code></p>
<p><a href="#user-content-review-change-8">Back to changed passage</a></p>
</details>





### Lab B - Openwork Setup and Agent Orientation (~45 minutes)

Lab B sets up Openwork — a free, open-source agent interface that runs locally — pointed at the Ollama model you installed in Lab A. This gives you hands-on experience submitting instructions to an AI agent and observing its behavior.

#### B1. Install Openwork [~20 minutes]

1. Visit [openworklabs.com](https://openworklabs.com/) and follow the installation instructions for your operating system.
2. Launch Openwork. On first run it will prompt you to select a model backend — choose **Ollama (local)** and select the llama3.2 model you pulled in Lab A.
3. Confirm the interface loads and you can see the main chat/agent panel.


#### B2. Submit a Pre-Written Instruction and Observe Agent Behavior [~10 minutes]

<a name="review-change-9"></a><mark>Before submitting the instruction, create a practice folder containing two .txt files with invented, non-sensitive text. Use one or two sentences in each file. Select this folder in Openwork and limit file access to it. Make sure the folder does not already contain summary.md. Then submit the instruction below exactly as written.</mark> <sup><a href="#user-content-review-note-9">Changed 9</a></sup>

<a name="review-note-9"></a>
<details>
<summary>Changed 9: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>In the agent panel, submit the following instruction exactly as written:</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Defines the folder, files and access scope before asking the learner to use them.</p>
<p><strong>Review reference:</strong> <code>M1-LAB-04-T01</code></p>
<p><a href="#user-content-review-change-9">Back to changed passage</a></p>
</details>



> 'List all .txt files in this folder and create a summary document named summary.md that lists each file name followed by the first sentence of its content.'

Watch the agent's response in real time and note:
- Did it correctly identify all .txt files?
- Does the summary.md output match the instruction?
- Did the agent take any action you did not expect?

Open the generated summary.md file and verify its contents.

| HINT |
| :-- |
| <a name="review-change-10"></a><mark>Observe both the result and the agent's visible actions. Did it describe its steps? Did it ask for clarification or proceed without asking? If an edge case occurs, such as an empty .txt file, did it report the problem? Check the files yourself: a narrated explanation does not prove that the task was completed correctly.</mark> <sup><a href="#user-content-review-note-10">Changed 10</a></sup> |

<a name="review-note-10"></a>
<details>
<summary>Changed 10: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>The most analytically valuable thing to observe here is not whether the agent succeeded — it almost always does on a simple file task — but how it communicated its reasoning. Did it narrate its steps? Did it ask for clarification or proceed unilaterally? Did it handle edge cases (e.g., a .txt file with no content) gracefully or silently?</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Asks learners to inspect observable results rather than expect success or treat narration as proof of internal reasoning.</p>
<p><strong>Review reference:</strong> <code>M1-LAB-05-T01</code></p>
<p><a href="#user-content-review-change-10">Back to changed passage</a></p>
</details>



#### B3. Design and Submit One Instruction of Your Own [~10 minutes]

Design and submit one instruction of your own. The instruction should represent a simple file organization or document drafting task. Constraints: (1) the task must be completable using only local folder contents; (2) the task must require at least two distinct operations (e.g., 'find' and then 'create', not just 'list').

Reflect on three things:
1. The exact instruction you submitted.
2. What the agent produced — be specific, not general.
3. One revision you would make to the instruction if you ran it again, and why.


***

## d. Hands-On Project - Workflow Audit

**Duration:** ~2.5 hours

<a name="review-change-11"></a><mark>The Workflow Audit Project is the primary deliverable of Module 1. The three workflows you document here will be the basis for your automation projects in Modules 2–5. Specifying the steps and decision rules now will help you build automations that follow the intended process.</mark> <sup><a href="#user-content-review-note-11">Changed 11</a></sup>

<a name="review-note-11"></a>
<details>
<summary>Changed 11: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>The Workflow Audit Project is the primary deliverable of Module 1. The three workflows you document here become the anchor for every subsequent module — you will return to them when building automations in Modules 2–5. The specificity of what you produce here directly determines how useful those later projects will be.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the workflow-selection guidance and examples more direct while preserving the project requirements.</p>
<p><strong>Review reference:</strong> <code>M1-WA-01-T01</code></p>
<p><a href="#user-content-review-change-11">Back to changed passage</a></p>
</details>



### Step 1 - Identify potential workflows to automate [~30 minutes]

<a name="review-change-12"></a><mark>Identify three repetitive, multi-step processes from your work or studies. Describe each in one or two sentences.</mark> <sup><a href="#user-content-review-note-12">Changed 12</a></sup>

<a name="review-note-12"></a>
<details>
<summary>Changed 12: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>Identify two repetitive, multi-step processes from your own professional or academic practice.  Explain each workflow in 1 or two sentences.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the required number of workflows consistently three, matching the overview and project instructions.</p>
<p><strong>Review reference:</strong> <code>PUB-M1-OV-04-01</code></p>
<p><a href="#user-content-review-change-12">Back to changed passage</a></p>
</details>



Guidance on choosing workflows:

+ <a name="review-change-13"></a><mark>Choose workflows you currently do at least once per week. More frequent workflows offer more opportunities to save time through automation, which can improve return on investment (ROI). They also give you more examples for estimating how long the workflow takes.</mark> <sup><a href="#user-content-review-note-13">Changed 13</a></sup>
+ <a name="review-change-14"></a><mark>For this project, choose workflows that cross at least two tools or systems. This gives you practice mapping how information moves between them. The number of applications alone does not tell you whether agent automation will be useful.</mark> <sup><a href="#user-content-review-note-14">Changed 14</a></sup>
+ <a name="review-change-15"></a><mark>Across your three workflows, include at least one work or research workflow and at least one separate administrative or coordination workflow.</mark> <sup><a href="#user-content-review-note-15">Changed 15</a></sup>

<a name="review-note-13"></a>
<details>
<summary>Changed 13: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><ul>
<li>Choose workflows you currently do at least once per week - the higher the frequency, the higher the automation ROI potential, and the more data you will have for the time estimate.</li>
</ul></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the workflow-selection guidance and examples more direct while preserving the project requirements.</p>
<p><strong>Review reference:</strong> <code>M1-WA-01-T02</code></p>
<p><a href="#user-content-review-change-13">Back to changed passage</a></p>
</details>

<a name="review-note-14"></a>
<details>
<summary>Changed 14: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><ul>
<li>Choose workflows that cross at least two tools or systems - a process that stays entirely within one application is unlikely to benefit from agent automation.</li>
</ul></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the workflow-selection guidance and examples more direct while preserving the project requirements.</p>
<p><strong>Review reference:</strong> <code>M1-WA-01-T03</code></p>
<p><a href="#user-content-review-change-14">Back to changed passage</a></p>
</details>

<a name="review-note-15"></a>
<details>
<summary>Changed 15: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><ul>
<li>Choose at least one workflow from each of two different domains: one professional workflow (work or research) and one administrative or coordination workflow.</li>
</ul></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the workflow-selection guidance and examples more direct while preserving the project requirements.</p>
<p><strong>Review reference:</strong> <code>M1-WA-01-T04</code></p>
<p><a href="#user-content-review-change-15">Back to changed passage</a></p>
</details>



|Example|
|:---|
| <a name="review-change-16"></a><mark>"I review incoming vendor invoices received by email and extract key fields (vendor name, invoice amount, and due date). I cross-reference the invoices with a shared spreadsheet to check for duplicate payments, then forward approved invoices to the accounting team with a summary note."</mark> <sup><a href="#user-content-review-note-16">Changed 16</a></sup>

<a name="review-note-16"></a>
<details>
<summary>Changed 16: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>| "I review incoming vendor invoices received by email, extracts key fields (vendor name, invoice amount, due date), cross-references a shared spreadsheet to check for duplicate payments, and forwards approved invoices to the accounting team with a summary note."</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the workflow-selection guidance and examples more direct while preserving the project requirements.</p>
<p><strong>Review reference:</strong> <code>M1-WA-01-T05</code></p>
<p><a href="#user-content-review-change-16">Back to changed passage</a></p>
</details>



**Workflow Mapping Template - Required Fields (per workflow)**

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/WorkflowMapping-Template.png" width=700>

### <a name="review-change-17"></a><mark>Step 2 - Three Workflow Maps [~60 minutes]</mark>

<sup><a href="#user-content-review-note-17">Changed 17</a></sup>

<a name="review-note-17"></a>
<details>
<summary>Changed 17: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p><strong>Step 2 - Two Workflow Maps [~60 minutes]</strong></p></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the required number of workflows consistently three, matching the overview and project instructions.</p>
<p><strong>Review reference:</strong> <code>PUB-M1-OV-04-02</code></p>
<p><a href="#user-content-review-change-17">Back to changed passage</a></p>
</details>



<a name="review-change-18"></a><mark>Fill out the Workflow Mapping Template for each of the three workflows you identified in Step 1.</mark> <sup><a href="#user-content-review-note-18">Changed 18</a></sup> Apply all five required fields to each workflow. 

<a name="review-note-18"></a>
<details>
<summary>Changed 18: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>Fill out the Workflow Mapping Template for each of the two workflows you identified in Step 1.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the required number of workflows consistently three, matching the overview and project instructions.</p>
<p><strong>Review reference:</strong> <code>PUB-M1-OV-04-03</code></p>
<p><a href="#user-content-review-change-18">Back to changed passage</a></p>
</details>



<a name="review-change-19"></a><mark>Write your workflow map as a procedure that someone who has never done your job can follow. They must be able to produce the same output without asking you for clarification.</mark>

<mark>For example, 'check the spreadsheet' is too vague. A more specific instruction is: 'Open the shared Google Sheet at [URL], filter column C for entries where Status = Pending, and copy the matching rows to a new tab labeled [current date].'</mark> <sup><a href="#user-content-review-note-19">Changed 19</a></sup>

<a name="review-note-19"></a>
<details>
<summary>Changed 19: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>The minimum level of specificity is: another person who has never done your job could follow your
workflow map as a procedure and produce the same output without asking you a single clarifying
question. If a step says 'check the spreadsheet,' it is underspecified. 'Open the shared Google Sheet
at [URL], filter column C for entries where Status = Pending, and copy the matching rows to a new tab
labeled [current date]' is correctly specified.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>States the required level of procedural detail and illustrates it with a specific spreadsheet instruction. The requirement to work without clarification is retained.</p>
<p><strong>Review reference:</strong> <code>M1-WA-02-T01</code></p>
<p><a href="#user-content-review-change-19">Back to changed passage</a></p>
</details>



| COMMON MISTAKE - READ BEFORE SUBMITTING |
| :-- |
| <a name="review-change-20"></a><mark>Choose a specific process, not a broad category such as 'I respond to customer emails.' For example: 'Every morning at 9 AM, I open the shared support inbox, read each unread message, classify it as billing, technical, or general, and forward it to the appropriate team alias. This takes approximately 20 minutes, and ambiguous cases occur no more than once per week.' In your map, explain how messages are classified and what currently happens when a message is unclear. For this project, choose a workflow with at least four steps. If your map has fewer steps, choose a larger process.</mark> <sup><a href="#user-content-review-note-20">Changed 20</a></sup> |

<a name="review-note-20"></a>
<details>
<summary>Changed 20: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>| The most common Task 1 failure is confusing a category of activity with a workflow. 'I respond to customer emails' is a category. 'Every morning at 9 AM, I open the shared support inbox, read each unread message, classify it as billing, technical, or general, and forward it to the appropriate team alias - a process taking approximately 20 minutes with no ambiguous cases more than once per week' is a workflow. If your workflow map would require fewer than four steps to complete, you have described a task, not a workflow. Choose a larger process. |</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Distinguishes this assignment’s minimum of four steps from the general definition of a workflow and makes the example’s actions more explicit.</p>
<p><strong>Review reference:</strong> <code>M1-WA-03-T01</code></p>
<p><a href="#user-content-review-change-20">Back to changed passage</a></p>
</details>



### Step 3 - Two-Dimensional Automation Assessment Matrix [~40 minutes]

For each of your three mapped workflows, complete the two-dimensional automation potential
assessment using the scoring framework below. This framework operationalizes the 'blast radius'
analysis introduced in the Automation Landscape Overview reading.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/2D-Automation-AssessmentMatrix.png" width=700>

<a name="review-change-21"></a><mark>For each workflow, write a justification of at least 100 words. Your justification must:</mark>

- <mark>Explain both your rule-based score and your consequence severity score.</mark>
- <mark>Use at least four of these course terms: rule-based, high-stakes, reversibility, trigger, blast radius, automation potential, conditional branch, orchestration.</mark> <sup><a href="#user-content-review-note-21">Changed 21</a></sup>

<a name="review-note-21"></a>
<details>
<summary>Changed 21: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>For each workflow, write a minimum 100-word justification explaining your rule-based and
consequence severity scores. The justification must use at minimum four of the following course-
specific terms: rule-based, high-stakes, reversibility, trigger, blast radius, automation potential,
conditional branch, orchestration.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Separates the justification requirements and explains the example’s purpose without presenting a short illustration as a complete submission.</p>
<p><strong>Review reference:</strong> <code>M1-WA-04-T01</code></p>
<p><a href="#user-content-review-change-21">Back to changed passage</a></p>
</details>



Vague justifications - 'This workflow has medium automation
potential because some steps require judgment' - do not meet the standard. Specific justifications -
'Step 3 (cross-referencing the duplicate payment spreadsheet) is fully rule-based because the duplicate
detection criterion is binary: invoice number appears more than once in column A, yes or no. The
consequence severity is 4 because an undetected duplicate payment is a financial error with external
vendor impact that requires manual reversal and notification - reversibility exists but is costly.' - meet the standard.

<a name="review-change-22"></a><mark>After scoring all three workflows, identify the one with the lowest automation potential score. In one sentence, explain how its need for human judgment, the consequences of errors, or both contribute to its lower score.</mark> <sup><a href="#user-content-review-note-22">Changed 22</a></sup>

<a name="review-note-22"></a>
<details>
<summary>Changed 22: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>After completing scores for both workflows: Identify the lower-scoring workflow and write one sentence explaining why it is a poor automation candidate - what specific property of the workflow produces the low score?</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Clarifies how the two ratings relate to the course’s assessment and combined score without introducing a new scoring system.</p>
<p><strong>Review reference:</strong> <code>M1-CH4-04-T08</code></p>
<p><a href="#user-content-review-change-22">Back to changed passage</a></p>
</details>



### Step 4 - Paradigm Selection Reflection [~20 minutes]

<a name="review-change-23"></a><mark>Write a 200-word reflection on the workflow with the highest automation potential score from Step 3. Address the following question:</mark> <sup><a href="#user-content-review-note-23">Changed 23</a></sup>

<a name="review-note-23"></a>
<details>
<summary>Changed 23: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>Write a 200-word reflection on your top-ranked workflow from Task 2 - the workflow with the highest
automation potential score. Address the following question:</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Clarifies how the two ratings relate to the course’s assessment and combined score without introducing a new scoring system.</p>
<p><strong>Review reference:</strong> <code>M1-CH4-04-T09</code></p>
<p><a href="#user-content-review-change-23">Back to changed passage</a></p>
</details>



|Question|
|:---|
|For this workflow, which automation paradigm - no-code, low-code, or code-first - is most likely appropriate, and why? Reference at least two specific trade-off criteria from the Automation Paradigms Comparison Diagram (Chapter 2) and name one specific tool as your recommended implementation platform. |


| HINT |
| :-- |
| <a name="review-change-24"></a><mark>In Step 4, justify your choice using the workflow's requirements, not a general preference. 'I would choose no-code because it is easier' does not explain why it suits this workflow. A more specific excerpt is: 'I would choose no-code using self-hosted n8n Community Edition. For flexibility, the workflow needs no custom logic beyond conditional routing, which n8n's visual nodes can handle without Python. For data governance, the workflow uses internal-only data and does not require third-party API authentication. Self-hosting gives my organization control over the n8n deployment. However, these facts alone do not establish low risk. I would still check where data is sent, who can access it, and how long it is retained.'</mark> <sup><a href="#user-content-review-note-24">Changed 24</a></sup> |

<a name="review-note-24"></a>
<details>
<summary>Changed 24: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>| The most common Task 3 error is selecting a paradigm based on general preference rather than the specific properties of the workflow. 'I would choose no-code because it is easier' is not a justified paradigm selection. 'I would choose no-code (specifically n8n Community Edition) because: (1) the workflow requires no custom logic beyond conditional routing, which n8n's visual node editor handles without Python; and (2) the data involved is internal-only with no third-party API authentication requirements, so data governance risk is low - the primary data governance concern for no-code (routing data through vendor servers) does not apply to a self-hosted n8n deployment' is a justified selection. |</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Avoids treating internal data or self-hosting as proof of low data-governance risk and identifies the checks still needed.</p>
<p><strong>Review reference:</strong> <code>M1-WA-05-T01</code></p>
<p><a href="#user-content-review-change-24">Back to changed passage</a></p>
</details>



**Workflow Audit Project - Rubric**

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/WorkflowAuditProject-Rubric.png" width=700>


## e. Peer Discussion (~ 30 min)

### Step 1 Discussion Post - Workflow Automation Insight [~20 minutes]

**Discussion Prompt**

Describe one workflow from your Workflow Audit that surprised you - either because it turned out to
be a better automation candidate than you expected, or a worse one. What specifically made the
difference? **Reference at least one course concept from Module 1** in your post (e.g., rule-based
specification, consequence severity, automation paradigm, agent loop, blast radius).

Reply to at least one classmate's post by asking a clarifying question or offering an alternative
assessment of their workflow's automation potential.

**Post Requirements**

* Initial post: 100–150 words. Name the workflow. State whether it was a better or worse candidate than
expected. Identify the specific property (rule-based score, consequence severity, or a particular step's
judgment requirement) that drove the surprise.

### Step 2 Peer reply [~10 minutes]
* Peer reply: 50–80 words. Either ask one specific clarifying question about your classmate's
assessment ('You scored the consequence severity at 3 - what specific reversal mechanism did you
assume that brought the score down from 5?') or offer an alternative assessment citing the course
framework.

| NOTE |
| :-- |
| <a name="review-change-25"></a><mark>A substantive peer reply names your classmate's specific workflow and refers to the scores or judgment requirement they discussed. General agreement alone is not enough.</mark> <sup><a href="#user-content-review-note-25">Changed 25</a></sup> |

<a name="review-note-25"></a>
<details>
<summary>Changed 25: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>A substantive peer reply names your classmate's specific workflow and references their scores — not just general agreement.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Ensures the initial post supplies the scores that the peer reply is expected to discuss.</p>
<p><strong>Review reference:</strong> <code>M1-DISC-01-T01</code></p>
<p><a href="#user-content-review-change-25">Back to changed passage</a></p>
</details>




| [Module 2](https://github.com/hagan/AI-Automation-and-Agents-v2/wiki/Module-2:-Overview) |
| :-- |
| Module 2 begins with your top-ranked workflow from the Workflow Audit. You will build your first no-code automation pipeline using Openwork or n8n applied to that workflow. Ensure your Workflow Audit document is complete before starting — it is the anchor for all subsequent module projects. |


***

Created: 04/22/2026 (C. Lizarraga) <br>
Updated: 07/21/2026 (M. Yung)




