# Or’s Harness (working name)

Or’s Harness is a reusable agent runtime. The caller supplies instructions, a model, tools, and permissions. The design draws on the open-source Codex CLI architecture while defining its own runtime and memory behavior. [Codex CLI source at `rust-v0.173.0`](https://github.com/openai/codex/tree/rust-v0.173.0/codex-rs)

- `main` holds this initial plan.
- `python` is for building and reviewing the behavior step by step.
- `rust` is for the eventual production runtime.

## Live execution

A session spans multiple messages. A turn starts with user input and can make several model calls before it finishes.

```text
Input → Build context → Call model and stream reply
                          ├─ Final reply → Finish turn
                          └─ Tool call → Validate → Apply policy
                              → Run if allowed → Feed outcome back to model
```

Build context from the caller’s instructions, project guidance, recent chat history, available tools, and optional memory. Stream replies to the caller. Validate tool calls, apply allow, deny, or approval policy, and feed results, denials, or errors back into the same turn. Tool policy controls whether a handler can run. OS sandboxing independently controls what a running handler can access.

Save an inspectable chat history and record tool outcomes. Support steering during a turn, interruption, and resuming the session. Bound retries, reuse recorded results for completed actions, and resolve uncertain outcomes before retrying anything that may have taken effect. Summarize older turns when working context grows, while retaining the full saved chat.

## Shared memory

Start with one shared store. Generation and recall can each be enabled independently.

1. Eligible session startup can schedule a background pass over older, idle chats.
2. A model extracts reusable notes or returns nothing. The proposed SQLite store records per-chat notes, their summaries, and extraction progress.
3. Consolidation creates a readable `MEMORY.md` index and a short `memory_summary.md` on the first run, with references to source chats as notes become available. Later passes update the files when needed and skip unchanged valid inputs and outputs.
4. When recall is enabled, future sessions can read the short summary and look up relevant details and source chats through the index.

Whether recall and new notes should later be scoped per project or by theme across projects is open. [Memory scope issue #1](https://github.com/OrMullerHahitti/self-contained-harness/issues/1)

## Proposed Python layout

```text
ors_harness/
├── harness.py              # callable entry point
├── config.py               # model, tools, permissions, and memory settings
├── session.py              # chat lifecycle and resumption
├── turn.py                 # model and tool loop
├── events.py               # events emitted to the caller
├── context/
│   ├── instructions.py     # load project guidance
│   ├── build.py            # assemble model context
│   └── compact.py          # summarize older context
├── model/
│   ├── client.py           # model interface and adapter
│   └── events.py           # model stream events
├── tools/
│   ├── registry.py         # available tools and schemas
│   ├── policy.py           # allow, deny, and approval
│   └── execute.py          # validate calls and run handlers
├── storage/
│   ├── history.py          # chat and action records
│   └── notes.py            # per-chat notes and progress
└── memory/
    ├── startup.py          # schedule work and select eligible chats
    ├── extract.py          # extract per-chat notes
    ├── consolidate.py      # write the shared memory files
    └── recall.py           # load the summary and find relevant details
```

## Build and verify

Begin with a minimal Python agent that calls the harness and a CLI that runs the same example with an offline scripted model and one simple tool. Review the session and tool loop first, then interruption and recovery, context compaction, and the memory pass.

Use the same offline scenarios for Python and Rust. Cover the full turn and tool round trip, permission decisions, failure recovery and resume, compaction with the saved history intact, and memory creation, updates, skips, and recall. Benchmark harness overhead separately from time spent waiting for models and tools.
