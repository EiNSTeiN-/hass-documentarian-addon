# Changelog

## 0.2.51

- Wake open tabs when Library or conversation changes are saved, and avoid
  repeated database work when no changes are waiting.
- Batch streaming text and reasoning updates without dropping content, and keep
  receiving OpenAI responses while local conversation data is being saved.
- Reduce disk writes during downloads, uploads, and other temporary work while
  retaining recovery records for files that must survive a restart.
- Reduce routine log noise from search and indexing maintenance while keeping
  progress, new failures, and recovery visible.

## 0.2.50

- Keep OpenAI WebSocket turns running when local processing is slow and recover
  eligible disconnects automatically, without resending the user's message or
  rerunning completed tools.
- Request detailed reasoning summaries for conversations and keep summaries
  supplied by OpenAI visible through reconnect and reload.
- Keep the same message bubble while sending, queuing, and confirming a message,
  with delivery status and recovery in predictable places.
- Align highlights and image overlays on rotated PDF pages, stop obsolete reads
  when a browser disconnects, and show when a conversation audit is waiting for
  resources.

## 0.2.49

- Continue a tool-using turn over one OpenAI WebSocket until the assistant
  hands control back, and preserve reusable guidance across model calls.
- Open and reconnect to long conversations faster, and keep conversation
  subscriptions and source viewers responsive while ingestion is busy.
- Reduce repeated work during Library startup, source browsing, and retries
  of candidate downloads.
- Keep the original documentation set available after an interrupted
  replacement import.
- Make newly published package templates visible to overlapping searches and
  let ranked package search prepare the metadata it needs.
- Let fresh Home Assistant installs save options without a manual model
  context-window override.
- Refresh the frontend's React, Socket.IO, and build-tool dependencies.

## 0.2.48

- Add a Library cover during initial preparation of a new set, using the
  existing cover-selection rules.
- Save an inspected link with its evidence intact, whether the saved address
  is the original URL or the redirect destination.
- Keep tool status visible until the saved result arrives, and distinguish it
  from waiting for the assistant. The Library conversation has one title bar
  with connection status.
- Reuse the page count when previewing the same PDF and avoid reading older
  transcript attachments when settling tools in a recent turn.

## 0.2.47

- Select GPT-6.2 Sol or Astra, with Sol as the default wherever Documentarian
  chooses a GPT model. Saved conversations keep their recorded models. Use
  `pin:` in add-on options to retain a deliberate override of an earlier default.
- See whether a tool is waiting, executing, interrupted, or finished, and
  whether the conversation is waiting to reconnect or actively reconnecting.
  Connection details explain the outage and the latest attempt.
- Retry recoverable conversation errors without repeating completed effects,
  and download a complete point-in-time transcript ZIP that can resume after
  a connection interruption.
- Bookmark and reload Documentarian pages inside the Home Assistant panel, and
  return to them with browser Back and Forward. This release requires Home
  Assistant Core 2026.2.0 or later.
- Keep saves and realtime updates responsive during history cleanup, and
  preserve exact saved results through resource waits and interrupted recovery.

## 0.2.46

- Continue long tool-using conversations after compaction without replaying
  orphaned tool-search calls or losing selected tool namespaces.
- Resume conversations affected by the tool-search compaction error without
  re-entering the message or repeating completed tool effects, including when
  another retry already failed.

## 0.2.45

- Prepare adjacent PDF pages for faster navigation in conversation and Library
  viewers, without waiting for separate page geometry or ordinary annotations.
- Keep displayed PDF pixels and overlays tied to the same source revision, and
  provide local display-timing diagnostics without blocking viewing.
- Generate conversation titles from the complete first saved user message while
  the agent works, preserving manual renames and conversation ordering.
- Preserve reasoning summaries through live updates, snapshot recovery,
  reconnects and interrupted responses.
- Maximize conversations and other information-dense work dialogs without
  resetting their contents, drafts or progress.
- Improve large-conversation tool-result persistence, settled exports, restart
  recovery, startup progress and retained top-bar conversation targets.

## 0.2.44

- Continue OpenAI Responses from durable provider anchors so later turns and
  tool rounds upload only new input while retaining complete local recovery.
- Reduce response startup and request overhead with local token estimation and
  progressive tool disclosure without removing tools available to the agent.
- Attach multiple photos or files in one selection from the mobile top-bar
  composer.

## 0.2.43

- Keep large package saves connected through durable completion while deferring
  expensive follow-up work outside the MCP request.
