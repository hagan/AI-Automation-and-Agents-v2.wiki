> **Annotated review: Additional Resources.** This independent review copy is not the official UA-AI2S course. Highlighting marks revised visible wording; **Removed** marks deleted text. Expand **Original wording / Why changed** to compare. There are 17 numbered changes on this page.
>
> For editorial review, not taking quizzes: annotations can draw attention to answer wording. Use the clean revision for uninterrupted reading.
>
> [Original snapshot](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-1%3A-Additional-Suggested-Resources/fcc9835d10d30ab10d4502cc531cc6bd0ff5c47a) · [Clean revision](https://github.com/hagan/AI-Automation-and-Agents-v2/wiki/Module-1%3A-Additional-Suggested-Resources/347488a71236231a8b7d144897641fbd933891c9) · [All A/B comparisons](https://github.com/hagan/AI-Automation-and-Agents-v2/wiki/Review-Preview) · [First change](#user-content-review-change-1)

## Generative AI foundations

*Key Definitions & Concepts*

* **Generative AI & LLMs:** AI that creates diverse content (text, code, images) from prompts, typically powered by Large Language Models (LLMs) that are pretrained on massive amounts of unstructured data.
* **Transformer Models:** The underlying architecture of modern LLMs that uses parallel processing and "self-attention" mechanisms to understand the contextual relationships between words.
* **<a name="review-change-1"></a><mark>Transfer Learning & RAG:</mark>** <mark>Transfer learning uses knowledge from a pretrained model for a new task. Fine-tuning, or training the model further on task-specific data, is one approach. Retrieval-Augmented Generation (RAG) supplies relevant external information as context for the model's answer.</mark> <sup><a href="#user-content-review-note-1">Changed 1</a></sup>
* **Alignment:** The process of ensuring a model's outputs safely meet user expectations, often achieved through Reinforcement Learning from Human Feedback (RLHF).
* **Model Ecosystem:** Developers can choose between highly capable proprietary models (like GPT-4), transparent open-source models, and highly efficient Small Language Models (SLMs) that require less computational power
* **Prompt Engineering:** The technique of carefully crafting inputs to guide the LLM using clear instructions, personas, delimiters, and step-by-step logic

<a name="review-note-1"></a>
<details>
<summary>Changed 1: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><ul>
<li><strong>Transfer Learning &#x26; RAG:</strong> Transfer learning fine-tunes a pretrained model for a new, specific task. Retrieval-Augmented Generation (RAG) further enhances models by fetching real-time, external knowledge to answer queries.</li>
</ul></blockquote>
<p><strong>Why changed</strong></p>
<p>Distinguishes transfer learning from fine-tuning and retrieval access from a guarantee of current information.</p>
<p><strong>Review reference:</strong> <code>M1-RES-01-T01</code></p>
<p><a href="#user-content-review-change-1">Back to changed passage</a></p>
</details>



**Connections to AI Agents**. Understanding these generative AI concepts is the bedrock of developing AI agents
* The LLM acts as the core reasoning engine for the agent, allowing it to perform complex tasks that were once exclusive to humans
* Furthermore, prompt engineering is the primary method developers use to program how an agent behaves and makes decisions
* Advanced techniques like RAG are also critical for agents, as they overcome an LLM's static training data by allowing the agent to actively retrieve external, up-to-date information while completing its goals

## Main Types of Agents

* **Simple Reflex Agents:** React only to immediate sensory inputs using basic "if-then" rules. They lack memory, making them easy to build but ineffective in unpredictable environments.
* **Model-Based Reflex Agents:** Maintain an internal model of their environment to predict the outcomes of their actions before making decisions. They adapt better to changes but are computationally expensive.
* **Goal-Based Agents:** Proactively plan and evaluate sequences of possible actions to achieve specific objectives, enabling high levels of autonomy.
* **Utility-Based Agents:** Weigh multiple scenarios using a "utility function" to select actions that optimize complex criteria like cost, quality, or time.
* **Learning Agents:** Continuously improve their performance by analyzing past experiences and feedback, though they require vast amounts of data and are resource-intensive.
* **Hierarchical Agents:** Work in a tiered structure where top-level agents set goals and delegate tasks to lower-level agents. This streamlines execution but can create rigid systems that are hard to repurpose.

A major takeaway from this is that as AI technology advances, these strict boundaries are blurring. Developers are increasingly building hybrid agents that combine the strengths of various approaches.

## Developing AI agents

**Development Environments & UI Tools**
* **Jupyter Notebook & Google Colab:** Web-based environments that allow you to combine live code, visualizations, and text. Colab operates in the cloud and provides free access to powerful hardware like GPUs.
* **VS Code:** A highly customizable code editor that acts as a full integrated development environment (IDE).
* **Streamlit & Gradio:** Rapid development tools that let you easily build interactive, web-based user interfaces for your AI models using just a few lines of Python.

**Foundational Platforms & Languages**
* **Hugging Face:** An open-source community hub where developers can access and share thousands of pre-trained models, datasets, and libraries.
* **Python:** The dominant programming language for AI development, favored because of its extensive ecosystem of machine learning libraries.

**Deploying and Customizing LLMs**
* **Deployment Options:** Developers can access LLMs via cloud APIs (like OpenAI) for high scalability, or run models entirely locally using tools like Ollama to prioritize data privacy and reduce costs.
* **Fine-Tuning:** The process of taking a general, pre-trained model and training it further on a smaller, task-specific dataset to make it highly specialized.
* **<a name="review-change-2"></a><mark>Retrieval-Augmented Generation (RAG):</mark>** <mark>A technique that retrieves relevant information from external sources and supplies it to an LLM as context for an answer. It can reduce hallucinations (made-up facts), but does not guarantee accuracy. The retrieved information is only as current as its sources.</mark> <sup><a href="#user-content-review-note-2">Changed 2</a></sup>

<a name="review-note-2"></a>
<details>
<summary>Changed 2: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><ul>
<li><strong>Retrieval-Augmented Generation (RAG):</strong> A technique that connects an LLM to an external database, allowing it to retrieve relevant, up-to-date information to answer a query. This significantly reduces "hallucinations" (made-up facts).</li>
</ul></blockquote>
<p><strong>Why changed</strong></p>
<p>Distinguishes transfer learning from fine-tuning and retrieval access from a guarantee of current information.</p>
<p><strong>Review reference:</strong> <code>M1-RES-01-T02</code></p>
<p><a href="#user-content-review-change-2">Back to changed passage</a></p>
</details>



## What is an Agent? and how differs from other technologies

<a name="review-change-3"></a><mark>An LLM-based AI agent uses a large language model (LLM) to interpret information and decide which actions to take toward a goal. The system carries out those actions and uses the results to decide what to do next. This section focuses on LLM-based agents; the agent types introduced above do not all require an LLM.</mark> <sup><a href="#user-content-review-note-3">Changed 3</a></sup>

<a name="review-note-3"></a>
<details>
<summary>Changed 3: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>An AI agent is a system that uses a large language model (LLM) as its cognitive engine to dynamically perceive its environment, make autonomous decisions, and take actions to meet specific goals.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Distinguishes the general agent concept from LLM-based implementations and allows chat interfaces to connect to actions.</p>
<p><strong>Review reference:</strong> <code>M1-RES-02-T01</code></p>
<p><a href="#user-content-review-change-3">Back to changed passage</a></p>
</details>



Here is how an agent differs from other familiar technologies:
* **<a name="review-change-4"></a><mark>Chatbot:</mark>** <mark>A chatbot provides a conversational interface. Some only generate replies; others are interfaces to agents that can use tools and carry out tasks. To recognize an agent, examine what the system does, not whether it uses chat.</mark> <sup><a href="#user-content-review-note-4">Changed 4</a></sup>
*   **API Call:** An API is simply a gateway used to request and exchange data between software. An agent *uses* APIs as tools to perform actions, but the API itself possesses no reasoning or autonomy.
*   **Rule-Based Automation Script:** Automation scripts (like traditional RPA) follow a rigid, developer-specified sequence of "if-then" rules. Agents can adapt to highly unstructured inputs and decide their own control flow at runtime.
* **<a name="review-change-5"></a><mark>Search Engine:</mark>** <mark>A search engine retrieves and ranks information relevant to a query. It can use machine learning to interpret queries and rank results. An agent can use a search engine as a tool, then use the results to decide what action to take next toward its goal.</mark> <sup><a href="#user-content-review-note-5">Changed 5</a></sup>

<a name="review-note-4"></a>
<details>
<summary>Changed 4: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><ul>
<li><strong>Chatbot:</strong> A chatbot is primarily designed for dialogue and conversational turn-taking. While a chatbot just talks, an agent can autonomously plan and execute multi-step tasks to achieve a goal.</li>
</ul></blockquote>
<p><strong>Why changed</strong></p>
<p>Distinguishes the general agent concept from LLM-based implementations and allows chat interfaces to connect to actions.</p>
<p><strong>Review reference:</strong> <code>M1-RES-02-T02</code></p>
<p><a href="#user-content-review-change-4">Back to changed passage</a></p>
</details>

<a name="review-note-5"></a>
<details>
<summary>Changed 5: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><ul>
<li><strong>Search Engine:</strong> A search engine retrieves and ranks documents based on matching algorithms, but involves no learning or autonomous task execution. An agent might use a search engine as a tool to gather information needed to complete a broader objective.</li>
</ul></blockquote>
<p><strong>Why changed</strong></p>
<p>Compares the systems without claiming that search engines never use learning.</p>
<p><strong>Review reference:</strong> <code>M1-RES-03-T01</code></p>
<p><a href="#user-content-review-change-5">Back to changed passage</a></p>
</details>



The core functioning of an agent relies on a continuous cycle, often modeled after the ReAct (Reasoning and Acting) loop:

**1. Perceive:** The agent receives an input or gathers current state information from its environment, such as a user prompt or system event.

&rarr; **2. Plan (Thought):** The LLM acts as the reasoning engine to analyze the context, break the problem into steps, and determine which tool is most appropriate to use next.

&rarr; **3. Act (Action):** The agent executes the chosen tool—like calling an API, running a script, or querying a database—using the parameters it decided on.

&rarr; **4. Observe (Observation):** The tool returns a result, which is fed back into the agent's context window. The agent evaluates this new information to decide if the goal is met or if the loop must repeat.

## Automation Paradigms

The three major automation paradigms progress from highly accessible visual builders to fully programmable environments:

*   **No-Code (e.g., Claude Cowork, n8n's visual builder):** These platforms use intuitive, drag-and-drop interfaces that are highly accessible to non-technical users, enabling rapid prototyping of <a name="review-change-6"></a><mark>simple workflows.</mark> <sup><a href="#user-content-review-note-6">Changed 6</a></sup> <a name="review-change-7"></a><mark>Some no-code tools support non-linear logic, such as routing a purchase request to different approvers based on its amount. More complex rules may require custom code if the platform’s built-in steps cannot implement them.</mark> <sup><a href="#user-content-review-note-7">Changed 7</a></sup> <a name="review-change-8"></a><mark>For no-code tools that use task-based cloud pricing, check how costs change as the number of billable tasks grows. These charges can become substantial at high volumes. Assess data governance by checking where the workflow runs and which third parties receive data. Also consider vendor lock-in: how difficult would it be to move the workflow and its data to another platform?</mark> <sup><a href="#user-content-review-note-8">Changed 8</a></sup>
*   **Low-Code (e.g., LangChain, CrewAI):** These frameworks blend pre-built components with custom code, requiring a moderate level of <a name="review-change-9"></a><mark>technical skill.</mark> <sup><a href="#user-content-review-note-9">Changed 9</a></sup> They offer significantly more flexibility to orchestrate multi-agent workflows, manage complex state, and connect <a name="review-change-10"></a><mark>diverse APIs.</mark> <sup><a href="#user-content-review-note-10">Changed 10</a></sup> <a name="review-change-11"></a><mark>When a low-code tool supports self-hosting or local models, the organization can reduce its reliance on provider-hosted processing. This supports data governance while still allowing external services when needed. Check which third parties receive data. To compare costs at high volumes, include usage charges, hosting costs, and staff time for development and maintenance.</mark> <sup><a href="#user-content-review-note-11">Changed 11</a></sup>
*   **Code-First (e.g., Claude Code, custom Python agents):** Relying entirely on programming, this paradigm has the steepest learning curve and lowest accessibility. In exchange, developers gain ultimate flexibility and fine-grained control over the system's architecture, reasoning logic, and <a name="review-change-12"></a><mark>tool integration.</mark> <sup><a href="#user-content-review-note-12">Changed 12</a></sup> <a name="review-change-13"></a><mark>Organizations can run code-first automation on private infrastructure with local, open-weight models without requiring the automation or model provider to process the data. This supports data governance while still allowing external services when needed. Private hosting alone does not guarantee complete data privacy; the organization must also check how the system handles and shares data. Whether code-first is more cost-efficient at scale depends on usage charges, hosting costs, and staff time for development and maintenance.</mark> <sup><a href="#user-content-review-note-13">Changed 13</a></sup>

<a name="review-note-6"></a>
<details>
<summary>Changed 6: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>simple workflows,.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Removes an extra comma immediately before the period; the meaning is unchanged.</p>
<p><strong>Review reference:</strong> <code>PUB-M1-SUP2-02-01</code></p>
<p><a href="#user-content-review-change-6">Back to changed passage</a></p>
</details>

<a name="review-note-7"></a>
<details>
<summary>Changed 7: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>However, they lack flexibility for highly complex or non-linear logic.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Qualifies the no-code limitation and gives a concrete example of branching logic.</p>
<p><strong>Review reference:</strong> <code>PUB-M1-SUP2-03-01</code></p>
<p><a href="#user-content-review-change-7">Back to changed passage</a></p>
</details>

<a name="review-note-8"></a>
<details>
<summary>Changed 8: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>They often rely on task-based cloud pricing, which can become prohibitively expensive at scale, and pose data governance challenges due to vendor lock-in and a reliance on third-party cloud servers.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Separates pricing, lock-in and processing considerations without assuming that every no-code deployment handles them the same way.</p>
<p><strong>Review reference:</strong> <code>PUB-M1-SUP2-04-01</code></p>
<p><a href="#user-content-review-change-8">Back to changed passage</a></p>
</details>

<a name="review-note-9"></a>
<details>
<summary>Changed 9: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>technical skill,.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Removes an extra comma immediately before the period; the meaning is unchanged.</p>
<p><strong>Review reference:</strong> <code>PUB-M1-SUP2-02-02</code></p>
<p><a href="#user-content-review-change-9">Back to changed passage</a></p>
</details>

<a name="review-note-10"></a>
<details>
<summary>Changed 10: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>diverse APIs,.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Removes an extra comma immediately before the period; the meaning is unchanged.</p>
<p><strong>Review reference:</strong> <code>PUB-M1-SUP2-02-03</code></p>
<p><a href="#user-content-review-change-10">Back to changed passage</a></p>
</details>

<a name="review-note-11"></a>
<details>
<summary>Changed 11: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>They are more cost-effective for high-volume tasks and provide better data governance by allowing organizations to self-host or integrate local models.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Preserves the low-code comparison while avoiding automatic cost or data-governance benefits.</p>
<p><strong>Review reference:</strong> <code>PUB-M1-SUP2-05-01</code></p>
<p><a href="#user-content-review-change-11">Back to changed passage</a></p>
</details>

<a name="review-note-12"></a>
<details>
<summary>Changed 12: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>tool integration,.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Removes an extra comma immediately before the period; the meaning is unchanged.</p>
<p><strong>Review reference:</strong> <code>PUB-M1-SUP2-02-04</code></p>
<p><a href="#user-content-review-change-12">Back to changed passage</a></p>
</details>

<a name="review-note-13"></a>
<details>
<summary>Changed 13: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>This approach is the most cost-efficient at scale and ensures absolute data governance, as organizations can run everything on private infrastructure using local, open-weight models to guarantee complete data privacy.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Preserves the code-first and data-governance concepts while making cost and privacy outcomes conditional on implementation.</p>
<p><strong>Review reference:</strong> <code>PUB-M1-SUP2-01-01</code></p>
<p><a href="#user-content-review-change-13">Back to changed passage</a></p>
</details>



**Difference between n8n (no-code) and LangChain (low-code)**

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Visual_vs_Programmatic.png" width=800>

## Transitioning from no-code prototype to low-code framework

Transitioning from a no-code prototype (like a Zapier workflow) to a low-code framework usually happens when your project hits limits in complexity, cost-scaling, or data governance. 

Here is a straightforward plan to make the transition:

*   **Document your working prototype:** Before moving anything, clearly define the exact triggers, data transformations, and AI prompts that are currently working in your no-code setup.
*   **Select your low-code path:** If you want to keep a visual interface but need more advanced data routing and lower scaling costs, tools like Make or n8n are excellent choices. If your workflow requires complex reasoning or multiple AI agents collaborating, a Python-based framework like LangChain or CrewAI is the better route.
*   **Rebuild modularly:** Break your workflow down into independent tools and actions. Low-code platforms allow you to use pre-built components for standard tasks while giving you the flexibility to write custom Python or JavaScript for the complex steps.
*   **Implement explicit error handling:** No-code tools often hide error handling. In your new low-code framework, take advantage of the ability to build custom routing for API failures, retries, and human-in-the-loop fallback logic. 

## Low-code examples

**LangChain**

Here is a quick code example showing how to define and connect a tool in LangChain:

<a name="review-change-14"></a>
<pre><code>from langchain_core.tools import tool
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage

# 1. Define a tool using the @tool decorator
@tool
def add_numbers(x: int, y: int) -&gt; int:
    &quot;&quot;&quot;Adds two numbers and returns the sum.&quot;&quot;&quot;
    return x + y

# 2. Initialize the LLM and bind the tool
llm = ChatOpenAI(model_name=&quot;gpt-4o&quot;)
llm_with_tools = llm.bind_tools([add_numbers])

<mark># 3. Ask a question; the model may request a tool call</mark>
messages = [HumanMessage(&quot;What is 11 + 49?&quot;)]
ai_msg = llm_with_tools.invoke(messages)
</code></pre>

<sup><a href="#user-content-review-note-14">Changed 14</a></sup>

<a name="review-note-14"></a>
<details>
<summary>Changed 14: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><pre><code># 3. Ask a question and let the LLM invoke the tool</code></pre></blockquote>
<p><strong>Why changed</strong></p>
<p>Distinguishes requesting a tool call from actually running the function; the shown code stops at the model response.</p>
<p><strong>Review reference:</strong> <code>M1-RES-04-T01</code></p>
<p><a href="#user-content-review-change-14">Back to changed passage</a></p>
</details>



<a name="review-change-15"></a><mark>The</mark> <mark>`@tool`</mark> <mark>decorator creates a tool from the Python function, including a description and an input schema that specifies the inputs it accepts.</mark> <mark>`bind_tools`</mark> <mark>makes that information available to the model. The model may respond with a tool-call request, but this example does not run</mark> <mark>`add_numbers`</mark> <mark>or return its result to the model. Additional code is needed to complete those steps.</mark> <sup><a href="#user-content-review-note-15">Changed 15</a></sup>

<a name="review-note-15"></a>
<details>
<summary>Changed 15: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>In this setup, the <code>@tool</code> decorator registers the custom Python function and automatically generates a schema that describes its inputs and outputs to the model. By using <code>bind_tools</code>, you give the LLM the awareness and ability to select and execute the tool whenever the user's prompt requires it.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Distinguishes requesting a tool call from actually running the function; the shown code stops at the model response.</p>
<p><strong>Review reference:</strong> <code>M1-RES-04-T02</code></p>
<p><a href="#user-content-review-change-15">Back to changed passage</a></p>
</details>



**CrewAI**

Here is a clean example using **CrewAI**, a popular low-code framework where you build agents primarily by defining their roles and goals in natural language.

```python
from crewai import Agent, Task, Crew

# 1. Define the Agent
researcher = Agent(
    role='Market Researcher',
    goal='Gather insights about current AI trends',
    backstory='You are an analytical researcher who loves data.',
    verbose=True
)

# 2. Define the Task
research_task = Task(
    description='Research current AI automation trends.',
    expected_output='A short summary of AI trends.',
    agent=researcher
)

# 3. Form the Crew and execute
crew = Crew(
    agents=[researcher],
    tasks=[research_task]
)

result = crew.kickoff()
```

<a name="review-change-16"></a><mark>In this low-code setup, you do not have to write every decision step yourself. You define the agent's role, goal and backstory, assign it a task, and CrewAI coordinates execution using the LLM. This example includes no search tool or current sources, so do not assume its summary reflects the latest AI trends.</mark> <sup><a href="#user-content-review-note-16">Changed 16</a></sup>

<a name="review-note-16"></a>
<details>
<summary>Changed 16: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>In this low-code setup, you don't have to write the complex logic for how the AI "thinks" or decides what to do next. You simply define the agent's personality and objectives, give it a task, and the framework's underlying LLM handles the execution.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Makes the task’s information needs and the surrounding system’s execution role clearer.</p>
<p><strong>Review reference:</strong> <code>M1-RES-05-T02</code></p>
<p><a href="#user-content-review-change-16">Back to changed passage</a></p>
</details>





<a name="review-change-17"></a><sup><a href="#user-content-review-note-17">Removed 17</a></sup>



<a name="review-note-17"></a>
<details>
<summary>Removed 17: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p><strong>Connecting CrewAi and LangChain</strong></p>
<p>Here is a quick code example showing how to define and connect a tool in LangChain:</p>
<pre><code class="language-python">from langchain_core.tools import tool
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage

# 1. Define a tool using the @tool decorator
@tool
def add_numbers(x: int, y: int) -> int:
    """Adds two numbers and returns the sum."""
    return x + y

# 2. Initialize the LLM and bind the tool
llm = ChatOpenAI(model_name="gpt-4o")
llm_with_tools = llm.bind_tools([add_numbers])

# 3. Ask a question and let the LLM invoke the tool
messages = [HumanMessage("What is 11 + 49?")]
ai_msg = llm_with_tools.invoke(messages)
</code></pre>
<p>In this setup, the <code>@tool</code> decorator registers the custom Python function and automatically generates a schema that describes its inputs and outputs to the model. By using <code>bind_tools</code>, you give the LLM the awareness and ability to select and execute the tool whenever the user's prompt requires it.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Removes a repeated LangChain example that did not demonstrate the CrewAI connection promised by its heading.</p>
<p><strong>Review reference:</strong> <code>M1-RES-06-T01</code></p>
<p><a href="#user-content-review-change-17">Back to changed passage</a></p>
</details>





***

Created: 05/09/2026 (C. Lizárraga) <br>
Updated: 05/09/2026 (C. Lizárraga)
