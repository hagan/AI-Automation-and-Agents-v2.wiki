> **Annotated review: Intelligent Agents: Article Summary.** This independent review copy is not the official UA-AI2S course. Highlighting marks revised visible wording; **Removed** marks deleted text. Expand **Original wording / Why changed** to compare. There are 6 numbered changes on this page.
>
> For editorial review, not taking quizzes: annotations can draw attention to answer wording. Use the clean revision for uninterrupted reading.
>
> [Original snapshot](https://github.com/UA-AI2S/AI-Automation-and-Agents-v2/wiki/Module-1%3A-Intelligent-Agents-(book-summary)/fcc9835d10d30ab10d4502cc531cc6bd0ff5c47a) · [Clean revision](https://github.com/hagan/AI-Automation-and-Agents-v2/wiki/Module-1%3A-Intelligent-Agents-(book-summary)/347488a71236231a8b7d144897641fbd933891c9) · [All A/B comparisons](https://github.com/hagan/AI-Automation-and-Agents-v2/wiki/Review-Preview) · [First change](#user-content-review-change-1)


<html><head></head><body>

<h1>The Student’s Guide to Intelligent Agents: Beyond Traditional Software</h1>
<b><a name="review-change-1"></a><mark>Article summary:</mark> <sup><a href="#user-content-review-note-1">Changed 1</a></sup></b> Wooldridge & Jennings (1995), <a href="https://www.cs.ox.ac.uk/people/michael.wooldridge/pubs/ker95.pdf">Intelligent Agents: Theory and Practice</a>

<a name="review-note-1"></a>
<details>
<summary>Changed 1: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p><b>Book summary:</b></p></blockquote>
<p><strong>Why changed</strong></p>
<p>Corrects the source-type label from book to article; the original opener is retained.</p>
<p><strong>Review reference:</strong> <code>M1-BK-01-T01</code></p>
<p><a href="#user-content-review-change-1">Back to changed passage</a></p>
</details>




<h2>1. Introduction: The Dawn of the Intelligent Assistant</h2>
<p>Welcome to the forefront of modern computing. As you progress in your study of Artificial Intelligence, you will find that we are moving away from a paradigm where humans "use" tools toward one where we "collaborate" with entities. In the field of Distributed Artificial Intelligence (DAI) and concurrent systems research, we describe these entities as agents. To understand the "magic" of agency, we must look at how these systems navigate complexity that would paralyze traditional software.</p><p><b>The Power of Agency in Action</b></p><p>Imagine a future where the key air-traffic control systems in the country of Ruritania suddenly fail due to freak weather conditions. Rather than a total system collapse, computerized air-traffic control systems in neighboring countries negotiate among themselves to track and reroute all affected flights, averting disaster. Back on the ground, you log into your computer and find your Personal Digital Assistant (PDA) has already sorted your email by importance. It draws your attention to a specific news article describing work close to your own and—having already communicated with other PDAs—it has retrieved a relevant technical report for you from a remote FTP site. Finally, upon detecting an acceptance email for a conference, your PDA predicts your need for travel and, without prompting, consults various databases to present you with a summary of the most convenient travel options.</p><p>The "so what?" of this technology is profound: agents are not just programs you run; they are hardware or software-based systems that act on your behalf. To design such systems, we must first master the fundamental definition of what constitutes "agency."</p>

<h2>2. Defining the Agent: The "Weak" Notion of Agency</h2>
<p>In mainstream computer science, the most common and uncontentious usage of the term is referred to as the <b>weak notion of agency</b>. This definition serves as our baseline, establishing the minimum criteria for a system to be considered an agent rather than a standard piece of software or a simple subroutine.</p><p>A hardware or (more usually) software-based computer system that enjoys the following properties:</p><ul><li><b>Autonomy:</b> Operating without the direct intervention of humans or others, possessing control over its actions and internal state.</li><li><b>Social Ability:</b> Interacting with other agents (and possibly humans) via an agent-communication language.</li><li><b>Reactivity:</b> Perceiving the environment and responding in a timely fashion to changes.</li><li><b>Pro-activeness:</b> Taking the initiative to exhibit goal-directed behavior.</li></ul><p><a name="review-change-2"></a><mark>Here, "weak" names a broad notion of agency, not poor performance. These four properties describe the framework used in this article; they are not a test that separates all agents from all other software.</mark> <sup><a href="#user-content-review-note-2">Changed 2</a></sup></p>

<a name="review-note-2"></a>
<details>
<summary>Changed 2: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>While "weak" may sound dismissive, this framework provides the four essential pillars that separate intelligent agents from the static code of the past.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Frames the properties and checklist within the article’s perspective rather than as universal requirements for every contemporary agent.</p>
<p><strong>Review reference:</strong> <code>M1-BK-02-T01</code></p>
<p><a href="#user-content-review-change-2">Back to changed passage</a></p>
</details>



<h2>3. The Four Pillars of Intelligent Behavior</h2>
<p><a name="review-change-3"></a><mark>Each of the four properties highlights a different aspect of agent behavior. Use the table to compare them, without assuming that every agent must implement them in the same way.</mark> <sup><a href="#user-content-review-note-3">Changed 3</a></sup></p>

<a name="review-note-3"></a>
<details>
<summary>Changed 3: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>To move beyond traditional software, a system must integrate four core properties. Each provides a distinct "Agent Advantage" that allows a system designer to handle unpredictability in ways traditional code cannot.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Frames the properties and checklist within the article’s perspective rather than as universal requirements for every contemporary agent.</p>
<p><strong>Review reference:</strong> <code>M1-BK-02-T02</code></p>
<p><a href="#user-content-review-change-3">Back to changed passage</a></p>
</details>



| Property | Core Definition | The "Agent Advantage" |
| :-- | :-- | :-- |
| Autonomy | The ability to operate without human intervention and maintain control over internal state. | Independent Operation: Designers can delegate tasks to the system, knowing it will manage its own execution path without constant polling. |
| Social Ability | Interaction via an expressive agent-communication language (e.g., KQML or KIF) to perform negotiation. | Sophisticated Coordination: Unlike simple message passing, agents can negotiate, cooperate, and solve conflicts through high-level communication. |
| Reactivity | The capacity to perceive environmental changes (via sensors or interfaces) and respond in real-time. | Timely Awareness: The system remains robust and relevant by adapting to "freak" events or changing user contexts as they occur. |
| Pro-activeness | The ability to take the initiative rather than simply responding to stimulus. | Goal-Directed Initiative: The agent doesn't just wait for a command; it actively seeks to fulfill its programmed objectives (e.g., booking travel). |

<p>While these four pillars define most contemporary agents, some researchers argue that "true" agency requires a deeper, more human-like abstraction.</p>

<h2>4. The "Strong" Notion: Agents with Intentionality</h2>
<p>In the more theoretical circles of Artificial Intelligence, we often employ a <b>strong notion of agency</b>. This approach characterizes agents using <b>mentalistic notions</b>—concepts usually reserved for humans. This is known as the <b>intentional stance</b>, a term coined by Daniel Dennett and championed by John McCarthy.</p><p>McCarthy argues that attributing "beliefs" or "desires" to a machine is not just anthropomorphism; it is a "legitimate" and "useful" abstraction tool, especially when the internal structure of a complex system is <b>incompletely known</b>. For example, it is more efficient to say a computer "knows" the printer is busy than to describe the millions of logical gate transitions occurring in the hardware.</p><p>We categorize these mental states into two distinct groups:</p><ul><li><b>Information Attitudes</b><ul><li><b>Belief:</b> The information an agent holds about its world. Unlike <i>Knowledge</i>, which implies the information is true, a <i>Belief</i> might be false.</li><li><b>Knowledge:</b> Information that is both believed and factually true.</li></ul></li><li><b>Pro-attitudes</b> (The states that guide and motivate action)<ul><li><b>Desire:</b> What the agent wants to see happen in the world.</li><li><b>Intention:</b> A persistent goal to which the agent is committed.</li><li><b>Obligation:</b> Actions the agent is required to perform based on its role.</li><li><b>Commitment:</b> The internal pledge to pursue a specific goal.</li><li><b>Choice:</b> The selection of a specific course of action from available alternatives.</li></ul></li></ul><p><a name="review-change-4"></a><mark>Belief statements can be</mark> <b><mark>referentially opaque</mark></b><mark>: knowing a fact under one name does not mean knowing it under another. For example, an agent may believe that “the department chair approved the request” without knowing that the chair is Dr. Lee. Even if both names identify the same person, we cannot assume the agent believes that “Dr. Lee approved the request.”</mark> <sup><a href="#user-content-review-note-4">Changed 4</a></sup></p>

<a name="review-note-4"></a>
<details>
<summary>Changed 4: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>Note that these intentional notions are <b>referentially opaque</b>. In standard logic, you can swap equal terms without changing truth, but in agent logic, "believing x" is not the same as "believing y" even if x=y, because the agent may not <i>know</i> they are the same.</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Uses an example to explain referential opacity while preserving the underlying logical distinction.</p>
<p><strong>Review reference:</strong> <code>M1-BK-03-T01</code></p>
<p><a href="#user-content-review-change-4">Back to changed passage</a></p>
</details>



<h2>5. Synthesis: Agents vs. Traditional Software Processes</h2>
<p>Students often ask: "Is an object in Java an agent? Is a UNIX process an agent?" The answer lies in the level of control and persistence. While agents can be as simple as subroutines, they are typically larger entities with <b>persistent control</b>.</p><p>Consider the distinction between an Object and an Agent: Objects encapsulate state and provide methods, but they do not have control over whether they execute those methods when called. As the literature famously notes: <b>"Objects do it for free; agents do it because they want to."</b> An agent has autonomous control over its state and may refuse a request.</p><p>A concrete example is Etzioni’s <b>"softbot"</b> (software robot). A softbot interacts with a software environment by issuing shell commands (like <code>ls</code> or <code>ftp</code>) and interpreting the feedback as sensory data. It is a persistent entity that lives in the environment, rather than a script that runs once and terminates.</p><h3>✅ Checklist for Agency</h3>
<p><a name="review-change-5"></a><mark>To examine your system using this article's perspective, ask:</mark> <sup><a href="#user-content-review-note-5">Changed 5</a></sup></p><ol><li><b>Does it exhibit initiative?</b> Does the system take action to achieve a goal without a direct user command?</li><li><b>Is its control persistent?</b> Does it monitor its environment over time rather than executing a linear script and exiting?</li><li><b>Does it have autonomous control over its state?</b> Can it choose how to respond to external requests based on its own goals?</li><li><b>Is it socially capable?</b> Does it use a high-level communication language to negotiate with other entities?</li></ol>

<a name="review-note-5"></a>
<details>
<summary>Changed 5: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p>To determine if your software qualifies as an agent, ask:</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Frames the properties and checklist within the article’s perspective rather than as universal requirements for every contemporary agent.</p>
<p><strong>Review reference:</strong> <code>M1-BK-02-T03</code></p>
<p><a href="#user-content-review-change-5">Back to changed passage</a></p>
</details>



<h2>6. Summary and Key Takeaways</h2>
<p>The transition to agent-based computing is one of the most significant shifts in modern software development. As you begin designing these systems, keep these three lessons in mind:</p><ol><li><b><a name="review-change-6"></a><mark>Two Notions of Agency:</mark></b> <mark>The</mark> <b><mark>Weak Notion</mark></b> <mark>describes autonomy, social ability, reactivity and pro-activeness. The</mark> <b><mark>Strong Notion</mark></b> <mark>also uses concepts such as belief and intention to describe or implement agents. These are theoretical distinctions, not levels of model capability.</mark> <sup><a href="#user-content-review-note-6">Changed 6</a></sup></li><li><b>The Four Pillars are Interconnected:</b> An intelligent agent must balance <b>reactivity</b> (responding to the world) with <b>pro-activeness</b> (taking initiative). A system that is only reactive is merely a slave to its environment; a system that is only pro-active is a blind "robot" that cannot adapt.</li><li><b>Agents are Intentional Systems:</b> Attributing mental states to software is a vital engineering tool for managing complexity. It allows us to predict and explain the behavior of sophisticated, concurrent systems where a purely mechanical description is no longer practicable.</li></ol><p>The future of technology belongs to those who can build systems that don't just compute, but <i>act</i>. Welcome to the age of the intelligent agent.</p>
</body></html>

<a name="review-note-6"></a>
<details>
<summary>Changed 6: Original wording / Why changed</summary>
<p><strong>Original wording</strong></p>
<blockquote><p><b>Agency is a Spectrum:</b> We distinguish between the <b>Weak Notion</b> (autonomy, social ability, reactivity, pro-activeness) and the <b>Strong Notion</b> (attributing mentalistic abstractions like belief and intention).</p></blockquote>
<p><strong>Why changed</strong></p>
<p>Frames the properties and checklist within the article’s perspective rather than as universal requirements for every contemporary agent.</p>
<p><strong>Review reference:</strong> <code>M1-BK-02-T04</code></p>
<p><a href="#user-content-review-change-6">Back to changed passage</a></p>
</details>

