# Jev Benchmark Orchestrator (jev-ex)

**An MCP server and React dashboard that use the TypeSafe Jev System-1 model to route engineering tasks across AI models and to drive an autonomous crypto paper-trading bot.**

The project has three parts that share one TypeSafe API key:

- **MCP server** (`mcp-server.js`): tools for Claude Desktop, Claude Code, Cursor, and other MCP clients that classify a task with TypeSafe Jev and return a model routing plan.
- **API server** (`server/server.js`): an Express server that exposes the same routing logic over HTTP, runs the paper-trading engine, and serves the built dashboard.
- **Web dashboard** (`src/`): a React and Tailwind UI with three views: Live Trading Bot, Task Distribution, and Benchmark Matrix.

> Paper trading only. The trading engine uses a simulated USDT balance and public market-data endpoints. It has no exchange account integration and places no real orders.

## Features

### Task distribution

- Sends the task to the TypeSafe Jev API (`https://api.typesafe.ai/v1/systemone`) with three questions: whether it should be split across models, which benchmark category dominates (SWE-bench, AIME, GPQA, or IFEval), and a 0 to 4 complexity score.
- Builds a routing plan from the answers. Distributed tasks get a four-phase plan (math and logic, multi-file implementation, schemas and docs, pre-commit gate); simpler tasks get a single-phase recommendation.
- Supports four target ecosystems: `hybrid_frontier` (default), `claude_focused`, `codex_focused`, and `gemini_focused`.

```text
[ Complex task ]
       │
       ▼  TypeSafe Jev classification
 ┌──────────────────────────────────────────────────────────────┐
 │ 1. Proofs and constraints      →  OpenAI o3-mini            │
 │ 2. Multi-file code and tests   →  Claude 3.7 Sonnet         │
 │ 3. Schemas and documentation   →  Claude 3.5 Haiku          │
 │ 4. Pre-commit safety gate      →  TypeSafe Jev              │
 └──────────────────────────────────────────────────────────────┘
        (hybrid_frontier plan; other ecosystems swap the models)
```

Model assignments and benchmark figures (SWE-bench Verified, AIME, GPQA Diamond, IFEval, speed, and price) are a static table in `mcp-server.js` and `src/data/benchmarks.js`, attributed in the code to ArtificialAnalysis.ai. They are not fetched live, so review them before relying on them.

### Paper-trading bot

- $100,000 USDT simulated balance across BTCUSDT, ETHUSDT, SOLUSDT, and BNBUSDT.
- Prices from the Binance US public API (falling back to binance.com) every 4 seconds; 1-minute candles from Coinbase Exchange or Binance; synthetic data when offline.
- RSI, EMA, MACD, and Bollinger indicators feed a TypeSafe Jev prompt that returns an action (BUY, SELL, HOLD, TAKE_PROFIT, STOP_LOSS), conviction, position size, and stop-loss profile.
- The bot starts automatically with the server and evaluates one asset every 3.5 seconds in rotation. If the API call fails, a local RSI and MACD heuristic decides instead.
- Simulated 0.04% fee and 0.02% slippage, stop-loss and take-profit orders with a trailing stop, market-shock injection, a live Server-Sent Events stream, and CSV export of closed trades.
- State is held in memory and resets when the server restarts.

### Dashboard