- Wait for actual memory capacity during candidate ingestion without counting
  retired parsing work or retained metadata twice.
- Show conversation reasoning and incoming content in place without false
  scroll notices, broken temporary messages, or plain-text documentation-set
  references.

## 0.2.42

- Keep startup and background semantic indexing responsive while saved manuals,
  discovery candidates, knowledge and package templates are reconciled.
- Show accurate conversation-delivery progress, recover safely from a lost
  connection acknowledgement, and keep documentation references clickable
  before the message becomes durable.
- Preserve one realtime publication identity for each accepted conversation,
  source or package through interrupted cleanup and upgrade reconciliation.

## 0.2.41

- Restore startup with candidate-promotion history saved before 0.2.40, while
  preserving accepted manuals, saved operation identities and publication history.
- Resume interrupted candidate acceptance across the upgrade and retain the
  same source on subsequent restarts.
- Include the record identity in candidate-promotion validation failures to
  make startup diagnostics actionable without exposing document contents.

## 0.2.40

- Offer GPT-6.1 Sol, GPT-6 Astra, GPT-6.1 Terra, GPT-6 Sol and GPT-6 Luna in
  every conversation model picker, with GPT-6.1 Sol as the default.
- Upgrade saved GPT-5/o model preferences and offer reasoning settings supported
  by the selected model, while preserving saved conversations and separately
  configured background workloads.
- Read complete source details through the shared HTTP path and keep open
  viewers and drawers aligned through metadata changes, imports and reconnects.
- Improve resource ownership across source ingestion, promotion, refresh and
  metadata reads while preserving parallel work and waiting for available capacity.
- Show explicit retry guidance when a document-renderer child fails, with
  terminal cleanup that permits the next page request to succeed.

## 0.2.39

- Keep independent model tool calls genuinely parallel while calls constrained
  by worker, controller, memory, disk, corpus, or materialization capacity wait
  at that exact resource instead of failing with `concurrency_exhausted`.
- Open conversation surfaces immediately from the user's text, photo, file, or
  existing-conversation intent, then reconcile delivery, queueing, retry, and
  errors inline without acknowledgement-gated UI lag.
- Preserve every emitted tool call's matching output through cancellation and
  bounded workflows, and allow productive tool rounds to finish without an
  arbitrary round ceiling.

## 0.2.38

- Add GPT-5.6 Terra, Sol, and Luna to the in-app model picker, with Terra on
  high reasoning as the default for message composers.
- Generate representative conversation titles with GPT-5.6 Luna on low
  reasoning.

## 0.2.37

- Deliver queued conversation follow-ups automatically when durable turn state
  reaches idle, including after reconnects, missed transient completion events,
  and brief backend cleanup races.
- Preserve queued text and attachments when another turn owns the conversation
  or a send fails, while preventing duplicate sends from repeated snapshots.

## 0.2.36

- Prepare missing or stale semantic vectors inside candidate, saved-resource,
  package-template, and knowledge searches instead of returning a
  `vectors_not_ready` failure.
- Prepare candidate-overlap metadata and accepted-source search indexes inside
  the originating tool call, with shared ownership for concurrent calls.
- Prepare package-catalog metadata for package inventory and search without
  asking the agent or user to run a separate repair step.

## 0.2.35

- Keep the conversation token footer cumulative while realtime tool activity
  resynchronizes or a failed turn is being durably finalized.
- Keep conversations resumable when a turn is stopped during tool use by
  preserving completed results and recording an interruption result for every
  unfinished tool call.

## 0.2.34

- Trust conversations after Documentarian accepts them so add-on startup does
  not rescan the complete local conversation store.
- Audit every portable conversation batch before its first conversation is
  published, including the proposed combined conversation hierarchy.
- Add an **Audit conversations** menu action with read-only structural and
  relationship progress, detailed findings, and resumable realtime status.

## 0.2.33

- Strengthen release validation across conversations, search, browser flows,
  saved-data restores, and both supported Home Assistant architectures while
  keeping the add-on's product behavior unchanged from 0.2.32.

## 0.2.32

- Let searches, document processing, imports, saved-data recovery, and other
  long-running work finish at their natural pace instead of failing only
  because a fixed amount of time elapsed.
- Keep startup, readiness, lazy loading, and transient reads recovering
  automatically until they succeed, encounter a concrete failure, or are
  canceled by the user.
