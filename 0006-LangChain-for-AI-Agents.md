# 1. Introduction to LangChain

Definition and LangChain building blocks

## 1.1 What is LangChain?

An open-source framework that connects Large Language Models with the outside world — tools, data, APIs, and each other.

<img width="1440" height="382" alt="Captura de tela 2026-08-01 074642" src="https://github.com/user-attachments/assets/08996a64-4ff1-423a-80bc-9959c1c6b3e3" />

## 1.2 LangChain Ecosystem

Interconnected components that work together

<img width="1435" height="371" alt="Captura de tela 2026-08-01 074827" src="https://github.com/user-attachments/assets/60cc9d8e-b333-42ce-8e72-9c2e6232e0e8" />

## 1.3 Models – Reasoning Engine

LangChain provides a unified interface—but model capabilities may still differ across providers.

<img width="796" height="442" alt="Captura de tela 2026-08-01 075014" src="https://github.com/user-attachments/assets/e575b70d-39ec-4ecf-a154-b79a39fb00a2" />

**OpenAI**\
GPT-5.5, GPT-40

**Anthropic**\
Claude 3.7 / 3.5 / 4

**Google**\
Gemini 2.5

**Open Source**\
Llama, Mistral

## 1.4 Prompt Template – Steering the Model

Prompts are reusable templates with placeholders. They let you build dynamic instructions for the LLM.

<img width="747" height="390" alt="Captura de tela 2026-08-01 075329" src="https://github.com/user-attachments/assets/dd3270cb-05ad-44b9-8eac-ec4ef0c09ca6" />

**PromptTemplate**\
For simple text input/output tasks with variable placeholders

**ChatPromptTemplate**\
For chat models with System, Human, and AI message roles

**Few-Shot Prompts**\
Include examples in the prompt to improve output quality

## 1.5 Chains — Connecting the Pieces

The "Chain" in LangChain. Pipe data through a sequence of steps.

<img width="1417" height="127" alt="Captura de tela 2026-08-01 075715" src="https://github.com/user-attachments/assets/2450c579-6f12-4176-9e47-821ea6aca721" />

**LangChain Expression Language (LCEL)**
<img width="847" height="322" alt="Captura de tela 2026-08-01 075735" src="https://github.com/user-attachments/assets/08e14db7-fce1-4274-9c42-32cd96c102be" />

# 2. Demo: LangChain Building Blocks
# 3. Building your first agent using LangChain

How agents reason, plan, and decide what to do next including patterns like ReAct and multi-step reasoning.

## 3.1 What makes an AI Agent?

<img width="1368" height="480" alt="Captura de tela 2026-08-01 081452" src="https://github.com/user-attachments/assets/0fb31b4a-0917-4653-8fb3-7d00970028e5" />

## 3.2 Tools — Giving LLMs Superpowers

Tools are functions that an LLM can call during its reasoning process. They extend the model beyond text generation into real-world actions.

**Web Search**\
Look up real-time information online

**Database Query**\
Read/write data in SQL or NoSQL

**Code Execution**\
Run Python code for calculations

**Custom APIs**\
Call any external service or endpoint

### 3.2.1 Anatomy an agent tool

<img width="796" height="211" alt="Captura de tela 2026-08-01 081739" src="https://github.com/user-attachments/assets/0f16f9c0-e5d0-4c5f-87b0-41b811bfb5c9" />

--> **@tool Decorator** — registers this function as a tool the agent can discover and call.

--> **a: float Type hints** — tells the LLM what data types to pass (auto-generates JSON schema).

--> **-> float Return type** — tells the agent what kind of data the tool sends back.

--> **'''''...''''' Docstring** — the LLM reads this to decide when to use this tool.\
Clear description = accurate tool selection.

|What the LLM sees: The framework converts your decorated function into a JSON schema — <br><br>{"name": "add", "description": "Add two numbers...", "parameters": {"a": {"type": "number"}, "b": {"type": "number"}}|
|---|


# 4. Demo: Building your first AI Agent
# 5. LangChain Agent under the hood - Part 1
# 6. LangChain Agent under the hood - Part 2