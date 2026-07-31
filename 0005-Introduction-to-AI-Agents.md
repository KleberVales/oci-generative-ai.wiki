# 1. What is an AI Agent

## 1.1 Chatbot vs Workflow vs AI Agent

Classical AI definition: an agent is any system that perceives an environment and acts within it.

- Chatbot: answers what you ask (reactive, single-turn).
- Workflow: follows a fixed, predefined sequence of steps.
- AI Agent: thinks and dynamically decides what to do next — this dynamic decision-making is the key differentiator.

## 1.2 What is an AI Agent?

AI Agent(LLM-Based) = LLM + Tools + Loop

- Four Key Properties of an AI Agent
   - Goal-directed — works toward an objective.
   - Autonomous — chooses next steps dynamically.
   - Tool-using — doesn't just generate text; it interacts with external systems.
   - Iterative — operates in a loop (observe → act → observe...), known as the agent execution loop.

- LLM vs. (LLM-Based) Agent

|Capability |LLM (alone)|LLM-Based Agent|
|-|-|-|
|State|Stateless — no memory between calls unless history is manually passed|Maintains state across multiple LLM calls|
|Action|Cannot take real-world actions|Can call tools to gather info or act|
|Self-correction|Cannot verify its own answers|Observes results and self-corrects|
|Completion|Generates text and stops|Decides when it's done or when to ask for help|


# 2. AI Agent Core Components
# 3. Reasoning Patterns
# 4. Your First AI Agent Walkthrough
# 5. Safety and Guardrails