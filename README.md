# Interactive product demo platform

A tool for making interactive product demos. You capture a real flow through a web app, edit it into clickable steps with callouts, and share a link that other people walk through themselves. Built for sales, onboarding, and marketing teams, and built multi-tenant from the first migration so it can host many customers.

> The source is private. This is a writeup of how it works and the decisions behind it.

## The problem

Showing software to a prospect usually means booking a live call or sending a video nobody scrubs through. An interactive demo sits in between: a real product flow, captured once, that anyone can click through at their own pace. This captures that flow from a browser, turns it into a guided walkthrough you can edit, and hosts it behind a share link, with each workspace's demos isolated from every other's.

## Architecture

```mermaid
flowchart TB
    EXT[Chrome extension<br/>capture] --> API
    CREATOR[Creator app<br/>React editor] --> API

    subgraph api [Fastify modular monolith]
        MODS[Modules: identity, workspaces,<br/>capture, editor, sharing,<br/>viewer, analytics, ai, library]
        WW[withWorkspace<br/>sets app.workspace_id]
        PR[withPublicRead<br/>sets app.public_read]
    end

    DB[(PostgreSQL<br/>row-level security)]
    STORE[Storage abstraction<br/>local or S3]
    AIP[LLM: Groq / Anthropic / OpenAI / mock]
    TTS[TTS: Kokoro / KittenTTS / mock]

    MODS --> WW --> DB
    MODS --> STORE
    MODS --> AIP
    MODS --> TTS

    PUBLISH[Publish: draft graph -> derived payload] --> STORE
    VIEWER[Viewer app<br/>public, unauthenticated] --> PR --> DB
    VIEWER -->|reads cached payload| STORE
    VIEWER -->|append-only events| API
```

The creator app and a capture extension talk to a Fastify API split into feature modules. Every request that touches tenant content goes through a helper that opens a transaction and sets the workspace id, so Postgres row-level security filters the data. Publishing turns the editable draft into a cached payload in storage that the separate, public viewer app serves. AI captioning and text-to-speech narration both sit behind provider interfaces.

## Engineering decisions

**Tenant isolation is two layers, never one.** Multi-tenant content cannot leak across workspaces, and I did not want that guarantee to rest on remembering to filter every query. Postgres row-level security is the primary wall, keyed on an `app.workspace_id` that a `withWorkspace` helper sets inside a transaction, and every content query is required to go through that helper. So there are two independent things that both have to fail for a leak to happen: the app-layer scope and the database policy. The cost is that each query pays for a transaction and a `set_config`, and there is a helper you must not bypass. This is the exact backstop an earlier project of mine lacked, and building it here is what taught me the difference.

**The public viewer has its own access mode and cannot read content tables.** The viewer is unauthenticated and gets far more traffic than the creator, and it needs to read a shared demo without a workspace and without opening a hole into tenant data. Rather than bypass RLS, there is a `withPublicRead` mode that sets `app.public_read` and a select-only policy on exactly two tables, share links and published versions. Content tables stay unreadable on that path even though it is public. The tradeoff is a second access mode to reason about instead of one, which is worth it to keep the public path provably narrow.

**The editor is a graph, not a list.** Real demos branch: a viewer picks a path and the demo follows it. If steps were a linear array, branching would be a painful retrofit later. So steps are nodes and transitions are edges, and a plain linear demo is just a graph where every step has one outgoing edge. This is more to model up front and there is no ordering assumption anywhere, which is the price of never having to rewrite the core when branching is needed.

**Captured artifacts are immutable and content-addressed.** A published demo should not change under someone's feet, and re-capturing a step should not corrupt older versions that still point at the old capture. Each capture writes an immutable, content-addressed artifact row, and re-capturing creates a new artifact that the step re-points to, keeping lineage. Uploading identical bytes returns the existing artifact instead of duplicating. The tradeoff is that storage is not deduplicated away and old artifacts stick around, in exchange for stable published demos and cheap, safe re-capture.

**The published payload is a derived cache, not the source of truth.** The viewer wants one fast, self-contained blob, but that blob must never become data you cannot rebuild. The normalized draft graph is canonical; publishing derives a cached JSON payload, keyed by an edit-surviving stable key, and writes it through the storage abstraction. If the cache is lost it can be regenerated from the relational graph. The cost is a rebuild step and keeping the cache in sync on publish, in exchange for a clean line between the data you edit and the data you serve.

## Stack

- TypeScript throughout, in a pnpm monorepo
- Fastify API, Drizzle ORM with drizzle-kit migrations, Zod validation
- PostgreSQL with row-level security
- React and Vite for the creator and viewer apps, Tailwind
- A Chrome extension (Manifest V3) for capture
- LLM behind an interface: Groq, Anthropic, OpenAI, plus an offline mock
- Text to speech behind an interface: Kokoro-82M and KittenTTS via a Python sidecar, plus a mock
- Storage abstraction over local disk or S3-compatible object storage

## What is weak, and what I would change

- **Some paths still assume a single instance.** Rate limiting is in-memory and media is served from the app in dev. Production needs a shared rate-limit store and signed object-storage or CDN URLs for media, which the storage abstraction leaves room for but does not yet do.
- **Publishing is inline.** Deriving the viewer payload happens in the request. That is fine at current sizes, but a heavy publish should go to a background job. The architecture leaves room for a queue, there just is not one yet.
- **Test coverage is uneven.** There is an end-to-end test on the API, but the editor's graph operations (add, reorder, branch, delete) deserve far more direct testing than they have.
- **Observability is just request logging.** No metrics or tracing, so diagnosing a slow publish or a viewer issue means reading logs.

## Screenshots

Capture these three, save them under `screenshots/` with these names:

- `screenshots/editor.png` — the editor with a captured step on the canvas and a callout being edited.
- `screenshots/steps.png` — the steps rail or graph view showing several steps and the flow between them.
- `screenshots/viewer.png` — the public viewer: a shared demo as an end user sees it, mid-walkthrough with the spotlight on an element.

<!--
![Editor](screenshots/editor.png)
![Steps](screenshots/steps.png)
![Viewer](screenshots/viewer.png)
-->
