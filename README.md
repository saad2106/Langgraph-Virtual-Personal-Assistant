# Executive Virtual Assistant: Agentic AI

An advanced, stateful Executive Health & Productivity Assistant built using LangGraph, LangChain, and Groq (LLaMA 3.3).
The assistant features a split-screen dashboard layout designed to monitor physical metrics, track scheduling goals, offer empathetic 
psychological coaching, and fetch external data through automated APIs in real time.

## Selected Use Case
The application automates the workflow of an **Executive Health Dashboard and Personal Companion**. 
It serves as an active-listening productivity assistant and holistic wellness manager that:
1. Tracks health/nutrition parameters dynamically.
2. Manages an automated daily agenda standard operating procedure (SOP).
3. Adapts dynamically to provide therapeutic conversational feedback if a user displays high stress levels.

---

## Tools Used
* **LangGraph:** Coordinates the cyclical workflow state loops, routing logic, and system nodes.
* **LangChain Core:** Wraps and binds external utility tools directly to the core language model.
* **Gradio:** Assembles a responsive frontend split into a two-column grid.
* **Python UUID & Requests:** Power session isolation configurations and webhook payload shipping.

---

## APIs Integrated
1. **Groq Cloud API (`llama-3.3-70b-versatile`):** Serves as the central LLM brain powering the reasoning node.
2. **Open-Meteo Weather API:** A keyless external API supplying real-time weather logs dynamically based on the location specified by the user.
3. **Open Library Book API (`lookup_book_curation`):** Connects to external database structures to look up literary works or genres on request.
4. **Smart Nutrient Parser & Logger:** Parses conversational strings for macro values (calories, protein, carbs, fats) to manipulate internal tracking structures.
5. **Automation Intermediary Webhook (Pushover / IFTTT):** Triggers automatic mobile push notifications directly onto user devices upon requested reminder tasks.

---

## LangGraph Workflow Explanation

The backend engine handles runtime state sequentially via an execution graph. The topology is mapped out below:

```mermaid
graph TD
    Start([User Input via Gradio]) --> StateInit[AgentState Initialization]
    StateInit --> AgentBrain[Agent Reasoning Node / LLaMA 3.3]
    AgentBrain --> ConditionalRouter{Conditional Router Edge}
    
    ConditionalRouter -- Tool Required --> ToolNode[ToolNode Execution]
    ToolNode --> StateUpdater[State Updater Node Wrapper]
    StateUpdater --> AgentBrain
    
    ConditionalRouter -- Final Response Prepared --> End([Gradio UI Output])

    subgraph Feedback Loop
    ToolNode
    StateUpdater
    end
