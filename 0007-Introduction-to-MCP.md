# 1. What is Model Context Protocol

## 1.1 What is MCP?
## 1.2 The Problem MCP Solves
## 1.3 MCP Architecture

# 2. MCP Core Components

## 2.1 Core primitives 
## 2.2 The MCP Connection Lifecycle
## 2.3 MCP uses JSON-RPC 2.0
## 2.4 MCP Method #1: tools/list
## 2.5 MCP Method #2: tools/call
## 2.6 MCP Transport Mechanisms

# 3. Add MCP Server to your first Agent

## 3.1 Before MCP: First Agent
## 3.2 After MCP: Two separate files (Client, Server)
## 3.3 MCP Server
## 3.4 Agent (MCP Client) connects to the MCP Server
## 3.5 Agent (MCP Client) discovers (and call) tools from MCP Server
## 3.6 After MCP: Agent Architecture
## 3.7 After MCP: What Changed (Tool Execution)
## 3.8 What Your Agent App No Longer Needs To Do
## 3.9 From the LLM's Point of View
## 3.10 Why MCP makes your Agent better
## 3.11 When Does MCP Actually Help?

# 4. Demo: MCP server with LangChain Client and Codex

# 5. Real-world MCP Walkthrough

## 5.1 From Sandbox to Real World MCP
## 5.2 Different Boundaries – Math vs Oracle Usage MCP server
## 5.3 OCI Usage MCP Server Details

# 6. Demo: Real World MCP Server


||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||


# 1. What is Model Context Protocol

## 1.1 What is MCP?

An open standard that provides a universal interface for AI applications to connect with external tools, data sources, and systems — securely and consistently.

<img width="1460" height="517" alt="Captura de tela 2026-08-01 101245" src="https://github.com/user-attachments/assets/209787cd-e723-4977-bf89-27315daf67a1" />

## 1.2 The Problem MCP Solves

<img width="1417" height="511" alt="Captura de tela 2026-08-01 101401" src="https://github.com/user-attachments/assets/08f2660b-1130-4147-8464-d01f2e94162c" />

## 1.3 MCP Architecture

The MCP architecture consists of three main participants:

- Host: The Host is the AI application that the user interacts with.
- MCP Client: Each MCP Client maintains a dedicated one-to-one connection with an MCP Server.
- MCP Server: An MCP Server exposes resources that the AI can use.

These components work together to allow AI applications to access external capabilities in a standardized way.

<img width="1242" height="535" alt="Captura de tela 2026-08-01 101522" src="https://github.com/user-attachments/assets/fcafc5a8-fc3c-426c-9d86-c0f2834ddd44" />


# 2. MCP Core Components

## 2.1 Core primitives 

<img width="1358" height="643" alt="Captura de tela 2026-08-01 101625" src="https://github.com/user-attachments/assets/dafab798-c4d3-488c-8d2f-935ca5148de0" />

## 2.2 The MCP Connection Lifecycle

<img width="1407" height="303" alt="Captura de tela 2026-08-01 101809" src="https://github.com/user-attachments/assets/4e7c9608-0ae4-4c0f-8390-a2655b58124e" />

## 2.3 MCP uses JSON-RPC 2.0

<img width="1382" height="658" alt="Captura de tela 2026-08-01 101919" src="https://github.com/user-attachments/assets/b92271e7-ba80-43b3-9f81-5cb29334b940" />

## 2.4 MCP Method #1: tools/list

<img width="1177" height="687" alt="Captura de tela 2026-08-01 102037" src="https://github.com/user-attachments/assets/a75ded2d-4076-4c41-a889-cc73b790248d" />

## 2.5 MCP Method #2: tools/call

<img width="1137" height="612" alt="Captura de tela 2026-08-01 102146" src="https://github.com/user-attachments/assets/acba481f-112c-4969-a27e-b91d6b533df1" />

## 2.6 MCP Transport Mechanisms

While JSON-RPC 2.0 defines the message format, it does not specify how messages travel between the client and server.

MCP supports two transport mechanisms.

<img width="1267" height="542" alt="Captura de tela 2026-08-01 102315" src="https://github.com/user-attachments/assets/a83ba21f-b3ff-49ed-a1e8-409b19694615" />


# 3. Add MCP Server to your first Agent

## 3.1 Introdution

### 3.1.1 Before MCP: First Agent

Everything lives in one file – tightly coupled

<img width="1012" height="547" alt="Captura de tela 2026-08-01 144307" src="https://github.com/user-attachments/assets/fc4248d8-730c-49b2-85e3-5580a784f0a3" />

### 3.1.2 After MCP: Two separate files (Client, Server)

Tools live on a server — any AI app can discover and use them

<img width="1220" height="522" alt="Captura de tela 2026-08-01 144501" src="https://github.com/user-attachments/assets/9c92de68-7262-4541-9ce1-7c36c8c6eef8" />

## 3.2 Build 

### 3.2.1 MCP Server