- Wait through temporary local database and resource contention while retaining
  reliable recovery when an external connection or worker genuinely stops.

## 0.2.31

- Open a newly created conversation immediately after sending a message from a
  documentation set instead of showing the Conversations empty state.
- Read requested manual pages reliably when an agent selects one page, several
  pages, or an inclusive page range.
- Make saved-document search ready automatically when its search index needs
  rebuilding, with a guided repair-and-retry action when preparation cannot
  complete automatically.

## 0.2.30

- Show clear, product-facing progress labels while Documentarian starts instead
  of exposing internal phase names in the Home Assistant tab.
- Open the workbench as soon as backend startup completes, and keep a live
  backend running when deeper diagnostic health checks are slow or temporarily
  unavailable.
- Reuse a durable successful safety check for unchanged saved conversations,
  while automatically running the full check again whenever relevant stored
  conversation state changes.

## 0.2.29

- Serve the ingress frontend and controlled startup-status endpoint before
  configuration preflight and backend recovery, so the Documentarian tab stays
  inspectable throughout a slow boot.
- Report bounded, redacted setup, publication, index-recovery, and storage-audit
  phases in add-on logs and the startup screen, then enter the workbench
  automatically when the backend becomes ready.
- Allow durable startup recovery to converge without a total wall-clock
  deadline while preserving process-exit detection, bounded individual probes,
  post-start liveness supervision, and controlled shutdown deadlines.

## 0.2.28

- Recover retained legacy source-corpus mutation records during cold upgrades
  instead of sending them through incompatible realtime-owner recovery.
- Allow bounded durable cold-start recovery up to 120 seconds while preserving
  the separate 30-second nginx startup and Home Assistant controlled-stop
  deadlines.

## 0.2.27

- Use durable OpenAI embeddings for semantic search across saved
  documentation, candidates, knowledge, links, packages, and package templates,
  with bounded paging and certified index generations.
- Scale corpus-wide retrieval and information-package materialization with
  paginated references, bounded query budgets, explicit scope selection, and
  atomic package replacement.
- Make documentation sets, sources, candidates, saved files, packages,
  templates, conversations, imports, and realtime publications transactional
  and crash recoverable across concurrent processes.
- Detect, quarantine, and recover stale or malformed indexes, durable records,
  PDF text layers, and viewer render caches without publishing partial state.
- Add configurable admission, memory, disk, upload, archive, and concurrency
  boundaries that prevent accidental local resource exhaustion while keeping
  large single-user workflows usable.
- Ship and validate a fixed SQLite 3.51.3 runtime, explicit runtime-store
  ownership, stopped-data migration, and cold upgrade/restore contracts for
  Home Assistant backups.
- Supervise the backend, nginx, and helper processes with truthful liveness and
  readiness checks, bounded graceful shutdown, watchdog support, and strict
  loopback/ingress access boundaries.
- Add durable optional per-tool Home Assistant approval policies and recovery
  cards while keeping tools approval-free unless the user selects Ask.
- Preserve structured multimodal tool outputs, classify weak PDF extraction
  and OCR need, and return consistent recoverable receipts for visual source
  failures.
- Manage OpenAI attachment-file ownership and cache validation so expired,
  malformed, or imported provider ids are repaired without losing the local
  attachment.
- Retry transient frontend reads, realtime snapshots, document assets, and
  thumbnail generation automatically with bounded backoff, visible countdowns,
  and persistent manual Retry actions after exhaustion.
- Load all Library and documentation covers on the first navigation, lazy-load
  large frontend features safely, and add polished responsive pages for every
  saved resource type.
- Add a production-backed component catalog with desktop/mobile viewport
  controls, executable loading and recovery states, accessibility auditing, and
  bundle-size enforcement.
- Bound the application diagnostic log with rotation and keep it in temporary
  storage so Home Assistant backups contain durable application data rather
  than transient logs.
- Add correlated operational metrics, logs, and traces with finite local
  retention and isolated diagnostic proofs.

## 0.2.26

- Add PDF image metadata tools so agents can list source-document images by
  page, coordinates, dimensions, and saved annotations, retrieve individual
  images, and build up source-image annotations as images are inspected.
- Render inline source-image citations in agent responses, including standalone
  visual references, document-viewer image highlighting, and annotation
  captions for referenced images.
- Add agent-driven set cover selection from saved files or source-document
  crops, with visual crop confirmation guidance and unified `set_cover` /
  `remove_cover` tooling across all cover sources.
