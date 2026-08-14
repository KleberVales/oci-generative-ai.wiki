# 1. Introduction to LangChain

## 1.1 What is LangChain?
## 1.2 LangChain Ecosystem
## 1.3 Models – Reasoning Engine
## 1.4 Prompt Template – Steering the Model
## 1.5 Chains — Connecting the Pieces

# 2. Demo: LangChain Building Blocks

# 3. Building your first agent using LangChain

## 3.1 What makes an AI Agent?
## 3.2 Tools — Giving LLMs Superpowers
### 3.2.1 Anatomy an agent tool
### 3.2.2 Python Essentials You'll Need
## 3.3 The ReAct pattern
## 3.4 Build your first agent

# 4. Demo: Building your first AI Agent

# 5. LangChain Agent under the hood - Part 1

## 5.1 User runs the Python code
## 5.2 LangChain calls Model API
## 5.3 Model Returns a Tool Call #1
## 5.4 LangChain interprets the response
### 5.4.1 LangChain maps Tool name to real Python function reference
## 5.5 LangChain executes the Python Function (Multiply)
## 5.6 LangChain sends the Tool#1 result back

# 6. LangChain Agent under the hood - Part 2

## 5.7 Model reasons and requests Tool #2
## 5.8 LangChain (interprets) and executes Python Function #2
## 5.9 LangChain returns Tool #2 result
## 5.10 Model generates final answer
## 5.11 Python prints the result




||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\

# 1. Introduction to LangChain

Definition and LangChain building blocks

## 1.1 What is LangChain?

An open-source framework that connects Large Language Models with the outside world — tools, data, APIs, and each other.

### 1.1.1 Core Capabilities

<img width="1440" height="382" alt="Captura de tela 2026-08-01 074642" src="https://github.com/user-attachments/assets/08996a64-4ff1-423a-80bc-9959c1c6b3e3" />

## 1.2 LangChain Ecosystem

Interconnected components that work together

### 1.2.1 four main components

<img width="1435" height="371" alt="Captura de tela 2026-08-01 074827" src="https://github.com/user-attachments/assets/60cc9d8e-b333-42ce-8e72-9c2e6232e0e8" />

## 1.3 steps use langchain


### 1.3.1 Prompt Template – Steering the Model1

Prompts are reusable templates with placeholders. They let you build dynamic instructions for the LLM.

**PromptTemplate**\
For simple text input/output tasks with variable placeholders

**ChatPromptTemplate**\
For chat models with System, Human, and AI message roles

**Few-Shot Prompts**\
Include examples in the prompt to improve output quality

<img width="747" height="390" alt="Captura de tela 2026-08-01 075329" src="https://github.com/user-attachments/assets/dd3270cb-05ad-44b9-8eac-ec4ef0c09ca6" />

### 1.3.2 Models – Reasoning Engine

The Model is the reasoning engine—the "brain"—of a LangChain application.\
LangChain provides a unified interface—but model capabilities may still differ across providers.

**OpenAI**\
GPT-5.5, GPT-40

**Anthropic**\
Claude 3.7 / 3.5 / 4

**Google**\
Gemini 2.5

**Open Source**\
Llama, Mistral

<img width="796" height="442" alt="Captura de tela 2026-08-01 075014" src="https://github.com/user-attachments/assets/e575b70d-39ec-4ecf-a154-b79a39fb00a2" />


### 1.3.3 Chains — Connecting the Pieces

The "Chain" in LangChain. Pipe data through a sequence of steps.

**Simple chain:**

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

A LangChain tool consists of four essential components.

--> **@tool Decorator** — registers this function as a tool the agent can discover and call.

--> **a: float Type hints** — tells the LLM what data types to pass (auto-generates JSON schema).

--> **-> float Return type** — tells the agent what kind of data the tool sends back.

--> **'''''...''''' Docstring** — the LLM reads this to decide when to use this tool.\
Clear description = accurate tool selection.

