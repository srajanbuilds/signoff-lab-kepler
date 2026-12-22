# Kepler Power: Signoff Lab Engineering Standards (`SIGNOFF_LAB_POWER.md`)

## 1. Execution Discipline (4-Run Budget Protection)
- **Single-Port Verification:** Always build `frontend/dist` and serve it through FastAPI on `http://127.0.0.1:8000` before running browser verification. Never rely on a separate Vite dev server during `Verify`.
- **No Scope Creep:** Implement only what is specified in the current Run prompt and `SPEC.md`. Do not introduce authentication, cloud telemetry, external CDNs, Docker requirements, or heavyweight ORMs.
- **Offline-First Guarantee:** Zero external font links, zero external icon CDNs, zero cloud LLM API calls. The app must load with zero failed network requests even with Wi-Fi disabled.

---

## 2. Coding Conventions
- **Python Backend:**
  - Use strict type hints and Pydantic v2 models for every endpoint.
  - Keep business logic inside `backend/app/services/`, never inside router handlers.
  - Use parameterized SQL queries exclusively in `db.py`.
  - Never swallow exceptions silently; return structured JSON error envelopes (`error`, `code`, `recovery_hint`) with appropriate HTTP status codes (400, 404, 422, 503).
- **React / TypeScript Frontend:**
  - Strict TypeScript (`noImplicitAny` clean; `npm run build` must succeed with 0 TypeScript errors).
  - Centralize all HTTP calls in `frontend/src/api/client.ts`.
  - Keep components small, accessible, and instrumented with explicit `data-testid` attributes.
  - Never render unsanitized HTML via `dangerouslySetInnerHTML`.

---

## 3. Strict Separation: Live Local Mode vs. Replay Sandbox Mode
- Both execution engines MUST implement the same service contract (`compile_and_simulate` and `run_repair_loop`):
  - **Live Provider (`compiler.py` + `ollama_client.py`):** Runs real `iverilog -Wall` + `vvp` subprocesses and queries local Ollama (`http://127.0.0.1:11434/api/generate`) with `signoff-4b-dpo:latest`.
  - **Replay Provider (`replay_provider.py`):** Serves realistic, pre-verified multi-attempt repair traces for all 6 curated labs and provides deterministic structural lint diagnostics for custom Verilog when `iverilog`/Ollama are unavailable.
- **Transparency Rule (Zero Deception):**
  - Every API response MUST include `"mode_used": "live" | "replay"`.
  - When `effective_mode == "replay"`, the Top Bar MUST display a visible amber badge (`REPLAY SANDBOX`) and tooltip explaining that local `iverilog`/Ollama were not detected and recorded traces are active.
  - Never pretend a Replay trace was executed live by Ollama.

---

## 4. Deterministic Error & Edge-Case Rules
- **Infinite Simulation Loops:** A Verilog testbench without `$finish` (or an unbounded `while(1)`) MUST terminate cleanly at `compile_timeout_sec` (default 5s) with `timed_out: true` and a clear recovery hint — never hanging Uvicorn workers. - **Ollama Offline Mid-Session:** If the user forces `live` mode while Ollama is unreachable, `/api/repair` MUST return HTTP `503` with `code: "OLLAMA_UNREACHABLE"` and a one-click UI action to switch to Replay Mode or open Settings. - **Malformed Model Output:** `ollama_client.py` MUST extract Verilog cleanly from markdown code fences (`verilog`, `systemverilog`, or plain triple-backtick blocks) or raw `module ... endmodule` blocks. If extraction fails, log the attempt as failed and retry within the 3-attempt budget rather than crashing. - **Unsafe Directives:** Block `$system`, `$fopen`, `$fwrite`, and `..` file paths before compilation.

---

## 5. Mandatory Kepler `Verify` Phase Gate
Before any Run enters `Deliver`, Kepler MUST run all backend `pytest` checks, build `frontend/dist`, start FastAPI on `http://127.0.0.1:8000`, and verify in a real headless browser:
1. **Zero Console / Page Errors:** `console.error` count == 0 and uncaught `pageerror` count == 0 across all user flows.
2. **Zero Failed API Requests** on happy-path flows (HTTP 2xx for `/api/health`, `/api/labs`, `/api/compile`, `/api/repair`, `/api/progress`, `/api/export`).
3. **Mandatory Verification Screenshots** saved under `docs/kepler/run-<N>/`:
   - Full-viewport desktop (`1440x900`) screenshot of the primary feature built in that run.
   - Post-action state screenshot proving interactive state change (e.g., repair trace completed, diff rendered, report exported, or error banner handled).
4. **Clean Teardown:** Stop the temporary Uvicorn verification server cleanly after tests finish so Windows does not leave orphaned Python processes locking `signoff_lab.db`.
