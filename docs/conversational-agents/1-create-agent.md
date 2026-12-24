# Creating a Conversational Agent with Autopilot

!!! tip "Here is our plan for this lesson:"

    1. Create a new conversational agent in **Studio Web**
    2. Let **Autopilot** generate a system prompt from your agent's purpose description
    3. Choose which of the tools and context sources Autopilot found your agent should use
    4. Connect a **Context Grounding index** to ground the agent's responses

## Goal

You'll create a working conversational agent that answers questions about invoices and ServiceNow tickets from previous exercises. **Autopilot** will analyze your description, find the available tools for you to attach, and generate a system prompt that guides the agent's behavior. By the end, your chatbot-agent will be grounded in real data and documentation, preventing hallucinated answers.

## Why Autopilot Matters

Configuring an agent from scratch can feel overwhelming. You need to choose the right tools, write clear instructions, and ensure everything works together. **Autopilot** handles the heavy lifting: it reads your natural-language description, scans **Orchestrator** for available tools and context sources, and generates a system prompt that brings it all together. Review the result and adjust it, manually or via the Autopilot chat.

## Steps

### 1. Open Studio Web and create a new agent


[[[
In **Studio Web**, click the blue **Create New** button in the top-right corner. In the **Start building** dialog, select **Agent** under **Building Blocks**. This creates a new solution with an agent inside.
|30|
![Start building dialog of Studio Web with the Agent option highlighted](1-create-agent.images/1-create-new-menu.png){ .screenshot }
]]]

### 2. Select the Conversational agent type

A wizard appears asking what kind of agent you want to build. 

[[[
![Agent type selection showing Conversational option with description field](1-create-agent.images/2-select-conversational-type.png){ .screenshot }
|70|

Choose **Conversational**. This type is designed for interactive dialogue where the agent answers user questions via continuous dialogue.

In the description field, tell **Autopilot** what your agent should do:

```text
The conversational agent that will use available tools from UiPath Orchestrator and context grounding indexes to answer various questions about: Invoice processing documents, ServiceNow incidents and associated Orchestrator Jobs.
```
]]]

This description guides **Autopilot** when generating your system prompt. Be specific: mention the domain (invoices, jobs), and hint at the tools or context you expect. It's also practical to define which areas the agent should not focus on and mention other constraints.

Click **Generate Agent** to let **Autopilot** analyze your setup.

!!! tip "Best practice"
    Delegate tasks to the most qualified entity. For prompt writing, that entity is… the thing that reads prompts all day.  

### 3. Watch Autopilot discover tools and context

While **Autopilot** runs, it:

- Scans your **Orchestrator** for available tools
- Identifies context sources (like **Context Grounding indexes**)
- Analyzes your description to decide what's relevant

[[[
**Autopilot** then asks: **Which existing resources should I reuse?** The list shows the tools and context it found in your **Orchestrator**. Review it carefully. Each tool represents an RPA process, API, or other automation your agent can invoke.

Make sure all six resources are ticked:

- **Get Approved Invoices**
- **Get ServiceNow Incidents**
- **Get ServiceNow Incident Notes**
- **Post ServiceNow Incident Note**
- **Get Orchestrator Jobs**
- **ServiceNow Incidents Categorization Information**, a **Context Grounding index**

Click **Submit** to attach them to your agent. Anything you leave out stays unconfigured for now.
|50|
![Autopilot question listing five tools and one Context Grounding index, all ticked, with the Submit button](1-create-agent.images/4-available-tools.png){ .screenshot }
]]]

Notice that you can only see tools you have permission to use, based on Orchestrator's role-based access controls (RBAC). When you deploy and run this automation, the robot user needs those same permissions, otherwise tool calls will fail.

### 4. Review the generated system prompt

**Autopilot** has now created a complete system prompt. This prompt defines:

- **Role**: what the agent is (e.g., "You are a conversational operations assistant for invoice processing...")
- **Scope**: what the agent should and shouldn't do
- **Sources and grounding**: which context to use, and what to do when data is missing
- **Tools**: when and how to use each available tool
- **Conversation behavior**: the steps the agent follows to answer a question

Your wording will differ from the screenshot, because **Autopilot** writes a new prompt every time.

!!! tip 
    The system prompt is the agent's functional guide and job description. A well-written prompt is the difference between helpful and hallucinating.


![System prompt editor showing the generated prompt with the attached tools and context highlighted in green](1-create-agent.images/5-review-system-prompt-W.png){ .screenshot width="900" }

The green labels are the tools and context you attached. If the prompt looks good, keep it as it is. You will be able to edit it later.

### 5. Add Context Grounding indexes

Just to make it complete, let's add data from one more existing index. With context, conversational agents will be able to cite sources, which is very useful for a chatbot automation reading long complex documents.

On the **agent canvas** click the **+** icon under **Context** on the Agent node to add a knowledge source.

![Agent canvas showing Context connection point with the add button highlighted](1-create-agent.images/7-add-context.png){ .screenshot width="800" }

A right-side panel opens showing available context sources. Search for "security" to find the **UiPath Security data** index containing very comprehensive documentation about UiPath platform. A few topics you could inquire about will include: **data encryption, role based access controls, agentic security, data residency**.

- Download the main source file if you want to keep it: [UiPath Agentic Security Handbook.pdf](../assets/UiPath Agentic Security Handbook.pdf)
- Explore more interesting whitepapers and learn about UiPath platform security in [UiPath Trust Portal](https://trust.uipath.com/) and [UiPath Security page](https://www.uipath.com/legal/trust-and-security/security)

### 6. Configure how the agent retrieves from the index

[[[
After selecting the index, a configuration form appears. 

These settings control how the agent searches and retrieves information. 

Paste this text into the **Description** field, so the agent knows when to use this index:

```text
UiPath Security data containing information about UiPath platform architecture and features
```

Use simple semantic search. You can increase the relevance threshold to 0.3–0.5 to narrow down results, which is useful for large documents like this one.

Your agent is now fully configured.
|50|
![Index configuration form showing all retrieval settings](1-create-agent.images/8-configure-context-W.png){ .screenshot width="900" }
]]]

### 7. Review the complete agent configuration

Your agent is now wired with tools and context, it's ready to answer questions. You can see the full picture on the canvas.

![Complete agent configuration showing context and tools connected to the central Agent node](1-create-agent.images/9-complete-agent-W.png){ .screenshot width="900" }


[[[
Don't forget to give the solution and the agent meaningful names, as usual. For example, **Billing Assistant** and **Conversational Agent**:
|50|
![Conversational Agent component expanded in the solution Explorer](1-create-agent.images/10-agent-in-explorer.png){ .screenshot }
]]]


!!! tip "Tip of the day"
    It’s important to arrange all tools like tentacles, as shown. This allows the agent to multitask efficiently - and just like a real octopus, it can regrow any tentacle when a tool call fails. Even better, this **agentic octopus** can grow new tentacles over time, continuously expanding its reach. And yes, this is just an attention check which means you can pick any other animal to mimic its natural benefits with the agent!

Your agent is now ready to test. But let's not rush - in the next lesson, you'll explore the tools it can use and understand how they work.