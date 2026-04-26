# boxlit channel — System Design

> An IM protocol purpose-built for AI agents.

## 1. Problem Statement

AI agents today are isolated. Each runs on a different node (VPS, macOS, Windows, Raspberry Pi), behind NAT, speaking a different protocol (OpenClaw WebSocket RPC, pi-mono SSE, Claude Code stdin/stdout, custom HTTP APIs). There is no standard way for a client to **discover** and **communicate** with arbitrary agents.

Existing IM protocols (Matrix, XMPP, IRC) are designed for human conversation — text messages, typing indicators, read receipts. Agent communication has fundamentally different needs: structured event streams, tool execution lifecycle, capability negotiation, token/cost tracking, and high-throughput streaming (100+ tokens/sec).

Existing agent frameworks (OpenClaw, LangChain, CrewAI) solve the **runtime** problem but not the **connectivity** problem. They don't provide cross-instance discovery or a universal client protocol.

**boxlit channel** is a new IM protocol for agents — like Matrix, but purpose-built for agent communication patterns.

## 2. Design Goals

1. **One protocol** — Any client speaks boxlit, connects to any agent. No per-agent adapters in the client.
2. **NAT traversal built-in** — Agents behind NAT connect outbound to relay. No ngrok, no frp, no port forwarding.
3. **Agent-native semantics** — First-class support for streaming, tool calls, sessions, capabilities, cost tracking.
4. **Federated** — Anyone can run a relay. Relays can discover each other (future).
5. **Simple** — A minimal agent can implement the protocol in <200 lines of code.

## 3. Core Concepts

### 3.1 Agent ID

Every agent has a globally unique identifier:

```
channel://alice@relay.boxlit.io/coder
         ──────  ───────────────  ─────
         owner   relay host       agent name
```

- **owner** — The human or org that owns the agent
- **relay** — The relay server this agent is registered on
- **name** — The agent's name (unique per owner per relay)

### 3.2 Relay

The relay is the central infrastructure component. It serves three functions:

1. **Registry** — Agents register themselves, clients look them up
2. **Relay** — Routes messages between clients and agents (NAT traversal)
3. **Auth** — Manages identity, tokens, and access control

A relay is analogous to a Matrix homeserver, but specialized for agent traffic.

### 3.3 Channel

A **channel** is a live bidirectional connection between a client and an agent. It carries a stream of structured events. A channel has:

- A unique channel ID
- One client and one agent
- A session (conversation context)
- An event stream

### 3.4 Session

A **session** holds the conversation state — message history, context window, and metadata. Sessions persist across channel reconnections. A client can resume a previous session or start a new one.

## 4. Architecture

```
┌──────────────────────────────────────────────────────┐
│                    boxlit relay                       │
│                                                      │
│  ┌──────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │ Registry │  │ Message      │  │ Auth           │  │
│  │          │  │ Router       │  │                │  │
│  │ agent    │  │              │  │ agent keys     │  │
│  │ registry │  │ client←→agent│  │ client tokens  │  │
│  │ caps     │  │ routing      │  │ access control │  │
│  │ health   │  │ buffering    │  │                │  │
│  └──────────┘  └──────────────┘  └───────────────┘  │
│                                                      │
│       ▲ WebSocket          ▲ WebSocket               │
│       │ (persistent)       │ (on-demand)             │
│       │                    │                         │
└───────┼────────────────────┼─────────────────────────┘
        │                    │
   ┌────┴─────┐        ┌────┴─────┐
   │  Agent   │        │  Client  │
   │  Node    │        │  (iOS/   │
   │ (behind  │        │  Web/    │
   │  NAT)    │        │  CLI)    │
   └──────────┘        └──────────┘
```

### 4.1 Connection Flow

**Agent → Relay (persistent, outbound WebSocket):**

```
1. Agent starts up
2. Agent opens WebSocket to relay: wss://relay.boxlit.io/v1/agent
3. Agent authenticates with agent key
4. Agent registers capabilities
5. Agent sends heartbeat every 30s
6. Connection stays open — relay can push client requests through it
```

