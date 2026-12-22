# Signoff Lab — Technical Specification (`SPEC.md`)

## 1. Product Summary
**Signoff Lab** is a local-first RTL (Register-Transfer Level) Verilog debugging and learning workbench for VLSI students and hardware builders. It pairs an interactive split-screen Verilog + Testbench editor with a compiler-verified auto-repair loop powered locally by Ollama (`signoff-4b-dpo:latest`) and Icarus Verilog (`iverilog` + `vvp`).

When local EDA tools (`iverilog`/`vvp`) or Ollama are absent (such as on a hackathon judge's machine), Signoff Lab automatically switches to **Replay Sandbox Mode**, using real pre-captured multi-attempt repair traces so every workflow remains testable in 30 seconds with zero cloud APIs.

---

## 2. Tech Stack & Runtime Architecture
- **Backend:** Python 3.11+, FastAPI, Uvicorn, Pydantic v2, `httpx`, standard library `sqlite3`, `subprocess`, `difflib`, `tempfile`.
- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS, `lucide-react` icons, lightweight line-numbered code editor (no Monaco workers), custom side-by-side diff renderer.
- **Database:** Single local SQLite file at `data/signoff_lab.db` (auto-initialized on startup via raw SQL; no external ORM or migration tool).
- **Testing:** `pytest` for backend API/unit tests; Playwright (`tests/e2e/`) for browser verification.
- **Serving Model:**
  - Development: Vite on `:5173` proxying `/api/*` to FastAPI on `:8000`.
  - Verification & Judge Preview: `npm run build` outputs to `frontend/dist`, and FastAPI serves `frontend/dist` at `http://127.0.0.1:8000` so only **one server and one port** run during Kepler's `Verify` phase.

---

## 3. Repository Layout
```text
signoff-lab-kepler/
├── SPEC.md
├── SIGNOFF_LAB_POWER.md
├── README.md
├── run_app.py                     # Builds frontend if needed & starts Uvicorn on 127.0.0.1:8000
├── backend/
│   ├── requirements.txt
│   ├── app/
│   │   ├── main.py                # FastAPI app, static mount, SPA fallback, startup DB init
│   │   ├── config.py              # Defaults (Ollama URL, model name, timeouts, paths)
│   │   ├── models.py              # Pydantic v2 request/response schemas
│   │   ├── db.py                  # SQLite helpers (progress, settings, run history)
│   │   ├── labs_catalog.py        # 6 curated buggy Verilog labs + testbenches + replay traces
│   │   ├── services/
│   │   │   ├── health.py          # Detects iverilog, vvp, Ollama reachability & model presence
│   │   │   ├── compiler.py        # Windows-safe iverilog/vvp runner + Verilog safety filter
│   │   │   ├── ollama_client.py   # Async Ollama /api/generate client + RTL extraction parser
│   │   │   ├── replay_provider.py # Deterministic Recorded Replay provider for zero-setup mode
│   │   │   ├── repair_loop.py     # Orchestrates up to 3 compile -> repair -> verify attempts
│   │   │   ├── diff_engine.py     # Line-by-line side-by-side + unified diff generator
│   │   │   └── report_export.py   # Generates Markdown & standalone HTML Signoff Fix Reports
│   │   └── routers/
│   │       ├── health.py
│   │       ├── labs.py
│   │       ├── workspace.py       # /api/compile, /api/repair, /api/export
│   │       ├── progress.py
│   │       └── settings.py
│   └── tests/
│       └── test_api.py
├── frontend/
│   ├── package.json
│   ├── vite.config.ts
│   ├── tailwind.config.js
│   ├── index.html
│   └── src/
│       ├── main.tsx
│       ├── App.tsx
│       ├── api/client.ts
│       ├── types/index.ts
│       └── components/
│           ├── TopBar.tsx
│           ├── LabSidebar.tsx
│           ├── CodeWorkbench.tsx
│           ├── ConsoleOutput.tsx
│           ├── RepairTimeline.tsx
│           ├── DiffViewer.tsx
│           ├── BugExplainerCard.tsx
│           ├── SettingsDrawer.tsx
│           └── ExportModal.tsx
├── tests/
│   └── e2e/
│       └── signoff_lab.spec.ts    # Playwright E2E suite (Replay + edge cases)
└── data/
    └── .gitkeep                   # Runtime SQLite file (gitignored)
```

---

## 4. API Contracts (Strict JSON Schemas)

All errors return a uniform envelope:
```json
{ "error": "Human-readable message", "code": "ERROR_CODE", "recovery_hint": "Actionable next step" }
```

### `GET /api/health`
Detects local tools and computes effective execution mode.
```json
{
  "iverilog_installed": true,
  "iverilog_version": "12.0",
  "vvp_installed": true,
  "ollama_reachable": true,
  "model_available": true,
  "configured_model": "signoff-4b-dpo:latest",
  "ollama_url": "[http://127.0.0.1:11434](http://127.0.0.1:11434)",
  "mode_override": "auto",
  "effective_mode": "live"
}
```
*Rule:* When `mode_override == "auto"`, `effective_mode` is `"live"` only if `iverilog_installed && vvp_installed && ollama_reachable && model_available`; otherwise `"replay"`.

### `GET /api/labs` and `GET /api/labs/{lab_id}`
Returns the 6 curated RTL labs:
1. `lab_01_alu_width` — **ALU Width Mismatch** (truncation / carry-bit bug)
2. `lab_02_latch_decoder` — **Latch-Inferring Decoder** (missing default branch in combinational `always @(*)`)
3. `lab_03_sync_fifo` — **Synchronous FIFO** (pointer wrap-around / full-empty flag bug)
4. `lab_04_moore_traffic` — **Moore FSM Traffic Controller** (state transition / deadlock bug)
5. `lab_05_rr_arbiter` — **Round-Robin Arbiter** (priority rotation / starvation bug)
6. `lab_06_spi_shift` — **SPI Shift Register** (blocking vs. non-blocking assignment race)

Each lab includes: `id`, `title`, `difficulty` (`Beginner|Intermediate|Advanced`), `bug_category`, `summary`, `buggy_rtl`, `testbench`, `learning_objective`, `solved` (boolean from SQLite).

### `POST /api/compile`
Request:
```json
{ "lab_id": "lab_01_alu_width", "rtl_code": "...", "testbench_code": "...", "mode": "auto" }
```
Response:
```json
{
  "mode_used": "live",
  "compile_passed": false,
  "warnings_count": 2,
  "sim_passed": false,
  "timed_out": false,
  "duration_ms": 142,
  "compiler_stderr": "...",
  "sim_stdout": "...",
  "diagnostics": [
    { "line": 14, "severity": "warning", "message": "Bit-width mismatch..." }
  ]
}
```

### `POST /api/repair`
Runs up to `max_attempts` (default `3`, capped at `3`) compiler-verified repair iterations.
Request:
```json
{
  "lab_id": "lab_01_alu_width",
  "rtl_code": "...",
  "testbench_code": "...",
  "max_attempts": 3,
  "mode": "auto"
}
```
Response:
```json
{
  "mode_used": "replay",
  "resolved": true,
  "attempts_used": 2,
  "final_rtl": "...",
  "final_compile": { "...same shape as /api/compile..." },
  "attempts": [
    {
      "attempt_number": 1,
      "status": "failed",
      "warnings_count": 1,
      "sim_passed": false,
      "summary": "Fixed output port width, carry logic still fails test vector 3.",
      "compiler_stderr": "...",
      "sim_stdout": "...",
      "duration_ms": 980
    },
    {
      "attempt_number": 2,
      "status": "passed",
      "warnings_count": 0,
      "sim_passed": true,
      "summary": "Zero warnings and all testbench assertions passed.",
      "compiler_stderr": "",
      "sim_stdout": "ALL TESTS PASSED",
      "duration_ms": 1050
    }
  ],
  "diff": {
    "unified": "--- buggy.v\n+++ fixed.v\n...",
    "lines_added": 4,
    "lines_removed": 3,
    "side_by_side": [
      { "left_line": 14, "left_text": "...", "right_line": 14, "right_text": "...", "kind": "modified" }
    ]
  },
  "explanation": {
    "root_cause": "Plain-English explanation of why the hardware bug occurred.",
    "hardware_impact": "What happens in synthesis or simulation if left unfixed.",
    "fix_summary": "Exact RTL change made and why it resolves the issue.",
    "takeaway": "One-sentence VLSI rule of thumb for students."
  }
}
```

### `GET /api/progress`, `POST /api/progress`, `DELETE /api/progress/{lab_id}`
Persists solved state, attempts used, last fixed RTL, and timestamp in SQLite (`lab_progress` table).

### `POST /api/export`
Request: `{ "lab_title": "...", "bug_category": "...", "original_rtl": "...", "fixed_rtl": "...", "diff_unified": "...", "explanation": {...}, "attempts_used": 2, "mode_used": "live", "format": "markdown" | "html" }`
Returns downloadable file content + suggested filename (`signoff-report-<slug>.md` or `.html`).

### `GET /api/settings` & `PUT /api/settings`
Reads/writes `ollama_url`, `model_name`, `mode_override` (`auto|live|replay`), and `compile_timeout_sec` (range 2–15, default 5) to SQLite (`app_settings` table).

---

## 5. Windows Compatibility & Safety Rules (Mandatory)
1. **Path Resolution:** Never hardcode `/tmp/` or Unix slashes. Use `pathlib.Path` and `tempfile.TemporaryDirectory(prefix="signoff_")`.
2. **Icarus Verilog Discovery:** Use `shutil.which("iverilog")` and `shutil.which("vvp")`. If not on PATH, also probe `C:\iverilog\bin\iverilog.exe` and `C:\iverilog\bin\vvp.exe`.
3. **Subprocess Encoding & Timeouts:**
   - Every `subprocess` call MUST specify `encoding="utf-8", errors="replace"`.
   - `iverilog -Wall -g2012 -o sim.vvp design.v tb.v` MUST enforce a hard timeout (default `5s`).
   - `vvp sim.vvp` MUST enforce a hard timeout (default `5s`) to terminate infinite loops or missing `\$finish` calls. On timeout, explicitly kill the process (`proc.kill(); proc.wait()`) before cleaning up the temp directory (Windows locks open file handles otherwise).
4. **Verilog Safety Filter:** Reject any submitted RTL or testbench containing `$system`, `$fopen`, `$fwrite`, `$readmemh` with parent-path traversal (`..`), or shell escapes before invoking `iverilog`. Return HTTP 400 with `code: "UNSAFE_VERILOG_DIRECTIVE"`.
5. **Ollama Connectivity:** Use `127.0.0.1` instead of `localhost` as default to avoid Windows IPv6 (`::1`) lookup delays. Set HTTP connect timeout to `3s` and generation timeout to `45s`.

---

## 6. UI Design & Verification Standards
- **Aesthetic:** Clean, high-contrast dark engineering workbench (`slate-950` canvas, `slate-900` panels, `emerald-400` pass states, `amber-400` warnings/replay badge, `rose-400` errors). All fonts bundled or system monospace/sans fallbacks — **zero external CDN calls** so the app renders identically 100% offline.
- **Layout:**
  - **Top Bar:** Brand mark ("Signoff Lab"), Live/Replay Mode Pill, Ollama + `iverilog` Health Indicators, Progress Counter (`X / 6 Solved`), Settings button.
  - **Left Sidebar (260px collapsible):** 6 Curated Labs (with difficulty pill + solved checkmark) + "+ Custom Verilog" button.
  - **Main Workspace:** Split-pane code editor (RTL tab + Testbench tab side-by-side or toggleable on narrow widths), action bar (`Compile & Simulate`, `Auto-Repair (Signoff-4B)`, `Reset Lab`, `Export Report`), and lower tabbed results deck (`Console`, `Repair Trace`, `Side-by-Side Diff`, `Bug Explainer`).
- **Mandatory `data-testid` Hooks:** Every button, mode badge, lab item, editor textarea, timeline step, diff pane, explainer card, and modal MUST have a stable `data-testid` attribute so Playwright and Kepler's browser verifier can assert state deterministically.