```python
from mcp.server.fastmcp import FastMCP
import math

# Create the MCP server
mcp = FastMCP("Math")

# These are the SAME tools from first_agent.py but now exposed via MCP instead of @tool
@mcp.tool()
def add(a: float, b: float) -> float:
    """Add two numbers together. Use for addition operations."""
    return a + b

@mcp.tool()
def multiply(a: float, b: float) -> float:
    """Multiply two numbers together. Use for multiplication operations."""
    return a * b

# Run the server
# transport="stdio" means the server communicates via stdin/stdout — the agent launches it as a subprocess.
if __name__ == "__main__":
    mcp.run(transport="stdio")

```

### 3.2.2 Agent (MCP Client) connects to the MCP Server

```python
from langchain_mcp_adapters.client import MultiServerMCPClient
from langchain.agents import create_agent

async def main():
    """
    Main async function – MCP connections are async because they involve I/O (spawning processes, network calls).
    """
    # ____________________________________________
    # Connect to the MCP Server
    #
    # Instead of defining tools locally, we point to an MCP server and let agent discover tools automatically.
    # Get the absolute path to the MCP server script
    current_dir = os.path.dirname(os.path.abspath(__file__))
    server_path = os.path.join(current_dir, "mcp_math_server.py")

    client = MultiServerMCPClient(
        {
            "math": {
                # The MCP server to connect to
                "command": "python",
                "args": [server_path],
                "transport": "stdio",  # Local process (stdin/stdout)
            },
        }
    )
```

### 3.2.3 Agent (MCP Client) discovers (and call) tools from MCP Server

```python
# Discover Tools from the MCP Server
#
# This is where the magic happens!
# The client connects to the server, performs the MCP
# handshake, and auto-discovers all available tools.
# Each MCP tool is converted into a LangChain tool.

tools = await client.get_tools()

print("=" * 55)
print("🧰 MCP Agent – Tools discovered from MCP Server")
print("=" * 55)
print(f"\n🔍 Found {len(tools)} tools from MCP server:\n")
for t in tools:
    print(f"🛠️ {t.name}: {t.description[:60]}...")
print()
```
```markdown
# 🧠 MCP Agent — Tools Discovered from MCP Server

==================================================
🧰 MCP Agent – Tools discovered from MCP Server
==================================================

🗒️ Found 4 tools from MCP server:

- 🔧 **add**: Add two numbers together. Use for addition operations...
- 🔧 **multiply**: Multiply two numbers together. Use for multiplication operat...
- 🔧 **divide**: Divide the first number by the second. Returns error if divi...
- 🔧 **square_root**: Calculate the square root of a number...
```

## 3.3 Architecture

### 3.3.1 After MCP: Agent Architecture

<img width="1211" height="691" alt="Captura de tela 2026-08-01 145242" src="https://github.com/user-attachments/assets/3e8dddfe-08b9-423d-a4c3-8e8f65ee5114" />

### 3.3.2 After MCP: What Changed (Tool Execution)

<img width="1131" height="580" alt="Captura de tela 2026-08-01 145348" src="https://github.com/user-attachments/assets/64afca12-fe3a-4e88-961a-d87062a2d10b" />

## 3.4 What Your Agent App No Longer Needs To Do

<img width="1332" height="606" alt="Captura de tela 2026-08-01 145447" src="https://github.com/user-attachments/assets/22cf5bba-0307-4f9e-b843-bf4cf87cf174" />

## 3.5 From the LLM's Point of View

<img width="1087" height="610" alt="Captura de tela 2026-08-01 145552" src="https://github.com/user-attachments/assets/6f93ed26-8b4b-4f52-b96d-8bd044eedc9d" />

## 3.6 Why MCP makes your Agent better


<img width="993" height="712" alt="Captura de tela 2026-08-01 145631" src="https://github.com/user-attachments/assets/1d23e091-bfca-444c-9835-ae5770cb0d4d" />

## 3.7 When Does MCP Actually Help?

<img width="1276" height="598" alt="Captura de tela 2026-08-01 145754" src="https://github.com/user-attachments/assets/3f0f7b49-9d0a-426b-aada-ac7400393392" />



# 4. Demo: MCP server with LangChain Client and Codex
# 5. Real-world MCP Walkthrough

## 5.1 From Sandbox to Real World MCP

<img width="1458" height="610" alt="Captura de tela 2026-08-01 150105" src="https://github.com/user-attachments/assets/f6aedc87-c186-41c0-9238-18c3bee81f73" />

## 5.2 Different Boundaries – Math vs Oracle Usage MCP server

<img width="1307" height="581" alt="Captura de tela 2026-08-01 150224" src="https://github.com/user-attachments/assets/4fcde8aa-f62b-49f7-bbe5-d0a3d4a3ff7c" />

## 5.3 OCI Usage MCP Server Details

<img width="1482" height="631" alt="Captura de tela 2026-08-01 150356" src="https://github.com/user-attachments/assets/6f79689c-e887-4471-8cf5-76f2f1a7fed0" />

# 6. Demo: Real World MCP Server