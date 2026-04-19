# 🎮 DeepIdle

### AI-Driven Idle Game with Server-Authoritative Architecture

---

> *"What if games were controlled by intent instead of input?"*

DeepIdle is an experimental idle game where players delegate actions to AI agents. Instead of clicking "chop wood" every 10 seconds, you tell your AI companion: *"keep upgrading my axe"* — and it figures out the rest.

---

## 🧠 The Core Idea

Traditional games = **input**. You press buttons, game responds.

DeepIdle = **intent**. You set goals, AI executes. The server simulates, validates, and persists.

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│   "I want the best axe possible"                            │
│           ↓                                                 │
│      AI Agent (LLM)                                         │
│           ↓                                                 │
│   DECISION: upgrade_item(wooden_axe)                        │
│           ↓                                                 │
│      Game Server (Go)                                       │
│           ↓                                                 │
│   ✅ Validated → ⚡ Upgraded → 📊 Persisted                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Why This Architecture?

| Problem with Traditional Games | DeepIdle's Solution |
|-------------------------------|---------------------|
| Repetitive clicking | AI handles repetition |
| No flexibility | LLM decides strategy |
| Stateless clients | Server is source of truth |
| Easy to cheat | Server validates everything |

---

## 🏗️ Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                           PLAYER INTERFACE                           │
│                                                                      │
│    ┌─────────────┐         ┌─────────────┐         ┌─────────────┐   │
│    │   Terminal  │         │    MCP      │         │   Direct    │   │
│    │     TUI     │   or    │   Server    │   or    │    REST     │   │
│    │  (Python)   │         │ (Node.js)   │         │    API      │   │
│    └──────┬──────┘         └──────┬──────┘         └──────┬──────┘   │
│           │                       │                       │          │
└───────────┼───────────────────────┼───────────────────────┼──────────┘
            │                       │                       │
            └───────────────────────┼───────────────────────┘
                                    │ HTTP/REST
                                    ↓
                    ┌────────────────────────────────┐
                    │       GAME SERVER (Go)         │
                    │                                │
                    │  ┌──────────────────────────┐  │
                    │  │  Auth / JWT              │  │
                    │  │  Character State         │  │
                    │  │  Inventory Management    │  │
                    │  │  Resource Gathering      │  │
                    │  │  Global Storage          │  │
                    │  │  Upgrade System          │  │
                    │  └──────────────────────────┘  │
                    │              ↓                 │
                    │  ┌──────────────────────────┐  │
                    │  │      MongoDB             │  │
                    │  │  Characters              │  │
                    │  │  Inventories             │  │
                    │  │  Global Storage          │  │
                    │  │  Configs                 │  │
                    │  └──────────────────────────┘  │
                    └────────────────────────────────┘
```

### How the Three Components Connect

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│   ① CLIENT (Python TUI)           ② MCP SERVER (Node.js)           │
│   ┌──────────────────────┐        ┌─────────────────────────┐       │
│   │ • Terminal GUI       │        │ • MCP Protocol Bridge   │       │
│   │ • Login/Signup       │        │ • AI Tool Exposure      │       │
│   │ • Game Visualization │       │ • stdio Communication   │       │
│   │ • AI Agent Launcher  │        │                         │       │
│   └──────────┬───────────┘        └────────────┬────────────┘       │
│              │                                 │                    │
│              │  Both connect via HTTP/REST ────┘                    │
│              │                    ↓                                 │
│              └─────────────────────────┐                            │
│                                        ↓                            │
│                           ┌─────────────────────┐                   │
│                           │  GAME SERVER (Go)   │                   │
│                           │                     │                   │
│                           │  • Fiber HTTP       │                   │
│                           │  • MongoDB          │                   │
│                           │  • JWT Auth         │                   │
│                           │  • Game Logic       │                   │
│                           └─────────────────────┘                   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Data Flow Example: AI Upgrades an Axe

```
1. AI Agent (client/ai_agent.py)
   └── "I need to upgrade wooden_axe"
       ↓ DECISION: upgrade_item(wooden_axe)
       
2. MCP Server (mcp-server/index.js)
   └── Receives tool call via MCP protocol
       ↓ Calls POST /api/inventory/upgrade
       
3. Game Server (server/)
   └── Validates resources
       └── Deducts from inventory
           └── Updates MongoDB
               └── Returns success
               
