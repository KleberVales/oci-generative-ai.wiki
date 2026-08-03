# 1. What is an AI Agent

## 1.1 Chatbot vs Workflow vs AI Agent
## 1.2 What is an AI Agent?
## 1.3 The Agent Execution Loop
### 1.3.1 Workflow

# 2. AI Agent Core Components
## 2.1 The Three Core Components of every agent 
## 2.2 LLM — Agent's Brain
## 2.3 Tools - Agents Hands
## 2.4 Loop (Orchestration) — Agent's Nervous System

# 3. Reasoning Patterns
## 3.1 Major Reasoning Framework
## 3.2 Chain of Thought (CoT): Thinking Step by Step
## 3.3 CoT Limitations for Agents
## 3.4 ReAct: Reasoning + Acting in a Loop

# 4. Your First AI Agent Walkthrough
## 4.1 Agent Framework
### 4.1.1 Step 1: Pick AI brain
### 4.1.2 Step 2: Define 4 tools
#### 4.1.2.1 Python Essentials You'll Need
#### 4.1.2.2 Anatomy of an Agent Tool
#### 4.1.2.3 build the agent's toolbox
### 4.1.3 Step 3: create_agent
#### 4.1.3.1 Agent's Secret: a reasoning loop
### 4.1.4 Step 4: Ask questions
## 4.2 Question 1: "What is 42 + 58?"
## 4.3 Question 2: "15 × 8, then ÷ 3"
## 4.4 Question 3: rectangle area + square root

# 5. Safety and Guardrails
## 5.1 Real-World Agent Attacks: These Already Happened
## 5.2 AI Agent Threat Model: What Can Go Wrong
## 5.3 Defense in Depth: Layered Guardrails Architecture


|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||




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

| Capability | Standalone LLM | AI Agent (LLM-based) |
|------------|----------------|----------------------|
| **Knowledge Access** | Training data + provided context (prompt); no built-in live access | Training + live tools (dynamic) |
| **Actions** | Generate text | Search, compute, call APIs, write code |
| **Memory** | None between calls | Working + persistent memory |
| **Planning** | Single-pass response | Multi-step planning & iteration |
| **Self-Correction** | Can do internal consistency checks; ext. verification requires tools or retrieval | Observes results, retries on error |
| **State** | no built-in persistent state (state is app-managed) | Maintains context across steps |

## 1.3 The Agent Execution Loop

```mermaid
flowchart LR

    A["**PERCEIVE**<br/>Receive input or observation"]
    B["**REASON**<br/>Selects next step"]
    C["**ACT**<br/>Call tool or respond to user"]
    D["**OBSERVE**<br/>Receive tool result or feedback"]

    A --> B
    B --> C
    C --> D
    D --> A

    E["Loop continues until goal achieved or max iterations reached"]
    D -.-> E
```

- Termination condition

   - The agent decides it has enough information to give a final answer, or
   - A maximum number of iterations is reached (a safety limit).
   - Error or timeout triggers fallback

- What can go wrong

   - Infinite loops (agent never decides it’s done)
   - Hallucinated tool calls (calling tools that don’t exist)
   - Cost explosion (too many LLM API calls)

### 1.3.1 Workflow

USER QUERY: "I want to book a flight from Austin to Zurich."

```mermaid
flowchart LR

subgraph LEFT[" "]
direction TB
    U["**1. User Question:**<br/><br/>I want to book a flight from Austin to Zurich."]
    R1["**2. Agent Reasons:**<br/><br/>I need to find available flights. The Flights tool can search for this."]
    A["**3. Agent Action:**<br/><br/>Use Flights tool → search(Austin, Zurich, [date])"]

    U --> R1
    R1 --> A
end

subgraph RIGHT[" "]
direction TB
    O["**4. Agent Observation:**<br/><br/>Flights tool returns: 3 options — prices $620, $740, $890"]
    R2["**5. Agent Reasons:**<br/><br/>I have results. I should present the options clearly to the user."]
    F["**6. Agent Final Answer:**<br/><br/>Here are the available flights from Austin to Zurich:<br/>[list]"]

    O --> R2
    R2 --> F
end

A --> O
```
Notice how reasoning determines when to call a tool and when to stop.


# 2. AI Agent Core Components

Deep dive into LLM, tools, Loop(Orchestration)

## 2.1 The Three Core Components of every agent 

- LLM

   - Language model (LM) at the center of decision-making.
   - Can be one or multiple models of any size.
   - Can be prompted with reasoning strategies like CoT and ReAct.
   - Same LLM can power different agents with different tool configurations — no retraining needed.

- Tools

   - Bridge between the agent and the external world.
   - Enable real-time data access and real-world actions.
   - Can wrap any function: API calls, database queries, code execution, file operations.
   - Unlock RAG and many other specialized capabilities.

