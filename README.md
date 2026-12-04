# AG-UI, explained by example

An interactive page that explains the AG-UI protocol (Agent-User Interaction
Protocol, 1.0) intuitively — by showing it work.

**This demo is a SIMULATION, not a live agent.** Every event is scripted in
the page. The shape of the conversation — chat, typed event stream, rendered
surface — is the real one.

## How it works

The page has three panels, side by side on desktop (stacked on mobile):

| Panel | What it is | In the real protocol |
| --- | --- | --- |
| **Chat** | You ask for a chart, a dashboard, or the calculator | Your message is the `RunAgentInput`: conversation, frontend tools, shared state, context — sent in one request |
| **Event stream** | A log of typed events with timestamps and JSON payloads | The agent streams typed events back over HTTP + SSE or Protobuf |
| **Rendered surface** | The chart, dashboard, or working calculator the events produce | Generative UI — drawn from the client's own pre-built component catalog. The agent sends data, not code |

## The three scenarios

1. **Chart** — weekly sales for the fictional shop "Maple Table Kitchen"
   (Mon 820, Tue 950, Wed 780, Thu 1100, Fri 1450, Sat 1680, Sun 1240 USD).
   All numbers are fictional sample data.
2. **Dashboard** — three metric cards (today's sales $1,680, orders this week
   342, repeat customers 38%) + a donut chart (Dine-in 45%, Takeout 32%,
   Delivery 23%) + the weekly bar chart, all arriving from one `STATE_DELTA`.
3. **Calculator** — a working calculator (digits, + − × ÷, %, AC, =).
   Every completed calculation sends a `STATE_DELTA` with the display value.
   AC clears and logs a `STATE_DELTA` too.

Click a chip, or type "chart", "dashboard", or "calculator" in the chat.
`TEXT_MESSAGE_CONTENT` streams chunk by chunk; events arrive with short
delays (300–500 ms) so it feels like streaming. The **Replay** button re-runs
the last scenario. The EN/KO toggle in the top corner translates all body
copy instantly (Korean in Gowun Batang); code, numbers, and component names
stay unchanged.

## How to open it

No build step, no server needed. Just open `index.html` in a browser, or
visit the GitHub Pages URL (once Pages is enabled for this repo):

https://jeonck.github.io/ag-ui-examples/

## Simulated vs real

| In this demo | In the real protocol |
| --- | --- |
| Events are scripted in the page, with fixed delays | Events stream from a live agent server over HTTP + SSE or Protobuf |
| Numbers are baked-in fictional sample data | Data comes from tools the agent calls during the run (`query_data` here stands in for a real tool) |
| The surface renders from a `STATE_DELTA` the page invents | The surface renders from a `STATE_DELTA` the agent sends (JSON Patch, RFC 6902) |
| The calculator's `STATE_DELTA` is emitted by the page itself | The calculator's state syncs the same way — the agent and the app share state |
| No network calls at all (except Google Fonts) | The app sends one `RunAgentInput` and receives the event stream |

## Event glossary

The AG-UI 1.0 spec defines 31 event types in eight families. Only the run
lifecycle is required; the rest are optional.

- **Runs and steps (REQUIRED)** — `RUN_STARTED`, `RUN_FINISHED`, `RUN_ERROR`,
  `STEP_STARTED`. Every run starts with `RUN_STARTED` and ends with
  `RUN_FINISHED` or `RUN_ERROR`.
- **Text messages** — `TEXT_MESSAGE_START`, `TEXT_MESSAGE_CONTENT`,
  `TEXT_MESSAGE_END`. The assistant's reply, streamed token by token.
- **Tool calls** — `TOOL_CALL_START`, `TOOL_CALL_ARGS`, `TOOL_CALL_RESULT`,
  `TOOL_CALL_END`. The agent using a tool, with streamed arguments and results.
- **State** — `STATE_SNAPSHOT`, `STATE_DELTA` (JSON Patch, RFC 6902),
  `MESSAGES_SNAPSHOT`. Shared state between agent and app.
- **Reasoning** — `REASONING_START`, `REASONING_MESSAGE`,
  `REASONING_ENCRYPTED_VALUE`. The agent's thinking, visible or encrypted.
- **Activity** — `ACTIVITY_SNAPSHOT`, `ACTIVITY_DELTA`. Progress indicators
  while the agent works.
- **Subagents** — `SUBAGENT_STARTED`, `SUBAGENT_FINISHED`, `SUBAGENT_ERROR`.
  Nested delegation to another agent.
- **Custom** — `CUSTOM`. An extension point for events outside the standard set.

The demo shows, per scenario: `RUN_STARTED` → `TEXT_MESSAGE_START` →
`TEXT_MESSAGE_CONTENT` (streamed) → `TEXT_MESSAGE_END` → `TOOL_CALL_START`
→ `TOOL_CALL_ARGS` → `TOOL_CALL_END` → `STATE_DELTA` → `RUN_FINISHED`.
The calculator additionally emits a `STATE_DELTA` for every completed
calculation and for AC.

## The protocol in one paragraph

AG-UI 1.0 (spec frozen) standardizes the connection between an AI agent and
the user screen as a single event stream: the app sends one `RunAgentInput`
and the agent streams typed events back. The 8 building blocks are streaming
chat, Generative UI, shared state, frontend tools, Human in the loop,
Reasoning, Subagents, and multimodal. MCP connects the agent to tools, A2A
connects agents to each other, and AG-UI connects the agent to the user
screen. 11 frameworks ship with demos, 22 including additional support.

## Run the REAL AG-UI

This page simulates the protocol. To run it for real:

```bash
npx create-ag-ui-app@latest
```

That scaffolds a CopilotKit (Next.js) app or a terminal client. The
no-API-key path: a Python FastAPI endpoint plus a TypeScript `HttpAgent`
streams "Hello from AG-UI!" — needs Python 3.9+ and Node.js 20+.
Try the live demo at https://dojo.ag-ui.com (the `beautiful-chat` demo shows
a chat rendering a sales dashboard, charts, and a task-manager app inline).

## Sources

- Protocol: https://github.com/ag-ui-protocol/ag-ui
- Live demo: https://dojo.ag-ui.com (beautiful-chat)
- The post this series is built from: @think.5x on Threads, Dec 3, 2026
  (AG-UI 1.0 frozen; 22,487 stars, +883 that week, as of that post)

## 빠른 시작 (Korean)

1. `index.html`을 브라우저로 열면 바로 실행됩니다. 서버나 빌드가 필요 없습니다.
2. 상단 칩 3개 중 하나를 누르세요 — 차트, 대시보드, 계산기.
   왼쪽 채팅에 질문이, 가운데에 이벤트 스트림이, 오른쪽에 렌더링된 화면이
   나타납니다. `Replay` 버튼으로 다시 재생할 수 있습니다.
3. 계산기는 실제로 동작합니다. `=`를 누를 때마다 표시값이 `STATE_DELTA`
   이벤트로 로그에 남습니다.
4. 우상단 EN/KO 토글을 누르면 본문 전체가 한국어로 바뀝니다
   (코드·숫자·컴포넌트 이름은 그대로).
5. **이 페이지는 시뮬레이션입니다.** 라이브 에이전트가 아니고, 모든 가게
   데이터는 가상의 샘플입니다. 실제 AG-UI를 돌리려면 위 "Run the REAL AG-UI"
   절을 보세요.
