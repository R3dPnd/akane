# Akane — Focus Areas with Tools and Data (Career first)

Date: 2026-12-01
Extends: `2026-10-26-akane-design.md` (§6.3 notebook, §10 "whether notebook
topics are implemented on top of focus areas" → yes, on top of focus areas).
Related: `2026-11-04-akane-job-hunt-design.md`,
`2026-11-19-akane-security-research-design.md` (a future focus area).

## 1. Intent and why

The user wants Akane to be a general-purpose local personal assistant where
they can **open separate chats about a subject**, and each subject:

- switches on **only the tools that subject needs**,
- draws on a **stored data source** about that subject, and
- is something Akane can **research and add to** over time.

The first subject is **Career**. The user's plan, in their words condensed:
keep working as a software engineer at The Pokémon Company while completing
the MS (UW Tacoma, Computer Science & Systems, cybersecurity focus); then move
into a **full-time cybersecurity role that still uses their coding skills**,
and **teach at a community college on the side** if possible. Akane should
know their career, education and anything else that helps them **plan career
actions**.

Today Akane knows none of this in one place: the resume lives in
pnd-job-search and `~/Documents`, education only in a spec, constraints in
`config.local.yaml` (read only by the job hunt).

## 2. What exists today (runtime, pnd-mcp)

- `focus_areas:` in config; each chat **work stream** is bound to one
  (`app/services/chat_service.py`). The dashboard has a Focus Areas tab.
- Each area has a folder, `~/.akane/focus_areas/<name>/`
  (`shared/focus_areas_store.py`). **Every** text file in it is concatenated
  into the system prompt on every turn (`read_focus_area_context`).
- `focus_areas_server.save_focus_area_note` lets the model write a note
  (not enabled in Akane's config).
- **Every chat sees every always-on tool** (`tools=mcp.tools`); the only
  narrowing is the per-server allowlist.
- `think_deeply` runs a detached Claude CLI job (WebSearch/WebFetch) and posts
  the answer to the stream via `/api/v1/announce`. Nothing is saved.

## 3. Goals

1. **Per-area tools.** A focus area may list the tool names its streams see.
   A Career chat sees career tools, not `open_app` or Godot.
2. **Per-area data source**, a folder of markdown Akane reads by **searching**,
   not by pasting the whole folder into every prompt. A few small "core" docs
   are always in the prompt so Akane always knows the basics.
3. **Akane contributes.** In chat she can save notes, log decisions and next
   steps, and update core docs when the user tells her something new.
4. **Research into the area.** "Research what AppSec engineer roles ask for"
   starts a background Claude job that saves a **sourced note** into the area,
   then announces it in the chat (same pattern as `think_deeply`).
5. **Career area, seeded.** A first-run step drafts the Career core docs from
   the resume, `config.local.yaml`, and the facts in §1, for the user to check.
6. **Generic.** Adding the next area (security, gamedev) is a config entry and
   optionally seed docs, with no new code.

## 4. Non-goals

- Voice. Spoken turns stay on today's behaviour (all tools, no area). Areas are
  for typed chat streams in this build.
- A new dashboard UI. The existing Focus Areas tab and chat stream picker are
  enough; showing core docs nicely is later.
- Nightly/scheduled research for Career (the security-research module has its
  own nightly plan; Career research is on demand).
- Replacing pnd-notes. It stays the user's curated, read-only knowledge base;
  area folders are Akane's own working data.
- Cloud sync or sharing of area data.

## 5. Anti-goals (failure even if it "works")

- **Inventing career facts.** Akane must never state as fact a job title, date,
  skill, cert or grade the user didn't give or a source didn't show. Seeded
  docs mark anything inferred as `(unconfirmed)` until the user confirms.
- **Silently rewriting the user's profile.** Research jobs never edit core
  docs; they write research notes. Core docs change only when the user tells
  Akane something or asks for the change.
- **Leaking personal career data into web queries.** Research prompts may use
  the target role and general facts (MS student, SWE), but not the employer
  name, salary, or the resume verbatim, in search queries.
- **Tool bloat for the 8B router.** If an area's tool list is long enough that
  routing quality drops, the area is wrong, not the router.
- Writing to `~/.dann`, `dann-of-thursday` or `pnd-notes`.

## 6. Constraints

- Runtime changes go in pnd-mcp, then a submodule bump here (CLAUDE.md).
- Claude only via the `claude` CLI (`shared/claude_cli.run_claude`); no SDK.
- Local model is `akane-router` (qwen3:8b); embeddings, if used, via a local
  Ollama embedding model.
- `config.yaml` stays secret-free; personal seed facts (employer, school) live
  in the area folder under `~/.akane`, not in tracked config.
- Backward compatible: an area with no `tools:` behaves exactly as today, so
  Dann (also on pnd-mcp) is unaffected.
- Launcher coverage stays ≥95%; runtime follows its own test conventions.

## 7. Approaches considered

| | Approach | Trade-off |
|---|---|---|
| **A (chosen)** | Generalize focus areas in the runtime: per-area `tools:`, a searchable markdown folder, area write tools, a `research_area` job. Career is the first config entry. | Most work lands in pnd-mcp; every future subject is config only. |
| B | A dedicated `career_server` with structured JSON goals/gaps (like `job_search_server`). | Quickest for Career; rebuilt per subject, against the user's "separate chats per subject" goal. |
| C | Let Claude Code manage the area folder (terminals already open in it). | Very capable, but every turn spends subscription; Akane's own chat stays unaware of the data. |

The user picked **A** (2026-12-01).

## 8. Design

### 8.1 Config shape

```yaml
focus_areas:
  - name: general
    description: "Anything — planning, thinking out loud, questions, the day ahead."
    enabled: true            # no `tools:` → every always-on tool (today's behaviour)

  - name: career
    description: >
      The user's career: current SWE role, MS progress, the path to a full-time
      security engineering role that uses coding, and community-college teaching.
    enabled: true
    tools: [search_area, read_area_doc, save_area_note, update_area_doc, log_area_entry,
            research_area, think_deeply, web_search,
            get_morning_report, get_lead, mark_applied, update_application,
            add_reminder, list_reminders, search_notes, get_note]
    core_docs: [profile.md, target.md]   # always folded into the prompt
    log_tail: 10                         # last N log.md entries folded in too
    prompt: |
      In this chat you're the user's career planning partner. Ground answers in
      the profile, target and log; search the area before saying you don't know.
      When the user tells you a career fact, update the profile. When a decision
      or next step comes up, log it.
```

- `tools:` names **MCP tool names**; the stream's tool list is
  `[t for t in mcp.tools if name in area.tools]`. Missing → all tools.
- A tool listed for an area but not provided by a running server is a config
  error caught by `tests/integration/test_persona_config.py` (persona repo).
- The `agents:` routing prompt is **filtered per area**: agents whose tools
  aren't in the area's list are left out, so the router is never told about
  tools it can't call. `list_modules`/`enable_module` are excluded in areas
  that set `tools:`.
- **Area-only servers.** `area_server` is marked `area_only: true` in
  `mcp.servers`. Its tools are connected at startup but are **not** in the
  default tool list (General chats, voice). They appear only in streams whose
  area lists them. This keeps General and voice exactly as today.

### 8.2 Area folder layout (`~/.akane/focus_areas/career/`)

```
profile.md      who the user is: role, education, skills, constraints   (core)
target.md       the goal roles, what they require, gaps, current plan   (core)
log.md          dated entries: decision / next step / question / done
research/       YYYY-MM-DD-<slug>.md, one sourced note per research job
notes/          free notes saved from chat (today's flat notes move here)
sources/        reference copies (e.g. resume as text) — read-only to Akane
.index.json     search index (generated; never hand-edited)
```

Existing flat notes in an area folder are **moved into `notes/`** on first
load (one-time migration). The Focus Areas tab endpoints
(`endpoints/focus_areas.py`, `list_notes`/`save_note`/`delete_note`) are
repointed to `notes/`, so core docs never show up as deletable notes. No new
UI.

### 8.3 Prompt folding

Per turn in an area stream, the system prompt gets: the area `prompt:`, the
core docs (capped, e.g. 6 KB total, truncated with a pointer to
`read_area_doc`), and the last `log_tail` log entries. Everything else is
reached through `search_area`. Replaces `read_focus_area_context`'s
whole-folder concat for areas that set `core_docs`; areas that don't keep
today's behaviour.

### 8.4 Area tools (one new MCP server, `area_server`, in pnd-mcp)

The focus area is injected automatically (as `stream_id`/`focus_area` already
are), so the model never names it.

| Tool | Does |
|---|---|
| `search_area(query)` | Top 5 matching chunks across the area folder, each with doc path and heading. |
| `read_area_doc(path)` | Full text of one doc in the area (path-traversal guarded). |
| `save_area_note(content, title)` | New file in `notes/`. |
| `update_area_doc(path, section, content)` | Replace or add one `##` section of a core doc (profile/target). Keeps a `.bak` of the previous version. |
| `log_area_entry(kind, text)` | Append `- YYYY-MM-DD [decision|next|question|done] text` to `log.md`. |
| `research_area(question)` | Start a background research job (§8.5); returns "On it" immediately. |

**Search:** chunk markdown by heading; embed chunks with a local Ollama
embedding model (`nomic-embed-text`, pulled by `scripts/setup.sh`); cosine
similarity; index rebuilt incrementally on file mtime change. If the embedding
model isn't available, fall back to keyword scoring so search never hard-fails.

### 8.5 Research job

`research_area` spawns `python -m integrations.area_research --area career
--stream-id ID --question TEXT`, modeled on `integrations/deep_think`:

1. Build a prompt from the question, `target.md`, and a **redacted** profile
   summary (§5). Redaction is mechanical: every term in `config.local.yaml`'s
   `user.redact:` list (e.g. the employer's name) is replaced with a generic
   phrase ("their current employer") before the prompt is sent, plus a prompt
   rule not to search for personal details. Tested.
2. `run_claude(..., allowed_tools=["WebSearch", "WebFetch"])`, asking for a
   markdown note: summary, key findings, what it means for the user's plan,
   suggested next steps, and a **Sources** list of working links.
3. Write `research/YYYY-MM-DD-<slug>.md` (with frontmatter: question, date,
   area), refresh the index.
4. POST `/api/v1/announce` to the stream: a 1–2 sentence summary + the note path.
   Suggested next steps are *offered*, not logged, until the user agrees.

One research job per area at a time (a lock file in the area folder). The
stream's background-job tracking (`pending_job`, `_background_status`) becomes
a small list, so a research job and a `think_deeply` job can run side by
side and the router knows about both.

### 8.6 Seeding Career

`akane area seed career` (launcher command) runs a one-off Claude job that reads:
the resume (pnd-job-search's active resume if reachable, else the newest of
`~/Documents/{Software Resume,Resume}.pdf`), `config.local.yaml`'s `user:` and
`job_hunt:` blocks, and a short seed file the user can edit,
`~/.akane/focus_areas/career/sources/seed.md`. The tracked code ships a
**generic** seed template (headings and placeholders only). The user's own §1
facts are written into their `~/.akane` copy once during the build, never into
a tracked repo.
It writes draft `profile.md` and `target.md`, marking inferred items
`(unconfirmed)`, and never overwrites existing core docs (`--force` to redo).
`target.md` starts with two tracks: **security engineering role** and
**community-college teaching**, each with requirements (to research) and gaps.

### 8.7 Preflight

`launcher/preflight.py` warns (not fails) when an enabled area that uses
`search_area` has no embedding model pulled, and when the career area has no
`profile.md` yet ("run `akane area seed career`").

## 9. Done when

- In a Career chat, the router is given only the career tools (verified
  in the request to Ollama); in a General chat, everything as before.
- "What am I working toward?" answers from `target.md` without a tool call;
  "what did that research say about certs?" finds it via `search_area`.
- "I just finished my crypto course with an A" updates `profile.md` (education
  section) and says so.
- "Research what community colleges in Washington require to teach CS" returns
  immediately, and minutes later a sourced note appears in `research/` and is
  announced in the chat.
- Dann, on the same runtime, runs unchanged.

## 10. Left to the builder

- Module, function and file names; whether `area_server` absorbs
  `focus_areas_server` or sits beside it.
- Chunk size, embedding batch size, index format.
- Exact prompt wording for research and seeding (within §5).
- How the injected `focus_area` reaches `area_server` (reuse the existing
  session-context injection in `integrations/client.call_tool`).

## 11. Calls made by the designer (check these)

- Areas apply to **typed chat only**; voice is unchanged this build.
- Area tools are **hidden outside area streams** (`area_only` servers).
- The routing prompt is **filtered per area**.
- **Mechanical redaction** via `user.redact:` in `config.local.yaml`.
- Flat area notes **migrate to `notes/`**; Focus Areas tab endpoints repointed.
- Stream background jobs become a **list** (research + think_deeply together).
- Seed template in code is **generic**; personal facts only under `~/.akane`.
- **Embeddings via local Ollama** (`nomic-embed-text`) with keyword fallback,
  matching the main spec's choice for topic matching.
- **Core docs + log tail always folded**, everything else searched.
- **Research never edits core docs**; suggested next steps need the user's ok.
- **Employer name kept out of research prompts** sent to the web.
- Personal seed facts live under `~/.akane`, not in tracked config.
- Career's tool list (§8.1), including job-hunt follow-ups but not
  `start_hunt`/`dismiss_lead` (side-work tools stay in General).
- Seeding is a launcher command, not a chat flow.