- Loop (Orchestration)

   - The 'thinking loop' — cyclical process governing decisions.
   - Manages memory (short-term and long-term).
   - Maintains state across multi-turn interactions.
   - Continues looping until goal is achieved or stopped.

## 2.2 LLM — Agent's Brain

- What LLM does inside an Agent

   - Understands user intent from natural language.
   - Plans multi-step sequences to achieve the goal.
   - Decides which tool to call and with what arguments.
   - Interprets tool results and determines next action.
   - Generates the final response to the user.

- Capabilities, Cost, Latency Tradeoffs

   - Model must reliably follow structured Instructions.
   - Large context window is preferred.
   - Strong reasoning capabilities help complex tasks.
   - Each loop iteration = 1+ LLM API call.
   - Two-tier pattern: cheap model for routing, capable model for reasoning.
   - Newer reasoning models have built-in chain-of-thought training via training, which can improve agent reasoning.

The LLM is the reasoning core — but selecting the right one is more nuanced than picking the highest benchmark score.

## 2.3 Tools - Agents Hands
```mermaid

flowchart LR
    A["1. Agent Defines Tools<br/>JSON schemas"]
    B["2. Agent Sends Tools to LLM<br/>Tools + user query"]
    C["3. LLM Decides<br/>Text or tool call"]
    D["4. Agent Executes Tool<br/>Your code runs it"]
    E["5. Agent Returns Results to LLM<br/>Back to LLM"]
 
    A --> B --> C --> D --> E
 
    style A fill:#6b6459,stroke:#6b6459,color:#fff
    style B fill:#a9790b,stroke:#a9790b,color:#fff
    style C fill:#6f8a90,stroke:#6f8a90,color:#fff
    style D fill:#8b3a2b,stroke:#8b3a2b,color:#fff
    style E fill:#5c7a52,stroke:#5c7a52,color:#fff
```

- Critical Security Boundary

   - LLM NEVER executes tools directly.
   - It emits a structured tool-call request, and your application validates and executes it.
   - MCP provides a standardized way to connect LLMs with the context they need, including resources, prompts, and tools.

|**Tools transform a language model from a text generator into an actor – capable of reading information and executing actions.**|
|----------|

## 2.4 Loop (Orchestration) — Agent's Nervous System

```mermaid
flowchart TB
    A[<strong>Loop Management<hr></strong><br/>Runs the Think–Act–Observe cycle.<br/>Knows when to continue, pause, or stop.]
    B[<strong>Reasoning Strategy<hr></strong><br/>Applies Chain-of-Thought, ReAct,<br/>or other prompting frameworks to break goals into steps.]
    C[<strong>Memory Management<hr></strong><br/>Short-term scratchpad for the current session;<br/>query stored history, documents, or KBs for longer-term context.]
    D[<strong>Tool Routing<hr></strong><br/>Selects which tool to call,<br/>formats the call, handles errors,<br/>and feeds results back.]
    E[<strong>State Machine<hr></strong><br/>Tracks where in the plan the agent is.<br/>Detects completion, loops, and failures.]
    F[<strong>Safety & Guardrails<hr></strong><br/>Hard-coded policy rules that override<br/>model reasoning when needed.]

    %% Layout: two rows, three columns
    A --- B --- C
    D --- E --- F
```

| The orchestration layer is the conductor of the entire agentic symphony — deciding when to reason, which tool to call, and how results inform the next step. |
|----|

# 3. Reasoning Patterns

How agents reason, plan, and decide what to do next – including ReAct, Chain-of-Thought, and Tree-of-Thoughts.

## 3.1 Major Reasoning Framework


<img width="1400" height="555" alt="Captura de tela 2026-07-31 180445" src="https://github.com/user-attachments/assets/4a5cf99d-fcc0-4380-b2a2-423654c95649" />

## 3.2 Chain of Thought (CoT): Thinking Step by Step

<img width="662" height="563" alt="Captura de tela 2026-07-31 181424" src="https://github.com/user-attachments/assets/841e24e9-9068-49f2-a41b-0001a00ec138" />

- The Core Idea

   - Instruct the LLM to reason step-by-step before answering
   - Dramatically improves accuracy on complex tasks
   - Transparency (we can see how the answer was derived)
   - Debuggability (we can spot where reasoning goes wrong)
   - Zero-shot: Add "Let's think step by step" to the prompt
   - Few-shot: Provide worked examples showing reasoning

|Chain-of-Thought does not make the model smarter – it helps the model use its reasoning ability more reliably.|
|---|

## 3.3 CoT Limitations for Agents