<img width="796" height="211" alt="Captura de tela 2026-08-01 081739" src="https://github.com/user-attachments/assets/0f16f9c0-e5d0-4c5f-87b0-41b811bfb5c9" />

|What the LLM sees: The framework converts your decorated function into a JSON schema — <br><br>{"name": "add", "description": "Add two numbers...", "parameters": {"a": {"type": "number"}, "b": {"type": "number"}}|
|---|

### 3.2.2 Python Essentials You'll Need

A quick refresher on the Python features used in the agent code that follows.

**Decorators (@tool)**

@tool wraps a function so the agent framework can register it as a callable tool.\
Think of @ as a label you stick on a function to give it special powers – the function itself doesn’t change.

**Docstrings ("""...""")**

The triple-quoted string right after a function definition describes what it does.\
The LLM reads docstrings to decide when and how to use each tool.\
Vague docstring = wrong tool choice.

**Type Hints (a: float)**

a: float tells the LLM what data type each parameter expects (number, string, etc.).\
The agent reads these hints to construct valid tool calls – wrong types = broken tools.\

**Return Types (-> float)**

-> float after the parameters tells the agent what kind of data the tool sends back.\
Helps the agent plan how to use one tool’s output as another tool’s input.

## 3.3 The ReAct pattern

<img width="1008" height="482" alt="Captura de tela 2026-08-01 082753" src="https://github.com/user-attachments/assets/dd882879-1b68-436c-babc-0d527e01647c" />

```mermaid
flowchart TB
    U["User: What's the weather in Seattle?"]

    R1["Agent Reasons: I need current weather data.\nI'll use the weather tool."]
    A["Agent Acts: Call search_weather with city='Seattle'"]
    O["Agent Observes: Got result: '55°F, cloudy'"]
    R2["Reason (Again): I have the answer.\nReturn to user."]

    U --> R1 --> A --> O --> R2
```
## 3.4 Build your first agent

```bash
# 1. Create a virtual environment
python -m venv langchain-env        # Creates a virtual environment folder called 'langchain-env'
source langchain-env/bin/activate   # Activates it (Linux/macOS). On Windows: langchain-env\Scripts\activate

# 2. Install packages
pip install langchain langchain-openai langgraph   # Installs LangChain core, OpenAI integration, and LangGraph
pip install python-dotenv            # Installs dotenv to load environment variables from .env file

# 3. Set your API key in a .env file
OPENAI_API_KEY=sk-your-key-here     # This is a line you add to a .env file (not a terminal command)
```

```python
from langchain.chat_models import init_chat_model
from langchain.agents import create_agent
from langchain_core.tools import tool

# 1. Initialize the model
model = init_chat_model("openai:gpt-4o")

# 2. Define your tools
@tool
def multiply(a: float, b: float) -> float:
    """Multiply two numbers together. Use for multiplication operations."""
    return a * b

@tool
def divide(a: float, b: float) -> float:
    """Divide the first number by the second. Returns error if dividing by zero."""
    if b == 0:
        return "Error: Cannot divide by zero"
    return a / b

# 3. Create the LangChain Agent - that's it!
agent = create_agent(model, [multiply, divide])

# 4. Run it
result = agent.invoke({"messages": [
    ("user", "What is 15 multiplied by 8, then divided by 3?")
]})
```


# 4. Demo: Building your first AI Agent
# 5. LangChain Agent under the hood - Part 1

A step-by-step walkthrough of what happens when you call agent.invoke().

## 5.1 User runs the Python code

Your Python code triggers the agent:
```python
run_agent("What is 15 multiplied by 8, then divided by 3?")
```

Inside run_agent this happens:
```python
result = agent.invoke({
        "messages": [("user", question)]
})
```

Chain of Control: User talks to your code

- Your Python code calls LangChain.
- LangChain prepares the Prompt and Tool definitions.
- LangChain sends a request to the Model API.
- User never directly communicates with the LLM.


<img width="583" height="520" alt="Captura de tela 2026-08-01 091347" src="https://github.com/user-attachments/assets/c1babf45-5057-46e1-ba22-916ddeae1f47" />

## 5.2 LangChain calls Model API

LangChain calls Model API with user message and available tools:

- Messages = conversation so far.
- Tools = the list of functions model is allowed to call.
- LangChain generated tool schemas from the @tool functions.

**Tools**

<img width="816" height="210" alt="Captura de tela 2026-08-01 091548" src="https://github.com/user-attachments/assets/6c7b453b-d395-419c-99ac-f359b69d2903" />

Think of it like giving the model a toolbox before asking the question.

```json
{
  "messages": [
    {
      "role": "user",
      "content": "What is 15 multiplied by 8, then divided by 3?"
    }
  ],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "multiply",
        "description": "Multiply two numbers",
        "parameters": {
          "type": "object",
          "properties": {
            "a": { "type": "number" },
            "b": { "type": "number" }
          },
          "required": ["a", "b"]
        }
      }
    }
  ]
}
```

## 5.3 Model Returns a Tool Call #1

The model sees the question and decides:

- First, I need to multiply 15 by 8.
- Then I need to divide that result by 3.
- But the model cannot execute Python itself. So, it returns a Tool Call request.
- Conceptually, the first response might look like this:


```json
{
  "role": "assistant",
  "content": "",
  "tool_calls": [
    {
      "id": "call_001",
      "type": "function",
      "function": {
        "name": "multiply",
        "arguments": "{\"a\": 15, \"b\": 8}"
      }
    }
  ]
}

```
**content: ""**\
No text answer yet, model wants an action

**tool_calls:**\
Structured request for a function call

**name: "multiply"**\
Which tool to invoke

**Arguments:**\
{"a": 15, "b": 8} — parsed by your app

**id: "call_001"**\
Links this request to its result later

## 5.4 LangChain interprets the response

LangChain reads that response and notices:

- LLM did not give a final natural-language answer yet. Instead, it asked for a tool call.

<img width="895" height="112" alt="Captura de tela 2026-08-01 092209" src="https://github.com/user-attachments/assets/ce9868e5-4386-498d-89f1-cd48acc2dd3b" />

LangChain extracts three pieces of info:

- Conceptually, LangChain does something like this.

<img width="623" height="322" alt="Captura de tela 2026-08-01 092333" src="https://github.com/user-attachments/assets/4807e430-2d52-4203-8994-01c45869bd4f" />

### 5.4.1 LangChain maps Tool name to real Python function reference

Internally, LangChain maintains a registry of tools like this:

Internally, LangChain maintains a registry of tools like this:

```
tool_registry = {
"add": add,
"multiply": multiply,
"divide": divide,
"square_root": square_root
}
```

Then it looks up:

```
selected_tool = tool_registry["multiply"]
```

Now selected_tool points to your actual Python function:

```
@tool
def multiply(a: float, b: float) -> float:
return a * b
```
<img width="342" height="398" alt="Captura de tela 2026-08-01 092708" src="https://github.com/user-attachments/assets/3e89dddd-203b-4b67-9a71-6a71800a5344" />

## 5.5 LangChain executes the Python Function (Multiply)

Real code runs on your machine — this is where reasoning becomes action.

```python
@tool
def multiply(a: float, b: float) -> float:
    return a * b

# LangChain calls it
result = multiply(a=15, b=8)
# result = 120
```

<img width="641" height="187" alt="Captura de tela 2026-08-01 093023" src="https://github.com/user-attachments/assets/6e7398c6-48cd-4e14-981b-95a9d90a69ff" />

In Real Systems, Tools Can Do Much More:

<img width="585" height="182" alt="Captura de tela 2026-08-01 093116" src="https://github.com/user-attachments/assets/80e6b52b-2ba6-43ea-ae1e-3244fa132b7d" />

```python
def lookup_order(order_id):
    return database.query(...)
```

## 5.6 LangChain sends the Tool#1 result back

What this tells the Model

- You asked for multiply(15, 8).
- I ran it.
- The result is 120.
- Now continue reasoning.

The full conversation history is re-sent every time - LLMs are stateless!

<img width="892" height="767" alt="Captura de tela 2026-08-01 093503" src="https://github.com/user-attachments/assets/ed5e2038-d03e-48de-b82c-b41d8ead2fed" />



# 6. LangChain Agent under the hood - Part 2

## 5.7 Model reasons and requests Tool #2

The model sees result = 120 and knows it still needs to divide by 3.

**LLM Reasoning:**\
"15 x 8 = 120 ✓ Now I need 120 / 3. Let me call divide."

<img width="1313" height="506" alt="Captura de tela 2026-08-01 094130" src="https://github.com/user-attachments/assets/393fea21-7baf-4334-8e5e-a399d6bb1142" />

## 5.8 LangChain (interprets) and executes Python Function #2

```python
@tool
def divide(a: float, b: float) -> float:
    """Divide the first number by the second. Returns error if dividing by zero."""
    if b == 0:
        return "Error: Cannot divide by zero"
    return a / b
```

**user** "What is 15 multiplied by 8, then divided by 3?"

**Assistant** (LLM) tool_call → multiply(a=15, b=8)

**Tool (Agent)** result: 120

**Assistant (LLM)** tool_call → divide(a=120, b=3)

**Tool (Agent)** result: 40.0

## 5.9 LangChain returns Tool #2 result

<img width="1440" height="717" alt="Captura de tela 2026-08-01 094714" src="https://github.com/user-attachments/assets/4a72ef09-fe93-4922-8493-722cee1f4296" />

## 5.10 Model generates final answer

No more tools needed — the model produces a natural-language response.

```json
{
  "role": "assistant",
  "content": "15 multiplied by 8 is 120, and 120 divided by 3 is 40."
}
```

<img width="761" height="108" alt="Captura de tela 2026-08-01 094916" src="https://github.com/user-attachments/assets/b1593b1c-7b0f-4bd8-a9f8-4687bcde22ca" />

**Exit Signal!**

- No tool_calls present this time.
- Content has actual text.
- LangChain sees this and knows the loop is done — time to return the result.

The Three Assistant (LLM) Responses:

|   |    |
|---|----|
|1st|Tool call → multiply(15, 8)|
|2nd|Tool call → divide(120, 3)|
|3rd|Final answer → "15 multiplied by 8 is 120..."|

## 5.11 Python prints the result

LangChain returns the result object, and your code prints the final answer.

```python
result = agent.invoke({
    "messages": [("user", question)]
})

print("🤖 Agent:", result)
```

>_ Terminal Output (with trace enabled):

```bash
🧑 User: What is 15 multiplied by 8, then divided by 3?

- - - - - - - - - - - - - - - - - - - - - - - - - - -- - 

🤖 Agent thinks → calling: multiply({'a': 15, 'b': 8})\
Tool result: 120

🤖 Agent thinks → calling: divide({'a': 120, 'b': 3})\
Tool result: 40.0

🤖 Agent answer: 15 multiplied by 8 is 120, and dividing by 3 gives 40.

- - - - - - - - - - - - - - - - - - - - - - - - - -- - - - - - - --
- - - - - - - - -- - - - - - - - - - - - - - - - - - - - -- - - - -
```

**What LangChain hides from you**

agent.invoke() is one line — but there is a LOT of machinery behind it.


<img width="1465" height="613" alt="Captura de tela 2026-08-01 100523" src="https://github.com/user-attachments/assets/c415961c-43d4-4e91-bac2-defa371a1d38" />

<img width="1050" height="688" alt="Captura de tela 2026-08-01 100559" src="https://github.com/user-attachments/assets/1da122ff-ebea-4772-9a42-3ffd57a02e43" />

<img width="850" height="747" alt="Captura de tela 2026-08-01 100639" src="https://github.com/user-attachments/assets/53f2cdd6-958c-4a2a-90ed-274667f459d7" />