- Expose `sets:list` to the main agent so broad set-maintenance requests can
  enumerate saved documentation sets directly.
- Preserve reasoning dependencies across conversation compaction and show
  compaction events inline in the conversation timeline.
- Display token usage from Responses API totals and propagate resource updates
  over realtime events so Library views refresh cover changes across tabs.
- Improve in-conversation tool bubbles and visual-content prompt guidance so
  users can understand tool calls without opening raw JSON and agents know to
  show visual content through inline citations.
- Keep the local Docker Compose nginx proxy aligned with the checked-in add-on
  proxy template so drag, paste, and file-picker uploads use the backend
  `/api/attachments` endpoint without stale trailing-slash redirects.
## 0.2.25

- Fix pasted file and image uploads in the Home Assistant add-on by preventing
  the nginx proxy from redirecting `POST /api/attachments` to a trailing-slash
  URL.

## 0.2.24

- Fix the optional workbench MCP webhook proxy so streamable HTTP clients can
  initialize against the public webhook URL without `/mcp` returning HTTP 405.
- Generate refreshed proxy configs with the backend `/mcp/` target and print
  the public webhook URL in add-on logs while keeping the internal proxy token
  private.

## 0.2.23

- Constrain the backend-starting notice to the library content width and keep
  the stable library surface visible during startup retry polling.

## 0.2.22

- Make the shared nginx front door re-resolve the backend upstream so local
  Docker Compose testing recovers when the backend container is recreated while
  nginx remains running.

## 0.2.21

- Rewrite the built frontend shell from Home Assistant's `X-Ingress-Path`
  header so JavaScript, CSS, favicon, API, and Socket.IO requests stay under
  the add-on panel path.
- Run the nginx reverse proxy in the default local Docker Compose stack so
  local testing uses the same front door as the Home Assistant add-on.
- Add a built-in loading shell that remains visible while the backend becomes
  available.

## 0.2.20

- Add an nginx front door for the add-on so Home Assistant can show the
  Documentarian frontend and `/addon-health` before the backend finishes
  startup.
- Move slow backend startup maintenance into background work so `/api/health`
  becomes available promptly.
- Preserve Home Assistant ingress restrictions through the nginx proxy without
  treating loopback itself as an allowed browser client.
- Return structured `backend_starting` JSON while the backend is unavailable,
  and make the frontend retry that state automatically.

## 0.2.19

- Add startup phase timing logs for the backend and Home Assistant add-on
  bootstrap path while keeping proxy secrets out of logs.
- Defer optional Home Assistant MCP status and tool-list work so the Library UI
  and backend health endpoint become available sooner.
- Cache Home Assistant MCP status/tool-list failures briefly, with explicit
  refresh and diagnostics paths still forcing live checks.
- Lazy-start the Documentarian workbench MCP session manager on first `/mcp`
  use and keep disabled proxy reload failures retryable in the background.

## 0.2.18

- Keep Documentarian running when the optional workbench MCP webhook proxy
  cannot register with Home Assistant Core immediately.
- Retry Home Assistant config-entry registration in the background so transient
  Core API 502s or first-install Core restarts do not force add-on restart
  loops.

## 0.2.17

- Confirm browser live-camera capture works in the actual Home Assistant mobile
  app and can send captured photo attachments to an agent.
- Reduce snapshot encoding work for large camera frames while preserving
  enough resolution for appliance labels and tags.

## 0.2.16

- Replace the mobile `Take photo` attachment action with a browser camera
  stream capture modal for Home Assistant add-on feasibility testing.
- Keep `Camera roll` as a separate image picker fallback when live camera
  access is unavailable or denied.

## 0.2.15

- Add an optional disabled-by-default workbench MCP webhook proxy that exposes
  Documentarian's own MCP tools through a generated Home Assistant
  `/api/webhook/mcp_...` URL.
- Install and reload a bundled Home Assistant custom integration that forwards
  webhook traffic to the Documentarian backend MCP endpoint after a health
  check.
- Protect the internal add-on hop with a generated backend token and document
  webhook rotation through the add-on options.

## 0.2.14

- Show saved structured package references on package pages, package modals,
  and conversation reference modals even when package prose does not include
  inline citation markers.
- Preserve package reference page locators and highlight text when opening
  linked source documents from the structured reference list.
- Tighten package-authoring guidance so generated durable packages prefer
  useful inline citations while still saving complete structured references.

## 0.2.13

