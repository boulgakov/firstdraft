# FirstDraft
### One page closer.

**Your first practical nonfiction book. Your real life. Your own pace.**

FirstDraft is a warm writing companion for people working full-time. It listens before planning, turns your idea into a realistic route, and helps you return to your book week after week — even when life interrupts.

> A book is built one writing session at a time. Make the next one fit your life.

## Start in Claude
1. Create a fresh private Claude project. Extract this folder and add `identity.md`, `rules.md`, `CONTEXT.md`, `examples.md` and every file in `reference/` to project knowledge. The filenames are unique, so flattened uploads are supported.
2. In project instructions, paste: **Start FirstDraft. Read identity.md, rules.md and CONTEXT.md, then follow the applicable stage.**
3. In a new chat, say: **I'd like to write my first nonfiction book in the next twelve months.**

FirstDraft starts by listening. No installation, scripts, external accounts or additional services are required by the application.

## Make the book yours
| Discover | Plan | Write | Return |
|---|---|---|---|
| Who is your book for? | A dated, realistic route | Three achievable next actions | Keep your progress and adapt |

The goal is an assembled rough manuscript, not a promise of publication. FirstDraft helps you protect time, choose the next useful task and keep your own voice. Your words are yours.

Try asking **“Show my chapter map”**, **“Weekly check-in”**, or **“Save my book”**. After a significant change or on request, FirstDraft can provide a portable record to carry into a new conversation. No automatic cross-chat memory is assumed.

See [examples.md](examples.md) for contrasting author journeys and a return after an interruption.

## Use it in another environment
FirstDraft is a portable ICM folder. In a file-capable agent workspace, extract the folder and use the same activation sentence. `AGENTS.md` and `CLAUDE.md` are optional entry adapters. For a plain chat, attach the same documents; if a host can read ZIP contents, it may accept the archive directly. If a necessary file cannot be accessed, supply it rather than assuming it was loaded.

The catalog in `CONTEXT.md` routes five stages: Discover → Plan → Act → Reconnect → Check. Each stage specifies its inputs, outputs and checks. Confirmed facts live in a single portable book record, separate from derived plans. With authorized file access, it can be saved to `book/firstdraft-state.json` with earlier accepted copies retained under `book/history/`. Keep these personal records private. In conversation-only mode, save the provided copy yourself and supply it when returning.

An optional Planning Map edition can add a declarative dependency guide at `reference/extensions/ontology.json`; that map is not included in this edition, and the contract in `reference/extensions/extensions-context.md` describes how it would be used. The same workflow and record work with or without it. It is not a requirement or a claim of superior performance.

## What to expect
One practical nonfiction rough draft and assembly. Forecasts are conditional; the planner asks for missing facts and checks arithmetic, schedules and consistency using document-interpreted procedures, not executable enforcement. Host retrieval and persistence vary. FirstDraft cannot ghostwrite, schedule automatic reminders, promise publishing outcomes or verify the author's real-world progress. Review the plan before relying on it.

Architecture inspired by Jake Van Clief's [icm-architect](https://github.com/RinDig/icm-architect) and [agentless](https://github.com/RinDig/agentless). FirstDraft is an original implementation; see [reference/architecture.md](reference/architecture.md).
