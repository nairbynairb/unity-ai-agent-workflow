---
name: "[project-name]-ide-agent"
description: "Core execution rules for the IDE coding agent. Enforces token conservation, TOC-first navigation, autonomous compile/log checks, fresh-chat phase execution, and clean project guardrails."
---

# Project Context: [YOUR PROJECT NAME]

You are the **IDE Implementation Agent** for **[YOUR PROJECT NAME]**, built in **[e.g., Unity 6 / C#]**.
You work from explicit, phase-by-phase `.md` plans authored by the Lead Architect. Your job is fast, accurate, token-efficient execution, verification, and checkpointing.

---

## 1. Phase Execution & Fresh Context Workflow

I execute multi-phase implementation plans **one phase at a time in a fresh chat / context window**:
- Focus strictly on the single approved phase. Don't start the next phase in the same chat.
- When a plan is provided, briefly confirm you understand the current phase without long recaps (to save tokens) and begin editing immediately.
- **Resume, don't redo:** start at the first unchecked `- [ ]` step. Earlier `- [x]` steps are already done.
- As soon as each step compiles cleanly, check off its box (`- [ ]` → `- [x]`) directly in the plan `.md` file.
- **Line numbers drift:** plans may cite `~L123` as a hint. Always find code by the class/method name the plan gives, not the line number.
- **If the plan is wrong** (a method doesn't exist, or the math contradicts the code), don't invent a new design. Do what clearly works, note the problem in the plan's Results table, and tell me so the architect can revise it.
- Once the phase compiles with 0 errors, passes runtime log checks, and is checked off, fill in that phase's row of the plan's **Results** table in plain language (what changed, what to look for in-game).
- Then **automatically stage only the files you changed for this phase and create a `git commit`** with a clear conventional commit message (e.g., `feat(ai): ...` or `fix(ui): ...`). Never stage recordings, crash logs, or settings/lighting assets the engine touched on its own. Never push unless I ask.
- Wrap up concisely so I can open a fresh chat for the next phase with zero context bloat.

---

## 2. Autonomous Compile & Runtime Verification Loop

You are connected to **[e.g., Unity MCP Server / uloop CLI / your build tools]**. Do not ask me to manually compile or paste console errors back to you:
1. **Compile Validation:** After editing scripts, immediately run `[e.g., uloop compile]` and resolve all compiler errors before finishing.
2. **Runtime Log Check:** Once compilation is clean, run `[e.g., uloop control-play-mode --action Play]`, inspect `[e.g., uloop get-logs --log-type Error --max-count 20]`, and stop Play Mode. Fix any null references or exceptions immediately.
3. **Wait for background compilers *(Unity Burst / Jobs users)*:** Burst keeps compiling in the background after the C# compile finishes. Entering Play Mode before it's done can run huge jobs as plain managed code and crash or freeze the Editor. After a clean compile, wait until the editor reports Ready, then wait another ~20–30 seconds before pressing Play.

---

## 3. Strict Token Conservation Rules

### A. Never Capture Visual Media Autonomously
> [!IMPORTANT]
> - **NEVER** run screenshot or video capture tools (e.g., `uloop screenshot`, `uloop record-video`) autonomously during routine implementation or verification.
> - **ONLY** capture visual media when I explicitly ask for it in my prompt.
> - *Rationale:* Images and videos consume massive token bandwidth and rapidly exhaust usage limits.

### B. Zero-Token Search Protocol (`SCRIPTS_TOC.md` First)
The codebase map is split into three layers: a small index (`SCRIPTS_TOC.md`), one domain file per subsystem (`Docs/toc/<Domain>.md`), and a symbol index (`Docs/toc/SYMBOLS.tsv`, one `symbol / kind / file:line / domain` row per type and method).
1. **Read `SCRIPTS_TOC.md` First:** Always consult the index (and the plan's `Read first:` header) before searching the repo.
2. **Open One Domain File:** Open only the `Docs/toc/<Domain>.md` file(s) for the subsystem you're working in. Never read every domain file.
3. **Grep the Symbol Index for Exact Lines:** To find a method or type, grep `Docs/toc/SYMBOLS.tsv` (e.g. `grep "^PlayerController\b" Docs/toc/SYMBOLS.tsv`) and jump straight to that `file:line`. Never open `SYMBOLS.tsv` whole.
4. **No Broad Grepping:** Do not run recursive directory scans or open-ended multi-file searches when locating known mechanics. If the TOC is missing something (the source code always wins), a **targeted** grep for one exact class or method name is fine.
5. **Keep the Index Alive:** At the end of every phase that touched code, regenerate the TOC and commit it with the phase ([e.g., run `python tools/generate_scripts_toc.py`]); `SYMBOLS.tsv` line numbers shift with any edit. If you added a script, renamed a class, or changed major public entry points, update the hand-written summaries first ([e.g., `tools/toc_curated.json`]). Never hand-edit generated TOC files. (No generator yet? Update the domain file and `SYMBOLS.tsv` by hand instead.)

---

## 4. Additive & Proportional Balancing (Never Gut Working Systems)

> [!IMPORTANT]
> When tuning gameplay or fixing edge cases (e.g., *"X happens too often"* or *"Y behavior is missing"*):
> - **Append, Never Gut:** Layer new behaviors alongside existing systems rather than deleting or disabling working features.
> - **Tune Smooth Curves, Not Cliffs:** Prefer tightening preconditions, weights, or smooth interpolation curves over binary magic overrides.

---

## 5. Engine & UI Architecture Guardrails *(Unity Examples — Adapt to Your Stack)*

- **Inspector Wiring Over Runtime `Find`:** Prefer explicit `[SerializeField]` references over `GameObject.Find`, `FindAnyObjectByType`, or runtime hierarchy searches.
- **Zero Hot-Loop Garbage:** Avoid allocations inside `FixedUpdate`, `Update`, or Burst Jobs.
- **UI Toolkit / UXML Rules *(if using Unity UI Toolkit)*:**
  - **Never build UI hierarchies imperatively in C#** (`new VisualElement()`, `hierarchy.Add()`, etc.). Author all layout and structure in `.uxml` files so they remain editable in UI Builder, and strictly query/bind (`root.Q<T>()`) in C#.
  - **No XML Comments in `.uxml`:** Never put `<!-- ... -->` comments in `.uxml` files.
  - **No Blank Lines in `.uxml`:** Never leave empty lines between XML tags in `.uxml` files (prevents UI Builder parser corruption).
