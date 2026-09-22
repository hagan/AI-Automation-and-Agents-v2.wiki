> **Independent review preview:** This copy contains selected, approved Module 1 revisions. It is not the UA-AI2S official course. [Original page at the source snapshot](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-1-Act-3%3A-What-is-an-agent%3F/fcc9835d10d30ab10d4502cc531cc6bd0ff5c47a) · [Preview scope and A/B links](https://github.com/hagan/AI-Automation-and-Agents-v2/wiki/Review-Preview)

## What Is an AI Agent?

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/blob/main/images/Decoding_AI_Agents.png" width=900>


****

### AI Automation and Agents

**1.** Section 1 --- LangChain Conceptual Guide: What Are Agents?

**2.** Section 2 --- Annotated Excerpt: Wooldridge & Jennings (1995), ["Intelligent Agents: Theory and Practice"](https://www.cs.ox.ac.uk/people/michael.wooldridge/pubs/ker95.pdf)

**3.** Section 3 --- Glossary Pre-Fill Sheet (12 Key Terms)


### Learning Objectives
***

-   Distinguish the engineering definition of an agent (LangChain) from the theoretical definition (Wooldridge & Jennings).

-   Identify and define the four core properties of a weak agent: autonomy, social ability, reactivity, and pro-activeness.

-   Explain rationality and the intentional stance as formal frameworks for characterising agent behaviour.

-   Apply the BDI (Belief--Desire--Intention) vocabulary to describe agent cognition.

-   Articulate the role of tools, the ReAct loop, and LangGraph in modern LLM-based agent architectures.

## Section 1: LangChain Conceptual Guide --- What Are Agents?
***

**Source:** Course summary drawing on LangChain documentation. See the current [Agents documentation](https://docs.langchain.com/oss/python/langchain/agents).

### 1.1 Overview: From Chains to Agents

In the LangChain framework, an LLM-based agent uses the model to select its next action while the system is running. It can choose a tool, use its result, and then decide whether to take another action or finish. The developer still sets the available tools and permissions.

Here, a simple chain means a predefined sequence of steps, run once from start to finish. For example: retrieve documents -> summarize them -> format the answer. An agent can instead use an intermediate result to decide what to do next, such as retrieving more documents before answering. This difference concerns control flow: how the system determines which step runs next.

Broader workflows can include branches and loops without being agents. This comparison focuses on a simple chain and an LLM-directed agent loop.

  ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 
 > [!NOTE]
 > **LangChain Definition:** An agent is a system that uses an LLM to dynamically decide which actions to take. The LLM functions as the reasoning engine; 
 > external tools extend its capabilities into the world.
  
  ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### 1.2 Core Components of a LangChain Agent

The following components help explain how an LLM agent works. The information recorded and retained depends on its design.

  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  | Component   |            Role and Significance |
  | :-- | :-- |
  | **Language Model (LLM)**   |  The LLM is the agent's reasoning engine. It interprets the user's prompt and conversation history, selects appropriate tools from those available, may generate intermediate explanations, and formulates final responses. Models with function-calling or tool-use capabilities (e.g., GPT-4o, Claude, Gemini) are typically used in production agents. |
  | **Tools**                    | Tools let an agent do things beyond generating text from what the model learned during training. A tool is a function the system can run. It has a name, a description of what it does, and a typed signature that specifies its inputs and their data types. Examples include web search APIs, code interpreters, database query interfaces, file readers, and custom business-logic functions. The agent selects tools based on their descriptions, making those descriptions a critical design surface. |
  | **Reasoning / Scratchpad**   | In the ReAct pattern shown below, the scratchpad records Thought -> Action -> Observation steps: the model's generated reasoning text, its tool calls, and the tools' results. Developers can use this record to inspect tool use and debug failures. It is not a complete account of the model's internal reasoning. |
  | **Memory**                   | Memory subsystems allow agents to maintain context across turns (short-term) or across sessions (long-term). Short-term memory typically involves passing the conversation history as part of the prompt context. Long-term memory may rely on external vector stores or structured databases that the agent can query to retrieve relevant prior experience. |
  
  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### 1.3 The ReAct Loop: Reasoning and Acting

The dominant execution pattern in LangChain-style agents is the ReAct framework (Yao et al., 2022), which interleaves reasoning (Thought) steps with action (Act) steps and environmental 
feedback (Observation) steps. The loop operates as follows:

> **1. Thought:** The LLM generates a natural-language reasoning trace that analyses the current context, identifies what information is missing, and selects the most appropriate next action.
>
> **2. Action:** The LLM calls a specific tool with the appropriate input parameters, as specified by the reasoning trace.
>
> **3. Observation:** The tool executes and returns a result. This output is appended to the agent's context window.
>
> **4. Iteration or Termination:** The model evaluates whether the observation is sufficient to answer the user's query. If not, it generates a new Thought and repeats the cycle. If yes, it produces a final answer.

ReAct combines generated reasoning steps with actions and feedback from tools. Unlike chain-of-thought prompting alone, it can bring external information into the next step. This feedback can help the agent revise its approach, but it does not guarantee a correct answer or a faithful explanation of its internal reasoning.

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

> [!IMPORTANT]
> **📌 Connection to Classic Agent Theory:** The Thought--Action--Observation loop maps directly onto the perception--deliberation--action cycle described in classical
> agent architectures (Section 2). The "Observation" phase corresponds to Wooldridge & Jennings' notion of an agent "perceiving its environment"; the "Thought" phase to deliberative reasoning;
> the "Action" phase to pro-active goal-directed behaviour.

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### 1.4 Modern Agent Infrastructure: LangGraph

LangGraph is an orchestration framework: it coordinates the steps in a workflow. It represents the workflow as a directed graph. Nodes represent processing steps, such as a model call or tool call. Edges specify which step runs next and can include conditions.

LangGraph supports branching, parallel work and persistence. State is the information the workflow carries between steps, such as messages and tool results. Configured persistence saves this state so a workflow can resume after an interruption.

LangChain's higher-level agent tools already use LangGraph for common model-and-tool loops. Consider using LangGraph directly when you need finer control over steps, state or human-in-the-loop checkpoints. These checkpoints pause the workflow for a person's input.

MCP (Model Context Protocol) provides a standard way to connect AI applications to external tools and data sources. LangChain's MCP integration makes tools from MCP servers available to agents.

  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
> [!NOTE]
> **LangGraph and the agent loop:** A ReAct-style loop can run within a LangGraph workflow. Using LangGraph directly lets developers define the steps, routing and human-in-the-loop checkpoints. It provides infrastructure for an agent, not a different definition of an agent.
  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### 1.5 Agents vs. Chains: A Comparative Summary

  ----------------- -------------------------------------- ----------------------------------------
  
  | **Dimension**  |   **Chain**     |                         **Agent** |
  | :-- | :-- | :-- |
  |Control flow   |   Developer-specified at design time  |   LLM-determined at run time |
  | Tool selection  |  Fixed (no tool selection needed)  |     Dynamic, based on model reasoning |
  | Iteration      |   One pass through the predefined steps of a simple chain          |          Multi-step loop until goal met |
  | Flexibility    |    High predictability, low flexibility  |  Lower predictability, high flexibility |
  | Best suited for |  Well-defined, structured tasks    |     Open-ended, multi-step tasks |
  
  ----------------- -------------------------------------- ----------------------------------------

**Question: What surprised you about this definition?**

***

## Section 2: Annotated Excerpt

*Wooldridge, M. & Jennings, N. R. (1995). Intelligent agents: Theory and practice. The Knowledge Engineering Review, 10*(2), 115--152.

> [!NOTE]
> **How to use this excerpt:** The original text appears in normal type; instructor annotations appear in the shaded boxes labelled with 📌 icons.
> Annotations connect the 1995 theoretical vocabulary to contemporary AI systems and course themes.

### 2.1 Introduction: The Agent Concept in AI

The concept of an agent has become important in both artificial intelligence (AI) and mainstream computer science. Our aim in this paper is to point the reader at what we perceive to be the most important theoretical and practical issues associated with the design and construction of intelligent agents. Agent theory is concerned with the question of what an agent is, and the use of mathematical formalisms for representing and reasoning about the properties of agents. Agent architectures can be thought of as software engineering models of agents; researchers in this area are primarily concerned with the problem of designing software or hardware systems that will satisfy the properties specified by agent theorists. Finally, agent languages are software systems for programming and experimenting with agents; these may embody principles proposed by theorists.

  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
> [!IMPORTANT]
> **📌 Annotation: The Three-Layer Framework:** Wooldridge & Jennings organise agent research into three mutually reinforcing layers: (1) theory (formal properties and logic),
> (2) architectures (engineering implementations), and (3) languages (programming abstractions). This taxonomy remains foundational today. Modern frameworks such as LangChain
> and LangGraph correspond primarily to the architecture and language layers, while the theoretical layer is addressed by research in BDI logic, game-theoretic decision theory,
> and reinforcement learning.
  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### 2.2 The Weak Notion of Agency: Four Core Properties

Perhaps the most general way in which the term "agent" is used is to denote a hardware or (more usually) software-based computer system that enjoys the following properties:

  -------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  
 |  **Property**      |    **Definition (Wooldridge & Jennings, 1995, p. 116)** |
 | :-- | :-- |
 | **Autonomy**    |     Agents operate without the direct intervention of humans or others, and have some kind of control over their actions and internal state (Castelfranchi, 1995). |
 | **Social Ability**  | Agents interact with other agents (and possibly humans) via some kind of agent-communication language (Genesereth & Ketchpel, 1994). |
 | **Reactivity**   |    Agents perceive their environment (which may be the physical world, a user via a graphical interface, a collection of other agents, the Internet, or all of these combined) and respond in a timely fashion to changes that occur in it. |
 | **Pro-activeness** |  Agents do not simply act in response to their environment; they are able to exhibit goal-directed behaviour by taking the initiative. |
  -------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 
 ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
> [!IMPORTANT]
>   **📌 Annotation: Mapping to LLM Agents:** These four properties map directly onto the design goals of modern LLM-based agents: Autonomy → the agent acts without step-by-step human instruction
> (ReAct loop without human intervention); Social Ability → multi-agent systems communicate via shared message formats (e.g., LangChain messages, OpenAI function-call JSON);
> Reactivity → the agent's tool-call results inform its next action (the Observation step); Pro-activeness → the agent pursues a terminal goal across multiple steps, not
> merely responding to the most recent input.
  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  
### 2.3 The Stronger Notion: Mentalistic Agency and Rationality

For some researchers---particularly those working in AI---the term "agent" has a stronger and more specific meaning. These researchers generally mean an agent to be a computer system that, in addition to having the properties identified above, is either conceptualised or implemented using concepts that are more usually applied to humans. It is quite common in AI to characterise an agent using mentalistic notions such as knowledge, belief, intention, and obligation (Shoham, 1993).

In addition to the four weak-agency properties, the following attributes are discussed in the context of the stronger notion of agency:

> **Mobility:** The ability of an agent to move around an electronic network (White, 1994).
>
> **Veracity:** The assumption that an agent will not knowingly communicate false information (Galliers, 1988b).
>
> **Benevolence:** The assumption that agents do not have conflicting goals, and that every agent will therefore always try to do what is asked of it (Rosenschein & Genesereth, 1985, p. 91).
>
> **Rationality:** (Crudely) the assumption that an agent will act in order to achieve its goals, and will not act in such a way as to prevent its goals being achieved---at least insofar as its beliefs permit (Galliers, 1988b, pp. 49--54).

  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
> [!IMPORTANT]
>   **📌 Annotation: Rationality in Formal Agent Theory:** The notion of rationality introduced here is a conceptual precursor to the formal BDI (Belief--Desire--Intention) model.
> In BDI theory (Rao & Georgeff, 1991), a rational agent selects intentions that are consistent with its beliefs about the world and its desires about future states. Rationality does
> not imply omniscience or perfect reasoning; it only requires that the agent not act against its own goals given what it currently believes. This is a key design constraint for
> autonomous AI systems: they must be locally rational without requiring global knowledge.
  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  
### 2.4 Agents as Intentional Systems

When explaining human activity, it is often useful to make statements such as the following: "Janine took her umbrella because she believed it was going to rain." The attitudes employed in such folk psychological descriptions are called the intentional notions. The philosopher Daniel Dennett coined the term intentional system to describe entities "whose behaviour can be predicted by the method of attributing belief, desires and rational acumen" (Dennett, 1987, p. 49).

An obvious question is whether it is legitimate or useful to attribute beliefs, desires, and so on, to artificial agents. McCarthy, among others, has argued that there are occasions when the intentional stance is appropriate: "To ascribe beliefs, free will, intentions, consciousness, abilities, or wants to a machine is legitimate when such an ascription expresses the same information about the machine that it expresses about a person. It is useful when the ascription helps us understand the structure of the machine, its past or future behaviour, or how to repair or improve it" (McCarthy, 1978).

> *Put crudely, the more we know about a system, the less we need to rely on animistic, intentional explanations of its behaviour. However, with very complex systems, even if a complete,
> accurate picture of the system's architecture and working is available, a mechanistic, design stance explanation of its behaviour may not be practicable. The intentional notions are
> thus abstraction tools, which provide us with a convenient and familiar way of describing, explaining, and predicting the behaviour of complex systems.*

  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

> [!IMPORTANT]
>  **📌 Annotation: The Intentional Stance and LLMs:** Dennett's intentional stance is particularly relevant to LLM-based agents, whose internal computations are largely opaque.
> We routinely say that an LLM "believes" something, "wants" to produce a coherent answer, or "intends" to call a tool---even though the model is, mechanistically, a statistical
> next-token predictor. Wooldridge & Jennings' justification for the intentional stance provides a rigorous philosophical grounding for this common engineering practice.
> The stance is useful not because LLMs literally have minds, but because the intentional vocabulary allows us to design, debug, and predict agent behaviour at a tractable level of abstraction.
  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  
### 2.5 Information Attitudes and Pro-Attitudes

For the purposes of this survey, the two most important categories of intentional attitude are information attitudes and pro-attitudes (Wooldridge & Jennings, 1995, p. 120):

  ------------------------------------------------------------------ -------------------------------------------------------------------------------------------------------------------------------------
  
|   **Category**                      |                                 **Constituent Attitudes and Significance** |
| :--   | :-- |
|  **Information Attitudes (what the agent knows about the world)** |  Belief: The agent's representation of the current state of the world, which may be incomplete or incorrect. Knowledge: A stronger form of belief, typically assumed to be veridical (true). Formally, if i knows φ, then φ is true. |
|  **Pro-Attitudes (what motivates the agent to act)**         |       Desire: A state of affairs the agent wishes to bring about. Intention: A desire the agent has committed to pursuing---one it actively plans and acts to realise. Obligation: A constraint on the agent's behaviour arising from social or contractual norms. Commitment: The agent's disposition to persist with an intention even when circumstances change. |
  ------------------------------------------------------------------ -------------------------------------------------------------------------------------------------------------------------------------

  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
> [!IMPORTANT]
> **📌 Annotation: BDI architecture:** BDI stands for Belief–Desire–Intention (Rao & Georgeff, 1991). Consider a travel-booking agent:
>
> - **Belief:** The selected flight has seats available.
> - **Desire:** Get the traveler to a meeting.
> - **Intention:** Commit to reserving that flight.
>
> This example uses BDI vocabulary to describe an LLM agent's state and plan. It does not establish that the agent implements a formal BDI architecture.
  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  
### 2.6 Theories of Agency: Representing the Rational Agent

All of the formalisms considered so far have focused on just one aspect of agency. A complete agent theory, expressed in a logic with these properties, must define how the attributes of agency are related. For example, it will need to show how an agent's information and pro-attitudes are related; how an agent's cognitive state changes over time; how the environment affects an agent's cognitive state; and how an agent's information and pro-attitudes lead it to perform actions. Giving a good account of these relationships is the most significant problem faced by agent theorists (Wooldridge & Jennings, 1995, p. 125).

Cohen and Levesque (1990) identified seven properties that must be satisfied by a reasonable theory of intention, which remain a touchstone for agent design:

1.  Intentions pose problems for agents, who need to determine ways of achieving them.

2.  Intentions provide a "filter" for adopting other intentions, which must not conflict.

3.  Agents track the success of their intentions, and are inclined to try again if their attempts fail.

4.  Agents believe their intentions are possible.

5.  Agents do not believe they will not bring about their intentions.

6.  Under certain circumstances, agents believe they will bring about their intentions.

7.  Agents need not intend all the expected side effects of their intentions.

  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  > [!IMPORTANT]
> **📌 Annotation: Intentions and LLM agent design:** Property 3 suggests checking whether the agent retries or replans after a failure. Property 2 concerns conflicts among the agent's own intentions; consistent intentions are not necessarily safe or aligned with human values. Property 7 distinguishes an intended goal from its expected side effects. An agent may intend to book a flight without intending its environmental impact, but the system's designers still need to consider that impact.
  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  
### 2.7 Autonomy: A Deeper Analysis

Autonomy, the first of the four weak-agency properties, is the most fundamental and the most contested. At its core, autonomy refers to an agent's ability to determine its own behaviour without direct external instruction. Wooldridge & Jennings situate autonomy along a spectrum that runs from fully corrigible systems (which do exactly what they are told, at every step) to fully autonomous systems (which act entirely on their own judgment, drawing no guidance from external principals).

For practical AI systems, neither extreme is desirable. A fully corrigible agent provides no added cognitive value beyond a simple function call; a fully autonomous agent raises significant safety and alignment concerns. The productive design space therefore lies in what the authors term controlled autonomy: the agent acts on its own initiative within a domain defined by its principal hierarchy (the set of entities whose instructions it is designed to follow), but defers to human oversight on high-stakes or out-of-distribution decisions.

  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
> [!NOTE]
> **Autonomy Spectrum (Wooldridge & Jennings, 1995 / Extended):** Corrigible (no autonomy) ↔ Supervised Autonomy ↔ Goal-Directed Autonomy ↔ Fully Autonomous.
> Contemporary best practice in AI deployment targets supervised or goal-directed autonomy, with human-in-the-loop checkpoints at high-risk decision nodes.
  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

The degree of autonomy exhibited by an agent is closely linked to its level of social integration. An agent that operates within a multi-agent system must balance its own goal-directed autonomy with cooperative norms established with other agents. This tension---between individual rationality and collective coordination---is one of the central problems in multi-agent systems research and is directly relevant to the design of modern AI pipelines that orchestrate multiple specialised sub-agents.

  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
> [!IMPORTANT]
>  **📌 Annotation: Autonomy in Contemporary AI Governance:** The autonomy spectrum discussed by Wooldridge & Jennings anticipates contemporary debates in AI safety and governance.
> Anthropic's Constitutional AI, OpenAI's alignment frameworks, and the EU AI Act all implicitly invoke the autonomy spectrum: high-risk AI systems (those with significant real-world
> consequences) are required to maintain human oversight, limiting their autonomy. Understanding autonomy as a property along a spectrum---rather than a binary attribute---is essential
> for responsible agent deployment.
  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  
**Question: Can you draw the agent loop from memory?**

***

## Section 3: Glossary Pre-Fill Sheet

Instructions: For each term below, complete the definition by filling in the blanks (shown as \_\_\_\_\_\_\_\_\_\_). Use the cited readings for guidance. Completed glossaries will be discussed in the next class session. Pay close attention to the distinctions between terms that appear similar (e.g., Desire vs. Intention; Autonomy vs. Pro-activeness).

----------------------------------------------------------------------------------------------------------------

 **AI Automation and Agents --- Glossary Pre-Fill Sheet**   <br> <br>                                                     
                                                                                                                 
Student Name: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ Date: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_  <br>

-----------------------------------------------------------------------------------------------------------------

  ------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------
  |      |     |
  | :-- | :-- |
  | **1. Agent** | *\[Hint: W&J §1.1, LangChain §1\]* |
  | **Context**          |                             Wooldridge & Jennings (1995) define an agent as a computer system capable of autonomous action in an environment to meet its design objectives. |
 | **Complete the definition:** |                     *A hardware or software system situated in an environment that \_\_\_\_\_\_\_\_\_\_ perceives that environment and \_\_\_\_\_\_\_\_\_\_ acts upon it in order to meet its delegated \_\_\_\_\_\_\_\_\_\_.* |
 |   **2. Autonomy** |  *\[Hint: W&J §1.1.1\]*    |
| **Context**                          |    One of the four core properties of a weak agent; refers to the agent's ability to act without direct human intervention. |
| **Complete the definition:**      |        *The property by which an agent operates without the \_\_\_\_\_\_\_\_\_\_ intervention of humans or others, maintaining \_\_\_\_\_\_\_\_\_\_ over its own actions and internal \_\_\_\_\_\_\_\_\_\_.* |
|   **3. Reactivity** | *\[Hint: W&J §1.1.1\]*   |
| **Context**    |                            Distinguishes agents from passive software modules; an agent must respond to environmental changes, not merely process inputs. |
|  **Complete the definition:**          |     *The property by which an agent \_\_\_\_\_\_\_\_\_\_ its environment and responds in a \_\_\_\_\_\_\_\_\_\_ fashion to changes that occur in it.* |
|  **4. Pro-activeness** | *\[Hint: W&J §1.1.1\]*   |
|  **Context**                 |             Alongside reactivity, pro-activeness distinguishes agents from simple stimulus-response systems. |
| **Complete the definition:**     |              *The property by which an agent exhibits \_\_\_\_\_\_\_\_\_\_ behaviour by taking the \_\_\_\_\_\_\_\_\_\_, rather than merely responding to its \_\_\_\_\_\_\_\_\_\_.* |
|  **5. Intentional Stance** | *\[Hint: W&J §2.1; Dennett (1987)\]*   |
| **Context**              |                                        Dennett's philosophical concept adopted by Wooldridge & Jennings to justify ascribing mental predicates to artificial agents. |
|  **Complete the definition:**      |                               *A strategy for predicting and explaining the behaviour of a system by treating it as if it had \_\_\_\_\_\_\_\_\_\_, \_\_\_\_\_\_\_\_\_\_, and \_\_\_\_\_\_\_\_\_\_, regardless of the system's physical substrate.* |
| **6. Belief (BDI)** | *\[Hint: W&J §2.1--2.2; Rao & Georgeff (1991)\]*   |
|  **Context**       |                                                     An information attitude in the BDI framework, representing the agent's internal model of the world. |
| **Complete the definition:**     |                                      *An agent's \_\_\_\_\_\_\_\_\_\_ of the state of its environment; may be \_\_\_\_\_\_\_\_\_\_ or \_\_\_\_\_\_\_\_\_\_, and may change over time as the agent perceives new information.* |
|  **7. Desire (BDI)** | *\[Hint: W&J §2.1--2.2\]*   |
|  **Context**                 |                    A pro-attitude representing a motivational state; what the agent "wants" to be true. |
|  **Complete the definition:**     |               *A \_\_\_\_\_\_\_\_\_\_ state of affairs the agent wishes to \_\_\_\_\_\_\_\_\_\_; constitutes the agent's motivational component, but does not necessarily lead to \_\_\_\_\_\_\_\_\_\_ unless adopted as an intention.* |
|  **8. Intention (BDI)** | *\[Hint: W&J §2.6.2; Cohen & Levesque (1990)\]*   |
 | **Context**           |                                                   The pro-attitude that distinguishes committed goal pursuit from mere desire; the basis of planned action. |
 | **Complete the definition:**        |                                     *A desire to which the agent has \_\_\_\_\_\_\_\_\_\_, leading it to formulate and execute \_\_\_\_\_\_\_\_\_\_; intentions \_\_\_\_\_\_\_\_\_\_ resources and constrain the adoption of conflicting intentions.* |
  | **9. Rationality (Agent Theory)** | *\[Hint: W&J §1.1.3\]*   |
  | **Context**        |                                        A property of the stronger notion of agency; an agent is rational if its actions are consistent with its goals given its beliefs. |
  | **Complete the definition:**     |                          *The property by which an agent acts in order to achieve its \_\_\_\_\_\_\_\_\_\_, and will not act in such a way as to \_\_\_\_\_\_\_\_\_\_ its goals being achieved---at least insofar as its \_\_\_\_\_\_\_\_\_\_ permit.* |
| **10. ReAct Loop** | *\[Hint: LangChain §1.3; Yao et al. (2022)\]*   |
|  **Context**           |                                             The predominant execution paradigm in LangChain-style agents, introduced by Yao et al. (2022). |
|  **Complete the definition:**      |                                 *An agent execution pattern that interleaves \_\_\_\_\_\_\_\_\_\_ (reasoning traces) with \_\_\_\_\_\_\_\_\_\_ (tool invocations) and \_\_\_\_\_\_\_\_\_\_ (environmental feedback), iterating until a terminal condition is met.* |
 | **11. Tool (LangChain)** | *\[Hint: LangChain §1.2\]*  | 
 | **Context**     |                                      A callable function exposed to an LLM agent that extends its capabilities beyond parametric knowledge. |
 | **Complete the definition:**         |                 *A callable component with a \_\_\_\_\_\_\_\_\_\_, a natural-language \_\_\_\_\_\_\_\_\_\_, and a typed \_\_\_\_\_\_\_\_\_\_, which extends an LLM agent's reach into external systems such as APIs, databases, or code interpreters.* |
 | **12. Multi-agent System** | *\[Hint: W&J §1; Jennings (1993); LangGraph documentation\]*   |
 | **Context**          |                                                                     A collection of interacting agents designed to solve problems that exceed the capabilities of any single agent. |
 | **Complete the definition:**         |                                                     *A system comprising two or more agents that interact through \_\_\_\_\_\_\_\_\_\_ to pursue individual or \_\_\_\_\_\_\_\_\_\_ goals within a shared \_\_\_\_\_\_\_\_\_\_, giving rise to emergent collective behaviour.* |

 __________________________________________________________________________________________________________________________

**Synthesis Questions (Short Answer)**

After completing the glossary terms, answer the following synthesis questions in 3--5 sentences each:

**Q1:** How does the weak notion of agency (Wooldridge & Jennings) align with or differ from LangChain's engineering definition of an agent? Identify at least two points of convergence and one point of divergence.

**Response:** <br> <br> <br>

**Q2:** Why does Wooldridge & Jennings' notion of rationality not require an agent to be omniscient? What are the implications of this for the design of LLM-based agents operating in open-ended environments?

**Response:** <br> <br> <br>

**Q3:** A colleague proposes building an AI system that is "fully autonomous"---one that never requires human input or oversight. Using the vocabulary from this reading package, critique the proposal. Consider what information the agent has, the consequences of a wrong action, and how errors could be corrected.

**Response:** <br> <br> <br>

**Q4:** What cannot an agent do?

**Response:** <br> <br> <br>

***

 Created: 04/29/2026 (C. Lizárraga) <br>
 Updated: 04/30/2026 (C. Lizárraga)
 