<img width="1437" height="332" alt="Captura de tela 2026-07-31 180939" src="https://github.com/user-attachments/assets/d419a557-eac3-4128-a40c-363417a47343" />

## 3.4 ReAct: Reasoning + Acting in a Loop

<img width="796" height="496" alt="Captura de tela 2026-07-31 181159" src="https://github.com/user-attachments/assets/59598046-8195-4e05-ae73-3f540a973618" />

- Why ReAct Works

   - Reasoning traces make agent's logic transparent and debuggable.
   - External tool use grounds the reasoning in real-world data, reducing hallucinations.
   - Interleaved format prevents the model from "making up" answers when it should look things up.
   - Outperforms both CoT-only and action-only approaches on QA and decision-making benchmarks.


# 4. Your First AI Agent Walkthrough

## 4.1 Agent Framework

From theory to practice: LangChain quick start.

<img width="1555" height="327" alt="Captura de tela 2026-07-31 192434" src="https://github.com/user-attachments/assets/7b06d647-15f6-4034-8a45-be580c23913f" />

- Practical Guidance

   - For learning: Start with a simple example to understand the internals.
   - For production: LangChain/LangGraph gives you the most flexibility and ecosystem support.
   - Frameworks help when complexity grows.

```mermaid
flowchart LR
    A["Step 1: Pick AI brain"]
    B["Step 2: Define 4 tools"]
    C["Step 3: create_agent"]
    D["Step 4: Ask questions"]

    A --> B --> C --> D
```

### 4.1.1 Step 1: Pick AI brain

<img width="885" height="235" alt="Captura de tela 2026-07-31 193102" src="https://github.com/user-attachments/assets/2b956ded-6ceb-4db9-bef7-34a50e2a8c36" />

```mermaid
flowchart LR
    A["init_chat_model('openai:gpt-4o-mini')"]
    B["GPT-4o-mini\nYour agent's reasoning engine"]

    A --> B
```

### 4.1.2 Step 2: Define 4 tools

<img width="1188" height="552" alt="Captura de tela 2026-08-01 063347" src="https://github.com/user-attachments/assets/410b4964-6bc1-4f4a-b5f6-76b6486a84a5" />

#### 4.1.2.1 Python Essentials You'll Need

A quick refresher on the Python features used in the agent code that follows.

<img width="1300" height="535" alt="Captura de tela 2026-08-01 063618" src="https://github.com/user-attachments/assets/6dcb3e9d-1be8-44b6-aee6-4dd0050a2173" />

#### 4.1.2.2 Anatomy of an Agent Tool

<img width="837" height="222" alt="Captura de tela 2026-08-01 064052" src="https://github.com/user-attachments/assets/50520ddf-fba9-4046-8013-bff5fae62d01" />

<img width="636" height="472" alt="Captura de tela 2026-08-01 064110" src="https://github.com/user-attachments/assets/242bca17-01b9-4141-8739-52e8ce5061f0" />


