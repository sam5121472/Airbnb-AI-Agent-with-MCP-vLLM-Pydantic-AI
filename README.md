# 🏡 Airbnb AI Agent with MCP, vLLM & Pydantic-AI

A hands-on project that builds a conversational AI agent capable of searching real Airbnb listings — powered by an open-source LLM (Qwen3-30B-A3B) served on an AMD MI300X GPU via vLLM, orchestrated with Pydantic-AI, and connected to real-world tools using the **Model Context Protocol (MCP)**.

Ask it something like:

> "Find a place to stay in Vancouver for next Sunday for 3 nights for 2 adults?"

...and it reasons through the request, calls the right tools, and comes back with real, priced Airbnb listings and links.

---

## ✨ What this project demonstrates

- 🖥️ **Serving an open-source LLM** (Qwen3-30B-A3B) with [vLLM](https://github.com/vllm-project/vllm) on AMD GPUs, exposed through an OpenAI-compatible API
- 🛠️ **Building an agent** with [Pydantic-AI](https://ai.pydantic.dev/), starting from a plain LLM with no external knowledge
- ⏰ **Custom tool calling** — giving the agent a simple Python function (`get_current_date`) so it can answer time-sensitive questions
- 🔌 **Swapping a custom tool for an MCP server** — replacing the hand-written date tool with the official MCP Time Server
- 🏠 **Connecting a real-world MCP server** — wiring in the [`@openbnb/mcp-server-airbnb`](https://github.com/openbnb-org/mcp-server-airbnb) server so the agent can search and retrieve live Airbnb listings
- 🧩 A clear before/after picture of the difference between a raw LLM and a fully tool-equipped agent

---

## 🧱 Architecture

```
┌─────────────────┐        OpenAI-compatible API        ┌───────────────────┐
│   Pydantic-AI     │ ───────────────────────────────▶ │  vLLM Server        │
│   Agent            │ ◀─────────────────────────────── │  Qwen3-30B-A3B      │
└─────────┬─────────┘                                    │  (AMD MI300X GPU)   │
          │                                               └───────────────────┘
          │ MCP (stdio)
          ▼
┌───────────────────────────┐        ┌───────────────────────────┐
│  MCP Time Server            │        │  MCP Airbnb Server          │
│  (mcp-server-time)          │        │  (@openbnb/mcp-server-airbnb)│
└───────────────────────────┘        └───────────────────────────┘
```

The LLM (the "brain") stays constant throughout the notebook — what changes is the **toolset** available to the agent, which determines what it's actually capable of doing.

---

## 📋 Prerequisites

- An AMD GPU instance (tested on MI300X) with ROCm installed
- Python 3.12+
- Node.js 20+ (for running MCP servers via `npx`)
- Jupyter environment

---

## 🚀 Getting Started

### 1. Launch the vLLM server

The LLM server needs to run as a **long-lived background process**, so start it in its own terminal (not inside a notebook cell — `vllm serve` never exits on its own, so it would block the notebook kernel):

```bash
VLLM_USE_TRITON_FLASH_ATTN=0 \
vllm serve Qwen/Qwen3-30B-A3B \
    --served-model-name Qwen3-30B-A3B \
    --api-key abc-123 \
    --port 8000 \
    --enable-auto-tool-choice \
    --tool-call-parser hermes \
    --trust-remote-code
```

Wait until you see `Uvicorn running on http://0.0.0.0:8000` in the logs before moving on.

Optional — monitor GPU usage in a second terminal:

```bash
watch rocm-smi
```

### 2. Verify the server is live

```bash
curl http://localhost:8000/v1/models -H "Authorization: Bearer abc-123"
```

You should see a JSON response listing `Qwen3-30B-A3B`.

### 3. Install dependencies

```bash
pip install "pydantic-ai-slim[mcp]==1.65.0"
pip install mcp-server-time
```

Install Node.js 20 (required for the Airbnb MCP server, launched via `npx`):

```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```

### 4. Run the notebook

Open `build_airbnb_agent_mcp.ipynb` and run the cells in order. The notebook walks through:

1. Connecting a basic agent to the vLLM endpoint
2. Showing the agent fail on time-sensitive questions (no tools)
3. Adding a custom `get_current_date` tool
4. Replacing that tool with the official MCP Time Server
5. Adding the Airbnb MCP server for real listing search

---

## 🧪 Example output

**Prompt:** `"Find a place to stay in Vancouver for next Sunday for 3 nights for 2 adults?"`

The agent calls the time tool to resolve "next Sunday," then queries the Airbnb MCP server and returns real listings with prices, ratings, and booking links — e.g. a private suite from $274/3 nights up to a downtown condo, complete with direct Airbnb URLs.

---

## 🧗 Challenge

Extend the agent further:

1. Add a weather MCP server
2. Register it as an additional tool on the agent
3. Have the agent recommend the best travel dates based on forecasted weather

---

## 🙏 Acknowledgments

Built as part of the **AMD AI Academy** workshop: *"AI Agents 101: Building AI Agents with MCP and Open-Source Inference."*

- [vLLM](https://github.com/vllm-project/vllm)
- [Pydantic-AI](https://ai.pydantic.dev/)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [MCP Servers directory](https://github.com/modelcontextprotocol/servers) / [mcp.so](https://mcp.so/)
- [@openbnb/mcp-server-airbnb](https://github.com/openbnb-org/mcp-server-airbnb)

---

## 📄 License

Add your preferred license here (e.g. MIT).
