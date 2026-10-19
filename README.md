# EuroVoyage HUB - Marble OS Edition
### An open, structured hub of **travel + learning** for my family — decomposed into 22 programs, wired into an auto-save graph, and aligned to real-life experiences. Produced for Roksana | Taifa | Tashrif.

> **Version:** `v2` · **Programs:** 22 · **Prerequisite Edges:** 1590+ · **Subjects:** 8 + Travel
> **Marker:** `787950.Fb8U9yav` · **Location:** Sanluri, Sardinia, Italy → Bangladesh

## See it
Every dot is a micro-topic my children will learn, colored by subject; height is age; each thread is a prerequisite. Every plane is a travel deal. Explore it interactively at **cocvghuj.github.io/trtt-motherbox-survival** — tap any deal to trace everything my family gains from it.

**Live Demo:** https://cocvghuj.github.io/trtt-motherbox-survival/
**Video:** curriculum-viz.gif - Everything a child learns

## What this is
Most travel blogs are just a flat list of affiliate links. This hub is a **connected graph of travel + learning**:

- **22 Travel Programs** — a single, bookable idea (e.g. *"Aviasales Flight to Rome"*, *"Booking.com Family Hotel"*), each with a plain-language description, mastery **evidence** criteria, a type (flight / hotel / tour / insurance / eSIM), a location + deal, and an approximate saving range.
- **1,590 Learning Dependencies** — from Marble OS Taxonomy: *"topic X depends on prerequisite Y"*, each edge tagged `hard`/`soft` and carrying a one-line **reason**. Integrated for Taifa & Tashrif.
- **Auto-Save Graph** — each micro-deal links to the AI ecosystem that powers it (ComfyUI, Ruflo, Orca, Headroom, AI-Memory, OpenCode).
- **Domain Clusters** — Family-friendly one-paragraph summaries per (destination, domain, age band).

### Subjects (from Marble + EuroVoyage)

| Subject | Topics | Travel Connection |
| --- | --- | --- |
| Science | 547 | Volcanoes in Sicily, Stars in Sardinia |
| Mathematics | 503 | Euro calculation, Flight time |
| English | 286 | Building sentences about trip |
| History | 90 | Colosseum, Roman Empire |
| Personal & Social | 88 | Family travel bonding |
| Life Skills | 37 | Packing, Booking, Safety |
| Computing | 21 | Auto-sync GitHub Actions |
| Learning to Learn | 18 | How Taifa learns to travel |

### Integrated Repos (285k+ Stars)

| Repo | Stars | Role |
| --- | --- | --- |
| ComfyUI | 122k | Auto poster gen |
| Ruflo | 76k | 60+ agent swarm |
| Headroom | 59k | 95% token compression |
| Orca | 18k | Parallel worktrees + Mobile |
| AI-Memory | 10k | Persistent memory |
| Marble OS | 1.5k | Learning taxonomy |

## How it works

```mermaid
graph LR
A[Push] --> B[GitHub Action auto_sync.yml]
B --> C[AI-Memory reads AGENTS.md]
C --> D[ComfyUI gen poster]
D --> E[Headroom compress 95%]
E --> F[Ruflo swarm optimize]
F --> G[Orca parallel check]
G --> H[Backup branch + data/live-22-full.json]
H --> I[Telegram @TRTTNEWS24BDITALY + Pages]