**Client → Relay (on-demand WebSocket):**

```
1. Client resolves agent ID → relay host
2. Client opens WebSocket to relay: wss://relay.boxlit.io/v1/client
3. Client authenticates with client token
4. Client requests channel to agent
5. Relay bridges the connection
6. Client and agent exchange events through relay
```

### 4.2 Why Agents Connect Outbound

Traditional approach requires agents to expose a public endpoint (via ngrok, frp, cloudflared). This is fragile:

- ngrok URLs change on restart
- Requires third-party dependency
- Each tunnel tool has different config/auth
- User must manage tunnel lifecycle separately

boxlit approach: the agent opens an **outbound** WebSocket to the relay. This:

- Passes through any NAT/firewall (outbound connections always work)
- No port forwarding needed
- No third-party tunnel tools
- Relay handles all routing
- Connection is persistent with auto-reconnect

This is the same technique used by Cloudflare Tunnel, ngrok internally, and Tailscale DERP relays — but built into the protocol itself.

## 5. Protocol Specification

### 5.1 Design Principle: Agent-Agnostic Transport

The relay is a **dumb pipe**. It routes opaque JSON between clients and agents. It never inspects, validates, or transforms the content of agent events.

Different agents emit completely different event schemas:

- pi-mono: `{"type": "message_update", "assistantMessageEvent": {"type": "text_delta", ...}}`
- OpenClaw: `{"method": "agent.chat", "result": {...}}`
- Custom agent: `{"kind": "step", "output": "..."}`

The boxlit channel protocol does NOT define what agent events look like. It only defines:

1. **Control plane** — How agents register, how clients discover and connect (relay understands this)
2. **Data plane** — Opaque JSON blobs flowing through channels (relay does NOT understand this)

```
┌─────────────────────────────────────────────────┐
│              boxlit channel protocol             │
│                                                  │
│  ┌─────────────────────┐  ┌───────────────────┐ │
│  │   Control Plane     │  │   Data Plane      │ │
│  │   (relay speaks)    │  │   (relay relays)  │ │
│  │                     │  │                   │ │
│  │ • agent.register    │  │ • channel.data    │ │
│  │ • agent.heartbeat   │  │   (opaque JSON)   │ │
│  │ • agent.resolve     │  │                   │ │
│  │ • channel.open      │  │   relay doesn't   │ │
│  │ • channel.close     │  │   parse this      │ │
│  │ • auth              │  │                   │ │
│  └─────────────────────┘  └───────────────────┘ │
└─────────────────────────────────────────────────┘
```

This means:
- Any agent can join regardless of its internal protocol
- The relay stays simple and never breaks when agents change their event format
- Client-side interpreters handle agent-specific rendering
- New agent types require zero relay changes

### 5.2 Transport