| What the LLM sees: The framework converts your decorated function into a JSON schema — <br> {"name": "add", "description": "Add two numbers...", parameters": {"a": {"type": "number"}, "b": {"type": "number"}}|
|----|

#### 4.1.2.3 build the agent's toolbox

Four math functions the AI can choose from when solving problems

<img width="1130" height="351" alt="Captura de tela 2026-08-01 064528" src="https://github.com/user-attachments/assets/826d4e08-491a-42ae-971e-3e528ad32850" />

**How does the AI know which tool to use?**

<img width="1071" height="101" alt="Captura de tela 2026-08-01 064634" src="https://github.com/user-attachments/assets/19d50d7f-db27-4391-bf7b-bd90b8c6400f" />

### 4.1.3 Step 3: create_agent

<img width="885" height="562" alt="Captura de tela 2026-08-01 065306" src="https://github.com/user-attachments/assets/b68b6101-369b-4f59-9947-4064732155f8" />

#### 4.1.3.1 Agent's Secret: a reasoning loop

<img width="952" height="642" alt="Captura de tela 2026-08-01 065634" src="https://github.com/user-attachments/assets/1920abb1-5e34-4e72-9c4b-ecd8787ac36c" />

### 4.1.4 Step 4: Ask questions

<img width="683" height="520" alt="Captura de tela 2026-08-01 065755" src="https://github.com/user-attachments/assets/57a21a25-36d8-4c1e-b907-eb871b059d11" />

<img width="816" height="396" alt="Captura de tela 2026-08-01 065821" src="https://github.com/user-attachments/assets/8593dc20-1f48-4e63-97d8-fd897ae410e7" />

## 4.2 Question 1: "What is 42 + 58?"

A simple question — the agent only needs one tool call

```mermaid
flowchart TB
    U["User: What is 42 + 58?"]
    R1["Reason: I need to add. I'll use the add tool."]
    A["Act: call add(42, 58)\nLangChain runs the function"]
    O["Observe: result = 100\nThe tool returned 100"]
    R2["Reason: I have the answer.\nNo more tools needed — done!"]
    F["Final answer: 42 + 58 = 100\nOnly 1 loop needed here!"]

    U --> R1 --> A --> O --> R2 --> F
```

## 4.3 Question 2: "15 × 8, then ÷ 3"

The agent loops TWICE — multiply first, then divide the result

```mermaid
flowchart TB

    U["User: 'What is 15 multiplied by 8, then divided by 3?'"]

    subgraph L1["Loop 1"]
        direction LR
        R1["Reason:<br/>'I need to multiply first'"]
        A1["Act: multiply(15, 8)"]
        O1["Observe:<br/>result = 120"]

        R1 --> A1
        A1 --> O1
    end

    subgraph L2["Loop 2"]
        direction LR
        R2["Reason:<br/>'Got 120. Now divide by 3.'"]
        A2["Act: divide(120, 3)"]
        O2["Observe:<br/>result = 40"]

        R2 --> A2
        A2 --> O2
    end

    F["Final answer:<br/>'The result is 40'"]

    U --> R1
    O1 --> R2
    O2 --> F
```

|<strong>Nobody programmed the order</strong> <br><br>The AI figured out "multiply first, then divide" on its own. That's what makes it an agent.|
|---|

## 4.4 Question 3: rectangle area + square root

The agent must plan a strategy: area first, then square root of that result

```mermaid
flowchart TB

    U["User: 'Rectangle: width 12, height 7.<br/>What is the area, and what is the square root of the area?'"]

    subgraph L1["Loop 1"]
        direction LR
        R1["Reason:<br/>'Area = width × height.<br/>Multiply.'"]
        A1["Act: multiply(12, 7)"]
        O1["Observe:<br/>area = 84"]

        R1 --> A1
        A1 --> O1
    end

    subgraph L2["Loop 2"]
        direction LR
        R2["Reason:<br/>'Now find the square root of 84.'"]
        A2["Act: square_root(84)"]
        O2["Observe:<br/>≈ 9.165"]

        R2 --> A2
        A2 --> O2
    end

    F["Final:<br/>'Area = 84,<br/>square root of 84 ≈ 9.165'"]

    U --> R1
    O1 --> R2
    O2 --> F
```

|<strong>Why this is remarkable</strong> <br><br> Nobody told the agent to multiply first, then take the square root.<br>It read the question, broke it into steps, picked the right tools, and passed each result<br> into the next step — all on its own.|
|----|

# 5. Safety and Guardrails

Threat model and defense in depth

## 5.1 Real-World Agent Attacks: These Already Happened

Threat Model and Defense in Depth

**Slack AI Data Exfiltration**\
Aug 2024 | PromptArmor

Prompt Injection

What happened: Attacker posted hidden instructions in a public Slack channel. When any user\
queried Slack AI, it pulled data from private channels (including API keys) and embedded it in a\
phishing link — exfiltrating secrets the attacker never had access to.

**ChatGPT Memory "spAlware"**\
Sep 2024 | Johann Rehberger

Memory Poisoning

What happened: Malicious instructions were injected into ChatGPT's persistent long-term memory\
via a crafted document. Once planted, the poisoned memory persisted across all future sessions —\
silently exfiltrating data to an external server.

## 5.2 AI Agent Threat Model: What Can Go Wrong
|   |    |
|---|----|
Prompt Injection | Attacker hijacks AI Agent via crafted input or poisoned retrieved content. One of the most important threats for AI Agents.
Tool Misuse | Agent calls tools with wrong or dangerous arguments (unauthorized emails, destructive DB queries).
Memory Poisoning | Poisoned content stored in memory can affect future behavior for affected users and potentially others if memory is shared or broadly retrieved.
Data Exfiltration | AI Agent tricked into leaking sensitive internal data through tool calls or responses.
Runaway Execution | Infinite loops or excessive API calls cause massive cost overruns and system strain.

## 5.3 Defense in Depth: Layered Guardrails Architecture

**Input Validation**\
Treat all external/retrieved content as untrusted data, PII detection, rate limiting

**LLM Guardrails**\
Safety system prompts, tool access controls, low-confidence outputs get routed to human review

**Tool Boundaries**\
Least-privilege, input validation, sandboxing, human-in-the-loop

**Output Filtering**\
PII screening, content policy, relevance verification

**Observability**\
Log traces: inputs, tool calls, outputs, errors, and costs

|No single layer is sufficient. Defense in depth catches what individual layers miss. Route by risk level.|
|-----------|








