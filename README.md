<h1 align="center">EchoChamber</h1>

<p align="center">
  <b>Bring a startup question to a roundtable of AI expert personas.</b><br/>
  <sub>A voice-roundtable prototype with a key-free mock server on the default branch.</sub>
</p>

<p align="center">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&amp;logo=typescript&amp;logoColor=white"/>
  <img alt="Node.js 20 or later" src="https://img.shields.io/badge/Node.js-20%2B-2D7044?style=flat-square&amp;logo=nodedotjs&amp;logoColor=white"/>
  <img alt="Express" src="https://img.shields.io/badge/HTTP-Express-252539?style=flat-square&amp;logo=express"/>
  <img alt="WebSockets via ws" src="https://img.shields.io/badge/WebSocket-ws-7050AE?style=flat-square"/>
</p>

<p align="center">
  <img src="docs/assets/hero.svg" alt="Animated illustration of a human seat surrounded by expert personas at a roundtable" width="900"/><br/>
  <sub>Illustration of the roundtable concept, not app footage.</sub>
</p>

<p align="center">
  <a href="#pipeline-at-a-glance">Pipeline</a> ·
  <a href="#demo">Demo</a> ·
  <a href="#quick-start">Quick start</a>
</p>

---

## The problem

A startup decision can look different from a product, growth, or engineering perspective. EchoChamber explores how to bring those perspectives into one voice roundtable by modeling them as AI expert personas. The default branch (`scaffold/foundation`) provides the expert roster, shared message contracts, and a key-free backend that returns a scripted reply over WebSocket; the full debate loop and real-provider calls are not implemented on this branch.

## Pipeline at a glance

```mermaid
flowchart LR
    R["Expert roster JSON"] -->|"GET /api/experts"| C["Client"]
    C -->|"user_utterance via /ws"| S["Express + ws<br/>Server scaffold"]
    S -->|"Text or mock transcription"| M["Mock adapter<br/>Scripted advisor reply"]
    M --> T["Speaker state + transcript"]
    T --> C
```

| Component | Role on this branch |
| --- | --- |
| **Roster** | [Persona data](data/personas/roster.json) backs the expert-list endpoint. |
| **Transport** | The [server entry point](apps/server/src/index.ts) serves the roster over HTTP and handles the placeholder WebSocket exchange. [REST routes](packages/shared/src/rest.ts) and [WebSocket messages](packages/shared/src/ws.ts) define the shared contracts. |
| **Voice** | The [voice adapters](packages/voice/src/index.ts) provide mock generation, transcription, and synthesis. The socket handler emits transcript and speaker state, not synthesized audio. |
| **Grounding & indexing** | The [grounding](packages/grounding/src/index.ts) and [DeepWiki](packages/deepwiki/src/index.ts) packages provide mock implementations; they do not participate in the socket reply shown above. |

## Demo

<p align="center">
  <img src="docs/assets/mock-room.webp" alt="EchoChamber mock pricing room with expert seats, transcript, and insight cards" width="900"/><br/>
  <sub>Local capture of the <a href="https://github.com/Zakee47/EchoChamber/tree/2c37dd400851665f29889c180a2757eb18d8fbe3/apps/web">Next.js frontend on the separate <code>main</code> branch</a> in browser mock mode. The discussion is simulated, not a live expert session.</sub>
</p>

## Quick start

**Prerequisites:** Node.js 20 or later and npm. The mock backend does not require API keys.

```bash
git clone https://github.com/Zakee47/EchoChamber.git
cd EchoChamber
npm ci
npm run typecheck
ECHO_ADAPTER_MODE=mock npm run dev:server
```

In a second terminal, smoke-check the server and roster:

```bash
curl -fsS http://localhost:8787/health
curl -fsS http://localhost:8787/api/experts
```

The [root scripts](package.json) compile and type-check the shared adapter packages. The health endpoint returns `{"ok":true,"mode":"mock"}`. On the default branch, `dev:web` is a placeholder; see the [frontend build notes](apps/web/BUILD.md) and [adapter configuration reference](.env.example).
