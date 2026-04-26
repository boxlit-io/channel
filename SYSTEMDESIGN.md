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

### 5.1 Transport

- **WebSocket** over TLS (wss://)
- Messages are JSON-encoded text frames
- Each message has a `type` field

### 5.2 Message Envelope

Every message follows this envelope:

```json
{
  "id": "msg_abc123",
  "type": "event.type.name",
  "timestamp": 1714100000000,
  "payload": { ... }
}
```

### 5.3 Agent → Relay Messages

#### Registration

```json
{
  "type": "agent.register",
  "payload": {
    "agent_id": "channel://alice@relay.boxlit.io/coder",
    "capabilities": ["chat", "code", "tool-use", "streaming"],
    "metadata": {
      "runtime": "pi-mono",
      "model": "claude-sonnet-4-6",
      "description": "A coding assistant"
    }
  }
}
```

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

#### Agent Events (relayed to client)

```json
{
  "type": "channel.event",
  "payload": {
    "channel_id": "ch_xyz",
    "event": { ... }
  }
}
```

### 5.4 Client → Relay Messages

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

#### Send Message

```json
{
  "type": "channel.message",
  "payload": {
    "channel_id": "ch_xyz",
    "message": {
      "role": "user",
      "content": "Fix the failing tests in auth.ts"
    }
  }
}
```

### 5.5 Agent Event Types (Channel Events)

These flow from agent → relay → client within an open channel.

#### Lifecycle Events

```json
{"event": "agent_start"}
{"event": "agent_end", "messages": [...]}
{"event": "turn_start"}
{"event": "turn_end", "message": {...}, "tool_results": [...]}
```

#### Streaming Events

```json
{"event": "message_start", "message": {"role": "assistant", ...}}
{"event": "message_delta", "delta": "I'll fix", "content_index": 0}
{"event": "message_end", "message": {"role": "assistant", ...}}
```

#### Tool Execution Events

```json
{"event": "tool_start", "tool_call_id": "tc_1", "tool_name": "bash", "args": {"command": "npm test"}}
{"event": "tool_update", "tool_call_id": "tc_1", "partial_result": "Running 42 tests..."}
{"event": "tool_end", "tool_call_id": "tc_1", "result": {...}, "is_error": false}
```

#### Usage Events

```json
{
  "event": "usage",
  "tokens": {"input": 1500, "output": 320, "cache_read": 800},
  "cost_usd": 0.0042,
  "model": "claude-sonnet-4-6"
}
```

### 5.6 Client Control Events

```json
{"type": "channel.steer", "payload": {"channel_id": "ch_xyz"}}
{"type": "channel.abort", "payload": {"channel_id": "ch_xyz"}}
{"type": "channel.close", "payload": {"channel_id": "ch_xyz"}}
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

## 7. Adapter Layer

Agents that already run OpenClaw, pi-mono, or other runtimes don't need to rewrite their core. A thin **adapter** bridges their native protocol to boxlit channel.

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  Agent Core  │────→│   Adapter    │────→│ boxlit relay  │
│  (OpenClaw/  │     │              │     │              │
│   pi-mono/   │     │ translates   │     │              │
│   custom)    │     │ native→boxlit│     │              │
└──────────────┘     └──────────────┘     └──────────────┘
```

### 7.1 Adapter SDK

The adapter SDK handles:

- WebSocket connection to relay with auto-reconnect
- Heartbeat management
- Channel lifecycle (open/close)
- Event translation (native events → boxlit events)

Example: pi-mono adapter

```typescript
import { BoxlitAgent } from "@boxlit/agent-sdk";
import { createPiAgent } from "@mariozechner/pi-agent";

const boxlit = new BoxlitAgent({
  relay: "wss://relay.boxlit.io",
  agentKey: "bxl_agent_xxxx",
  agentId: "channel://alice@relay.boxlit.io/coder",
  capabilities: ["chat", "code", "tool-use", "streaming"],
});

boxlit.onChannel(async (channel) => {
  const agent = createPiAgent({ model: "claude-sonnet-4-6" });

  channel.onMessage(async (msg) => {
    const stream = agent.prompt(msg.content);
    for await (const event of stream) {
      channel.emit(translatePiEvent(event));
    }
  });
});

boxlit.connect();
```

### 7.2 Supported Runtimes (Planned)

| Runtime | Adapter Status |
|---|---|
| pi-mono | Planned |
| OpenClaw | Planned |
| LangChain | Planned |
| Custom HTTP | Generic adapter available |
| Raw LLM API | Minimal adapter (~50 lines) |

## 8. Relay Implementation

### 8.1 Tech Stack

- **Runtime**: Node.js / Bun
- **WebSocket**: ws or Bun native WebSocket
- **Storage**: SQLite (single-node) or PostgreSQL (multi-node)
- **Cache**: In-memory (single-node) or Redis (multi-node)

### 8.2 Components

```
relay/
├── src/
│   ├── server.ts           # WebSocket server entrypoint
│   ├── registry/
│   │   ├── agent-store.ts  # Agent registration & lookup
│   │   └── session-store.ts # Session persistence
│   ├── router/
│   │   ├── channel.ts      # Channel lifecycle management
│   │   └── message.ts      # Message routing agent↔client
│   ├── auth/
│   │   ├── agent-auth.ts   # Agent key verification
│   │   ├── client-auth.ts  # Client token verification
│   │   └── access.ts       # Channel authorization
│   └── health/
│       ├── heartbeat.ts    # Agent liveness tracking
│       └── metrics.ts      # Relay metrics & monitoring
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

// Open channel
let channel = try await client.open(
    agentId: "channel://alice@relay.boxlit.io/coder"
)

// Send message and receive streaming events
let stream = try await channel.send("Fix the auth bug")
for try await event in stream {
    switch event {
    case .messageDelta(let delta):
        print(delta, terminator: "")
    case .toolStart(let name, let args):
        print("Running: \(name)")
    case .toolEnd(let result):
        print("Result: \(result)")
    case .agentEnd:
        print("\nDone.")
    }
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

for await (const event of channel.send("Fix the auth bug")) {
  if (event.event === "message_delta") process.stdout.write(event.delta);
  if (event.event === "agent_end") console.log("\nDone.");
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
| **Message format** | JSON events | XML stanzas | Typed agent events |
| **Streaming** | Not native | Not native | First-class (token-level) |
| **Tool execution** | N/A | N/A | First-class lifecycle events |
| **NAT traversal** | Requires public homeserver | Requires public server | Built-in (outbound WS to relay) |
| **Discovery** | DNS + .well-known | DNS SRV | Relay registry + .well-known |
| **Federation** | Yes | Yes | Planned |
| **Cost tracking** | N/A | N/A | Native usage events |
| **Capability negotiation** | Limited | XEPs | Native registration |

## 12. Milestones

### M1: Protocol Spec + Relay MVP

- [ ] Finalize protocol spec (message types, envelope format)
- [ ] Implement relay server (WebSocket, registry, router)
- [ ] Implement agent SDK (TypeScript)
- [ ] Implement client SDK (TypeScript)
- [ ] End-to-end demo: agent ↔ relay ↔ CLI client

### M2: iOS Client

- [ ] Swift client SDK
- [ ] SwiftUI chat interface with streaming
- [ ] Agent discovery / browse
- [ ] Multi-agent support
- [ ] Session history

### M3: Adapters

- [ ] pi-mono adapter
- [ ] OpenClaw adapter
- [ ] Generic HTTP adapter
- [ ] Adapter development guide

### M4: Federation

- [ ] Relay-to-relay discovery
- [ ] Cross-relay channel routing
- [ ] DNS .well-known support
