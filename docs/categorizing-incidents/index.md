# Categorizing Technical Support Incidents

**Build an intelligent ServiceNow incident triage agent for ticket routing**

## Overview

**UiPath Agent Builder** lets you build intelligent automation solutions with minimal coding experience. You use it to create, design, and deploy agents that can run automations, call APIs, and work with other systems.

Because Agent Builder is a low-code environment, both technical and non-technical users can build context-driven agents for their own operational needs.

In this exercise you'll use **UiPath Agent Builder** to create an agent that automatically categorizes and routes ServiceNow incidents. You'll learn how to ground decisions in real data, validate performance with automated tests, and connect your agent to live systems.

The progression unfolds in a few steps:

- First, you'll teach the agent to categorize incidents based on static descriptions and test it with sample inputs to observe LLM behavior.

- Then, you'll use **Context Grounding** to refine results and validate performance with **Evaluations**.

- Next, you'll "grow the agent's hands" by connecting it to **ServiceNow** using **Integration Service** so it can retrieve incident details and update tickets based on its analysis.

- Finally, you'll configure **Escalations** so the agent can route uncertain cases to humans via **Action Center**.

By the end, you'll have a fully functional, production-ready triage agent. Let's get started!


## Steps

| Step | Focus |
| ---: | :--- |
| [**LLM with Context**](1-llm-with-context.md) | Ground your agent in real incident data to eliminate hallucinations. Create an agent that analyzes incident descriptions, anchors decisions to structured context, and validates performance with evaluation sets. |
| [**Tools and Escalations**](2-tools-and-escalations.md) | Connect your agent to ServiceNow's live API and implement escalation workflows. Retrieve incident details from real systems, update tickets with categorization decisions, and route ambiguous cases to human reviewers via Action Center. |

!!! tip "Training Environment"
    Log in at **[cloud.uipath.com/tpenlabs](https://cloud.uipath.com/tpenlabs)** and remember using tenant **AgenticPracticeCourse** for this exercise.