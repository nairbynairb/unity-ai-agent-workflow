# Bootstrapping a Split `SCRIPTS_TOC` for Your Project

The Table of Contents is the backbone of the Brain & Intern workflow. It gives your web-browser Architect a map of the codebase, and it stops your IDE agent from burning tokens scanning folders.

**Why it's split into small files instead of one big one:** my original single `SCRIPTS_TOC.md` grew past **500 KB** once the project hit ~260,000 lines. Attaching it to every chat started eating the exact token budget it was meant to save. So the TOC is now three layers:

| Layer | File | Size | Who reads it, and when |
| :--- | :--- | :--- | :--- |
| **1. Index** | `SCRIPTS_TOC.md` (project root) | Keep it **under ~20–25 KB** | Every chat, every time. Metrics, domain list, and the Quick Feature Lookup table. |
| **2. Domain files** | `Docs/toc/<Domain>.md` (e.g. `AI.md`, `UI.md`, `Core.md`) | One per folder/subsystem | Only the 1–2 domains the current task touches. Full per-script summaries and key methods. |
| **3. Symbol index** | `Docs/toc/SYMBOLS.tsv` | Large, but never read whole | Grepped by the IDE agent for an exact `file:line` (`grep "^PlayerController\b" Docs/toc/SYMBOLS.tsv`). |

**The rule of thumb:** index → one domain file → grep for the exact line. Nobody (human or AI) ever opens the whole thing.

Use **Part 1** if you already have a project with existing scripts, **Part 2** if you're starting from scratch, and **Part 3** once the project is big enough that keeping the files current by hand gets annoying.

---

## Part 1: One-Shot Generator Prompt (For Existing Projects)

Copy and paste this prompt into your IDE coding agent **once**:

~~~text
Scan all active scripts in [e.g., Assets/Scripts/ and Assets/Editor/] and build a split Table of Contents. Do not modify any code files; only create the files below.

1. Group every script into domains by folder/subsystem (e.g., Core, Gameplay, AI, Data, UI, Editor). Aim for 5–12 domains with no domain file over ~90 KB; split a domain if it gets too big.

2. For each domain, create Docs/toc/<Domain>.md containing:
   - A header line: domain name, folders covered, script count, total lines, and a link back to ../../SCRIPTS_TOC.md.
   - One entry per script, sorted by filename:
     - Relative path (as a link)
     - Defined types (classes, structs, enums)
     - Namespace and exact line count
     - A concise 1–3 sentence summary of what it owns
     - Key methods (important public/internal entry points only, skip boilerplate)
   - If a class is split across partial files (e.g., Player.cs + Player.Movement.cs), list them together under the main class.

3. Create Docs/toc/SYMBOLS.tsv with a header row "symbol<TAB>kind<TAB>location<TAB>domain" and one row per class, struct, enum, method and property, where location is "path/to/File.cs:<line>". Sort by symbol name.

4. Create SCRIPTS_TOC.md in the project root, kept UNDER 25 KB, containing ONLY:
   - Project metrics: total script count, total lines of code, number of indexed symbols.
   - A "How to Search" section: (1) start here, (2) open one domain file in Docs/toc/, (3) grep Docs/toc/SYMBOLS.tsv for exact file:line, (4) source code wins if the TOC disagrees.
   - A Domains table: domain name, link to its file, script count, line count, one-line scope.
   - A "Quick Feature & Subsystem Lookup" table mapping high-level game features to their domain(s), 1–3 key scripts, and primary entry-point methods.
   Do NOT put per-script summaries in SCRIPTS_TOC.md; those live in the domain files.
~~~

---

## Part 2: Blank Starter Skeleton (For Brand-New Projects)

Create these three files. Your IDE agent adds new scripts to the right domain file (and new rows to `SYMBOLS.tsv`) at the end of each phase.

**`SCRIPTS_TOC.md`** (project root):

~~~markdown
# [YOUR PROJECT NAME] – Project Scripts Index (`SCRIPTS_TOC.md`)

> **Project Metrics:** 0 Active Scripts | ~0 Total Lines of Code | 0 Indexed Symbols

## How to Search

1. **Start here.** Find the subsystem in the domain list or Quick Lookup table below.
2. **Open one domain file** in `Docs/toc/` for script summaries and key methods.
3. **Grep `Docs/toc/SYMBOLS.tsv`** for exact `file:line` locations (e.g. `grep "^GameManager\b" Docs/toc/SYMBOLS.tsv`).
4. **Source code always wins** if it disagrees with the TOC.

## Domains

