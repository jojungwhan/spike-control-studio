# SPIKE Control Studio

Browser-based control platform for LEGO SPIKE Prime hubs running Pybricks firmware. Roadmap beyond MVP 1: `docs/multi-generation-plan.md`.

## Architecture Boundary

Two protocol layers separated by the safety kernel: operator clients speak the JSON **host protocol** (`packages/protocol/src/host.ts`) to the **Robot Host** (browser in direct Web Bluetooth mode, or Python bridge on desktop/Pi). Only kernel-approved, limited, ramped motor values leave the Robot Host as **SCS binary frames** (`packages/protocol/src/scs.ts`) over Pybricks stdio. The hub never sees leases, sessions, or sequence numbers—only drive commands plus its own watchdog.

## Safety & Hardware Invariants

- **Pure safety kernel:** `packages/safety-kernel/src/kernel.ts` is a deterministic reducer `step(state, event, nowMs)` with zero IO, timers, or clock reads (host injects monotonic `nowMs`). Preserve purity so the Python mirror stays provably equivalent via golden-vector replay.
- **Receiver-monotonic freshness:** Judge command freshness strictly against the receiving host's monotonic clock at receipt time. `sentAt` is diagnostic only—never use it for freshness checks (phone/Pi wall-clock skew would gate motion).
- **Three distinct watchdogs (never collapse):**
  1. **Input release** (UI) — explicit stop on release (responsiveness, not safety).
  2. **Host lease TTL** (kernel, 150 ms–10 s, default 600 ms) — operator intent freshness.
  3. **Hub watchdog** (agent, 100–1000 ms, hard-capped at 1000 ms regardless of profile) — link liveness, kept alive by heartbeats.
- **Never-disableable protections:** Expert Mode may relax max power, ramping, and latency response, but must never disable manual command expiration, emergency stop, command ownership, freshness validation, or hardware clamping (`normalizeConfig()` enforces this structurally; never expose a `SafetyConfig` knob that could turn them off).
- **Only real knobs:** `SafetyConfig` holds only settings enforced today—no placeholder controls for future milestones.
- **BLE disconnect does not stop Pybricks (`pybricks/support#212`):** Only the hub watchdog stops motors when BLE drops. Never treat "disconnected" as "stopped".
- **Check hub revision before flashing:** Pybricks 4.1.0b2 ships `prime_hub_f4` and `prime_hub_h5`. Newer STM32H5 hubs require the Pybricks 4.1 beta line rather than pinned 4.0.1—verify hardware revision before flashing.
- **Linux/Pi Web Bluetooth:** Chrome's Linux Web Bluetooth is unsupported without an experimental flag. Treat the Python bridge (`apps/bridge/`) as the first-class path on Linux/Pi; never route Linux setup docs to a Chrome flag.
- **Property test coverage guard:** `packages/safety-kernel/src/kernel.test.ts` ("invariant 0") asserts the generator reaches motion, e-stop, lease expiry, transport loss, and every reject/stop reason. If changing the generator trips this guard, fix the generator, not the guard.

## Build, Ports & Scratch

- Use `pnpm` only (Node pinned in `.nvmrc`). Run `pnpm verify` to include Python bridge tests (`pnpm test:py` via `uv run pytest`).
- `pnpm typecheck` uses `tsconfig.typecheck.json` (includes tests); `pnpm build` uses `tsconfig.json` (excludes tests).
- Check `docs/PORTS.md` and running services before claiming a port. Put scratch files on real disk under `$HOME`, never `/tmp` (tmpfs RAM on some hosts).
