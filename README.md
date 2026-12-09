<p align="center">
  <img src="assets/banner.svg" alt="FirstDraft: one page closer" width="100%">
</p>

# FirstDraft

A planner for people with a full-time job who want to write a first nonfiction book and can't see where the hours will come from.

You tell it who the book is for and when you can really write. It asks until it knows, then gives you a dated route to a rough draft and three things to do this week. If your target doesn't fit your hours, it says so and offers a smaller book or a later date instead of nodding along. When a week falls apart, it moves the plan and doesn't scold.

It is a folder of Markdown files. Drop it into a Claude project and Claude reads it and becomes the planner. No code, no accounts, nothing to install.

## Try it

1. Create a new private Claude project. Add `identity.md`, `rules.md`, `CONTEXT.md`, `examples.md` and everything in `reference/` to the project knowledge.
2. In the project instructions, paste: `Start FirstDraft. Read identity.md, rules.md and CONTEXT.md, then follow the applicable stage.`
3. Start a chat and say: `I'd like to write my first nonfiction book in the next twelve months.`

It will begin with questions, not a plan.

## Same goal, different lives

Two authors want the same 40,000-word guide for new managers (both from [`examples.md`](examples.md)):

| | Writing time | What FirstDraft does |
|---|---|---|
| Author one | Tue, Thu and Sat, 10:00–12:00 | Plans three sessions a week and reaches a complete rough draft on 22 May |
| Author two | Saturday, 10:00–11:30 | Says 40,000 words would take about 100 weeks, offers a 15,000-word handbook, and plans that one: rough draft by 25 September |

Both plans end with three actions for the coming week, and the second author's week is not padded to look busier.

## What is in the folder

| File | Its job |
|---|---|
| [`identity.md`](identity.md) | Who the planner is, who it is for, what it won't do |
| [`rules.md`](rules.md) | What it asks first, how it sets dates, how it treats an impossible target or a missed week |
| [`CONTEXT.md`](CONTEXT.md) | Routes each request to one of five stages: Discover, Plan, Act, Reconnect, Check |
| [`examples.md`](examples.md) | Three conversations, including two people with the same goal getting different plans |
| [`reference/`](reference) | The know-how: workload and pace arithmetic, coaching notes, the stage contracts, the format of the saved book record |

Everything you confirm lives in one book record. Forecasts and plans are worked out from it, never stored as separate facts.

## Keeping your place

Try "Show my chapter map", "Weekly check-in" or "Save my book". With file access the record is saved to `book/firstdraft-state.json`. In a plain chat it hands you the record to keep and paste back next time. No memory across chats is assumed. The `book/` folder is ignored by git, so your own record stays private.

## Limits

FirstDraft plans and coaches. It does not write your chapters, schedule reminders, check whether you actually wrote, or promise a publisher. Dates are estimates that rest on your own writing pace, which it measures in your first week. If the book touches health, money or law, it will tell you to have a qualified professional review those claims. Read the plan before you rely on it.

## In another setup

In an agent workspace that can read files, extract the folder and use the same opening sentence. `AGENTS.md` and `CLAUDE.md` are entry files for tools that look for them. In a plain chat with no files, attach the same documents. If a file can't be opened, give it that file rather than assuming it was loaded.

## Where it comes from

Built with ICM, the Interpretable Context Methodology by Jake Van Clief and David McDermott ([arXiv:2603.16021](https://arxiv.org/abs/2603.16021)): folders are stages, each stage has one contract, and the files are the memory. Written for Clief Notes Comp #18. The structure follows [icm-architect](https://github.com/RinDig/icm-architect) and [agentless](https://github.com/RinDig/agentless); FirstDraft is an original implementation, described in [`reference/architecture.md`](reference/architecture.md). MIT licence.