| Domain | File | Scripts | Lines | Scope |
| :--- | :--- | ---: | ---: | :--- |
| **Core Systems** | [`Docs/toc/Core.md`](Docs/toc/Core.md) | 0 | 0 | Game loop, match state, save/load (`Assets/Scripts/Core/`) |
| **Gameplay & AI** | [`Docs/toc/Gameplay.md`](Docs/toc/Gameplay.md) | 0 | 0 | Player control, AI, physics (`Assets/Scripts/Gameplay/`) |
| **UI & Presentation** | [`Docs/toc/UI.md`](Docs/toc/UI.md) | 0 | 0 | HUD, menus, cameras (`Assets/Scripts/UI/`) |
| **Editor Tools** | [`Docs/toc/Editor.md`](Docs/toc/Editor.md) | 0 | 0 | Custom windows, importers (`Assets/Scripts/Editor/`) |

## Quick Feature & Subsystem Lookup

| Feature / Subsystem | Domain | Key Scripts | Primary Entry Points |
| :--- | :--- | :--- | :--- |
| **Player Input & Movement** | Gameplay | `PlayerController.cs` | `HandleInput()`, `ApplyMovement()` |
| **Game Loop & Rules** | Core | `GameManager.cs` | `StartMatch()`, `TriggerStateChange()` |
| **UI & HUD** | UI | `HudController.cs` | `BindRoot()`, `RefreshHud()` |
~~~

**`Docs/toc/Core.md`** (one file like this per domain):

~~~markdown
# Core Systems

> **Domain:** `Core` | **Folders:** `Assets/Scripts/Core/` | **Scripts:** 1 | **Lines:** 140
> Back to [SCRIPTS_TOC.md](../../SCRIPTS_TOC.md) | Symbol index: [SYMBOLS.tsv](SYMBOLS.tsv)

---

## [`GameManager.cs`](../../Assets/Scripts/Core/GameManager.cs)
- **Types:** `GameManager : MonoBehaviour`, `MatchState` (enum)
- **Namespace:** `Core` | **Lines:** 140
- **Summary:** Central match state coordinator managing round flow, pause states, and scene transitions.
- **Key Methods:**
  - `StartMatch()` / `EndMatch()`: Initializes and concludes active play sessions.
  - `TriggerStateChange(MatchState next)`: Broadcasts match state transitions to subscribed systems.
~~~

**`Docs/toc/SYMBOLS.tsv`** (tab-separated):

~~~text
symbol	kind	location	domain
GameManager	class	Assets/Scripts/Core/GameManager.cs:8	Core
MatchState	enum	Assets/Scripts/Core/GameManager.cs:3	Core
StartMatch	method	Assets/Scripts/Core/GameManager.cs:42	Core
~~~

---

## Part 3 (Optional): Auto-Regenerate It With a Script

Once you're past ~100 scripts, line counts and `SYMBOLS.tsv` drift fast if the agent maintains them by hand. The fix I landed on:

- **Hand-written text lives in one JSON file** (`tools/toc_curated.json`): the summary and key methods for each script. The Quick Lookup rows live in a short list at the top of the script. Those two are the only parts that need a human (or the agent) to write.
- **A generator script rebuilds everything else** (`tools/generate_scripts_toc.py`): it scans the source, counts lines, finds every class/method/property and its line number, sorts scripts into domains by folder, and rewrites the index, the domain files and `SYMBOLS.tsv` from scratch.
- **Agents never edit the generated `.md` files directly.** They re-run the script at the end of every phase that touched code (line numbers in `SYMBOLS.tsv` shift with any edit), and update the JSON first when they add or rename scripts.

Prompt to have your IDE agent build it:

~~~text
Write tools/generate_scripts_toc.py (Python 3, standard library only) that regenerates SCRIPTS_TOC.md, Docs/toc/<Domain>.md and Docs/toc/SYMBOLS.tsv in the exact formats already used in this project.

- Scan [Assets/Scripts/, Assets/Editor/], skipping third-party folders.
- Map folders to domains with a DOMAINS table at the top of the script.
- Read per-script "summary", "methods" and "types" text from tools/toc_curated.json (keyed by filename). Scripts with no entry get a "TODO: summary" placeholder so missing entries are easy to spot.
- Read the Quick Lookup rows from a QUICK_LOOKUP_ROWS list in the script.
- Find types, methods and properties with regexes and record their line numbers for SYMBOLS.tsv.
- Write deterministic output (sorted, UTF-8, LF line endings) so diffs stay small, and print a loud warning if SCRIPTS_TOC.md is over 25 KB.

Then move the existing hand-written summaries from the current TOC files into tools/toc_curated.json, run the script, and confirm the regenerated files match the old content.
~~~

Then add one line to your IDE agent's skill file: *"At the end of every phase that touched code, run `python tools/generate_scripts_toc.py` and commit the result. If you added, renamed or removed scripts, update `tools/toc_curated.json` first."*