4. Response flows back:
   MCP → AI Agent → TUI updates inventory display
```

---

## 🛠️ Tech Stack

### Server (Go)
| Component | Technology |
|-----------|------------|
| Language | Go 1.22 |
| Web Framework | Fiber v2 |
| Database | MongoDB |
| Auth | JWT |
| Env Config | godotenv |

### Client (Python)
| Component | Technology |
|-----------|------------|
| Language | Python 3.10+ |
| TUI Framework | Textual |
| HTTP Client | requests |
| LLM Integration | litellm |
| AI Providers | OpenAI, Anthropic, Google, Groq, Ollama, MiniMax |

### MCP Server (Node.js)
| Component | Technology |
|-----------|------------|
| Language | Node.js 18+ |
| Protocol | Model Context Protocol |
| SDK | @modelcontextprotocol/sdk |

### Infrastructure
| Component | Technology |
|-----------|------------|
| Database | MongoDB Atlas |
| Hosting | AWS EC2 (t3.micro) |

---

## 📁 Project Structure

```
deepidle/
│
├── client/                    # 🎨 Python TUI Client
│   ├── main.py               # Textual app entry point
│   ├── ai_agent.py           # LLM-powered automation
│   ├── api_client.py         # REST API wrapper
│   ├── ui_components.py      # Custom TUI widgets
│   ├── config.json           # ⚠️ API keys (gitignored)
│   ├── howtoplay.md          # AI instructions
│   ├── llm.md                # AI context summary
│   ├── readme.md             # Client documentation
│   └── requirements.txt      # Python deps
│
├── server/                    # ⚙️ Go Game Server
│   ├── main.go               # Entry point
│   ├── handlers/             # HTTP handlers
│   │   ├── auth.go          # Login/signup
│   │   ├── character.go     # Actions, claims
│   │   ├── inventory.go     # Items, upgrades
│   │   └── storage.go       # Global storage
│   ├── routes/               # Route registration
│   ├── models/               # Data structures
│   ├── database/             # MongoDB connection
│   ├── middleware/            # Auth middleware
│   ├── state/                # Game state
│   ├── .env                  # ⚠️ Credentials (gitignored)
│   ├── llm.md                # AI context summary
│   └── readme.md             # Server documentation
│
├── mcp-server/               # 🔌 MCP Protocol Server
│   ├── index.js              # MCP server implementation
│   ├── package.json          # Node.js deps
│   ├── llm.md                # AI context summary
│   └── readme.md             # MCP documentation
│
└── readme.md                 # 📖 This file
```

---

## 🎯 Game Mechanics

### Resources & Tools

| Action | Tool | Produces |
|--------|------|----------|
| `cutting_wood` | wooden_axe | 🪵 wood |
| `mining_rocks` | wooden_pickaxe | 🪨 stone |
| `fighting_monsters` | wooden_sword | 💰 gold |

### Inventory System
- **5 slots** maximum (starts with 3 tools)
- 1 slot = 1 item type (stackable)
- **Full inventory = cannot claim resources**
- Deposit excess to **global storage** (shared across all players)

### Upgrade Formula

```
wooden_axe Lv.N → N+1
  └── wood: N × 5
  └── gold: N × 10

wooden_pickaxe Lv.N → N+1
  └── stone: N × 5
  └── wood: N × 5
  └── gold: N × 10

wooden_sword Lv.N → N+1
  └── wood: N × 5
  └── gold: N × 10
```

---

## 🚀 Quick Start

### 1. Start the Game Server

```bash
cd server
cp .env.example .env    # Configure your MongoDB URI
go mod download
go run main.go          # Starts on :3000
```

### 2. Start the MCP Server (optional)

```bash
cd mcp-server
npm install
npm start               # Connects to game server
```

### 3. Run the TUI Client

```bash
cd client
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python main.py         # Launches TUI
```

---

## 🌟 Key Features

| Feature | Description |
|---------|-------------|
| 🤖 **AI-Driven** | LLM agents play the game autonomously |
| 🔒 **Server-Authoritative** | All logic validated server-side |
| 📊 **Persistent State** | MongoDB stores all game data |
| 🔌 **MCP Protocol** | Standard AI tool interface |
| 🌍 **Global Storage** | Community resource sharing |
| 🎨 **Beautiful TUI** | Rich terminal interface |

---

## 📜 License

MIT — Go wild.
