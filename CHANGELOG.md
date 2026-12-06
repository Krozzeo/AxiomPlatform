# 0.1.14 — Project operations in long-running sessions

- Project operations continue after the recent-response cache fills. Older operation IDs still prevent an accidental replay and can be recovered through refreshed project status.

# 0.1.13 — Product editor tab branding

- The active product can supply its public title and a bounded PNG favicon to its containing editor tab. A fresh per-load challenge, frame source and origin checks reject foreign or stale messages. No product/native/account authority changes.
- Older products and hosts retain the generic editor presentation. Platform self replacement remains manual.

# 0.1.12 — Latest builds, history and Engineer CAD readiness

- Show only the latest published experimental build per repository/product/PR by default; retain all stable versions and an installable Build history. Historical builds do not inflate new-update badges or remove installed versions.
- Register Axiom Engineer CAD as a planned product, with configurable official repository source, product tabs, truthful unavailable states and automatic future compatible-release integration. Add its distinct prepared artifact name; no CAD implementation, schema or placeholder adapter is shipped.
- Automatically refresh installations at normal startup: reconcile missing/changed packages, apply valid pending activations and force a metadata check after account restoration while preserving rate-limit/backoff/offline behavior. Keep Hub startup responsive.

# 0.1.11 — Version-owned demos and automatic project recognition

- Installed version cards open their own folder with the existing folder icon. Completed downloads show a confirmation instead of a100% progress bar; finished main-list indicators expire while notification history remains.
- Optional product-owned `project.demos` and manifest catalogs generate only that build's declared demos in configured Project Storage. Load Demos runs in the background, shows a spinner and emits completion/failure notifications. Repeated loads preserve edits and registration; generated projects open with their source installation without changing the global active version. Removal waits for demo loading.
- Local Add project uses read-only product detection regardless of the current tab or hidden creation selection. Ambiguous folders are rejected explicitly. Successful local/GitHub imports select their actual product tab; GitHub discovery aggregates installed adapters with the relevant capability.
- Standardization starts with a new immutable experimental Game Engine0.0.60 build supplying the M20 lab. Older publications remain unchanged; Math Lab demo generation is intentionally out of scope. IPC/API/native formats and M20 completion status remain unchanged.

# 0.1.10 — Resilient published-version discovery

- Keep the last validated public catalog in the local profile across restarts, bound to its configured repository; validate cached entries before reuse.
- Reuse fresh checks on opening Add installation; explicit Refresh uses conditional GitHub requests and reuses unchanged release manifests. Retain the previous complete source catalog on network/service failures.
- Use the connected GitHub account only for API calls to the official GitHub API, after account restoration; never send its token to artifact downloads or redirects. Anonymous discovery remains supported.
- Honor shared rate-limit reset/Retry-After and transient-error backoff, including after restart. Distinguish rate limits, credentials, permissions, missing sources, service failures, malformed metadata, loading, unchecked and successful-empty results in the dialog and list. Product filters show their own relevant errors.
- Add offline/restart/quota/conditional-request/token-boundary and real-browser acceptance. IPC/API/product SDK and formats are unchanged. No executable signing is added.

# 0.1.9 — Provider accounts and background installations

- Authenticate OpenAI through model discovery; keep model availability/errors independent of account authentication.
- Add Anthropic, Google, Ollama and loopback OpenAI-compatible transport adapters, native provider controls, tool/result/vision conversion, signature preservation and token accounting.
- Remember GitHub and provider-specific tokens with Windows user encryption; restore on startup and forget on explicit disconnect. No plaintext storage fallback.
- Reconcile missing/changed installations and project paths on refresh; show Stable labels, product project tabs and larger Settings icon.
- Persist unread release state, add per-product/Add installation badges, show installed versions in gray and unread versions in bold, sort by publication time and omit closed-PR candidates.
- Download in background with progress and optional automatic activation/scheduling; notify on completion and close notification history on outside click.

# Changelog

## 0.1.7 / Product integration services —2026-10-22

Post-MVP owner-approved expansion: products cannot replace/disconnect shared accounts; effective project AI inheritance and testing remain separate. Official public GitHub prepared-release discovery, pending-update badge, persistent Platform-update banner, compatible version picker, bounded hash-verified staging and side-by-side installation reuse deferred activation/rollback. Added persistent Product Storage, sanitized diagnostic export and an empty first-launch Hub. Startup retains selected installations rather than reverting to an older bundled version; settings validate before committing preferences. UI/CLI host version derives from package metadata. [Contract and limits](docs/PRODUCT_RELEASES.md).