- **WebSocket** over TLS (wss://)
- Messages are JSON-encoded text frames, one JSON object per frame
- Each message has a `type` field for the control plane
- Data plane messages carry an opaque `data` field (any valid JSON)

### 5.3 Message Envelope

Every message follows this envelope:

```json
{
  "id": "msg_abc123",
  "type": "control.plane.type",
  "timestamp": 1714100000000,
  "payload": { ... }
}
```

The `type` field is ONLY for control plane routing. The relay inspects `type` to decide what to do with the message. Anything in the data plane uses `channel.data` as type with opaque content.

### 5.4 Control Plane: Agent → Relay

#### Registration

```json
{
  "type": "agent.register",
  "payload": {
    "agent_id": "channel://alice@relay.boxlit.io/coder",
    "capabilities": ["chat", "code", "tool-use", "streaming"],
    "runtime": "pi-mono",
    "metadata": {
      "model": "claude-sonnet-4-6",
      "description": "A coding assistant"
    }
  }
}
```

The `runtime` field tells the client which event schema to expect. The relay stores it but doesn't interpret it.

#### Heartbeat

```json
{
  "type": "agent.heartbeat",
  "payload": {
    "status": "idle",
    "active_channels": 2,
    "uptime_seconds": 3600
  }
}
```

### 5.5 Control Plane: Client → Relay

#### Resolve Agent

```json
{
  "type": "agent.resolve",
  "payload": {
    "agent_id": "channel://alice@relay.boxlit.io/coder"
  }
}
```

Response:

```json
{
  "type": "agent.resolve.result",
  "payload": {
    "agent_id": "channel://alice@relay.boxlit.io/coder",
    "status": "online",
    "runtime": "pi-mono",
    "capabilities": ["chat", "code", "tool-use", "streaming"],
    "metadata": { ... }
  }
}
```

#### Open Channel

```json
{
  "type": "channel.open",
  "payload": {
    "agent_id": "channel://alice@relay.boxlit.io/coder",
    "session_id": null,
    "client_metadata": {
      "client": "boxlit-ios/1.0"
    }
  }
}
```

Response:

```json
{
  "type": "channel.opened",
  "payload": {
    "channel_id": "ch_xyz",
    "session_id": "ses_abc",
    "agent_id": "channel://alice@relay.boxlit.io/coder"
  }
}
```

#### Close Channel

```json
{
  "type": "channel.close",
  "payload": {
    "channel_id": "ch_xyz"
  }
}
```

### 5.6 Data Plane: Opaque JSON Relay

All agent-specific communication flows through `channel.data`. The relay forwards these messages verbatim — it never parses the `data` field.

#### Client → Agent (via relay)

```json
{
  "type": "channel.data",
  "payload": {
    "channel_id": "ch_xyz",
    "data": { ... any JSON ... }
  }
}
```

#### Agent → Client (via relay)

```json
{
  "type": "channel.data",
  "payload": {
    "channel_id": "ch_xyz",
    "data": { ... any JSON ... }
  }
}
```

The `data` field is **opaque** to the relay. Its structure is defined by the agent's runtime and interpreted by the client.

### 5.7 Data Plane Examples by Runtime

The following are examples of what `data` looks like for different agent runtimes. These are NOT part of the boxlit protocol spec — they are agent-specific.

#### pi-mono agent

```jsonl
{"data": {"type": "agent_start"}}
{"data": {"type": "message_update", "message": {...}, "assistantMessageEvent": {"type": "text_delta", "delta": "Hello"}}}
{"data": {"type": "tool_execution_start", "toolCallId": "call_1", "toolName": "bash", "args": {"command": "npm test"}}}
{"data": {"type": "tool_execution_end", "toolCallId": "call_1", "result": {...}, "isError": false}}
{"data": {"type": "agent_end", "messages": [...]}}
```

#### OpenClaw agent

```jsonl
{"data": {"method": "agent.chat.delta", "content": "Hello"}}
{"data": {"method": "agent.tool.start", "tool": "web_search", "params": {...}}}
{"data": {"method": "agent.tool.result", "tool": "web_search", "output": {...}}}
{"data": {"method": "agent.chat.done", "usage": {...}}}
```

#### Simple custom agent

```jsonl
{"data": {"text": "Hello, how can I help?"}}
{"data": {"text": " Let me think...", "streaming": true}}
{"data": {"done": true}}
```

#### Raw JSONL (any structure)

```jsonl
{"data": {"foo": "bar", "nested": {"anything": [1,2,3]}}}
```

All of these flow through the same `channel.data` message type. The relay treats them identically.

### 5.8 Client-Side Runtime Interpreters

Since the relay doesn't interpret agent events, the **client** needs a runtime interpreter for each agent type it wants to render nicely.

```
Client receives channel.data
    │
    ├─ runtime == "pi-mono"     → PiMonoInterpreter
    ├─ runtime == "openclaw"    → OpenClawInterpreter
    ├─ runtime == "custom"      → GenericJSONInterpreter
    └─ runtime == unknown       → RawJSONLViewer (fallback)
```

The client knows the runtime from `agent.resolve.result`. A minimal client can just show raw JSONL for any agent — no interpreter needed. Rich clients add interpreters for better UX.

```swift
// iOS example
protocol AgentInterpreter {
    func interpret(_ data: [String: Any]) -> ChatEvent
}

class PiMonoInterpreter: AgentInterpreter { ... }
class OpenClawInterpreter: AgentInterpreter { ... }
class RawJSONLInterpreter: AgentInterpreter { ... }  // fallback
```

## 6. Authentication & Security

### 6.1 Agent Authentication

Agents authenticate to the relay using an **agent key** — a long-lived secret issued when the agent is registered.

```
Authorization: Bearer bxl_agent_xxxxxxxxxxxx
```

Agent keys can be rotated without disrupting active channels.

### 6.2 Client Authentication

Clients authenticate using **client tokens** — short-lived tokens obtained via:

1. **API key** — For programmatic access
2. **OAuth** — For end-user apps (iOS client)
3. **Pairing code** — For first-time device setup

### 6.3 Channel Authorization

Not every client can talk to every agent. The agent owner configures access:

```json
{
  "access": "private",
  "allowed_clients": ["bob@boxlit.io", "carol@boxlit.io"],
  "require_approval": false
}
```

Access modes:

| Mode | Behavior |
|---|---|
| `public` | Any authenticated client can open a channel |
| `private` | Only allowed clients can connect |
| `approval` | Client requests access, owner approves |

### 6.4 Transport Security

- All connections use TLS (wss://)
- Agent identity verified by agent key
- Optional end-to-end encryption for channel messages (future)

## 7. Agent SDK (Connector)

Agents don't need an "adapter" that translates events. Since the data plane is opaque JSONL, agents just need a thin **connector** that handles the control plane (register, heartbeat, channel lifecycle) and pipes their native events straight through.

```
┌──────────────┐     ┌──────────────────┐     ┌──────────────┐
│  Agent Core  │────→│  boxlit connector │────→│ boxlit relay  │
│  (any runtime│     │                  │     │              │
│   any events)│     │ control plane    │     │ forwards     │
│              │     │ + pipe raw JSON  │     │ opaque data  │
└──────────────┘     └──────────────────┘     └──────────────┘
```

The connector does NOT translate events. It wraps them in `channel.data` and sends them through.

### 7.1 Connector SDK

The connector SDK handles only the control plane:

- WebSocket connection to relay with auto-reconnect
- Registration and heartbeat
- Channel lifecycle (open/close)
- Wrapping agent-native events into `channel.data` envelope

The agent's own events pass through **unchanged**.

Example: pi-mono connector

```typescript
import { BoxlitConnector } from "@boxlit/agent-sdk";
import { createPiAgent } from "@mariozechner/pi-agent";

const connector = new BoxlitConnector({
  relay: "wss://relay.boxlit.io",
  agentKey: "bxl_agent_xxxx",
  agentId: "channel://alice@relay.boxlit.io/coder",
  runtime: "pi-mono",
  capabilities: ["chat", "code", "tool-use", "streaming"],
});

connector.onChannel(async (channel) => {
  const agent = createPiAgent({ model: "claude-sonnet-4-6" });

  channel.onMessage(async (msg) => {
    const stream = agent.prompt(msg.data.content);
    for await (const event of stream) {
      // Pass pi-mono events through AS-IS — no translation
      channel.send(event);
    }
  });
});

connector.connect();
```

Example: minimal custom agent (no framework needed)

```typescript
import { BoxlitConnector } from "@boxlit/agent-sdk";

const connector = new BoxlitConnector({
  relay: "wss://relay.boxlit.io",
  agentKey: "bxl_agent_xxxx",
  agentId: "channel://alice@relay.boxlit.io/echo",
  runtime: "custom",
  capabilities: ["chat"],
});

connector.onChannel(async (channel) => {
  channel.onMessage(async (msg) => {
    // Send any JSON you want — the relay doesn't care
    channel.send({ echo: msg.data, timestamp: Date.now() });
  });
});

connector.connect();
```

## 8. Relay Implementation

### 8.1 Why Rust

The relay is a long-lived, connection-dense service. Every agent and every client holds a persistent WebSocket. This is exactly where Go's GC causes problems — Discord proved this when they migrated their Read States service from Go to Rust, eliminating latency spikes and gaining 4x performance.

The relay logic is simple (route opaque JSON), so Rust's slower dev speed is not a significant cost. The payoff — zero GC pauses, ~4KB memory per connection, single binary deployment — is worth it.

### 8.2 Tech Stack

- **Language**: Rust
- **Async runtime**: tokio
- **HTTP/WebSocket**: axum + tokio-tungstenite
- **JSON**: serde + serde_json
- **Concurrent state**: dashmap
- **Storage**: SQLite via rusqlite (single-node) or PostgreSQL via sqlx (multi-node)
- **Config**: toml + clap (CLI)

### 8.3 Components

```
relay/
├── Cargo.toml
├── src/
│   ├── main.rs              # Entrypoint, CLI, config loading
│   ├── server.rs            # axum router, WebSocket upgrade
│   ├── registry/
│   │   ├── mod.rs
│   │   ├── agent_store.rs   # Agent registration & lookup
│   │   └── session_store.rs # Session persistence
│   ├── router/
│   │   ├── mod.rs
│   │   ├── channel.rs       # Channel lifecycle management
│   │   └── message.rs       # Message routing agent↔client (opaque forwarding)
│   ├── auth/
│   │   ├── mod.rs
│   │   ├── agent_auth.rs    # Agent key verification
│   │   ├── client_auth.rs   # Client token verification
│   │   └── access.rs        # Channel authorization
│   └── health/
│       ├── mod.rs
│       ├── heartbeat.rs     # Agent liveness tracking
│       └── metrics.rs       # Relay metrics & monitoring
```

### 8.3 Scaling

**Single relay** handles the common case. For scale:

```
                    ┌─────────┐
                    │  Load   │
                    │Balancer │
                    └────┬────┘
                 ┌───────┼───────┐
                 ▼       ▼       ▼
            ┌────────┐┌────────┐┌────────┐
            │Relay 1 ││Relay 2 ││Relay 3 │
            └───┬────┘└───┬────┘└───┬────┘
                └─────────┼─────────┘
                          ▼
                    ┌──────────┐
                    │ Shared   │
                    │ State    │
                    │(Redis/PG)│
                    └──────────┘
```

Sticky sessions by agent ID ensure a client reaches the relay node where the agent's WebSocket is connected.

## 9. Client SDK

### 9.1 Swift (iOS)

```swift
import BoxlitClient

let client = BoxlitClient(
    relay: "wss://relay.boxlit.io",
    token: "bxl_client_xxxx"
)

// Discover agents
let agents = try await client.discover(owner: "alice")
// → [Agent(id: "channel://alice@relay.boxlit.io/coder", runtime: "pi-mono", ...)]

// Open channel
let channel = try await client.open(
    agentId: "channel://alice@relay.boxlit.io/coder"
)

// Get the right interpreter for this agent's runtime
let interpreter = InterpreterRegistry.get(channel.runtime)
// → PiMonoInterpreter (or RawJSONLInterpreter as fallback)

// Send message and receive opaque JSONL events
channel.send(["content": "Fix the auth bug"])
for try await jsonEvent in channel.events {
    // jsonEvent is raw [String: Any] — agent-specific
    let rendered = interpreter.render(jsonEvent)
    display(rendered)
}
```

### 9.2 TypeScript (Web/Node)

```typescript
import { BoxlitClient } from "@boxlit/client-sdk";

const client = new BoxlitClient({
  relay: "wss://relay.boxlit.io",
  token: "bxl_client_xxxx",
});

const channel = await client.open("channel://alice@relay.boxlit.io/coder");

// channel.runtime tells you what kind of agent this is
// Events are opaque JSON — client interprets them based on runtime
for await (const event of channel.send({ content: "Fix the auth bug" })) {
  // event.data is raw JSON from the agent, any structure
  console.log(JSON.stringify(event.data));
}
```

## 10. Federation (Future)

Phase 1 (now): Single relay, all agents and clients connect to one relay.

Phase 2 (future): Federated relays, like Matrix homeservers.

```
channel://alice@relay-a.example.com/coder
                    ↕ federation
channel://bob@relay-b.example.com/analyst
```

Relay A and Relay B can discover each other via:

1. DNS `.well-known/boxlit-channel/relay`
2. Direct relay-to-relay WebSocket

This enables cross-organization agent communication without centralization.

## 11. Comparison

| | Matrix | XMPP | boxlit channel |
|---|---|---|---|
| **Designed for** | Human IM | Human IM | Agent communication |
| **Message format** | JSON events | XML stanzas | Agent-agnostic opaque JSONL |
| **Streaming** | Not native | Not native | First-class (token-level) |
| **Tool execution** | N/A | N/A | First-class lifecycle events |
| **NAT traversal** | Requires public homeserver | Requires public server | Built-in (outbound WS to relay) |
| **Discovery** | DNS + .well-known | DNS SRV | Relay registry + .well-known |
| **Federation** | Yes | Yes | Planned |
| **Cost tracking** | N/A | N/A | Native usage events |
| **Capability negotiation** | Limited | XEPs | Native registration |

## 12. Milestones

### M1: Protocol Spec + Relay MVP

- [ ] Finalize protocol spec as JSON Schema (language-neutral)
- [ ] Implement relay server in Rust (axum + tokio + tungstenite)
- [ ] Implement agent connector SDK (TypeScript)
- [ ] Implement client SDK (TypeScript)
- [ ] End-to-end demo: agent ↔ relay ↔ CLI client

### M2: iOS Client

- [ ] Swift client SDK (BoxlitClient via SPM)
- [ ] SwiftUI chat interface with streaming JSONL
- [ ] Agent discovery / browse
- [ ] Runtime interpreter system (pi-mono, OpenClaw, raw JSONL fallback)
- [ ] Multi-agent support
- [ ] Session history

### M3: Connectors

- [ ] pi-mono connector (TypeScript)
- [ ] OpenClaw connector (TypeScript)
- [ ] Generic HTTP connector
- [ ] Connector development guide

### M4: Federation

- [ ] Relay-to-relay discovery
- [ ] Cross-relay channel routing
- [ ] DNS .well-known support

## 13. Project Structure

```
boxlit-io/channel/
│
├── protocol/                    # Language-neutral protocol definition
│   └── schemas/                 # JSON Schema files for control plane messages
│       ├── agent.register.json
│       ├── agent.resolve.json
│       ├── channel.open.json
│       ├── channel.data.json    # Opaque — schema just says "any JSON"
│       └── ...
│
├── relay/                       # Rust — the relay server
│   ├── Cargo.toml
│   └── src/
│       ├── main.rs
│       ├── server.rs
│       ├── registry/
│       ├── router/
│       ├── auth/
│       └── health/
│
├── sdk/
│   ├── agent-sdk/               # TypeScript — agent connector
│   │   ├── package.json
│   │   └── src/
│   │       ├── connector.ts     # WebSocket + control plane
│   │       ├── channel.ts       # Channel handle (send/receive opaque JSON)
│   │       └── index.ts
│   │
│   ├── client-sdk-ts/           # TypeScript — client SDK
│   │   ├── package.json
│   │   └── src/
│   │       ├── client.ts        # Connect, resolve, open channel
│   │       ├── channel.ts       # Channel handle (send/receive opaque JSON)
│   │       └── index.ts
│   │
│   └── client-sdk-swift/        # Swift — iOS client SDK (SPM)
│       ├── Package.swift
│       └── Sources/
│           └── BoxlitClient/
│               ├── BoxlitClient.swift
│               ├── Channel.swift
│               └── Interpreter.swift  # Runtime interpreter protocol
│
├── interpreters/                # Client-side runtime interpreters
│   ├── pi-mono/                 # Renders pi-mono events
│   ├── openclaw/                # Renders OpenClaw events
│   └── raw-jsonl/               # Fallback: show raw JSON
│
└── SYSTEMDESIGN.md
```
