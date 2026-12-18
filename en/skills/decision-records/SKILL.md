---
name: decision-records
description: Records technical decisions as ADRs (Architecture Decision Records) in docs/decisions, with context, options considered, decision, consequences and status, numbered and linked to each other. Use it when the user says "document this decision", "ADR", "why did we choose X", "let's keep a record of this", when technologies or approaches are compared in the conversation, or when a previous decision is being replaced.
---

# Architecture Decision Records (ADR)

An ADR answers, six months from now, the question "why is it built this way?". It's short, honest about costs and never deleted: if the decision changes, you write a new one that supersedes the old one.

## Language

Write everything you deliver (documents, headings, tables, chat messages) in the language the user writes to you in. If the user writes in Spanish, deliver in Spanish even though these instructions are in English. If the project already has documentation in another language, ask which one they prefer before mixing. The folder and file names suggested here are examples: if the project already has its own documentation folders, use those.

## Step 1: Find the record

- Look for an existing folder: `docs/decisions/`, `docs/adr/`, `adr/`, `doc/architecture/decisions/`. If it exists, respect its format and numbering.
- If it doesn't exist, create `docs/decisions/` with a `README.md` that serves as the index.

## Step 2: Gather the context

Take the information from the conversation and the code. If something essential is missing, ask in a single round:

- What problem or force requires a decision? (requirement, incident, cost, deadline)
- Which options were considered? At least two, including "do nothing" if it's real.
- What was chosen and who decided?

## Step 3: Write the ADR

File name: `NNNN-title-in-kebab-case.md` (for example `0007-use-postgresql-instead-of-mongodb.md`). The number is the next one available.

```markdown
# NNNN. Title phrased as a decision

- **Status:** Proposed | Accepted | Superseded by [NNNN](NNNN-....md) | Deprecated
- **Date:** YYYY-MM-DD
- **Deciders:** names or roles

## Context
What's going on, what constraints exist. Facts, not opinions. 1 to 3 paragraphs.

## Options considered
### Option A: ...
- Pros: ...
- Cons: ...
### Option B: ...

## Decision
"We chose X because ..." One clear sentence, then the main justification.

## Consequences
- Positive: ...
- Negative and accepted costs: ...
- What we'll need to watch: ...

## References
Links to issues, PRs, benchmarks, documentation.
```

Rules:

- The title is the decision, not the topic: "Use SQS queues for webhooks", not "Webhooks".
- Negative consequences are mandatory. A decision with no costs isn't credible.
- One page maximum. If you need more, the detail goes in a linked design document.

## Step 4: Keep the index and links up to date

- Add the line to the index `docs/decisions/README.md`: `| NNNN | Title | Status | Date |`.
- If the new decision supersedes another, edit the previous ADR only to change its status to "Superseded by NNNN". Don't delete its content.

## Step 5: Confirm

Show the user the title, the status and the file path. If you left it as "Proposed", remind them who should approve it.