## 0.1.6 / Startup recovery — 2026-10-21

Recover settings locks left by terminated Platform processes, including legacy P4/P5 PID-only locks. Preserve active or indeterminate owners and reject malformed/linked locks. Serialize recovery across processes and use per-acquisition tokens so an old close cannot remove a replacement owner. Shared profile settings explain why a stale lock also blocked older extracted builds. No settings reset or project deletion. Added crash, legacy compatibility, live owner, concurrent process and ownership regression tests.

## 0.1.5 / Platform MVP — 2026-10-21

P0–P5 feature scope integrated into main through PR6, including the previously stacked P2–P5 work. Independent account connection now uses a fixed small probe; model/Reasoning Effort remain editable and separately testable after connection. Defaults save without credentials and products retain overrides. Added reference-style gear icons, visible bell in both themes, empty-space deselection, distinct blue active rows and canonical Windows Shell folder opening with surfaced errors. Automatic high-range loopback ports avoid browser-blocked service ports observed in Windows regression.

Math Lab0.1.1 demonstrates independent native documents, reviewed AI operations, default inheritance and project model/reasoning tests. Engine0.0.55 consumes the shared contracts; its script-boundaries CI setup now installs locked SDK dependencies before testing. Public source pins/integrity and prepared ZIP evidence remain reproducible. Local checks: Platform40, Math7, Engine447; browser P1–P5 plus MVP passed. Platform acceptance13 and Documentation15 approved the feature integration; Math acceptance7 passed. Live-provider/interactive native/hardware checks remain separate.

ADR-P0007 moves the still-missing standalone game exporter into its owning Engine build/export plan. It is not implemented by this release. No Unity/shader/compute/GPU milestone credit. Existing recovery refs are preserved; the MVP tag is an additional recovery point. New Platform functionality requires a separately scoped expansion; maintenance can address regressions.

## 0.1.4 / P5 — 2026-10-21 (historical candidate)

Introduced independent Math Lab, stable authenticated editor shells, one hosted editor per project, disconnection/input blocking and reconnection. Added modern native Open/Folder/Save dialogs, recoverable recycling, notification toasts/history and shared AI transport budgets. The final MVP supersedes the candidate account/model UI and export-gate ownership. Earlier reports retain their original evidence and limits.

## 0.1.3 / P4 — 2026-10-21 (review candidate)

Redesigned English Hub with one project/session table and icon actions. Separate Settings pages, shared GitHub/AI account icons, disconnected import gate, light/dark/system appearance, keyboard support and Axiom identity. Added rename, catalog removal and reviewed permanent deletion. Native picker has an owned foreground dialog, cancellation and bounded timeout. Relocatable Windows startup verifies/downloads missing runtimes, installs locked dependencies, opens the browser and retains startup errors. Product installations support compatibility validation, deferred activation and rollback. Game Engine hosted project creation restores its 3D starter scene. Earlier P2/P3 branches and remote CI issues remain separate integration gates.

## 0.1.2 / P3 — 2026-10-21 (review candidate)

Shared provider/turn runtime, cancellation/usage, session credential broker, registry/validator, journal and human diff/review gates. Context, game tools and application transaction remain in Engine. P2 is not integrated by this delivery; real-model evaluation and #55 remain separate.

## 0.1.1 / P2 — 2026-10-21 (review candidate)

Persistent catalog/settings, folder selection/import and session GitHub transport/account with isolated project destinations. HTTPS pinned provider with integrity; selective adoption of native preferences. P1 accepted by the user and integrated after CI.

## 0.1.0 / P1 — 2026-10-21

Local Hub/host, executable descriptor/IPC, revision-aware sessions/save/close, bounded paths and diagnostics. Independent real Engine adapter without format migration or GitHub/AI extraction. Joint and Null browser acceptance; subsequently integrated after CI and manual acceptance.

## P0 — 2026-10-21

Master plan, ownership, preliminary contracts, sessions/AI/compatibility/migration/validation and P0–P5 roadmap. Public MIT by owner decision. No executable extraction in P0.
