# 1. Module Intro
# 2. Need for Agent Lifecycle and Runtime

## 2.1 The question every beginner hits

- Scenario: you follow a tutorial, install **LangChain**, write ~10 lines of code, and your agent correctly solves something like *15 × 8 ÷ 3*.
- You share a screenshot. Someone asks: **"Cool, can I use it?"**
- Reality check: it only runs **on your own laptop**. Only you can run it. If you close the lid, it's gone.
- This is where the real questions begin — not about writing *better agent code*, but about something else entirely: **runtime architecture**.
- Key questions that surface:
  - Where does the agent run?
  - How does it scale?
  - Who lets users call it?
  - Where does memory live?
  - What happens if something fails?
  - How do you debug it a day later?
- This gap — going from a working demo to a **production-grade, shippable agent** — is the focus of this lesson.

## 2.2 The car analogy

- Building a brilliant **engine** is a massive engineering achievement — but an engine sitting on a workbench doesn't drive anyone anywhere.
- To actually move, a car also needs: a fuel system, cooling system, brakes, steering, roads, traffic lights, fuel stations, and a mechanic for when things break.
- **Mapping this onto agents:**
  - **Engine = Agent logic** — the part you write with LangChain, the OpenAI Agents SDK, etc. Contains the reasoning, tool calls, and prompting. This is "the brain."
  - **Everything else** (where it runs, how requests reach it, how it scales, how you observe what it did) = **the runtime architecture**.
- **Key line:** *"Agent intelligence without runtime architecture is like a brilliant brain in a box or a jar."*

## 2.3 Agent atack
## 2.4 Inside the runtime — things you didn't write
## 2.5 Two paths to production
## 2.6 Key takeaway



# 3. Introduction to OCI Enterprise AI Platform
# 4. Agentic AI for Enterprises
# 5. OCI Enterprise AI Agents Building Blocks
# 6. Getting Started with OCI Enterprise AI Agents
# 7. Demo: OCI Enterprise AI Agents
# 8. OCI Enterprise AI Agents - Deploy and Scale