- **Live Trading Bot**: portfolio, positions, decisions, activity log, bot controls, shock buttons, and a randomized Monte Carlo simulator (it does not replay the bot's own trades).
- **Task Distribution**: preset and custom prompts, the generated phase pipeline, request history, and the raw request and response JSON.
- **Benchmark Matrix**: the bundled benchmark table grouped by ecosystem.
- **MCP setup** and **ROI calculator** dialogs.

## Requirements

- Node.js 20 or later (the Docker image uses `node:20-alpine`; the code relies on the built-in `fetch`).
- npm.
- A TypeSafe API key. Without one, upstream calls fail: task distribution returns an error, `/api/health` reports an error status, and the trading bot falls back to its local heuristic.
- Optional: Docker with Compose, or PM2 for `setup-memoh-agent.sh`.

## Getting started

```bash
git clone https://github.com/WXK-AI/jev-ex.git
cd jev-ex
npm install
cp .env.example .env    # then set TYPESAFE_API_KEY
npm run dev
```

`npm run dev` starts the API server on port 3001 and the Vite dev server on port 5173. Open http://localhost:5173; Vite proxies `/api` requests to port 3001.

To run a production build from a single port:

```bash
npm run build    # builds the dashboard into dist/
npm start        # serves the API and dist/ at http://localhost:3001
```

### npm scripts

| Script | What it runs |
| --- | --- |
| `npm run dev` | API server and Vite dev server together (via `concurrently`) |
| `npm start` / `npm run server` | `node server/server.js` |
| `npm run client` | Vite dev server only |
| `npm run build` | Production build of the dashboard into `dist/` |
| `npm run preview` | Vite preview of the production build |

## Configuration

Settings are read from environment variables or a `.env` file. The API server loads `.env` from the current working directory, so start it from the repository root. The MCP server loads `.env` from the directory that contains `mcp-server.js`.

| Variable | Used by | Default | Purpose |
| --- | --- | --- | --- |
| `TYPESAFE_API_KEY` | API server, trading engine, MCP server | empty | Bearer token for the TypeSafe Jev API |
| `PORT` | API server; MCP server (to reach the trading API) | `3001` | HTTP port |
| `NODE_ENV` | Express | unset (`production` in Docker) | Runtime mode |

`.env.example` also contains `VITE_API_URL`, but the current frontend does not read it; it calls relative `/api` paths.

## MCP integration

Use the absolute path to `mcp-server.js` in your clone. The key can be set in the client config, as below, or in a `.env` file next to `mcp-server.js`.

**Claude Desktop** (`~/Library/Application Support/Claude/claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "jev-orchestrator": {
      "command": "node",
      "args": ["/absolute/path/to/jev-ex/mcp-server.js"],
      "env": {
        "TYPESAFE_API_KEY": "your_typesafe_api_key_here"
      }
    }
  }
}
```

**Claude Code**:

```bash
claude mcp add --transport stdio --env TYPESAFE_API_KEY=your_typesafe_api_key_here \
  jev-orchestrator -- node /absolute/path/to/jev-ex/mcp-server.js
```

**Cursor and other clients** (`.cursor/mcp.json`, or the client's MCP settings): use the same `mcpServers` block as Claude Desktop.

### MCP tools

| Tool | Arguments | Description |
| --- | --- | --- |
| `distribute_and_route_task` | `task_or_prompt` (required), `connected_agent` | Classifies a task and returns a phased routing plan. `connected_agent` is one of `hybrid_frontier` (default), `claude_focused`, `codex_focused`, `gemini_focused`. |
| `get_benchmark_matrix` | `agent_ecosystem`, `focus_metric` | Returns the bundled benchmark table, filtered by `all`, `claude`, `codex`, `deepseek`, `gemini`, or `jev`. `focus_metric` is accepted but not applied yet. |
| `route_single_prompt` | `prompt` (required), `connected_agent` | Recommends a single model for one prompt. |
| `system_one_reflex` | `state`, `decision_type`, `instructions` (required), `options` | Direct `choice`, `score`, or `noul` (probability) decision from TypeSafe Jev. |
| `jev_get_trading_state` | none | Portfolio summary, open positions, latest decisions, and recent activity. |
| `jev_trigger_scan` | `symbol`, `context` | Runs an immediate Jev decision for one asset (default `BTCUSDT`). |
| `jev_close_position` | `position_id` (required), `reason` | Closes an open paper position. |

The three `jev_*` trading tools call the API server at `http://localhost:$PORT`, so the server must be running.

## HTTP API

All endpoints are served by `server/server.js` (default `http://localhost:3001`).

| Method | Path | Body or notes |
| --- | --- | --- |
| GET | `/api/health` | Pings the TypeSafe API and reports latency and status |
| POST | `/api/distribute-route` | `{ "prompt": "...", "target_ecosystem": "hybrid_frontier" }` |
| GET | `/api/mcp/status` | MCP server path and transport information |
| GET | `/api/trading/state` | Full trading state |
| GET | `/api/trading/stream` | Server-Sent Events stream of state updates |
| POST | `/api/trading/toggle` | `{ "running": true }` starts the bot; `false` pauses it |
| POST | `/api/trading/trigger` | `{ "symbol": "ETHUSDT", "context": "..." }` |
| POST | `/api/trading/order` | `{ "symbol", "side": "LONG" or "SHORT", "amount", "stopLossPct", "takeProfitPct" }` |
| POST | `/api/trading/close-position` | `{ "positionId": "pos-...", "reason": "..." }` |
| POST | `/api/trading/shock` | `{ "symbol", "percentChange": -3.5, "label" }` |
| POST | `/api/trading/config` | `{ "activeSymbol", "riskProfile", "botIntervalMs" }` |
| POST | `/api/trading/reset` | Resets the paper account |
| GET | `/api/trading/export-csv` | Closed trades as CSV |

Example:

```bash
curl -s -X POST http://localhost:3001/api/distribute-route \
  -H 'Content-Type: application/json' \
  -d '{"prompt": "Build a REST API with unit tests and an OpenAPI spec", "target_ecosystem": "claude_focused"}'
```

## Deployment

### Docker Compose

```bash
export TYPESAFE_API_KEY=your_typesafe_api_key_here
docker compose up --build -d
```

The image builds the dashboard and serves everything on port 3001, with a health check against `/api/health`. Note that this health check calls the TypeSafe API every 30 seconds. The repository has no `.dockerignore`, so remove any local `.env` or `node_modules` before building, or add a `.dockerignore`, to keep them out of the image.

### Cloud agent script

`setup-memoh-agent.sh` prepares a Linux host: it installs Node.js 20 from NodeSource if Node is missing (this needs root and `apt-get`), writes `.env`, installs dependencies, builds the dashboard, and starts the server with PM2, or with `nohup` if PM2 is not installed (logs go to `/tmp/jev-trading-bot.log`).

```bash
TYPESAFE_API_KEY=your_typesafe_api_key_here bash setup-memoh-agent.sh
```

The script also accepts the key as its first argument, or prompts for it.

## Security notes

- The API has no authentication and enables CORS for every origin, and the server listens on all network interfaces. Any website you visit, and anyone who can reach the port, can call it and use your TypeSafe quota. Run it only on a trusted machine or network, or put it behind a reverse proxy with authentication.
- The trading bot starts on boot and calls the TypeSafe API about every 3.5 seconds while it runs. Pause it from the dashboard or with `POST /api/trading/toggle` when you are not using it.
- Keep `.env` out of version control; it is already listed in `.gitignore`.

## Project structure

```text
.
├── mcp-server.js            # MCP server (stdio) with routing and trading tools
├── server/
│   ├── server.js            # Express API, trading endpoints, static dashboard
│   └── tradingEngine.js     # Paper-trading engine, market data, Jev decisions
├── src/
│   ├── App.jsx              # Dashboard shell and view switching
│   ├── components/          # Views and dialogs
│   └── data/                # Benchmark table and task presets
├── index.html               # Vite entry
├── vite.config.js           # Dev server on 5173, /api proxy to 3001
├── tailwind.config.js
├── postcss.config.js
├── Dockerfile
├── docker-compose.yml
├── setup-memoh-agent.sh
└── .env.example
```