- Polish Library loading placeholders so empty and loading states match the
  saved documentation card layout.
- Improve Home Assistant MCP settings diagnostics for configured URLs and make
  the settings modal usable on mobile viewports.
- Snap compact modals and drawers to the viewport on smaller screens and keep
  conversation content from overflowing message boundaries.

## 0.2.12

- Probe Home Assistant MCP internal URL candidates before saving them, using
  Supervisor IP and hostname metadata before slug-derived fallbacks.
- Keep failed raw slug candidates diagnostic-only so unresolved add-on DNS names
  are not persisted as working Home Assistant MCP URLs.
- Redact Home Assistant MCP probe diagnostics by default while preserving an
  explicit reveal action for local troubleshooting.

## 0.2.11

- Replace the native remote Home Assistant MCP connector with backend-local MCP
  access that exposes selected Home Assistant tools as ordinary Documentarian
  function tools.
- Add Home Assistant MCP tool exposure controls for exposing all discovered
  tools or selecting exact tool names.
- Show Home Assistant MCP backend diagnostics and structured tool-list errors
  in the settings modal.
- Treat saved Webhook Proxy MCP URLs as stale and re-discover the internal
  `ha-mcp` server URL from Supervisor after confirmation.

## 0.2.10

- Run archive imports as background jobs so large restores can progress through
  Home Assistant ingress without a long synchronous HTTP request timing out.
- Add import duplicate handling choices for skipping existing resources or
  replacing them by id, with progress and per-item failure reporting.
- Recover running import status after modal reopen or page refresh and keep
  successful durable imports from being marked failed when realtime
  notifications are unavailable.

## 0.2.9

- Remove deferred loading from the native Home Assistant MCP Responses tool so
  OpenAI can import the remote tool list without requiring tool search.
- Add a Home Assistant MCP Test action that makes a real Responses API request
  and shows the raw diagnostic transcript, including the MCP URL and API error
  details.

## 0.2.8

- Add Home Assistant MCP settings so saved runtime MCP URLs can be refreshed,
  forgotten, or re-discovered without editing add-on files.
- Let imports continue when an archive contains duplicate data members by
  using the first validated copy and reporting a warning.
- Avoid writing duplicate child-conversation members into new export archives.

## 0.2.7

- Require Home Assistant MCP auto-configuration to use the Nabu Casa / Webhook
  Proxy for HA MCP `/api/webhook/mcp_...` endpoint instead of falling back to a
  direct MCP add-on secret path.
- Retry conversations without the optional Home Assistant MCP tool when OpenAI
  cannot retrieve the remote MCP tool list, so the agent can explain the
  connector issue instead of ending with an error-only turn.

## 0.2.6

- Upload import archives in browser-sized chunks so large exports can be
  previewed and restored through Home Assistant ingress and proxied add-on
  access.

## 0.2.5

- Fix Home Assistant MCP Confirm when Supervisor rejects direct reads of the
  Webhook Proxy add-on options.
- Use the documented add-on info endpoint for Home Assistant MCP option
  discovery and avoid returning ingress-transformable 502 responses for
  auto-configuration failures.

## 0.2.4

- Prefer the `ha-mcp` Webhook Proxy add-on when auto-configuring Home
  Assistant MCP from the main UI Confirm action.
- Show concise API error messages when Home Assistant ingress returns an HTML
  error page.

## 0.2.3

- Add a Camera attachment action to all message composers so mobile users can
  capture appliance tags and other photos directly.
- Reduce export archive size by omitting transient candidates, viewer caches,
  generated indexes, lock files, and model upload caches, and use staged
  browser-native export downloads for large archives.

## 0.2.2

- Auto-configure Home Assistant MCP from the detected `ha-mcp` add-on after
  the user confirms the main UI prompt.

## 0.2.1

- Fix live Home Assistant MCP tool bubbles so completed calls render as
  completed instead of remaining in the working state.

## 0.2.0

- Add optional Home Assistant MCP connection settings and autodetection support.
- Expose Home Assistant MCP to the main Documentarian agent as a native
  Responses API MCP tool when an OpenAI-reachable URL is configured.

## 0.1.3

- Allow Socket.IO to complete connections through Home Assistant ingress origins.

## 0.1.2

- Suppress disabled OpenTelemetry export warnings during Home Assistant add-on startup.

## 0.1.1

- Remove the custom AppArmor profile so Home Assistant uses its default profile.

## 0.1.0

- Initial private development add-on packaging for Documentarian.
