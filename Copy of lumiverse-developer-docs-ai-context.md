# Lumiverse Developer Docs - AI Context Archive

Source root: https://docs.lumiverse.chat/
Generated: 2026-05-23T22:03:18.322Z
Pages captured: 72

This file is organized for AI context ingestion. Each page keeps its source URL, title, headings, tables, lists, and code blocks where present.

## Coverage Inventory

| # | Page | URL |
| --- | --- | --- |
| 1 | Spindle Extension Developer Guide | https://docs.lumiverse.chat/ |
| 2 | Quick Start | https://docs.lumiverse.chat/getting-started/quick-start/ |
| 3 | Backend API | https://docs.lumiverse.chat/backend-api/ |
| 4 | Frontend API | https://docs.lumiverse.chat/frontend-api/ |
| 5 | Lifecycle | https://docs.lumiverse.chat/lifecycle/ |
| 6 | Examples | https://docs.lumiverse.chat/examples/ |
| 7 | REST API Reference | https://docs.lumiverse.chat/rest-api/ |
| 8 | Manifest (spindle.json) | https://docs.lumiverse.chat/getting-started/manifest/ |
| 9 | Permissions | https://docs.lumiverse.chat/getting-started/permissions/ |
| 10 | Backend Capabilities | https://docs.lumiverse.chat/getting-started/capabilities/ |
| 11 | Runtime Modes | https://docs.lumiverse.chat/getting-started/runtime/ |
| 12 | TypeScript Setup | https://docs.lumiverse.chat/getting-started/typescript-setup/ |
| 13 | Events | https://docs.lumiverse.chat/backend-api/events/ |
| 14 | Macros | https://docs.lumiverse.chat/backend-api/macros/ |
| 15 | Interceptors | https://docs.lumiverse.chat/backend-api/interceptors/ |
| 16 | Context Handlers | https://docs.lumiverse.chat/backend-api/context-handlers/ |
| 17 | LLM Tools | https://docs.lumiverse.chat/backend-api/llm-tools/ |
| 18 | Generation | https://docs.lumiverse.chat/backend-api/generation/ |
| 19 | Image Generation | https://docs.lumiverse.chat/backend-api/image-generation/ |
| 20 | Theme | https://docs.lumiverse.chat/backend-api/theme/ |
| 21 | Storage | https://docs.lumiverse.chat/backend-api/storage/ |
| 22 | Shared RPC Pool | https://docs.lumiverse.chat/backend-api/shared-rpc-pool/ |
| 23 | Ephemeral Storage | https://docs.lumiverse.chat/backend-api/ephemeral-storage/ |
| 24 | Variables | https://docs.lumiverse.chat/backend-api/variables/ |
| 25 | Tokens | https://docs.lumiverse.chat/backend-api/tokens/ |
| 26 | Characters | https://docs.lumiverse.chat/backend-api/characters/ |
| 27 | Chats | https://docs.lumiverse.chat/backend-api/chats/ |
| 28 | Presets | https://docs.lumiverse.chat/backend-api/presets/ |
| 29 | World Books | https://docs.lumiverse.chat/backend-api/world-books/ |
| 30 | Regex Scripts | https://docs.lumiverse.chat/backend-api/regex-scripts/ |
| 31 | Databanks | https://docs.lumiverse.chat/backend-api/databanks/ |
| 32 | Memories | https://docs.lumiverse.chat/backend-api/memories/ |
| 33 | Personas | https://docs.lumiverse.chat/backend-api/personas/ |
| 34 | Council | https://docs.lumiverse.chat/backend-api/council/ |
| 35 | Chat Mutation | https://docs.lumiverse.chat/backend-api/chat-mutation/ |
| 36 | Event Tracking | https://docs.lumiverse.chat/backend-api/event-tracking/ |
| 37 | Secure Enclave | https://docs.lumiverse.chat/backend-api/secure-enclave/ |
| 38 | CORS Proxy | https://docs.lumiverse.chat/backend-api/cors-proxy/ |
| 39 | OAuth Callbacks | https://docs.lumiverse.chat/backend-api/oauth/ |
| 40 | Logging | https://docs.lumiverse.chat/backend-api/logging/ |
| 41 | Toast Notifications | https://docs.lumiverse.chat/backend-api/toast/ |
| 42 | Text Editor | https://docs.lumiverse.chat/backend-api/text-editor/ |
| 43 | Modal | https://docs.lumiverse.chat/backend-api/modal/ |
| 44 | Push Notifications | https://docs.lumiverse.chat/backend-api/push-notifications/ |
| 45 | Web Search | https://docs.lumiverse.chat/backend-api/web-search/ |
| 46 | User Context | https://docs.lumiverse.chat/backend-api/user-presence/ |
| 47 | Backend-to-Frontend Communication | https://docs.lumiverse.chat/backend-api/frontend-communication/ |
| 48 | Frontend Process Lifecycle | https://docs.lumiverse.chat/backend-api/frontend-processes/ |
| 49 | Backend Process Lifecycle | https://docs.lumiverse.chat/backend-api/backend-processes/ |
| 50 | Command Palette Commands | https://docs.lumiverse.chat/backend-api/commands/ |
| 51 | UI Automation | https://docs.lumiverse.chat/backend-api/ui-automation/ |
| 52 | Version | https://docs.lumiverse.chat/backend-api/version/ |
| 53 | DOM Helper | https://docs.lumiverse.chat/frontend-api/dom-helper/ |
| 54 | UI Events Helper | https://docs.lumiverse.chat/frontend-api/ui-events-helper/ |
| 55 | Frontend Events | https://docs.lumiverse.chat/frontend-api/events/ |
| 56 | UI Placement API | https://docs.lumiverse.chat/frontend-api/ui-placement/ |
| 57 | Shared Components | https://docs.lumiverse.chat/frontend-api/shared-components/ |
| 58 | Frontend-to-Backend Communication | https://docs.lumiverse.chat/frontend-api/backend-communication/ |
| 59 | Frontend Process Lifecycle | https://docs.lumiverse.chat/frontend-api/processes/ |
| 60 | Message Tag Interceptors | https://docs.lumiverse.chat/frontend-api/message-tags/ |
| 61 | File Uploads | https://docs.lumiverse.chat/frontend-api/file-uploads/ |
| 62 | Minimal Backend Extension | https://docs.lumiverse.chat/examples/minimal-backend/ |
| 63 | Prompt Interceptor Extension | https://docs.lumiverse.chat/examples/prompt-interceptor/ |
| 64 | Frontend-Only UI Extension | https://docs.lumiverse.chat/examples/frontend-only/ |
| 65 | Full-Stack Extension (Backend + Frontend) | https://docs.lumiverse.chat/examples/full-stack/ |
| 66 | Frontend Process Watchdog | https://docs.lumiverse.chat/examples/frontend-process-watchdog/ |
| 67 | Backend Process Watchdog | https://docs.lumiverse.chat/examples/backend-process-watchdog/ |
| 68 | Macro Interceptor | https://docs.lumiverse.chat/backend-api/macro-interceptor/ |
| 69 | World Info Interceptor | https://docs.lumiverse.chat/backend-api/world-info-interceptor/ |
| 70 | Message Content Processor | https://docs.lumiverse.chat/backend-api/message-content-processor/ |
| 71 | HTML Islands | https://docs.lumiverse.chat/frontend-api/html-islands/ |
| 72 | Extension-Owned Character Gallery | https://docs.lumiverse.chat/examples/character-gallery/ |

## Pages

---

# 1. Spindle Extension Developer Guide

Source: https://docs.lumiverse.chat/

Description: Build extensions for Lumiverse using Spindle

## Spindle Extension Developer Guide

Build extensions for Lumiverse using Spindle — an isolated extension system with backend runtimes, safe DOM injection, and a tiered permission model.

---

> **Runtime rollout update**
>
> Backend extensions now default to `process` mode instead of the legacy `worker` mode. The extension API is unchanged, but backend execution now runs in a separate Bun subprocess by default. See [Runtime Modes](https://docs.lumiverse.chat/getting-started/runtime/) for details, platform behavior, and opt-in runtime instrumentation.

### What is Spindle?

Spindle is Lumiverse's extension framework. It lets you add custom functionality to Lumiverse through isolated modules that run in backend runtimes and/or in the browser.

**Backend modules** run in isolated runtimes with access to the `spindle` global API — events, storage, LLM generation, macros, and more. Depending on server configuration, that runtime may be a Bun subprocess, a sandboxed subprocess, or a legacy worker thread.

**Frontend modules** run in the browser with APIs for direct host DOM rendering, event handling, backend communication, and isolated sandbox frames when needed. All injected HTML is sanitized through DOMPurify.

### Key Features

- **Event-driven** — subscribe to any Lumiverse lifecycle event
- **Custom macros** — register `{{macros}}` for use in prompts and preset blocks
- **LLM generation** — fire raw, quiet, or batch generations programmatically
- **Prompt interceptors** — modify the assembled prompt before it reaches the LLM
- **Scoped storage** — private file storage per extension, per user, or ephemeral with TTL
- **Secure enclave** — AES-256-GCM encrypted secret storage for API keys and tokens
- **Safe DOM injection** — inject sanitized HTML and CSS via the frontend DOM helper
- **Isolated iframe widgets** — opt into host-managed sandbox frames for scriptable child documents
- **UI placements** — drawer tabs, floating widgets, dock panels, input bar actions
- **CORS proxy** — make HTTP requests through the server, bypassing browser restrictions
- **OAuth support** — full OAuth PKCE flow with callback handler registration

### Quick Links

- [Quick Start](https://docs.lumiverse.chat/getting-started/quick-start/) — get your first extension running
- [Manifest Reference](https://docs.lumiverse.chat/getting-started/manifest/) — configure `spindle.json`
- [Permissions](https://docs.lumiverse.chat/getting-started/permissions/) — understand the permission model
- [Backend Capabilities](https://docs.lumiverse.chat/getting-started/capabilities/) — opt out of install-time scanner blocks
- [Runtime Modes](https://docs.lumiverse.chat/getting-started/runtime/) — understand `process`, `sandbox`, and `worker`
- [Backend API](https://docs.lumiverse.chat/backend-api/) — the `spindle` global reference
- [Frontend API](https://docs.lumiverse.chat/frontend-api/) — the `ctx` context reference
- [Examples](https://docs.lumiverse.chat/examples/) — complete working extensions
- [REST API](https://docs.lumiverse.chat/rest-api/) — manage extensions via HTTP

---

# 2. Quick Start

Source: https://docs.lumiverse.chat/getting-started/quick-start/

Description: Build extensions for Lumiverse using Spindle

## Quick Start

### Extension Structure

```
my-extension/
├── spindle.json          # required — extension manifest
├── src/
│   ├── backend.ts        # runs in an isolated Bun worker
│   └── frontend.ts       # runs in the browser
├── dist/                 # compiled output
│   ├── backend.js
│   └── frontend.js
├── tsconfig.json
└── package.json
```

1. Create a GitHub repo with this structure
2. Add a `spindle.json` manifest
3. Write your backend and/or frontend modules
4. Build to `dist/` (or let Lumiverse auto-build from `src/`)
5. Users install via the Extensions panel or `POST /api/v1/spindle/install`

### Backend vs Frontend

Extensions can have a **backend module**, a **frontend module**, or both.

- **Backend** (`dist/backend.js`) — runs in an isolated Bun worker thread. Has access to the `spindle` global API. Cannot access the DOM or Lumiverse internals directly.
- **Frontend** (`dist/frontend.js`) — loaded in the browser via dynamic import. Receives a context object for DOM rendering, events, and backend communication. Most extension UI should render directly into host DOM roots with `ctx.dom.*` or `ctx.ui.*`. For form atoms, model pickers, and searchable selects, mount Lumiverse's first-party components via `ctx.components.*` so your UI inherits the host theme automatically. When you need isolated scriptable HTML, use the host-managed `ctx.dom.createSandboxFrame()` or `ctx.messages.renderWidget()` APIs instead of creating raw iframes.

If your `dist/` folder doesn't exist but `src/backend.ts` and/or `src/frontend.ts` do, Lumiverse will auto-build them with `bun build` on install.

### Next Steps

- [Configure your manifest](https://docs.lumiverse.chat/getting-started/manifest/)
- [Understand permissions](https://docs.lumiverse.chat/getting-started/permissions/)
- [Set up TypeScript](https://docs.lumiverse.chat/getting-started/typescript-setup/)

---

# 3. Backend API

Source: https://docs.lumiverse.chat/backend-api/

Description: Build extensions for Lumiverse using Spindle

## Backend API

Your backend module runs in an isolated Bun worker thread. The `spindle` global is automatically available — no imports needed.

For TypeScript support, add this at the top of your backend file:

```
declare const spindle: import('lumiverse-spindle-types').SpindleAPI
```

### API Surface

| Category | Permission | Description |
| --- | --- | --- |
| Events | Free | Subscribe to Lumiverse lifecycle events |
| Macros | Free | Register custom {{macros}} for prompts |
| Interceptors | interceptor | Modify the prompt before it reaches the LLM |
| Context Handlers | context_handler | Enrich the generation context before assembly |
| Macro Interceptor | macro_interceptor | Transform raw templates before macro parsing/dispatch |
| World Info Interceptor | generation | Disable world info entries or override their content before activation |
| Message Content Processor | chat_mutation | Transform message content before it is written to the database |
| LLM Tools | tools | Register function-calling tools + Council-eligible tools |
| Generation | generation | Fire LLM generations + inspect connections |
| Image Generation | image_gen | Generate images via image gen connection profiles |
| Images | images | Read, upload, filter, and delete stored images |
| Theme | app_manipulation | Apply CSS variable overrides on top of the user's theme |
| Storage | Free | Scoped file storage (extension + per-user) |
| Shared RPC Pool | Free | Cross-extension latest-state and on-demand reads across the worker isolation boundary |
| Ephemeral Storage | ephemeral_storage | Temporary storage with TTL and quotas |
| Variables | Free | Local (chat-scoped) and global variable access |
| Tokens | Free | Count text, message arrays, or stored chats against an explicit model or the main/sidecar model |
| Characters | characters | CRUD on character cards |
| Chats | chats | CRUD on chat sessions + active chat |
| Presets | presets | CRUD on user presets, prompt blocks, and category groups |
| World Books | world_books | CRUD on world books and entries |
| Regex Scripts | regex_scripts | CRUD on regex scripts (find/replace rules) |
| Databanks | databanks | CRUD on databanks and their documents |
| Memories | memories | Memory Cortex (entities, relations, vaults, consolidations) + long-term chat memory CRUD |
| Personas | personas | CRUD on personas + active switching + attached world books |
| Council | Free | Read the active council members and configuration |
| Chat Mutation | chat_mutation | Read and modify chat messages |
| Event Tracking | event_tracking | Structured telemetry and analytics |
| Secure Enclave | Free | Encrypted secret storage |
| CORS Proxy | cors_proxy | Server-side HTTP requests |
| OAuth | oauth | OAuth callback handler registration |
| Logging | Free | Server console logging |
| Toast Notifications | Free | Show success/warning/error/info toasts in the frontend |
| Text Editor | Free | Open the full-screen text editor modal with macro highlighting |
| Modal | Free | Open a system-themed modal overlay with structured content |
| Input Prompt | Free | Present a text input modal and await the user's response |
| Push Notifications | push_notification | Send OS-level push notifications to user devices |
| Web Search | web_search | Run searches via the user's configured search provider (SearXNG) and read the safe view of their web search settings |
| User Context | Free | Check user visibility and read extension-facing user roles |
| Frontend Communication | Free | Message passing to/from frontend |
| Frontend Process Lifecycle | Free | Spawn and supervise long-lived frontend-side controllers |
| Backend Process Lifecycle | Free | Spawn and supervise isolated backend subprocesses |
| Commands | Free | Register custom commands in the command palette (Cmd/Ctrl+K) |
| Version | Free | Read the backend and frontend semantic versions |

---

# 4. Frontend API

Source: https://docs.lumiverse.chat/frontend-api/

Description: Build extensions for Lumiverse using Spindle

## Frontend API

Your frontend module must export a `setup(ctx)` function. It receives a `SpindleFrontendContext` for host DOM rendering, events, backend communication, and opt-in sandbox frames.

```
import type { SpindleFrontendContext } from 'lumiverse-spindle-types'

export function setup(ctx: SpindleFrontendContext) {
  // Your initialization code here

  // Return a cleanup function (optional)
  return () => {
    ctx.dom.cleanup()
  }
}
```

Alternatively, export a `teardown()` function:

```
export function setup(ctx: SpindleFrontendContext) {
  // init
}

export function teardown() {
  // cleanup
}
```

### API Surface

Frontend UI can follow two supported rendering paths:

- direct host rendering through `ctx.dom.*` and `ctx.ui.*`
- isolated iframe rendering through `ctx.dom.createSandboxFrame(...)` and `ctx.messages.renderWidget(...)`

| Category | Permission | Description |
| --- | --- | --- |
| DOM Helper | Free | Inject sanitized HTML/CSS in the host DOM and create host-managed sandbox frames |
| UI Event Helpers | Free | Keyboard/Drawer/Settings state and DOM Action delegation |
| HTML Islands | Free | Auto-isolation of styled HTML in messages, and how to opt out |
| Events | Free | Subscribe to WebSocket events, emit custom events |
| UI Placement | Varies | Drawer tabs, float widgets, dock panels, modals, context menus, input bar actions |
| Shared Components | Free | Mount Lumiverse's first-party React components — model picker, form atoms, searchable selects, pagination — into extension-owned DOM |
| Backend Communication | Free | Send/receive messages to/from backend worker |
| Frontend Process Lifecycle | Free | Register backend-spawned frontend process handlers |
| Message Tags | Free | Intercept custom XML tags in chat messages |
| File Uploads | Free | Open file picker and read selected files |

---

# 5. Lifecycle

Source: https://docs.lumiverse.chat/lifecycle/

Description: Build extensions for Lumiverse using Spindle

## Lifecycle

### Installation

1. User provides a GitHub URL
2. Lumiverse clones the repo to `{DATA_DIR}/extensions/{identifier}/repo/`
3. Reads and validates `spindle.json`
4. If no `dist/` folder exists, runs `bun build` on `src/backend.ts` and `src/frontend.ts`
5. Extension is registered in the database
6. Backend runtime is started if the extension is enabled

### Enable / Disable

- **Enable:** starts the backend runtime and schedules the frontend module to load
- **Disable:** sends `shutdown` to the backend runtime (5s grace period), tears down the frontend module, unregisters all macros/interceptors/tools/context handlers, and stops any active frontend processes owned by the extension

By default, backend runtimes start in `process` mode. See [Runtime Modes](https://docs.lumiverse.chat/getting-started/runtime/) for platform-specific behavior.

### Update

1. Runs `git pull` in the extension's repo directory
2. Re-reads `spindle.json`
3. Rebuilds from source if needed
4. Restarts the backend runtime if the extension was running

### Removal

1. Stops the backend runtime
2. Deletes the database row (cascades permission grants)
3. Deletes the extension directory (repo + storage)

### Startup Order

On Lumiverse boot, all enabled extensions are started after database migrations complete. Extensions should not depend on a specific load order.

---

# 6. Examples

Source: https://docs.lumiverse.chat/examples/

Description: Build extensions for Lumiverse using Spindle

## Examples

Complete working extension examples to get you started.

| Example | Type | Permissions | Description |
| --- | --- | --- | --- |
| Minimal Backend | Backend only | None | Message counter with a custom macro |
| Prompt Interceptor | Backend only | interceptor | Modify generation tone via a frontend-controlled setting |
| Frontend Only | Frontend only | None | Live word counter badge |
| Full Stack | Backend + Frontend | cors_proxy, generation | External API bridge with UI |
| Character Gallery | Backend + Frontend | images, image_gen, chats | Extension-owned per-character image gallery with thumbnail retrieval |
| Frontend Process Watchdog | Backend + Frontend | None | Supervised frontend loop with ready/heartbeat/stop lifecycle |
| Backend Process Watchdog | Backend + Frontend | None | Supervised backend subprocess with ready/heartbeat/stop lifecycle |

---

# 7. REST API Reference

Source: https://docs.lumiverse.chat/rest-api/

Description: Build extensions for Lumiverse using Spindle

## REST API Reference

Lumiverse exposes two useful HTTP surfaces for developers:

- the app's core `/api/v1/settings` endpoints for persisted user preferences
- the `/api/v1/spindle/*` endpoints for managing installed extensions

### Settings API

Use the settings endpoints when you need to inspect or update persisted host preferences.

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | /api/v1/settings | List all settings as { key, value, updated_at }[] |
| GET | /api/v1/settings/:key | Get a single setting row |
| PUT | /api/v1/settings | Bulk upsert settings from a flat { key: value } object |
| PUT | /api/v1/settings/:key | Upsert one setting from { value } |
| DELETE | /api/v1/settings/:key | Delete a single setting row |

#### Landing Page Display Settings

The landing page layout is controlled by persisted display settings:

| Key | Type | Description |
| --- | --- | --- |
| landingPageLayoutMode | 'cards' \\| 'compact' | Switches the home screen between the existing card gallery and the compact adaptive recent-chat list. |
| landingPageChatsDisplayed | number | Controls the recent-chat batch size loaded per request. |

```
# Switch the landing page to the compact adaptive list view
curl -X PUT http://localhost:7860/api/v1/settings/landingPageLayoutMode \
  -H 'Content-Type: application/json' \
  -d '{ "value": "compact" }'

# Or update multiple display settings in one request
curl -X PUT http://localhost:7860/api/v1/settings \
  -H 'Content-Type: application/json' \
  -d '{
    "landingPageLayoutMode": "compact",
    "landingPageChatsDisplayed": 24
  }'
```

### Spindle Extension Endpoints

Extensions can also be managed via the HTTP API.

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | /api/v1/spindle | List all installed extensions |
| POST | /api/v1/spindle/install | Install from { github_url } |
| POST | /api/v1/spindle/:id/update | Pull latest + rebuild |
| DELETE | /api/v1/spindle/:id | Remove extension |
| POST | /api/v1/spindle/:id/enable | Enable + start worker |
| POST | /api/v1/spindle/:id/disable | Disable + stop worker |
| GET | /api/v1/spindle/:id/permissions | Get requested and granted permissions |
| POST | /api/v1/spindle/:id/permissions | Grant/revoke: { grant: [...], revoke: [...] } |
| GET | /api/v1/spindle/:id/manifest | Get parsed spindle.json |
| GET | /api/v1/spindle/tools | List all registered LLM tools |
| GET | /api/v1/spindle/:id/frontend | Serve frontend JS bundle |

### Install

```
curl -X POST http://localhost:7860/api/v1/spindle/install \
  -H 'Content-Type: application/json' \
  -d '{ "github_url": "https://github.com/you/my-extension" }'
```

### Manage Permissions

```
# View permissions
curl http://localhost:7860/api/v1/spindle/my_extension/permissions

# Grant permissions
curl -X POST http://localhost:7860/api/v1/spindle/my_extension/permissions \
  -H 'Content-Type: application/json' \
  -d '{ "grant": ["generation", "interceptor"] }'

# Revoke permissions
curl -X POST http://localhost:7860/api/v1/spindle/my_extension/permissions \
  -H 'Content-Type: application/json' \
  -d '{ "revoke": ["cors_proxy"] }'
```

### Enable / Disable

```
# Enable
curl -X POST http://localhost:7860/api/v1/spindle/my_extension/enable

# Disable
curl -X POST http://localhost:7860/api/v1/spindle/my_extension/disable
```

### Update

```
curl -X POST http://localhost:7860/api/v1/spindle/my_extension/update
```

### Remove

```
curl -X DELETE http://localhost:7860/api/v1/spindle/my_extension
```

---

# 8. Manifest (spindle.json)

Source: https://docs.lumiverse.chat/getting-started/manifest/

Description: Build extensions for Lumiverse using Spindle

## Manifest (spindle.json)

Every extension needs a `spindle.json` at the repository root.

```
{
  "version": "1.0.0",
  "name": "My Extension",
  "identifier": "my_extension",
  "author": "Your Name",
  "github": "https://github.com/you/my-extension",
  "homepage": "https://example.com",
  "description": "A brief description of what this extension does.",
  "permissions": ["generation", "interceptor"],
  "entry_backend": "dist/backend.js",
  "entry_frontend": "dist/frontend.js",
  "minimum_lumiverse_version": "0.1.0"
}
```

### Fields

| Field | Required | Description |
| --- | --- | --- |
| version | Yes | Semver version string |
| name | Yes | Human-readable display name |
| identifier | Yes | Unique ID. Lowercase letters, numbers, and underscores only. Must start with a letter. Pattern: /^[a-z][a-z0-9_]*$/ |
| author | Yes | Author name |
| github | Yes | GitHub repository URL |
| homepage | Yes | Extension homepage or docs URL |
| description | No | Short description shown in the Extensions panel |
| permissions | Yes | Array of gated permissions this extension requires (can be []) |
| requested_capabilities | No | Array of declared backend capabilities that suppress specific install-time scanner blocks. See Backend Capabilities |
| entry_backend | No | Path to backend entry. Default: "dist/backend.js" |
| entry_frontend | No | Path to frontend entry. Default: "dist/frontend.js" |
| minimum_lumiverse_version | No | Minimum Lumiverse version required |
| storage_seed_files | No | Files/directories to copy into extension storage on install (see below) |
| interceptorTimeoutMs | No | Per-extension override (in milliseconds) for how long the host will wait for this extension's interceptor to return. See Interceptor Timeout below |

### Requested Capabilities

`requested_capabilities` is distinct from `permissions`. Permissions gate runtime API surfaces (`spindle.generate`, `spindle.chats`, etc.). Capabilities suppress install-time **scanner blocks** for code patterns the extension legitimately needs — usually because a bundled dependency (Zod, Handlebars) or your own helper trips a heuristic that's looking for malware-style obfuscation.

```
{
  "requested_capabilities": ["dynamic_code_execution", "base64_decode"]
}
```

Available capabilities:

| Capability | Suppresses |
| --- | --- |
| "dynamic_code_execution" | The dynamic code execution block. Required when the bundled backend contains eval( or Function( / new Function( — including inside vendored libraries (Zod feature-detect probes), inside RegExp literals whose source mentions Function\s*\(, or as part of a sandboxed in-extension script runner |
| "base64_decode" | The base64 decoding block. Required when the bundled backend uses Buffer.from(value, "base64") — common for binary asset I/O and image helpers |

Only declare capabilities you actually need. A full description of each, plus the list of patterns that **cannot** be opted out of, is in [Backend Capabilities](https://docs.lumiverse.chat/getting-started/capabilities/).

### Storage Seed Files

Seed files let you ship default data (config templates, databases, assets) that get copied into the extension's storage directory on install.

```
{
  "storage_seed_files": [
    { "from": "defaults/config.json", "to": "config.json" },
    { "from": "assets/", "to": "assets/", "overwrite": false },
    { "from": "required-data.db", "required": true }
  ]
}
```

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| from | string | required | Source path relative to the extension repo root |
| to | string | same as from | Destination path relative to extension storage root |
| overwrite | boolean | false | If true, overwrite existing files on update |
| required | boolean | false | If true, fail installation when the source file is missing |

### Interceptor Timeout

Extensions that register a pre-generation interceptor are bound by a wall-clock budget. The host resolves this budget **per run**, so both the manifest value and the user's Spindle setting take effect on the next generation without requiring the extension to re-register.

Resolution order (highest priority first):

1. `interceptorTimeoutMs` in your manifest
2. The user's `spindleSettings.interceptorTimeoutMs` setting (configurable in the Spindle panel)
3. Default: `10000` ms

All values are clamped to `[1000, 300000]` ms (1 second to 5 minutes).

```
{
  "identifier": "my_retrieval_extension",
  "permissions": ["interceptor"],
  "interceptorTimeoutMs": 45000
}
```

Use this when your interceptor performs real work before the LLM call — multi-step retrieval, graph traversal, external API lookups, or controller-driven context assembly — and needs a larger budget than the 10 second default. See [Interceptors → Timeout](https://docs.lumiverse.chat/backend-api/interceptors/#timeout) for the full behavior, including what happens when the budget is exceeded.

---

# 9. Permissions

Source: https://docs.lumiverse.chat/getting-started/permissions/

Description: Build extensions for Lumiverse using Spindle

## Permissions

Extensions have two tiers of capabilities.

### Free Tier (no declaration needed)

These are always available:

- **Events** — subscribe to any Lumiverse event
- **Storage** — read/write to your extension's scoped storage directory
- **Shared RPC Pool** — publish and read cross-extension latest-state endpoints
- **User Storage** — per-user isolated storage, even for operator-scoped (globally installed) extensions
- **Secure Enclave** — encrypted at-rest secret storage (AES-256-GCM), per-user isolated
- **Macros** — register custom `{{macros}}` for use in prompts
- **DOM** — inject sanitized HTML and CSS via the frontend DOM helper
- **Drawer Tabs** — register tabs in the ViewportDrawer sidebar
- **Input Bar Actions** — register actions in the chat input bar Extras popover
- **Variables** — read/write local (chat-scoped) and global (cross-chat) variables
- **Logging** — write to the server console
- **Toast Notifications** — show success/warning/error/info toasts in the frontend UI
- **Frontend <-> Backend messaging** — relay messages between your modules

### Gated Tier (must declare in permissions and be granted by the user)

| Permission | Description |
| --- | --- |
| "generation" | Fire LLM generations (raw, quiet, batch) on behalf of the user. Also grants access to list/inspect connection profiles. |
| "interceptor" | Register a pre-generation interceptor that can modify the prompt before it reaches the LLM |
| "tools" | Register LLM tools (function calling). Council-eligible tools appear in the Council tools list and can be assigned to members for pre-generation analysis |
| "cors_proxy" | Make HTTP requests through the Lumiverse server (bypass CORS) |
| "context_handler" | Register middleware that enriches the generation context before prompt assembly |
| "generation_parameters" | Inject provider-specific parameters (e.g. response_format, sampling overrides) into in-flight generations via interceptors. Requires interceptor to be useful |
| "ephemeral_storage" | Use temporary storage with TTL, memory pooling, and per-extension quotas |
| "characters" | Full CRUD on character cards (list, get, create, update, delete) |
| "chats" | CRUD on chat sessions (list, get, update, delete) + get active chat |
| "presets" | CRUD on user presets, prompt blocks, and derived category groups |
| "world_books" | Full CRUD on world books and their entries (list, get, create, update, delete) |
| "databanks" | Full CRUD on databanks and their documents (list, get, create, update, delete, reprocess, read parsed content) |
| "memories" | Full CRUD on the Memory Cortex (entities, relations, consolidations, salience, vaults, chat links) and long-term chat memory (vectorized chunks, top-K retrieval, warmup, cache) |
| "personas" | Full CRUD on personas (list, get, create, update, delete) + active switching + attached world book retrieval |
| "chat_mutation" | Read and modify chat messages (append, update, delete, hide/unhide, inspect raw message history) |
| "event_tracking" | Track, query, and replay extension-level telemetry events |
| "ui_panels" | Create floating widgets and docked edge panels that overlay/consume screen space |
| "app_manipulation" | Mount unrestricted portals into the document body that persist across routes. Also grants access to the Theme API for applying CSS variable overrides on top of the user's theme |
| "oauth" | Register an OAuth callback handler to receive authorization redirects from external services |
| "push_notification" | Send OS-level push notifications to users' devices even when the app is closed or backgrounded |
| "image_gen" | Generate images via image gen connection profiles. Also grants access to list providers, connections, and models |
| "web_search" | Run searches against the user's configured web search provider (currently SearXNG) and read the safe view of their web search settings. The host enforces all upstream limits — extensions cannot supply their own endpoint or API key |

Users grant permissions individually from the Extensions panel. Your extension should degrade gracefully if a permission isn't granted.

### Live Permission Updates

Permission changes take effect **immediately** — the extension does not restart when a user grants or revokes a permission. This means:

- The host enforces permissions on every API call in real time. A revoked permission blocks the very next request.
- Your extension receives a `permission_changed` notification so it can react instantly (enable/disable features, update UI, re-register tools, etc.).
- The local permission cache (`spindle.permissions.has()`) is kept in sync automatically.
- Shared RPC on-demand handlers run under the endpoint's delegated permission policy during cross-extension calls, so they do not inherit unrelated owner permissions.

This makes permission management fast and seamless for users. Your extension should be designed to activate and deactivate features on the fly.

### Checking Permissions

#### Synchronous Check (recommended)

Use `spindle.permissions.has()` for instant, zero-cost permission checks. It reads from a local cache that is seeded on startup and kept in sync by `permission_changed` messages:

```
if (spindle.permissions.has('generation')) {
  // Safe to use spindle.generate.* and spindle.connections.*
  await initGenerationFeatures()
}
```

This is ideal for gating features at startup or inside event handlers.

#### Async Check

Use `spindle.permissions.getGranted()` to fetch the full list of granted permissions from the host. This performs an RPC roundtrip but is guaranteed to be authoritative:

```
const granted = await spindle.permissions.getGranted()
if (granted.includes('generation')) {
  // ...
}
```

### Handling Permission Denials

All permission-gated operations return structured errors when the required permission has not been granted.

#### Request/Response Operations

For generation, connections, CORS, chat, events, and ephemeral storage, the returned error string is prefixed with `PERMISSION_DENIED:` followed by the permission name:

```
try {
  await spindle.generate.quiet({ messages: [...] })
} catch (err) {
  if (err.message.startsWith('PERMISSION_DENIED:')) {
    spindle.log.warn('Generation permission not granted — feature disabled')
  } else {
    spindle.log.error(`Generation failed: ${err.message}`)
  }
}
```

#### Fire-and-Forget Registrations

For interceptors, tools, and context handlers, the host sends a `permission_denied` notification. Listen for these via `spindle.permissions.onDenied()`:

```
spindle.permissions.onDenied(({ permission, operation }) => {
  spindle.log.warn(`Permission "${permission}" denied for ${operation}`)
})

// This registration will silently no-op if "interceptor" isn't granted,
// but your onDenied handler will fire with the details.
spindle.registerInterceptor(async (messages, ctx) => { ... })
```

### Reacting to Permission Changes

Use `spindle.permissions.onChanged()` to respond when a user grants or revokes a permission at runtime. This is the core mechanism for building extensions that activate features on the fly:

```
spindle.permissions.onChanged(({ permission, granted, allGranted }) => {
  if (permission === 'generation') {
    if (granted) {
      spindle.log.info('Generation permission granted — enabling features')
      startGenerationFeatures()
    } else {
      spindle.log.info('Generation permission revoked — disabling features')
      stopGenerationFeatures()
    }
  }
})
```

The handler receives a `PermissionChangedDetail` object:

| Field | Type | Description |
| --- | --- | --- |
| permission | string | The permission that changed |
| granted | boolean | true if granted, false if revoked |
| allGranted | string[] | Full list of currently granted permissions after the change |

You can also listen for the `PERMISSION_CHANGED` event via `spindle.on()`:

```
spindle.on('PERMISSION_CHANGED', (detail) => {
  // detail has the same shape as PermissionChangedDetail
})
```

### Patterns

#### Gate Features at Startup, Activate on Grant

The recommended pattern is to check permissions at startup, then listen for changes:

```
// ── Startup ──
if (spindle.permissions.has('generation')) {
  startGenerationFeatures()
}

if (spindle.permissions.has('tools')) {
  registerAllTools()
}

// ── React to live changes ──
spindle.permissions.onChanged(({ permission, granted }) => {
  switch (permission) {
    case 'generation':
      granted ? startGenerationFeatures() : stopGenerationFeatures()
      break
    case 'tools':
      granted ? registerAllTools() : unregisterAllTools()
      break
  }
})
```

#### Deferred Registration

If your extension's core feature requires a gated permission, you can defer registration until the permission is granted:

```
let interceptorRegistered = false

function tryRegisterInterceptor() {
  if (interceptorRegistered) return
  if (!spindle.permissions.has('interceptor')) return

  spindle.registerInterceptor(async (messages, ctx) => {
    // Modify the prompt...
    return messages
  })
  interceptorRegistered = true
  spindle.log.info('Interceptor registered')
}

// Try immediately
tryRegisterInterceptor()

// Also try whenever permissions change
spindle.permissions.onChanged(({ permission, granted }) => {
  if (permission === 'interceptor' && granted) {
    tryRegisterInterceptor()
  }
})
```

#### Graceful Degradation with User Feedback

Show the user what's missing using toast notifications:

```
async function generateSummary(chatId: string) {
  if (!spindle.permissions.has('generation')) {
    spindle.toast.warning(
      'Enable the "Generation" permission in the Extensions panel to use this feature.'
    )
    return null
  }

  const result = await spindle.generate.quiet({
    messages: [{ role: 'user', content: 'Summarize this conversation.' }],
  })
  return result
}
```

---

# 10. Backend Capabilities

Source: https://docs.lumiverse.chat/getting-started/capabilities/

Description: Build extensions for Lumiverse using Spindle

## Backend Capabilities

`requested_capabilities` is an install-time declaration in your `spindle.json` that opts your extension out of specific scanner heuristics. It is distinct from `permissions`:

|  | Permissions | Capabilities |
| --- | --- | --- |
| What it does | Gates runtime API surfaces (spindle.generate, spindle.chats, …) | Suppresses install-time scanner blocks for code patterns Spindle treats as risky by default |
| Enforced at | Every API call, in real time | Install time and backend-process spawn time |
| Surfaced to user | At install + can be revoked any time from the Extensions panel | At install (cannot be revoked without reinstall) |
| Changes at runtime? | Yes (onChanged notifications) | No |
| Default | None granted | None declared |

Most extensions don't need any capabilities. Declare one only if the install scanner blocks your bundle and you've confirmed the matched pattern is legitimate.

### The install-time scanner

When Lumiverse installs or rebuilds an extension, it text-scans the bundled backend (`entry_backend`) for patterns that frequently indicate malicious or footgun-prone code:

- direct filesystem access (`fs`, `node:fs`)
- subprocess spawning (`child_process`)
- raw network sockets (`net`, `tls`, `dgram`, `http`, `https`)
- worker/cluster modules (`worker_threads`, `cluster`)
- direct SQLite access (`bun:sqlite`, `node:sqlite`)
- dangerous `Bun.*` system methods (`Bun.file`, `Bun.write`, `Bun.spawn`, `Bun.serve`, …)
- dangerous `process.*` properties (`process.env`, `process.exit`, …)
- dynamic code execution (`eval(`, `Function(` / `new Function(`)
- base64 decoding (`Buffer.from(…, "base64")`)

The scanner is conservative: it tracks strings, comments, regex literals, and a number of evasion patterns (`String.fromCharCode`, computed property access, aliased references) so it doesn't fire on examples in documentation strings or comment-out lines. But two patterns — dynamic code execution and base64 decoding — show up legitimately often enough that they can be declared away.

If your bundle hits a non-declarable category, the scanner is telling you the code is genuinely unsafe in a Spindle extension. Refactor or split the work off into a separate process boundary.

### Available capabilities

#### dynamic_code_execution

Suppresses the `dynamic code execution` block (`eval(`, `Function(`, `new Function(`).

Declare this when your bundled backend contains any of:

- **Vendored libraries that feature-detect `new Function("")`**. Zod, for example, runs `try { new Function(""); return true } catch { return false }` to check for Cloudflare-Workers-style environments that disable the Function constructor. The empty-body form has no execution capability, but the bundle still contains the literal text `new Function(`. The scanner now carves out empty-body probes automatically, but partial matches in minified code can still surface.
- **`RegExp` literals whose source mentions `Function\s*\(` or `eval\s*\(`**. Common in extensions that ship their own security check banning the Function constructor in user-supplied code. The scanner skips regex literals, but only when the leading `/` is unambiguously in regex context (after `(`, `,`, `=`, `return`, etc.). Edge-case minified output may still trip.
- **Intentional sandboxed code execution**. Extensions like LumiScript run user-supplied JavaScript inside an `AsyncFunction` sandbox. The `Function` reference is mandatory for the sandbox to work; the safety story is provided by the sandbox itself, not by Spindle's static scanner.

Declaring this capability does **not** unlock filesystem, subprocess, network, or any other category. Each is independently scanned.

#### base64_decode

Suppresses the `base64 decoding` block (`Buffer.from(value, "base64")`).

Declare this when your bundle contains base64-to-binary helpers, typically for:

- decoding image bytes received over IPC or a message channel
- ingesting binary assets bundled as base64 in your source
- round-tripping binary payloads through string-only transports

Base64 decode is sometimes used to smuggle code payloads past static scanners (decode → eval), which is why the heuristic exists. Pair this capability with `dynamic_code_execution` **only** if you actually need both, not as a habit.

### Hard-blocked patterns (no opt-in)

These categories have no `requested_capabilities` value. If your bundle matches, you must refactor:

| Block | Triggered by |
| --- | --- |
| filesystem module access | Importing fs, fs/promises, node:fs, node:fs/promises |
| subprocess module access | Importing child_process, node:child_process |
| direct socket module access | Importing net, tls, dgram, http, https, node:net, node:tls, node:dgram, node:http, node:https |
| worker or cluster module access | Importing worker_threads, cluster, node:worker_threads, node:cluster |
| direct SQLite module access | Importing bun:sqlite, node:sqlite |
| dangerous Bun system API usage | Reading Bun.file, Bun.write, Bun.spawn, Bun.spawnSync, Bun.serve, Bun.connect, Bun.listen (including aliased / destructured / computed-property forms) |
| dangerous process API usage | Reading process.env, process.exit, process.kill, process.chdir, process.dlopen (including aliased / destructured / computed-property forms) |

Spindle provides scoped equivalents for the legitimate use cases:

- **File I/O** — `spindle.storage.*` (per-extension storage) and `spindle.ephemeralStorage.*`
- **HTTP** — `spindle.corsProxy.*` (requires `"cors_proxy"` permission)
- **Secrets** — `spindle.secureEnclave.*` (AES-256-GCM at-rest encryption)
- **Subprocess isolation** — [`spindle.backendProcesses.*`](https://docs.lumiverse.chat/backend-api/backend-processes/)
- **Settings & metadata** — host-managed surfaces; `process.env` is never the right answer

If your refactor still hits a hard block, the design is asking too much for the extension boundary. Open an issue.

### Declaring capabilities

```
{
  "version": "1.0.0",
  "name": "Image Helper",
  "identifier": "image_helper",
  "permissions": ["images"],
  "requested_capabilities": ["base64_decode"]
}
```

Invalid entries are dropped silently. The scanner still enforces the underlying check — an unrecognised capability value just means no opt-in.

### When to use capabilities, not workarounds

A few patterns worth avoiding:

- **Don't wrap forbidden tokens in `eval(atob("…"))` to smuggle them past the scanner.** The scanner is layered (string-content evasion, alias detection, computed-property tracking) and will catch most of it; what it doesn't catch still leaves you with code that can't be reviewed.
- **Don't move dangerous logic to a runtime-loaded module.** The scanner re-runs on every backend-process spawn (`spindle.backendProcesses.spawn`), so dynamically loaded entries are scanned with the same rules.
- **Don't strip comments / strings hoping to slip under the radar.** Both are explicitly tracked as ignored spans; their content never reaches the heuristic.

If your code is legitimate and the scanner is wrong, the fix is one of:

1. Declare the appropriate capability (this page).
2. File an issue with a reproducer if the false positive sits outside an existing capability.

---

# 11. Runtime Modes

Source: https://docs.lumiverse.chat/getting-started/runtime/

Description: Build extensions for Lumiverse using Spindle

## Runtime Modes

Spindle backend extensions no longer assume a single execution model.

Lumiverse can run a backend extension in one of three runtime modes:

- `process` — separate Bun subprocess per extension. This is the default.
- `sandbox` — Bun subprocess wrapped in a platform sandbox when available.
- `worker` — legacy Bun worker-thread execution inside the main server process.

The backend and frontend extension APIs do **not** change across these modes. Existing extensions should keep using the same `spindle` API and the same frontend `ctx` APIs.

That includes the process lifecycle surfaces: `spindle.frontendProcesses` on the backend and `ctx.processes.register(...)` on the frontend behave the same across `process`, `sandbox`, and `worker` runtime modes, and `spindle.backendProcesses` always spawns an isolated subprocess boundary for child backend work.

### Default Behavior

If `LUMIVERSE_SPINDLE_RUNTIME_MODE` is not set, Lumiverse defaults to:

```
LUMIVERSE_SPINDLE_RUNTIME_MODE=process
```

This gives each backend extension its own process boundary without requiring extra configuration.

### Runtime Mode Env Vars

| Variable | Default | Description |
| --- | --- | --- |
| LUMIVERSE_SPINDLE_RUNTIME_MODE | process | Runtime mode for backend extensions: process, sandbox, or worker |
| LUMIVERSE_SPINDLE_RUNTIME_STATS | disabled | Enable runtime startup/RSS instrumentation when set to true, 1, or yes |
| LUMIVERSE_SPINDLE_RUNTIME_SAMPLE_INTERVAL_MS | 30000 when stats are enabled | RSS sampling interval for subprocess runtimes. Set to 0 to disable periodic sampling |

### Platform Behavior

#### macOS

- `process` runs each extension in its own Bun subprocess.
- `sandbox` wraps that subprocess with `sandbox-exec` (Seatbelt).
- `worker` uses the old Bun worker-thread model.

#### Linux

- `process` runs each extension in its own Bun subprocess.
- `sandbox` currently falls back to `process` because there is no Linux sandbox wrapper in place yet.
- `worker` uses the old Bun worker-thread model.

#### Windows

- `process` runs each extension in its own Bun subprocess.
- `sandbox` currently falls back to `process`.
- `worker` uses the old Bun worker-thread model.

#### Termux / Android

Subprocess runtimes reuse Lumiverse's existing Termux-aware Bun command wrapper. This means the same `LUMIVERSE_BUN_PATH`, `LUMIVERSE_BUN_METHOD`, `proot`, `grun`, and glibc linker handling used during extension install/build is also used when starting backend extension runtimes.

### Sandbox Notes

`sandbox` is currently strongest on macOS.

- macOS: real Seatbelt sandboxing via `sandbox-exec`
- Linux: falls back to `process`
- Windows: falls back to `process`

If you need predictable cross-platform behavior today, treat `sandbox` as:

- a macOS hardening mode
- a no-op alias for `process` elsewhere

### Runtime Stats

Runtime stats are **off by default** so normal users and operators do not get extra WS events or log noise.

To enable them:

```
LUMIVERSE_SPINDLE_RUNTIME_STATS=true
```

When enabled, Lumiverse emits `SPINDLE_RUNTIME_STATS` events and backend log lines for:

- startup timing
- subprocess RSS samples
- shutdown samples

This is intended for benchmarking and rollout validation, not normal production operation.

### Frontend Startup Expectations

Frontend extension loading is intentionally decoupled from backend runtime start.

- enabling an extension updates extension state immediately
- frontend bundle loading may complete slightly later
- extension list refreshes do not block on all frontend modules finishing setup

That improves perceived startup performance, but it means frontend-capable extensions should not assume their UI is fully mounted the instant the backend runtime becomes ready.

### Developer Guidance

#### Recommended Mode By Trust Level

- trusted local / first-party extensions: `process` or `worker`
- third-party or less-trusted extensions: `sandbox` on macOS, otherwise `process`

#### What Should Not Change In Your Extension

You should **not** need to change:

- backend `spindle.*` API usage
- frontend `ctx.*` API usage
- frontend/backend messaging patterns
- permission handling patterns

Runtime mode is an execution detail owned by Lumiverse, not by extension authors.

### Per-Task Isolation

Runtime mode controls how the main backend extension runtime starts.

If one part of your extension needs a stronger kill boundary than the rest, use [`spindle.backendProcesses`](https://docs.lumiverse.chat/backend-api/backend-processes/) to move just that slice into a host-supervised child subprocess.

That is especially useful when a loop could block its own event loop. In that case, the host can still fire watchdog timers and terminate the child even though the child can no longer cooperate.

---

# 12. TypeScript Setup

Source: https://docs.lumiverse.chat/getting-started/typescript-setup/

Description: Build extensions for Lumiverse using Spindle

## TypeScript Setup

For type support in your extension project, install the [`lumiverse-spindle-types`](https://www.npmjs.com/package/lumiverse-spindle-types) package from NPM.

### Install

```
# npm
npm install -D lumiverse-spindle-types

# bun
bun add -d lumiverse-spindle-types
```

> **Note**
>
> Previous versions required copying a bundled `.d.ts` file from the Lumiverse server into your project. This is no longer necessary — install the package from NPM instead.

### tsconfig.json

```
{
  "compilerOptions": {
    "target": "ESNext",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "outDir": "./dist",
    "declaration": false,
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

### Building

```
# Backend (targeting Bun)
bun build src/backend.ts --outfile dist/backend.js --target bun

# Frontend (targeting browser)
bun build src/frontend.ts --outfile dist/frontend.js --target browser
```

### Backend Type Declaration

For backend modules, add this at the top of your file to get full type support for the `spindle` global:

```
declare const spindle: import('lumiverse-spindle-types').SpindleAPI
```

### Frontend Type Import

For frontend modules, import the context type directly:

```
import type { SpindleFrontendContext } from 'lumiverse-spindle-types'

export function setup(ctx: SpindleFrontendContext) {
  // fully typed ctx
}
```

---

# 13. Events

Source: https://docs.lumiverse.chat/backend-api/events/

Description: Build extensions for Lumiverse using Spindle

## Events

Subscribe to any Lumiverse lifecycle event. Returns an unsubscribe function.

```
// Subscribe
const unsub = spindle.on('MESSAGE_SENT', (payload) => {
  spindle.log.info(`Message sent in chat ${payload.chatId}`)
})

// Unsubscribe later
unsub()
```

### Available Events

#### Chat Lifecycle

| Event | Payload |
| --- | --- |
| MESSAGE_SENT | { chatId, message } |
| MESSAGE_EDITED | { chatId, message } |
| MESSAGE_DELETED | { chatId, messageId } |
| MESSAGE_SWIPED | MessageSwipedPayloadDTO — see Swipe Events |
| SWIPE_EDITED | SwipeEditedPayloadDTO — see Swipe Events |
| CHAT_CHANGED | { chatId } |
| CHAT_SWITCHED | { chatId: string \\| null } — null when the user returns to the home screen |
| CHARACTER_MESSAGE_RENDERED | { chatId, messageId } |
| USER_MESSAGE_RENDERED | { chatId, messageId } |

#### Generation

> **Permission required: generation**
>
> Subscribing to generation events requires the `generation` permission. Without it, the subscription is rejected and a `permission_denied` notification is sent to the extension.

| Event | Typed Payload | Description |
| --- | --- | --- |
| GENERATION_STARTED | GenerationStartedPayloadDTO | A generation has begun |
| STREAM_TOKEN_RECEIVED | StreamTokenPayloadDTO | A token was received from the LLM |
| GENERATION_ENDED | GenerationEndedPayloadDTO | Generation completed (success or error) |
| GENERATION_STOPPED | GenerationStoppedPayloadDTO | User stopped the generation |

These events have typed overloads — payloads are automatically narrowed when using `lumiverse-spindle-types`:

```
spindle.on('STREAM_TOKEN_RECEIVED', (payload) => {
  // payload: StreamTokenPayloadDTO — fully typed
  console.log(payload.token, payload.seq, payload.type)
})
```

See [Generation > Stream Observation](https://docs.lumiverse.chat/backend-api/generation/#stream-observation) for the high-level `observe()` helper and full payload field reference.

#### Swipe Events

Swipe state changes are surfaced through two events. Pick whichever matches how you want to react:

- **`MESSAGE_SWIPED`** — fine-grained. Fires from the four dedicated REST swipe routes (`addSwipe`, `updateSwipe`, `deleteSwipe`, `cycleSwipe`). Payload carries an `action` discriminator so you can tell add/update/delete/navigate apart without diffing arrays.
- **`SWIPE_EDITED`** — coarse. Fires when `spindle.chat.updateMessage` explicitly supplies one or more of `swipes` / `swipe_id` / `swipe_dates`. Use this when an extension rewrites the swipe array wholesale (e.g. regenerating alternates, merging variants) and you just need to know "the swipe state for this message changed, refetch it."

Plain content-only edits via `updateMessage` (patches that only touch `content`, `metadata`, `name`, or `reasoning`) do **not** emit `SWIPE_EDITED` — they emit `MESSAGE_EDITED` only, even though the host mirrors the new content into the active swipe slot under the hood.

##### MESSAGE_SWIPED

```
spindle.on('MESSAGE_SWIPED', (payload) => {
  // payload: MessageSwipedPayloadDTO — fully typed
  switch (payload.action) {
    case 'added':
      // payload.swipeId === payload.message.swipe_id (the new variant)
      break
    case 'updated':
      // payload.swipeId is the edited slot (may not be the active one)
      break
    case 'deleted':
      // payload.swipeId is the removed slot (no longer in message.swipes)
      // payload.previousSwipeId tells you the active slot before deletion
      if (payload.previousSwipeId === payload.swipeId) {
        // the active swipe was the one removed
      }
      break
    case 'navigated':
      // payload.swipeId === payload.message.swipe_id (the destination)
      // payload.previousSwipeId tells you which direction the user came from
      break
  }
})
```

| Field | Type | Notes |
| --- | --- | --- |
| chatId | string |  |
| message | ChatMessageDTO | The full message after the mutation. Use message.swipes[] for the current swipe set. |
| action | 'added' \\| 'updated' \\| 'deleted' \\| 'navigated' | Discriminator for the swipe operation. |
| swipeId | number | The swipe index this event concerns. For deleted, the slot is no longer present in message.swipes; for the other actions, message.swipes[swipeId] is the affected variant. |
| previousSwipeId | number? | Active swipe index before the change. Present for navigated and deleted; omitted for added and updated. |

> **Backwards compatibility**
>
> Subscribers that only read `payload.chatId` and `payload.message` keep working unchanged — the discriminator fields are purely additive.

##### SWIPE_EDITED

```
spindle.on('SWIPE_EDITED', (payload) => {
  // payload: SwipeEditedPayloadDTO — fully typed
  const { chatId, message, previousSwipeId } = payload

  if (previousSwipeId !== message.swipe_id) {
    // The active slot moved — treat as a navigation
  }
  // Re-render from message.swipes / message.swipe_dates
})
```

| Field | Type | Notes |
| --- | --- | --- |
| chatId | string |  |
| message | ChatMessageDTO | The full message after the mutation. |
| previousSwipeId | number | Active swipe index before the mutation. Equal to message.swipe_id when only swipes or swipe_dates changed (no navigation). |

No `action` discriminator is provided — if you need add/update/delete/navigate semantics, diff `message.swipes` / `message.swipe_dates` against your cached state, or subscribe to `MESSAGE_SWIPED` instead.

#### Entities

| Event | Payload |
| --- | --- |
| CHARACTER_EDITED | { id, character } |
| CHARACTER_DELETED | { id } |
| CHARACTER_DUPLICATED | { id, newId } |
| CHARACTER_AVATAR_CHANGED | { chatId, characterId, imageId } |
| PERSONA_CHANGED | { persona } |

#### Settings

| Event | Payload |
| --- | --- |
| SETTINGS_UPDATED | { key, value } |
| PRESET_CHANGED | { presetId } |
| CONNECTION_PROFILE_LOADED | { connectionId } |
| MAIN_API_CHANGED | { provider } |
| WORLD_INFO_ACTIVATED | { entries } |

#### Images

| Event | Payload |
| --- | --- |
| IMAGE_UPLOADED | { imageId } |
| IMAGE_DELETED | { imageId } |

#### Regex Scripts

> **Permission required: regex_scripts**

| Event | Payload |
| --- | --- |
| REGEX_SCRIPT_CHANGED | { id, script } — fires on create, update, duplicate, reorder, and enable/disable. script is a RegexScriptDTO. |
| REGEX_SCRIPT_DELETED | { id } |

#### Expressions

| Event | Payload |
| --- | --- |
| EXPRESSION_CHANGED | { chatId, characterId, label, imageId } |

#### Spindle Extensions

| Event | Payload |
| --- | --- |
| SPINDLE_THEME_OVERRIDES | { extensionId, extensionName, overrides } — overrides is { variables: Record<string, string> } or null when cleared |
| SPINDLE_EXTENSION_LOADED | { extensionId } |
| SPINDLE_EXTENSION_UNLOADED | { extensionId } |
| SPINDLE_EXTENSION_ERROR | { extensionId, error } |
| SPINDLE_RUNTIME_STATS | { extensionId, identifier, name, runtimeMode, phase, pid, rssKb, startupMs? } — emitted only when LUMIVERSE_SPINDLE_RUNTIME_STATS is enabled |

#### Permissions

| Event | Payload |
| --- | --- |
| PERMISSION_CHANGED | { permission, granted, allGranted } — fired when a permission is granted or revoked at runtime. See Permissions for usage. |

---

# 14. Macros

Source: https://docs.lumiverse.chat/backend-api/macros/

Description: Build extensions for Lumiverse using Spindle

## Macros

Register custom macros that users can use in their prompts and preset blocks with `{{macro_name}}` syntax.

### Push Model (recommended)

The push model lets your extension proactively send the latest macro value to the host. During prompt assembly the host returns the cached value instantly — no RPC roundtrip to the worker, no risk of stalling generation.

1. **Register** the macro (metadata only — the handler can be empty).
2. **Push** the value with `updateMacroValue()` whenever the underlying data changes.

```
// Register macro metadata at startup
spindle.registerMacro({
  name: 'weather',
  category: 'extension:my_extension',
  description: 'Returns the current weather',
  returnType: 'string',
  handler: '',  // not used — values are pushed
})

// Push the value whenever it changes (e.g. from a polling loop)
setInterval(async () => {
  const weather = await fetchWeather()
  spindle.updateMacroValue('weather', `${weather.condition}, ${weather.temp}°F`)
}, 60_000)

// Unregister later
spindle.unregisterMacro('weather')
```

`updateMacroValue(name, value)` is fire-and-forget — it posts the value to the host and returns immediately. The onus of data freshness is on the extension; the backend simply uses whatever was last pushed.

### Pull Model (legacy)

If `updateMacroValue()` has never been called for a macro, the host falls back to invoking the handler via RPC at generation time. This is the original behavior and still works, but adds latency to prompt assembly (up to the 5-second timeout per macro).

```
spindle.registerMacro({
  name: 'weather',
  category: 'extension:my_extension',
  description: 'Returns the current weather (pull model)',
  returnType: 'string',
  handler: (ctx) => ctx.commit ? 'Sunny, 72°F' : 'Preview unavailable',
})
```

> **When to use which**
>
> Use the push model whenever your extension already has the data available (polling loops, event listeners, cached state). Use the pull model only for macros whose values are impossible to pre-compute without the generation-time `MacroExecContext`.

#### Handler Context: ctx.commit

Custom macro handlers receive a `commit` boolean on their execution context:

- `true` — normal committing execution
- `false` — dry / non-committing execution

This is primarily useful when your macro has separate display-only and state-mutating paths.

### MacroDefinitionDTO

| Field | Type | Description |
| --- | --- | --- |
| name | string | Macro name (used as {{name}} in prompts) |
| category | string | Category for grouping. Convention: "extension:your_identifier" |
| description | string | Shown in the macro reference panel |
| returnType | "string" \\| "integer" \\| "number" \\| "boolean" | Optional. Default: "string" |
| args | Array<{ name, description?, required? }> | Optional argument definitions |
| handler | function \\| "" | Optional macro handler. Use a function for pull-model macros, or an empty string when using the push model. |
| volatile | boolean | Optional. Set true when the macro returns different output across calls with the same args (time, randomness, idle duration, etc.) so the display-regex cache doesn't store the result as static. |

> **Reading variables inside a handler**
>
> If your handler reads `ctx.env.variables.local` (or `.global`/`.chat`), use `.get(key)` and `.has(key)`. Iteration (`.entries()`, `.keys()`, `for...of`) isn't recorded in the per-resolution dependency fingerprint, so the cached output may be stale longer than expected when those vars change.

> **When to set volatile: true**
>
> Set the flag when the handler's output isn't a pure function of its args and tracked env reads.
> **Needs the flag:** time based output (`Date.now()`, `new Date()`), random output (`Math.random()`), stateful side effects (read then write to a var, mutable internal counters), or external calls (HTTP, files, anything outside the env).
> **Doesn't need the flag (auto invalidates):** variable reads via `.get(key)` / `.has(key)` (the fingerprint records the dependency and the cache invalidates when that var changes), static fields on `env` (character, persona, scenario), and computed-from-tracked-inputs handlers (math, conditionals, string ops) where args evaluate through the same fingerprint mechanism so dependencies propagate.
> Rule of thumb: if the handler only touches `ctx.args` and `env.variables.<scope>.get(...)`, leave the flag off. If it reaches for `Date`, `Math.random`, or mutates state, set it.

### Methods

| Method | Description |
| --- | --- |
| registerMacro(def) | Register a macro with metadata and an optional handler |
| unregisterMacro(name) | Remove a registered macro |
| updateMacroValue(name, value) | Push the latest value for a registered macro (fire-and-forget) |

---

### Resolving Macros Programmatically

Resolve `{{macro}}` placeholders in arbitrary text using the full Lumiverse macro engine. Useful for extensions that build their own prompts and want to support the same macro syntax users are familiar with.

#### spindle.macros.resolve(template, options?)

```
const { text } = await spindle.macros.resolve(
  'Hello {{user}}, I am {{char}}! The scenario is: {{scenario}}',
  { chatId: 'abc123', characterId: 'xyz456' },
)
```

| Parameter | Type | Description |
| --- | --- | --- |
| template | string | Text containing {{macro}} placeholders |
| options.chatId | string? | Chat ID for full context (messages, variables, etc.) |
| options.characterId | string? | Character ID (inferred from chat if omitted) |
| options.userId | string? | For operator-scoped extensions only |
| options.commit | boolean? | Defaults to true. Set to false for a dry / non-committing resolve. |

**Returns:** `Promise<{ text: string; diagnostics: Array<{ message: string; offset: number; length: number }> }>`

- `text` — the fully resolved string
- `diagnostics` — any warnings from the macro engine (unknown macros, evaluation errors, etc.)

#### Dry / Non-Committing Resolves

Use `commit: false` when you want rendered text without allowing the resolve path to persist side effects.

```
const { text } = await spindle.macros.resolve(template, {
  chatId: activeChatId,
  characterId: activeCharacterId,
  commit: false,
})
```

When `commit: false` is active:

- extension macro handlers receive `ctx.commit === false`
- host-backed mutating Spindle APIs called from that macro invocation reject instead of persisting changes
- nested `spindle.macros.resolve()` calls inherit the current commit mode unless you explicitly override it

This lets extensions cleanly separate preview/display parsing from generation-time state mutation.

#### Context Levels

The macros that resolve depend on how much context you provide:

| Context Provided | Available Macros |
| --- | --- |
| Nothing | Time/date ({{time}}, {{date}}), random ({{random}}), primitives ({{space}}, {{newline}}) |
| characterId only | Above + character fields ({{char}}, {{description}}, {{personality}}, {{scenario}}, etc.) |
| chatId + characterId | Above + chat context ({{lastMessage}}, {{messageCount}}, variables ({{getvar::key}}), etc.) |

#### Example: Custom Prompt with Macros

```
const template = `You are {{char}}. {{personality}}
The current scenario: {{scenario}}
There are {{messageCount}} messages in this conversation.`

const { text } = await spindle.macros.resolve(template, {
  chatId: activeChatId,
  characterId: activeCharacterId,
})

const result = await spindle.generate.quiet({
  messages: [
    { role: 'system', content: text },
    { role: 'user', content: 'Continue the story.' },
  ],
})
```

> **Macros vs Generate**
>
> `generate.quiet()` and `generate.raw()` do **not** resolve macros in messages — they send them directly to the LLM provider. Use `spindle.macros.resolve()` to expand macros before passing text to generation.

---

# 15. Interceptors

Source: https://docs.lumiverse.chat/backend-api/interceptors/

Description: Build extensions for Lumiverse using Spindle

## Interceptors

> **Permission required: interceptor**

Interceptors run after prompt assembly but before the messages reach the LLM provider. They can modify, add, or remove messages, optionally inject generation parameters, and mark injected messages as first-class Prompt Breakdown entries.

```
spindle.registerInterceptor(async (messages, context) => {
  // `messages` is an array of { role, content, name? }
  // `context` contains generation metadata (chatId, generationType, etc.)

  // Example: add a system message
  return [
    { role: 'system', content: '[Extension note] Be extra creative today.' },
    ...messages,
  ]
}, 50) // priority: lower runs first (default: 100)
```

### Parameters

| Param | Type | Description |
| --- | --- | --- |
| handler | (messages: LlmMessageDTO[], context: unknown) => Promise<LlmMessageDTO[] \\| InterceptorResultDTO> | Receives the current message array, must return the (modified) array or an InterceptorResultDTO |
| priority | number | Optional. Lower values run first. Default: 100 |

### Return Types

#### Plain array (backwards-compatible)

Return a `LlmMessageDTO[]` to modify only the messages:

```
spindle.registerInterceptor(async (messages, context) => {
  return [
    { role: 'system', content: 'Extra instruction' },
    ...messages,
  ]
})
```

#### InterceptorResultDTO (with parameter injection)

> **Additional permission required: generation_parameters**

Return an `InterceptorResultDTO` to modify both messages and generation parameters. This allows injecting provider-specific parameters like `response_format`, sampling overrides, or any other key into the outgoing LLM request.

```
interface InterceptorResultDTO {
  messages: LlmMessageDTO[]
  parameters?: Record<string, unknown>
  breakdown?: InterceptorBreakdownEntryDTO[]
}

interface InterceptorBreakdownEntryDTO {
  messageIndex: number
  name?: string
}
```

```
spindle.registerInterceptor(async (messages, context) => {
  return {
    messages,
    parameters: {
      response_format: {
        type: 'json_schema',
        json_schema: {
          name: 'prefill_output',
          schema: { type: 'object', properties: { text: { type: 'string' } } },
        },
      },
    },
  }
})
```

Without the `generation_parameters` permission, returned parameters are silently stripped. The extension still works as a message-only interceptor — just the parameters are ignored.

#### Prompt Breakdown entries

If your interceptor injects one or more messages that users should be able to inspect in Prompt Breakdown, return them in `breakdown`.

`messageIndex` points at the message inside the interceptor's returned `messages` array. The host resolves the message role/content from that index and automatically stamps the entry with the extension's manifest-based attribution (`extensionId`, `extensionName`).

```
spindle.registerInterceptor(async (messages) => {
  const injected = {
    role: 'system' as const,
    content: '[Lore Recall] Relevant memory snippets...'
  }

  return {
    messages: [injected, ...messages],
    breakdown: [
      {
        messageIndex: 0,
        name: 'Retrieved Lore',
      },
    ],
  }
})
```

Use `breakdown` when you want the injected content to appear in:

- `spindle.generate.dryRun()` results
- the live generation breakdown payload sent at generation start
- saved `/generate/breakdown/:messageId` snapshots after the message is stored

If you omit `breakdown`, the injected message still reaches the model normally — it just will not be represented as its own breakdown block.

#### Parameter merge order

Interceptor parameters are merged between the preset parameters and the user's request-level overrides:

```
preset parameters < interceptor parameters < request overrides
```

This means interceptor-injected parameters override preset defaults, but the user's explicit input parameters always take precedence.

When multiple interceptors inject parameters, they are merged in priority order (lower priority runs first). Later interceptors override earlier ones for the same key.

### LlmMessageDTO

```
interface LlmMessageDTO {
  role: "system" | "user" | "assistant"
  content: string | LlmMessagePartDTO[]
  name?: string
}

type LlmMessagePartDTO =
  | { type: "text"; text: string }
  | { type: "image"; data: string; mime_type: string }
  | { type: "audio"; data: string; mime_type: string }
  | { type: "tool_use"; id: string; name: string; input: Record<string, unknown> }
  | { type: "tool_result"; tool_use_id: string; content: string; is_error?: boolean }
```

`content` accepts a plain string or an array of typed parts. Tool calls and tool results are first-class parts — see [Generation › Tool calling](https://docs.lumiverse.chat/backend-api/generation/#tool-calling).

### Context Object

The `context` parameter is an object containing metadata about the current generation:

| Field | Type | Description |
| --- | --- | --- |
| chatId | string | The chat being generated for |
| connectionId | string | The connection profile ID |
| personaId | string | The active persona ID |
| generationType | string | One of "normal", "continue", "regenerate", "swipe", "impersonate", "quiet" |
| activatedWorldInfo | array | World info entries activated for this generation |

The context is read-only for informational purposes. To influence the generation, return modified messages or parameters.

### Timeout

Interceptors run inside a wall-clock budget. When the budget is exceeded, the interceptor is skipped and the pre-interceptor messages are passed through unchanged — the generation still proceeds.

The budget is resolved **per run**, immediately before each invocation, in this order:

1. **`interceptorTimeoutMs` in your `spindle.json`** — a per-extension override shipped with the manifest
2. **`spindleSettings.interceptorTimeoutMs`** — the user's setting (adjustable in the Spindle panel)
3. **Default `10000` ms** — applied when neither of the above is set

All values are clamped to **`[1000, 300000]` ms** (1 second to 5 minutes).

Because resolution is per-run, users can change the Spindle timeout in the Spindle panel and the new value takes effect on the next generation — your extension does not need to re-register.

#### Picking a timeout

The default 10 s covers simple prompt shaping. If your interceptor does real pre-generation work — multi-step retrieval, graph traversal, controller-driven context assembly, or external API calls — bump the manifest value to match your expected worst-case latency:

```
{
  "identifier": "my_retrieval_extension",
  "permissions": ["interceptor"],
  "interceptorTimeoutMs": 45000
}
```

> **Users notice the wait**
>
> The interceptor runs **before** the LLM call, so every millisecond of interceptor work is a millisecond of visible silence before the first streamed token. Ship the tightest timeout that still accommodates your worst case, not the largest value you can get away with.

#### What happens on timeout

When your handler exceeds the budget, the host:

1. Rejects the pending RPC with an `Interceptor timeout from <your_id> (Ns)` error
2. Logs `[Spindle] Interceptor error from <your_id>:` with the rejection
3. **Passes the last-known message list through** to the next interceptor (or to the LLM if you were last)

This means a partial failure in your extension will never block the user's generation — it just means your modifications didn't land. Design your interceptor so that a timeout is a graceful no-op rather than a corrupted prompt.

---

# 16. Context Handlers

Source: https://docs.lumiverse.chat/backend-api/context-handlers/

Description: Build extensions for Lumiverse using Spindle

## Context Handlers

> **Permission required: context_handler**

Context handlers run _before_ prompt assembly. They can enrich or modify the generation context that feeds into the assembler.

```
spindle.registerContextHandler(async (context) => {
  // Add custom data to the generation context
  return {
    ...context,
    myExtensionData: {
      customField: 'value',
    },
  }
}, 50) // priority: lower runs first (default: 100)
```

Use this when you need to influence how the prompt is built rather than modifying the final messages.

> **Context Handlers vs Interceptors**
>
> **Context handlers** run _before_ prompt assembly and modify the context that drives assembly. **Interceptors** run _after_ assembly and modify the final message array. Use context handlers when you need to affect how the prompt is constructed; use interceptors when you need to tweak the finished output.

---

# 17. LLM Tools

Source: https://docs.lumiverse.chat/backend-api/llm-tools/

Description: Build extensions for Lumiverse using Spindle

## LLM Tools

> **Permission required: tools**

Register tools (function calling) that LLM providers can invoke during generation. Tools can also be made available as **Council tools**, allowing users to assign them to Council members for pre-generation analysis.

### Registering a Tool

```
spindle.registerTool({
  name: 'search_knowledge_base',
  display_name: 'Search Knowledge Base',
  description: 'Searches the extension knowledge base for relevant information',
  parameters: {
    type: 'object',
    properties: {
      query: { type: 'string', description: 'Search query' },
      limit: { type: 'number', description: 'Max results', default: 5 },
    },
    required: ['query'],
  },
  council_eligible: true,
})

// Unregister
spindle.unregisterTool('search_knowledge_base')
```

### ToolRegistrationDTO

| Field | Type | Description |
| --- | --- | --- |
| name | string | Unique tool identifier (bare name — no colons) |
| display_name | string | Human-readable name shown in the Council tools list |
| description | string | Description for the LLM. Used in function calling and as the tool prompt for Council sidecar mode |
| parameters | JSONSchema | JSON Schema defining the tool's input arguments |
| council_eligible | boolean | Optional. When true, the tool appears in the Council tools list and can be assigned to Council members. Default: false |

The `extension_id` field is set automatically by the host — you don't need to provide it.

### Council Tool Integration

When `council_eligible: true`, your tool appears in the user's Council panel alongside built-in tools. Users can assign it to any Council member. During generation, if the member is active (passes their dice roll), your tool is invoked.

#### How tools are invoked

Tools execute differently depending on the Council **mode** (configured by the user):

| Mode | How your tool runs |
| --- | --- |
| Sidecar (default) | A separate sidecar LLM reads your tool's description as a prompt and generates a text response. Your extension is not called — sidecar tools use the LLM, not your code. |
| Inline | Your tool definition is sent as a function-call schema to the primary LLM. The LLM decides when to invoke it. |

> **Extension tools always route to your worker**
>
> Unlike built-in/DLC tools (which are pure LLM prompts), **extension-registered tools** are always invoked via your worker — even in sidecar mode. The host sends a `tool_invocation` message to your worker with the chat context, and your code returns the result.

#### Handling tool invocations

When your tool is invoked during Council execution, the host sends a `TOOL_INVOCATION` event to your worker:

```
spindle.on('TOOL_INVOCATION', async (payload) => {
  const { toolName, args, councilMember, contextMessages } = payload

  if (toolName === 'search_knowledge_base') {
    const results = await searchMyKnowledgeBase(args.query, args.limit)

    // Inspect the structured chat context if you need role boundaries
    const lastAssistant = contextMessages
      ?.filter(m => m.role === 'assistant')
      .pop()

    // When invoked via council, tailor the output to the assigned member's voice
    if (councilMember) {
      return `${councilMember.name} (${councilMember.role || 'analyst'}) reports:\n` +
        results.map(r => r.summary).join('\n')
    }

    return results.map(r => r.summary).join('\n')
  }

  return 'Unknown tool'
})
```

The return value is a string that becomes the tool's result in the Council deliberation block (visible to the main LLM during generation).

#### Tool naming

Extension tools are stored internally with a qualified name: `extensionId:toolName`. When a user assigns your tool to a Council member, the qualified name is used. You don't need to worry about collisions with other extensions' tools.

#### Invocation payload

The handler receives a `ToolInvocationPayloadDTO`:

| Field | Type | Description |
| --- | --- | --- |
| toolName | string | The bare name you registered (no extensionId: qualifier) |
| args | Record<string, unknown> | Arguments matching your tool's parameters schema, plus the host-supplied fields below |
| requestId | string | Host-side correlation id for this invocation |
| councilMember | CouncilMemberContext \\| undefined | Assigned member snapshot when invoked via council — see below. Undefined for non-council invocation paths |
| contextMessages | LlmMessageDTO[] \\| undefined | Structured chat context for council invocations — the same content as the flattened args.context string, but with role boundaries preserved. See below. Undefined for non-council invocation paths |

Host-supplied fields inside `args` for council invocations:

| Field | Type | Description |
| --- | --- | --- |
| context | string | Formatted chat context (character info, world info, recent messages) — the same context sidecar tools see. Kept for backwards compatibility; use contextMessages (top-level) when you need role boundaries |
| __deadlineMs | number | Timestamp by which the tool must respond (derived from timeoutMs setting) |

> **No __userId in args**
>
> The worker host strips `__userId`, `__user_id`, and `userId` from `args` before delivering the invocation. Extensions identify their owner via their worker context, not a string parameter. Any userId you receive in `args` would be untrusted; don't rely on one being present.

#### Council member context

When a tool is invoked as part of a council cycle, the host attaches a `councilMember` snapshot of the assigned member. Use it to personalise your tool's response in the member's voice, filter by role, or surface the avatar in modal UI.

```
interface CouncilMemberContext {
  memberId: string              // Council settings row id
  itemId: string                // Backing Lumia item id
  packId: string                // Pack the item lives in
  packName: string              // Pack display name
  name: string                  // Member / Lumia item name
  role: string                  // User-assigned role (e.g. "Plot Enforcer")
  chance: number                // Participation probability 0–100
  avatarUrl: string | null      // Relative URL (e.g. /api/v1/images/{id})
  definition: string            // Lumia "definition" field
  personality: string           // Lumia "personality" field
  behavior: string              // Lumia "behavior" field
  genderIdentity: 0 | 1 | 2 | 3 // 0=feminine, 1=masculine, 2=neutral, 3=any
}
```

The context is built entirely host-side from the user's council settings row and the backing Lumia item. It is delivered as a separate top-level field on the payload so user-space `args` cannot collide with or spoof it. `councilMember` is `undefined` for any non-council invocation path (future inline function calling, etc.) — guard on presence before reading.

#### Structured context messages

Council invocations also deliver the assembled chat context as a structured `contextMessages: LlmMessageDTO[]` field. This is the same content that populates `args.context` (kept for backwards compatibility), but with role boundaries preserved so you can filter by role, extract the last user/assistant turn, or re-render the context in your own format.

```
interface LlmMessageDTO {
  role: 'system' | 'user' | 'assistant'
  content: string | LlmMessagePartDTO[]
  name?: string
}
```

Multi-part content (text, image, audio, `tool_use`, `tool_result`) is flattened to its text portion before being forwarded to Council tool handlers — non-text parts are dropped here. See [Interceptors › LlmMessageDTO](https://docs.lumiverse.chat/backend-api/interceptors/#llmmessagedto) for the full part union, and [Generation › Tool calling](https://docs.lumiverse.chat/backend-api/generation/#tool-calling) for the wire shapes per provider.

Like `councilMember`, `contextMessages` is delivered as a separate top-level payload field so it cannot collide with or be spoofed by user-space `args`. It is `undefined` for any non-council invocation path — guard on presence before reading.

#### Tool lifecycle

- Tools are registered when your extension loads (`spindle.registerTool()`)
- Tools are automatically unregistered when your extension stops or unloads
- If the `tools` permission is revoked, registration silently fails and a `permission_denied` event fires

### Sidecar LLM

Council tools, expression detection, and other background LLM features share a **sidecar LLM connection** configured by the user in the Council panel under "Sidecar LLM". This is independent of the user's main generation connection.

The sidecar connection is stored as the `sidecarSettings` user setting:

```
interface SidecarConfig {
  connectionProfileId: string  // FK to a connection profile
  model: string                // Model override
  temperature: number          // Default: 0.7
  topP: number                 // Default: 0.9
  maxTokens: number            // Default: 1024
}
```

Your extension doesn't need to interact with sidecar settings directly — tool invocations are routed through the host, which handles connection resolution. If you need to fire your own LLM calls, use `spindle.generate.quiet()` or `spindle.generate.raw()` with the `generation` permission instead.

---

# 18. Generation

Source: https://docs.lumiverse.chat/backend-api/generation/

Description: Build extensions for Lumiverse using Spindle

## Generation

> **Permission required: generation**

Fire LLM generations programmatically.

### spindle.generate.raw(input)

Direct generation — you specify the provider, model, and messages.

```
const result = await spindle.generate.raw({
  messages: [
    { role: 'user', content: 'Summarize this text: ...' },
  ],
  parameters: { temperature: 0.3, max_tokens: 200 },
  connection_id: 'optional-connection-id',
})
// result: { content: string, finish_reason: string, usage: { ... } }
```

### spindle.generate.quiet(input)

Uses the user's active connection profile and preset parameters.

```
const result = await spindle.generate.quiet({
  messages: [
    { role: 'system', content: 'You are a helpful assistant.' },
    { role: 'user', content: 'Hello!' },
  ],
})
```

### spindle.generate.batch(input)

Run multiple generation requests.

```
const results = await spindle.generate.batch({
  requests: [
    { messages: [...], provider: 'openai', model: 'gpt-4o' },
    { messages: [...], provider: 'openai', model: 'gpt-4o' },
  ],
  concurrent: true,
})
// results: Array<{ index, success, content?, error? }>
```

### GenerationRequestDTO

| Field | Type | Description |
| --- | --- | --- |
| messages | LlmMessageDTO[] | The message array to send |
| parameters | Record<string, unknown> | Optional LLM parameters (temperature, max_tokens, etc.) |
| connection_id | string | Optional. Use a specific connection profile (see Connection Profiles below) |
| tools | ToolSchemaDTO[] | Optional. Function/tool schemas exposed to the model (raw / quiet only). See Tool calling below |
| reasoning | GenerationReasoningOverrideDTO | Optional. Per-request override for extended-thinking settings — see Reasoning below |
| signal | AbortSignal | Optional. Cancel the in-flight LLM request when the signal fires (see Cancellation below) |

---

### Tool calling

Pass tool schemas via `tools` and the model can call them. Tool calls land in `response.tool_calls` (non-stream) or the terminal `done` chunk (stream) as `ToolCallDTO[]`. You execute the tool, then send the result back as a `tool_result` part on the next user message.

```
const result = await spindle.generate.raw({
  type: 'raw',
  messages: [{ role: 'user', content: 'What is the weather in SF?' }],
  tools: [{
    name: 'get_weather',
    description: 'Look up current weather for a city.',
    parameters: {
      type: 'object',
      properties: { city: { type: 'string' } },
      required: ['city'],
    },
  }],
})

// result.tool_calls?.[0] = { name: 'get_weather', args: { city: 'SF' }, call_id: 'toolu_…' }
```

Round-trip the call by appending two messages: an `assistant` with a `tool_use` part carrying the same `call_id`, then a `user` with a `tool_result` part keyed back to it.

```
const followup = await spindle.generate.raw({
  type: 'raw',
  messages: [
    { role: 'user', content: 'What is the weather in SF?' },
    {
      role: 'assistant',
      content: [
        { type: 'tool_use', id: 'toolu_abc', name: 'get_weather', input: { city: 'SF' } },
      ],
    },
    {
      role: 'user',
      content: [
        { type: 'tool_result', tool_use_id: 'toolu_abc', content: '72F, clear' },
      ],
    },
  ],
  tools: [/* same schema */],
})
```

#### Parts

| Type | Fields | Used by |
| --- | --- | --- |
| text | text: string | Any role |
| image | data: string (base64), mime_type: string | user |
| audio | data: string (base64), mime_type: string | user |
| tool_use | id, name, input: Record<string, unknown> | assistant |
| tool_result | tool_use_id, content: string, is_error?: boolean | user |

Use the same `call_id` returned in `ToolCallDTO` as `tool_use.id` and `tool_result.tool_use_id`. Provider adapters translate to each upstream's native shape (Anthropic content blocks, OpenAI `tool_calls` / `role:"tool"`, Gemini `functionCall` / `functionResponse`, OpenAI Responses API `function_call` / `function_call_output`).

> **Tool result formatting**
>
> Anthropic requires the `tool_result` parts to come first in the content array of the user message that follows an assistant `tool_use`. The host enforces this; you just need to put them in a dedicated user message that immediately follows.

#### ToolSchemaDTO

| Field | Type | Description |
| --- | --- | --- |
| name | string | Function name the model uses to invoke the tool |
| description | string | Natural-language description shown to the model |
| parameters | JSONSchema | JSON Schema for the call arguments |

#### ToolCallDTO

| Field | Type | Description |
| --- | --- | --- |
| name | string | Tool name matching one of your ToolSchemaDTO entries |
| args | Record<string, unknown> | Parsed JSON arguments |
| call_id | string | Provider call id (Anthropic id, OpenAI id, synthetic UUID for Gemini). Pass back as tool_use.id / tool_result.tool_use_id |

---

### Reasoning / extended thinking

Most modern frontier models expose a "thinking" knob — Anthropic's `thinking` block, Google's `thinkingConfig`, DeepSeek's `reasoning_effort`, the OpenAI-compatible `reasoning.effort`, and so on. Lumiverse wraps that surface in a single high-level shape so extensions don't have to encode each provider's quirks.

By default, every generation request inherits the **resolved user reasoning settings**:

1. If the request resolves a connection (`connection_id`, or `quiet` resolving the user's active connection) and that connection has a binding (`metadata.reasoningBindings`), the binding wins.
2. Otherwise the user's global `reasoningSettings` is applied.
3. The host translates the resolved `{ apiReasoning, reasoningEffort, thinkingDisplay }` into the provider-specific parameters before dispatching the request.

You can inspect what a connection is bound to via `spindle.connections.get()` — the `reasoning_bindings` field is the parsed, typed view.

#### Per-request override

Pass `reasoning` on any `generate.*` call to bypass the inherited settings for that single request:

```
// Force thinking off — cheaper one-shot summarization on a connection
// that normally has high-effort reasoning enabled.
await spindle.generate.raw({
  messages: [{ role: 'user', content: 'TL;DR this paragraph.' }],
  connection_id: connId,
  reasoning: { source: 'off' },
})

// Crank the effort up just for this one call.
await spindle.generate.quiet({
  messages,
  reasoning: { source: 'custom', apiReasoning: true, effort: 'max' },
})

// Anthropic — opt into summarised thinking blocks for this call.
await spindle.generate.raw({
  messages,
  connection_id: anthropicConnId,
  reasoning: {
    source: 'custom',
    apiReasoning: true,
    effort: 'high',
    thinkingDisplay: 'summarized',
  },
})

// Echo the connection's bound settings back, then dial effort up one tier.
const conn = await spindle.connections.get(connId)
const bound = conn?.reasoning_bindings?.settings
if (bound?.apiReasoning) {
  await spindle.generate.rawStream({
    messages,
    connection_id: connId,
    reasoning: { source: 'custom', apiReasoning: true, effort: 'max' },
  })
}
```

#### GenerationReasoningOverrideDTO

| Field | Type | Description |
| --- | --- | --- |
| source | "inherit" \\| "off" \\| "custom" | Default "inherit" — apply the connection binding then fall back to the user setting. "off" strips every provider reasoning field and applies the off-switch unconditionally. "custom" uses the explicit fields below. |
| apiReasoning | boolean | Used when source === "custom". Defaults to true. Set false to mean the same thing as source: "off". |
| effort | ReasoningEffortDTO | Used when source === "custom". One of "auto" \\| "none" \\| "minimal" \\| "low" \\| "medium" \\| "high" \\| "max" \\| "xhigh". Defaults to "auto". |
| thinkingDisplay | ThinkingDisplayDTO | Anthropic-only. One of "auto" \\| "summarized" \\| "omitted". Maps to thinking.display. Defaults to "auto" (model-specific default). |

#### Precedence

Raw values supplied in `parameters` still take precedence at the field level. The override only fills in fields that aren't already set on the request — the same behaviour as the inherited settings. The single exception is `source: "off"` (or `source: "custom", apiReasoning: false`), which unconditionally strips `thinking` / `thinkingConfig` / `reasoning` / `reasoning_effort` and applies the provider's documented off-switch.

That means an extension can opt out of host translation entirely by writing the provider-specific shape into `parameters` directly — `reasoning` is only a convenience layer.

#### Provider mapping

| Provider | apiReasoning: true produces | Effort handling |
| --- | --- | --- |
| Anthropic (Claude 4.6+ adaptive) | thinking: { type: "adaptive" } + output_config.effort | low \\| medium \\| high \\| max (+ xhigh on Opus 4.7) |
| Anthropic (legacy) | thinking: { type: "enabled", budget_tokens: N } | low=2048, medium=8192, high=16384, max=32768 |
| Google (Gemini / Vertex) | thinkingConfig: { thinkingLevel, includeThoughts: true } | minimal \\| low \\| medium \\| high |
| DeepSeek | thinking: { type: "enabled" } + reasoning_effort | low/medium/high → "high", max/xhigh → "max" |
| OpenRouter | reasoning: { effort } | none \\| minimal \\| low \\| medium \\| high \\| xhigh |
| NanoGPT | reasoning: { effort } (object form preserves exclude / delta_field) | none \\| minimal \\| low \\| medium \\| high |
| Moonshot, Z.AI | thinking: { type: "enabled" } (toggle-only) | Effort ignored — apiReasoning alone gates it |
| Generic OpenAI-compatible | reasoning: { effort } | Passed verbatim |

When `apiReasoning: false` the host writes the provider's documented "no extended thinking" shape — `thinking: { type: "disabled" }` for Anthropic and DeepSeek, `reasoning: { exclude: true }` for NanoGPT, omission for everyone else.

---

### Cancellation

Every generation method (`raw`, `quiet`, `batch`, `rawStream`, `quietStream`) accepts an optional `AbortSignal`. When the signal fires, the upstream LLM HTTP request is torn down and the call rejects with a standard `DOMException` whose `.name === "AbortError"`.

The signal is consumed inside the extension worker and never crosses the wire. When abort fires, the worker posts an internal `cancel_generation` message to the host, which calls `controller.abort()` on the `AbortController` it created for the upstream provider call.

```
const controller = new AbortController()
const timer = setTimeout(() => controller.abort(), 5_000)

try {
  const result = await spindle.generate.raw({
    messages: [{ role: 'user', content: 'Write a long essay…' }],
    signal: controller.signal,
  })
  // result: { content, finish_reason, usage }
} catch (err) {
  if (err.name === 'AbortError') {
    spindle.log.info('Generation cancelled')
  } else {
    throw err
  }
} finally {
  clearTimeout(timer)
}
```

Compose with `AbortSignal.timeout()` and `AbortSignal.any()` for richer cancellation semantics:

```
const userController = new AbortController()
const signal = AbortSignal.any([
  userController.signal,
  AbortSignal.timeout(30_000),
])

await spindle.generate.quiet({ messages, signal })
```

For `batch`, the same signal is threaded into every sub-request. Aborting mid-flight cancels the in-flight call and prevents any not-yet-started sequential calls from beginning. With `concurrent: true`, every parallel call sees the abort.

---

### Streaming

Stream tokens incrementally as the LLM emits them, instead of waiting for the full response. `rawStream` and `quietStream` mirror their non-streaming counterparts but return an `AsyncGenerator<StreamChunkDTO>` that you can iterate with `for await`.

The generator yields one or more `token` / `reasoning` chunks and exactly one terminal `done` chunk carrying the aggregated response. If the call fails or is aborted, the generator throws instead of yielding `done`.

#### spindle.generate.rawStream(input)

```
let acc = ''
for await (const chunk of spindle.generate.rawStream({
  provider: 'openai',
  model: 'gpt-4o',
  messages: [{ role: 'user', content: 'Tell me a story.' }],
})) {
  if (chunk.type === 'token') {
    acc += chunk.token
    process.stdout.write(chunk.token)
  } else if (chunk.type === 'reasoning') {
    spindle.log.info(`[thinking] ${chunk.token}`)
  } else if (chunk.type === 'done') {
    spindle.log.info(`Final usage: ${chunk.usage?.total_tokens} tokens`)
    spindle.log.info(`finish_reason: ${chunk.finish_reason}`)
  }
}
```

#### spindle.generate.quietStream(input)

Same semantics as `rawStream`, but uses the user's active connection profile and preset parameters (no `provider`/`model` required).

```
for await (const chunk of spindle.generate.quietStream({
  messages: [{ role: 'user', content: 'Hello!' }],
})) {
  if (chunk.type === 'token') process.stdout.write(chunk.token)
}
```

#### Cancelling a stream

`rawStream` / `quietStream` accept the same `AbortSignal` as the non-streaming methods. The generator throws `AbortError` on abort. You can also break out of the `for await` loop early — the generator's cleanup posts a cancel message to tear down the upstream request.

```
const controller = new AbortController()
setTimeout(() => controller.abort(), 2_000)

try {
  for await (const chunk of spindle.generate.rawStream({
    messages: [{ role: 'user', content: 'Long answer…' }],
    signal: controller.signal,
  })) {
    if (chunk.type === 'token') process.stdout.write(chunk.token)
  }
} catch (err) {
  if (err.name === 'AbortError') spindle.log.info('Stream cancelled')
  else throw err
}

// Or break early — same effect, no AbortController needed:
for await (const chunk of spindle.generate.quietStream({ messages })) {
  if (chunk.type === 'token' && shouldStop()) break // host receives cancel
}
```

#### StreamChunkDTO

A discriminated union with three variants:

| type | Fields | Description |
| --- | --- | --- |
| "token" | token: string | Incremental content token. |
| "reasoning" | token: string | Incremental chain-of-thought token (provider-dependent). |
| "done" | content: string, reasoning?: string, finish_reason: string, tool_calls?: ToolCallDTO[], usage?: { prompt_tokens, completion_tokens, total_tokens } | Terminal chunk — emitted exactly once on success. Carries the aggregated response so you don't need to accumulate manually if you don't want to. |

> **No batchStream**
>
> Batch is just a wrapper around N raw calls. If you want parallel streamed responses, run `Promise.all([rawStream(a), rawStream(b)])` and consume each iterator however you like.

---

### Dry Run (Prompt Assembly)

Run the full prompt assembly pipeline — macros, world info, context filters, memory retrieval, token counting — without actually calling the LLM. Useful for prompt debugging, token budget analysis, and previewing what the model will see.

#### spindle.generate.dryRun(input, userId?)

```
const result = await spindle.generate.dryRun({
  chatId: 'chat-id',
}, userId) // userId required for operator-scoped extensions

spindle.log.info(`Provider: ${result.provider}, Model: ${result.model}`)
spindle.log.info(`Assembled ${result.messages.length} messages`)
spindle.log.info(`Breakdown: ${result.breakdown.length} blocks`)

if (result.tokenCount) {
  spindle.log.info(`Total tokens: ${result.tokenCount.total_tokens}`)
}

if (result.worldInfoStats) {
  spindle.log.info(`WI entries activated: ${result.worldInfoStats.activatedAfterBudget}`)
}

if (result.memoryStats?.enabled) {
  spindle.log.info(`Memory chunks retrieved: ${result.memoryStats.chunksRetrieved}`)
}
```

You can optionally override the connection, persona, preset, or generation type:

```
const result = await spindle.generate.dryRun({
  chatId: 'chat-id',
  connectionId: 'specific-connection',   // default: user's default connection
  personaId: 'specific-persona',         // default: user's active/default persona
  presetId: 'specific-preset',           // default: connection's linked preset
  generationType: 'continue',            // default: 'normal'
  parameters: { temperature: 0.8 },      // override sampler params
}, userId)
```

#### DryRunRequestDTO

| Field | Type | Description |
| --- | --- | --- |
| chatId | string | Required. The chat to assemble the prompt for. |
| connectionId | string | Optional. Use a specific connection profile. |
| personaId | string | Optional. Use a specific persona. |
| presetId | string | Optional. Use a specific preset. |
| generationType | string | Optional. One of "normal", "continue", "regenerate", "swipe", "impersonate". |
| parameters | Record<string, unknown> | Optional. Override sampler parameters. |

`dryRun` also accepts a second argument:

| Argument | Type | Description |
| --- | --- | --- |
| userId | string | Required for operator-scoped extensions. The user ID to scope the dry run to. For user-scoped extensions, this is inferred automatically and can be omitted. |

#### DryRunResultDTO

| Field | Type | Description |
| --- | --- | --- |
| messages | LlmMessageDTO[] | The fully assembled message array that would be sent to the LLM. |
| breakdown | AssemblyBreakdownEntryDTO[] | Ordered list of prompt blocks showing how the prompt was built. |
| parameters | Record<string, unknown> | Final merged sampler parameters. |
| model | string | The model that would be used. |
| provider | string | The provider that would be used. |
| tokenCount | DryRunTokenCountDTO | Optional. Per-block token counts (if a tokenizer is available). |
| worldInfoStats | ActivationStatsDTO | Optional. World info activation statistics. |
| memoryStats | MemoryStatsDTO | Optional. Long-term memory retrieval statistics. |

#### AssemblyBreakdownEntryDTO

Each entry represents one block in the assembled prompt:

| Field | Type | Description |
| --- | --- | --- |
| type | string | Block type: "block", "chat_history", "world_info", "authors_note", "utility", "long_term_memory", "separator", "append", "sidecar", "extension". |
| name | string | Human-readable block name. |
| role | string | Message role ("system", "user", "assistant"). |
| content | string | The resolved text content. |
| blockId | string | Preset block ID (if from a preset block). |
| extensionId | string | Present for interceptor-injected breakdown blocks. Resolved from the installed extension manifest. |
| extensionName | string | Human-readable extension attribution for interceptor-injected breakdown blocks. |

When an interceptor returns `breakdown: [{ messageIndex, name? }]`, the host turns those referenced messages into `type: "extension"` breakdown entries. This means retrieval or prompt-engineering extensions can expose their injected context in both dry-run results and persisted prompt breakdown snapshots without having to parse or diff the final prompt themselves.

#### ActivationStatsDTO

| Field | Type | Description |
| --- | --- | --- |
| totalCandidates | number | Total WI entries considered. |
| activatedBeforeBudget | number | Entries that matched before budget enforcement. |
| activatedAfterBudget | number | Entries included after budget enforcement. |
| evictedByBudget | number | Entries dropped due to budget limits. |
| evictedByMinPriority | number | Entries dropped due to minimum priority threshold. |
| estimatedTokens | number | Approximate total WI tokens (chars/4). |
| recursionPassesUsed | number | Number of keyword-chaining recursion passes. |

#### MemoryStatsDTO

| Field | Type | Description |
| --- | --- | --- |
| enabled | boolean | Whether long-term memory is active. |
| chunksRetrieved | number | Number of memory chunks included. |
| chunksAvailable | number | Total chunks in the vector store. |
| chunksPending | number | Chunks awaiting vectorization. |
| injectionMethod | string | How memories were injected: "macro", "fallback", or "disabled". |
| queryPreview | string | Truncated query text used for vector search. |
| settingsSource | string | Whether settings came from "global" or "per_chat" overrides. |

> **Tip**
>
> Dry run mirrors the exact assembly pipeline used during real generation (macros, world info, context filters, memory) but skips the council execution and LLM call. It's the fastest way to debug prompt construction.

---

### Structured Output

Some providers support native structured output, ensuring the LLM response conforms to a JSON schema. Pass provider-specific parameters via the `parameters` field.

#### Google Gemini

Use `responseMimeType` and `responseSchema` to request structured JSON output:

```
const result = await spindle.generate.raw({
  messages: [
    { role: 'user', content: 'Extract the character name and age from: "Alice is 25 years old."' },
  ],
  parameters: {
    responseMimeType: 'application/json',
    responseSchema: {
      type: 'object',
      properties: {
        name: { type: 'string' },
        age: { type: 'integer' },
      },
      required: ['name', 'age'],
    },
  },
  connection_id: 'my-gemini-connection',
})
// result.content: '{"name": "Alice", "age": 25}'
```

`responseJsonSchema` is accepted as an alias for `responseSchema`.

#### OpenAI-compatible

Use the standard `response_format` parameter:

```
const result = await spindle.generate.raw({
  messages: [
    { role: 'user', content: 'Extract the character name and age.' },
  ],
  parameters: {
    response_format: {
      type: 'json_schema',
      json_schema: {
        name: 'character_info',
        schema: {
          type: 'object',
          properties: {
            name: { type: 'string' },
            age: { type: 'integer' },
          },
          required: ['name', 'age'],
        },
      },
    },
  },
  connection_id: 'my-openai-connection',
})
```

#### Anthropic

Anthropic uses tool definitions for structured output. Define a tool with the desired output schema and set `tool_choice` to force it:

```
const result = await spindle.generate.raw({
  messages: [
    { role: 'user', content: 'Extract the character name and age.' },
  ],
  parameters: {
    tools: [{
      name: 'extract_info',
      description: 'Extract structured character information',
      input_schema: {
        type: 'object',
        properties: {
          name: { type: 'string' },
          age: { type: 'integer' },
        },
        required: ['name', 'age'],
      },
    }],
    tool_choice: { type: 'tool', name: 'extract_info' },
  },
  connection_id: 'my-anthropic-connection',
})
```

> **Tip**
>
> Provider-specific parameters are passed through to the underlying API. Any parameter not explicitly handled by Lumiverse is forwarded directly, so you can use provider-specific features even if they aren't documented here.

---

### Stream Observation

Observe an in-flight LLM generation in real time. `observe()` subscribes to all generation lifecycle events for a specific chat, accumulates streamed content and reasoning tokens automatically, and exposes them through a simple callback API.

#### spindle.generate.observe(chatId)

Returns a `GenerationObserver` that filters events to the given chat.

```
const observer = spindle.generate.observe('chat-uuid')

observer.onStart((info) => {
  spindle.log.info(`Generation started: ${info.model}`)
})

observer.onToken((token) => {
  // Called for every streamed token (content and reasoning)
  if (token.type === 'reasoning') {
    spindle.log.info(`[thinking] ${token.token}`)
  }
})

observer.onEnd((result) => {
  if (result.error) {
    spindle.log.error(`Generation failed: ${result.error}`)
  } else {
    spindle.log.info(`Done — ${observer.content.length} chars`)
  }
  observer.dispose()
})

observer.onStop((result) => {
  spindle.log.info(`Stopped early — partial: ${observer.content.length} chars`)
  observer.dispose()
})
```

At any point during streaming you can read the accumulated state:

```
observer.content    // all content tokens concatenated
observer.reasoning  // all reasoning tokens concatenated
observer.generationId  // active generation ID, or null if idle
```

> **Always call dispose()**
>
> The observer subscribes to four event channels internally. Call `observer.dispose()` when you no longer need it to unsubscribe and free resources.

#### GenerationObserver

| Property / Method | Type | Description |
| --- | --- | --- |
| onStart(handler) | (info: GenerationStartedPayloadDTO) => void | Called when a generation begins on this chat |
| onToken(handler) | (token: StreamTokenPayloadDTO) => void | Called for each streamed token |
| onEnd(handler) | (result: GenerationEndedPayloadDTO) => void | Called when the generation completes or errors |
| onStop(handler) | (result: GenerationStoppedPayloadDTO) => void | Called when the user stops the generation |
| content | string (readonly) | Accumulated content tokens |
| reasoning | string (readonly) | Accumulated reasoning/CoT tokens |
| generationId | string \\| null (readonly) | Active generation ID |
| dispose() | () => void | Unsubscribe from all events |

#### GenerationStartedPayloadDTO

| Field | Type | Description |
| --- | --- | --- |
| generationId | string | Unique generation ID |
| chatId | string | Chat this generation belongs to |
| model | string | Model being used |
| targetMessageId | string | Optional. ID of the message being generated/regenerated |
| characterId | string | Optional. Target character ID |
| characterName | string | Optional. Target character name |

#### StreamTokenPayloadDTO

| Field | Type | Description |
| --- | --- | --- |
| generationId | string | Generation this token belongs to |
| chatId | string | Chat ID |
| token | string | The text chunk |
| seq | number | Monotonic sequence number (for deduplication) |
| type | "reasoning" | Optional. Present for chain-of-thought tokens |

#### GenerationEndedPayloadDTO

| Field | Type | Description |
| --- | --- | --- |
| generationId | string | Generation ID |
| chatId | string | Chat ID |
| messageId | string | ID of the saved message (absent on error) |
| content | string | Final generated content (absent on error) |
| error | string | Error message (absent on success) |

#### GenerationStoppedPayloadDTO

| Field | Type | Description |
| --- | --- | --- |
| generationId | string | Generation ID |
| chatId | string | Chat ID |
| content | string | Partial content accumulated before the stop |

#### Raw event subscription

If you need lower-level control (e.g. observing multiple chats, or only specific events), you can subscribe to the generation events directly. These are fully typed when using `lumiverse-spindle-types`:

```
const unsub = spindle.on('STREAM_TOKEN_RECEIVED', (payload) => {
  // payload is typed as StreamTokenPayloadDTO
  console.log(payload.token, payload.seq)
})

// Clean up when done
unsub()
```

Available generation events: `GENERATION_STARTED`, `STREAM_TOKEN_RECEIVED`, `GENERATION_ENDED`, `GENERATION_STOPPED`.

---

### Connection Profiles

Extensions with the `generation` permission can discover and inspect the user's connection profiles. This lets you present a UI for selecting which LLM provider/model to use, or programmatically pick the right connection for your use case.

Connection profiles are returned as safe `ConnectionProfileDTO` objects — **API keys are never exposed** (only a `has_api_key` boolean).

#### spindle.connections.list(userId?)

List all connection profiles available to the user.

```
const connections = await spindle.connections.list()
// connections: Array<{ id, name, provider, model, is_default, has_api_key, ... }>

const defaultConn = connections.find(c => c.is_default)
if (defaultConn) {
  const result = await spindle.generate.quiet({
    messages: [{ role: 'user', content: 'Hello' }],
    connection_id: defaultConn.id,
  })
}
```

#### spindle.connections.get(connectionId, userId?)

Get a single connection profile by ID. Returns `null` if not found.

```
const conn = await spindle.connections.get('some-connection-id')
if (conn) {
  spindle.log.info(`Using ${conn.provider} / ${conn.model}`)
}
```

#### ConnectionProfileDTO

| Field | Type | Description |
| --- | --- | --- |
| id | string | Unique connection profile ID |
| name | string | Human-readable display name |
| provider | string | LLM provider identifier (e.g. "openai", "anthropic") |
| api_url | string | Custom API URL (empty string for default) |
| model | string | Selected model identifier |
| preset_id | string \\| null | Associated generation preset |
| is_default | boolean | Whether this is the user's default connection |
| has_api_key | boolean | Whether an API key is configured (key itself is never exposed) |
| metadata | Record<string, unknown> | Raw provider-specific metadata bag (Anthropic caching flags, Google thinking budget config, the unparsed reasoningBindings blob, etc.) |
| reasoning_bindings | ConnectionReasoningBindingsDTO \\| null | Typed view of the connection's bound reasoning settings, parsed from metadata.reasoningBindings. null when nothing is bound — generation falls back to the user's global reasoningSettings in that case. |
| created_at | number | Unix timestamp |
| updated_at | number | Unix timestamp |

#### ConnectionReasoningBindingsDTO

When a user binds reasoning settings to a connection from the Connection Manager UI, the snapshot is exposed here so extensions can inspect it without grovelling through `metadata`.

| Field | Type | Description |
| --- | --- | --- |
| settings | ReasoningSettingsDTO | The bound reasoning snapshot — see below. |
| promptBias | string | Optional. Bound "Start Reply With" assistant prefill captured alongside the reasoning snapshot. Overrides the user's global promptBias for this connection. |

#### ReasoningSettingsDTO

| Field | Type | Description |
| --- | --- | --- |
| apiReasoning | boolean | Master switch — whether the provider should produce thinking output. |
| reasoningEffort | ReasoningEffortDTO | One of "auto" \\| "none" \\| "minimal" \\| "low" \\| "medium" \\| "high" \\| "max" \\| "xhigh". See the provider mapping table. |
| thinkingDisplay | ThinkingDisplayDTO | Anthropic-only. "auto" \\| "summarized" \\| "omitted". |
| prefix | string | Opening delimiter for the delimited-reasoning parser (e.g. "<think>\n"). Only affects parsing, not the outgoing request. |
| suffix | string | Closing delimiter for the delimited-reasoning parser. |
| autoParse | boolean | Whether to auto-parse delimited reasoning out of the assistant content stream. |
| keepInHistory | number | How many recent reasoning blocks to retain in assembled prompt history. 0 strips all, -1 keeps everything, N keeps the last N. |

```
const conn = await spindle.connections.get(connId)
if (conn?.reasoning_bindings) {
  const { apiReasoning, reasoningEffort } = conn.reasoning_bindings.settings
  spindle.log.info(
    `Bound: thinking=${apiReasoning}, effort=${reasoningEffort}`,
  )
}
```

> **Note**
>
> For user-scoped extensions, the `userId` parameter is automatically inferred from the extension owner. For operator-scoped extensions, pass `userId` to scope the query to a specific user.

---

# 19. Image Generation

Source: https://docs.lumiverse.chat/backend-api/image-generation/

Description: Build extensions for Lumiverse using Spindle

## Image Generation

> **Permission required: image_gen**

Generate images programmatically via the user's configured image gen connection profiles. Supports listing providers, connections, available models, and firing image generations.

### spindle.imageGen.generate(input)

Generate an image using a connection profile. If `connection_id` is omitted, uses the user's default image gen connection.

```
const result = await spindle.imageGen.generate({
  prompt: 'A serene mountain landscape at sunset, anime style',
  connection_id: 'optional-connection-id',
})
// result: { imageDataUrl: "data:image/png;base64,...", model: "...", provider: "..." }
```

You can override the model and pass provider-specific parameters:

```
const result = await spindle.imageGen.generate({
  prompt: '1girl, fantasy armor, detailed background',
  connection_id: 'my-novelai-connection',
  model: 'nai-diffusion-4-5-full',
  parameters: {
    resolution: '1024x1024',
    steps: 35,
    guidance: 7,
    sampler: 'k_euler_ancestral',
  },
})
```

For full control, use `rawRequestOverride` to deep-merge arbitrary JSON into the provider's request body:

```
const result = await spindle.imageGen.generate({
  prompt: 'A futuristic cityscape',
  parameters: {
    rawRequestOverride: JSON.stringify({
      generationConfig: {
        imageGenerationConfig: { aspectRatio: '21:9' },
      },
    }),
  },
})
```

#### ImageGenRequestDTO

| Field | Type | Description |
| --- | --- | --- |
| prompt | string | Required. Text prompt for image generation. |
| connection_id | string | Optional. Use a specific image gen connection profile. If omitted, uses the user's default. |
| model | string | Optional. Override the connection profile's model. |
| negativePrompt | string | Optional. Negative prompt (provider-dependent). |
| parameters | Record<string, unknown> | Optional. Provider-specific parameters, merged with the connection's default_parameters. |
| owner_character_id | string | Optional. Tag the persisted generated image to a specific character. |
| owner_chat_id | string | Optional. Tag the persisted generated image to a specific chat. |
| userId | string | Required for operator-scoped extensions. |

#### ImageGenResultDTO

| Field | Type | Description |
| --- | --- | --- |
| imageDataUrl | string | Base64-encoded data URL of the generated image (e.g. data:image/png;base64,...). |
| model | string | The model that was used. |
| provider | string | The provider that was used (google_gemini, nanogpt, novelai). |
| imageId | string | Optional. The persisted image ID in the images table. Present when persistence succeeds. |
| imageUrl | string | Optional. Public URL path for the image (e.g. /api/v1/image-gen/results/{id}). Works without authentication — suitable for push notification image field, embeds, and external references. |

#### Image Persistence

Generated images are automatically saved to the images table with full thumbnail support. The persisted row is automatically tagged to the current extension, and you can additionally pass `owner_character_id` and/or `owner_chat_id` to make later retrieval via `spindle.images.list()` and `spindle.images.get()` much cheaper and more targeted.

The `imageId` can be used to reference the image in other APIs (gallery, backgrounds, etc.), and `imageUrl` provides unauthenticated public access.

```
const result = await spindle.imageGen.generate({
  prompt: 'Character portrait for the current scene',
  owner_character_id: 'char-id',
  owner_chat_id: 'chat-id',
})

const relatedImages = await spindle.images.list({
  onlyOwned: true,
  characterId: 'char-id',
  specificity: 'sm',
})
```

#### Push Notification Integration

The `imageUrl` is designed to work with push notifications. Since push payloads can't carry inline images, use the URL in the `image` field:

```
const result = await spindle.imageGen.generate({
  prompt: 'A cozy campfire scene at night',
})

if (result.imageUrl) {
  await spindle.push.send({
    title: 'Scene Generated',
    body: 'A new background image is ready',
    image: result.imageUrl,
  })
}
```

The `?size=sm` or `?size=lg` query parameter can be appended to get thumbnails:

```
const thumbUrl = `${result.imageUrl}?size=sm`  // ~300px thumbnail
```

---

### spindle.imageGen.getProviders(userId?)

List available image generation providers with their capability schemas. The schemas describe each provider's supported parameters, models, and features — useful for building dynamic settings UIs.

```
const providers = await spindle.imageGen.getProviders()

for (const provider of providers) {
  spindle.log.info(`${provider.name} (${provider.id})`)
  spindle.log.info(`  Models: ${provider.capabilities.staticModels?.map(m => m.label).join(', ')}`)
  spindle.log.info(`  Parameters: ${Object.keys(provider.capabilities.parameters).join(', ')}`)
}
```

#### ImageGenProviderDTO

| Field | Type | Description |
| --- | --- | --- |
| id | string | Provider identifier (google_gemini, nanogpt, novelai). |
| name | string | Display name. |
| capabilities | object | Provider capabilities (see below). |

#### Capabilities

| Field | Type | Description |
| --- | --- | --- |
| parameters | Record<string, ImageGenParameterSchemaDTO> | Supported parameters with types, defaults, min/max, options. |
| apiKeyRequired | boolean | Whether an API key is required. |
| modelListStyle | "static" \\| "dynamic" \\| "google" | How models are listed: baked-in, live API fetch, or Google model filtering. |
| staticModels | Array<{ id, label }> | Baked-in model list (always present for static providers). |
| defaultUrl | string | Default API endpoint. |

#### ImageGenParameterSchemaDTO

| Field | Type | Description |
| --- | --- | --- |
| type | string | "number", "integer", "boolean", "string", "select", "image_array". |
| default | unknown | Default value. |
| min, max, step | number | Range constraints (for numeric types). |
| description | string | Human-readable description. |
| options | Array<{ id, label }> | Fixed options (for select type). |
| group | string | UI grouping hint ("advanced", "references"). |

---

### spindle.imageGen.listConnections(userId?)

List the user's image gen connection profiles. API keys are never exposed — only the `has_api_key` boolean.

```
const connections = await spindle.imageGen.listConnections()

for (const conn of connections) {
  spindle.log.info(`${conn.name} (${conn.provider}) — model: ${conn.model}`)
}
```

#### ImageGenConnectionDTO

| Field | Type | Description |
| --- | --- | --- |
| id | string | Connection profile ID. |
| name | string | Display name. |
| provider | string | Provider identifier. |
| api_url | string | Custom API endpoint (empty = provider default). |
| model | string | Selected model. |
| is_default | boolean | Whether this is the user's default image gen connection. |
| has_api_key | boolean | Whether an API key is configured (value never exposed). |
| default_parameters | Record<string, unknown> | Provider-specific default parameters. |
| metadata | Record<string, unknown> | Arbitrary metadata. |
| created_at | number | Unix epoch seconds. |
| updated_at | number | Unix epoch seconds. |

---

### spindle.imageGen.getConnection(connectionId, userId?)

Get a single image gen connection profile by ID. Returns `null` if not found.

```
const conn = await spindle.imageGen.getConnection('connection-id')
if (conn) {
  spindle.log.info(`Using ${conn.name} with model ${conn.model}`)
}
```

---

### spindle.imageGen.getModels(connectionId, userId?)

List available models for a specific connection profile. For providers with dynamic model lists (e.g. NanoGPT), this fetches live from the upstream API.

```
const models = await spindle.imageGen.getModels('connection-id')

for (const model of models) {
  spindle.log.info(`${model.id}: ${model.label}`)
}
```

Returns `Array<{ id: string; label: string }>`.

---

# 20. Theme

Source: https://docs.lumiverse.chat/backend-api/theme/

Description: Build extensions for Lumiverse using Spindle

## Theme

> **Permission required: app_manipulation**

Apply CSS variable overrides on top of the user's current theme. Overrides are scoped to your extension and automatically removed when the extension is disabled or unloaded. Active extension themes appear in the user's Theme panel with attribution.

### spindle.theme.apply(overrides)

Push CSS variable overrides to the frontend. Small partial updates merge with any previously applied overrides from your extension — new keys are added, existing keys are overwritten. Full theme-sized payloads are treated as replacements for their scope (`variables`, `variablesByMode.dark`, `variablesByMode.light`) so stale alpha/glass/fill tokens do not accumulate across repeated theme regeneration. The UI updates immediately via WebSocket.

```
await spindle.theme.apply({
  variables: {
    '--lumiverse-primary': 'hsl(210, 80%, 60%)',
    '--lumiverse-prose-dialogue': 'hsl(210, 70%, 75%)',
  },
})
```

#### Mode-Aware Overrides

Use `variablesByMode` to specify different values for light and dark mode. When the user switches modes, the frontend automatically selects the matching set. Mode-specific values take precedence over flat `variables` for the same key.

```
await spindle.theme.apply({
  // Flat variables apply in both modes
  variables: {
    '--lumiverse-primary': 'hsl(210, 80%, 60%)',
    '--lumiverse-prose-dialogue': 'hsl(210, 70%, 75%)',
  },
  // Mode-specific variables override flat values when active
  variablesByMode: {
    dark: {
      '--lumiverse-bg': 'hsl(210, 12%, 11%)',
      '--lumiverse-bg-elevated': 'hsl(210, 12%, 14%)',
      '--lcs-glass-bg': 'hsla(210, 12%, 6%, 0.55)',
    },
    light: {
      '--lumiverse-bg': 'hsl(210, 20%, 96%)',
      '--lumiverse-bg-elevated': 'hsl(210, 20%, 100%)',
      '--lcs-glass-bg': 'hsla(210, 20%, 92%, 0.55)',
    },
  },
})
```

#### ThemeOverrideDTO

| Field | Type | Description |
| --- | --- | --- |
| variables | Record<string, string> | CSS custom property overrides applied regardless of mode. Keys must start with --. Max 200 per extension. |
| variablesByMode | { dark?: Record<string, string>; light?: Record<string, string> } | Mode-specific CSS overrides. Selected based on the user's resolved mode. Override flat variables for the same key. |

---

### spindle.theme.applyPalette(palette, userId?)

Apply a safe palette-driven theme without letting the extension push raw CSS variables. Lumiverse preserves the user's current glass, radius, font, and UI-scale settings, generates both light and dark variable maps internally, and owns alpha-heavy presentation tokens like fills, glass backgrounds, shadows, and scrims.

This is the preferred API for live theming from avatars, album art, or other frequently changing color sources.

Pass `null` when no valid color data is available. Lumiverse treats that as a clear operation for your extension's active palette override and immediately falls back to the user's currently selected base theme.

```
await spindle.theme.applyPalette({
  accent: { h: 210, s: 60, l: 58 },
}, userId)
```

```
// No usable palette right now? Clear the extension-owned palette override.
await spindle.theme.applyPalette(null, userId)
```

#### ThemePaletteConfigDTO

| Field | Type | Description |
| --- | --- | --- |
| accent | { h, s, l } | Primary accent color in HSL. Lumiverse derives the final full palette and mode-aware CSS vars from this. |

#### Notes

- `applyPalette()` never mutates the user's saved theme selection. It only layers an extension-scoped override on top.
- `applyPalette(null, userId?)` is equivalent to clearing that extension-scoped palette override.
- After a clear, the UI reverts to the user's current base theme and preferences (accent, glass, radius, font scale, UI scale, resolved mode).

#### Available CSS Variables

Lumiverse generates 100+ CSS custom properties from the active theme. All are overridable:

| Group | Variables |
| --- | --- |
| Primary accent | --lumiverse-primary, -hover, -light, -muted, -text, -010, -015, -020, -050, -contrast |
| Backgrounds | --lumiverse-bg, -elevated, -hover, -dark, -darker, -deep, -040, -050, -070, -elevated-040, -deep-080, -scene-text-scrim |
| Text | --lumiverse-text, -muted, -dim, -hint |
| Borders | --lumiverse-border, -hover, -light, -neutral, -neutral-hover |
| Status | --lumiverse-danger, --lumiverse-success, --lumiverse-warning (each with -015, -020, -050 variants) |
| Glass | --lcs-glass-bg, -bg-hover, -border, -border-hover, -blur, -soft-blur, -strong-blur |
| Prose | --lumiverse-prose-italic, -bold, -dialogue, -blockquote, -link |
| Shadows | --lumiverse-shadow, -sm, -md, -lg, -xl |
| Radii | --lumiverse-radius, -sm, -md, -lg, -xl, --lcs-radius, -sm, -xs |
| Fills | --lumiverse-fill, -subtle, -hover, -medium, -strong, -heavy, -deepest |
| Cards | --lumiverse-card-bg, --lumiverse-card-image-bg |
| Icons | --lumiverse-icon, -muted, -dim |
| Modals | --lumiverse-modal-backdrop, --lumiverse-gradient-modal, --lumiverse-swatch-border |
| Typography | --lumiverse-font-family, --lumiverse-font-mono, --lumiverse-font-scale |
| Transitions | --lumiverse-transition, --lumiverse-transition-fast, --lcs-transition, --lcs-transition-fast |

---

### spindle.theme.clear(userId?)

Remove all CSS variable overrides from your extension. The UI reverts to the user's base theme immediately.

```
await spindle.theme.clear()
await spindle.theme.clear(userId)
```

---

### spindle.theme.getCurrent(userId?)

Get a read-only snapshot of the user's current theme configuration. Returns the base theme info without any extension overrides applied.

```
const theme = await spindle.theme.getCurrent()
spindle.log.info(`Mode: ${theme.mode}, Accent: hsl(${theme.accent.h}, ${theme.accent.s}%, ${theme.accent.l}%)`)

if (theme.mode === 'dark') {
  await spindle.theme.apply({
    variables: { '--lumiverse-bg': 'hsl(220, 15%, 8%)' },
  })
}
```

#### ThemeInfoDTO

| Field | Type | Description |
| --- | --- | --- |
| id | string | Theme preset ID (e.g. "lumiverse-purple", "character-aware", "custom"). |
| name | string | Display name of the theme. |
| mode | "light" \\| "dark" | Resolved mode — always concrete, never "system". |
| accent | { h, s, l } | Primary accent color in HSL (hue 0–360, saturation 0–100, lightness 0–100). |
| enableGlass | boolean | Whether glassmorphic backdrop-filter effects are enabled. |
| radiusScale | number | Border radius multiplier (1.0 = default). |
| fontScale | number | Font size multiplier (1.0 = default). |
| characterAware | boolean | Whether the theme dynamically adapts to the active character's avatar. |

---

### spindle.theme.extractColors(imageId, userId?)

Extract a color palette from an image stored in Lumiverse's image system. The image is sampled across five regions (top, center, bottom, left, right) plus a full-image dominant and average. This is the same algorithm Lumiverse uses internally for Character Aware theming.

```
// Extract colors from a character's avatar
const character = await spindle.characters.get(characterId)
if (!character?.image_id) return

const palette = await spindle.theme.extractColors(character.image_id)
spindle.log.info(`Dominant: hsl(${palette.dominantHsl.h}, ${palette.dominantHsl.s}%, ${palette.dominantHsl.l}%)`)
spindle.log.info(`Light image: ${palette.isLight}`)
```

#### ColorExtractionResult

| Field | Type | Description |
| --- | --- | --- |
| dominant | ColorRGB | Overall dominant color of the full image. |
| regions | { top, center, bottom, left, right } | Dominant color per sampled region (each ColorRGB). |
| flatness | { top, center, bottom, left, right, full } | Per-region flatness score (0–1). High values indicate monotone/solid regions that should be deprioritized. |
| average | ColorRGB | Simple average color across all sampled pixels. |
| isLight | boolean | Whether the dominant color is perceived as light (luminance > 152). |
| dominantHsl | ColorHSL | HSL representation of the dominant color. |

#### ColorRGB / ColorHSL

```
interface ColorRGB { r: number; g: number; b: number }  // 0–255
interface ColorHSL { h: number; s: number; l: number }   // h: 0–360, s/l: 0–100
```

#### Flatness Scores

The `flatness` field helps you avoid sampling background regions. A score above `0.5` indicates a monotone region (solid color fill, white/black background). When choosing which region to derive your accent from, prefer regions with lower flatness — they represent the "interesting" parts of the image (the character, not the background).

---

### spindle.theme.generateVariables(config)

Generate the full set of Lumiverse CSS variables from a theme configuration. Returns a `Record<string, string>` containing every CSS variable the theme engine would produce — primary accent variants, backgrounds, borders, text, glass tokens, shadows, radii, prose tokens, and more (~80+ variables). The result can be passed directly to `apply()` for a complete, coherent theme override.

This is the same engine that powers Lumiverse's built-in Character Aware theme. Instead of manually crafting individual CSS variables and risking gaps (e.g. forgetting `--lcs-glass-bg` while overriding `--lumiverse-bg`), you provide an accent color and mode and receive the entire variable map.

```
// Generate a complete blue theme for dark mode
const vars = await spindle.theme.generateVariables({
  accent: { h: 210, s: 60, l: 58 },
  mode: 'dark',
})

// Apply every variable at once — no gaps, fully coherent
await spindle.theme.apply({ variables: vars })
```

#### Combining with extractColors

The most powerful pattern is extracting colors from an image and feeding the result directly into `generateVariables`:

```
const palette = await spindle.theme.extractColors(character.image_id)
const vars = await spindle.theme.generateVariables({
  accent: palette.dominantHsl,
  mode: 'dark',
})
await spindle.theme.apply({ variables: vars })
```

This gives your extension the same full-palette theming that Character Aware provides, with zero manual variable mapping.

#### ThemeVariablesConfigDTO

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| accent | { h, s, l } | (required) | Primary accent color in HSL. |
| mode | "dark" \\| "light" | (required) | Target color mode. |
| enableGlass | boolean | true | Whether to generate glassmorphic backdrop-filter tokens. |
| radiusScale | number | 1 | Border radius multiplier. |
| fontScale | number | 1 | Font size multiplier. |
| uiScale | number | 1 | Full UI zoom multiplier. |
| baseColors | object | — | Optional base color overrides (see below). |
| statusColors | object | — | Override danger/success/warning colors. |

#### baseColors

When provided, these hex/hsl color strings override the accent-derived defaults for specific variable groups. The engine automatically generates all related variants (hover, muted, opacity stops, etc.) from each base color.

| Key | Affects |
| --- | --- |
| primary | --lumiverse-primary and all -hover, -light, -muted, -text, -010 through -050, -contrast variants |
| secondary | --lumiverse-secondary, -hover, -border |
| background | --lumiverse-bg, -elevated, -hover, -deep |
| text | --lumiverse-text, -muted, -dim, -hint |
| danger | --lumiverse-danger and all variants |
| success | --lumiverse-success and all variants |
| warning | --lumiverse-warning and all variants |
| speech | --lumiverse-prose-dialogue |
| thoughts | --lumiverse-prose-italic |

---

### User Visibility

When your extension applies theme overrides, users see an **Extension Themes** section in their Theme panel. Each entry shows your extension name, a color swatch strip, the number of overrides applied, and a dismiss button. This gives users full transparency into what's modifying their theme and the ability to remove overrides at any time.

Overrides are automatically cleared when:

- Your extension calls `spindle.theme.clear()`
- The extension is disabled or unloaded
- The extension worker crashes
- The user clicks the dismiss button in the Theme panel

---

### Example: Character-Derived Theme with Mode Support

This example extracts colors from the active character's avatar and applies a complete theme using `generateVariables`. Compare this to the manual approach — no need to guess variable names or worry about missing glass/border/shadow tokens.

```
declare const spindle: import('lumiverse-spindle-types').SpindleAPI

async function applyCharacterTheme(characterId: string) {
  const character = await spindle.characters.get(characterId)
  if (!character?.image_id) {
    await spindle.theme.clear()
    return
  }

  const palette = await spindle.theme.extractColors(character.image_id)
  const theme = await spindle.theme.getCurrent()

  // Generate a complete variable map for both modes
  const darkVars = await spindle.theme.generateVariables({
    accent: palette.dominantHsl,
    mode: 'dark',
    enableGlass: theme.enableGlass,
    radiusScale: theme.radiusScale,
  })
  const lightVars = await spindle.theme.generateVariables({
    accent: palette.dominantHsl,
    mode: 'light',
    enableGlass: theme.enableGlass,
    radiusScale: theme.radiusScale,
  })

  // Apply with mode-awareness — every variable is covered
  await spindle.theme.apply({
    variablesByMode: { dark: darkVars, light: lightVars },
  })
}

// React to chat switches
spindle.on('SETTINGS_UPDATED', async (payload: any) => {
  if (payload.key === 'activeChatId' && payload.value) {
    const chat = await spindle.chats.get(payload.value)
    if (chat?.character_id) {
      await applyCharacterTheme(chat.character_id)
    }
  }
})
```

#### Manual approach (partial overrides)

If you only need to override a few specific variables rather than the full theme, you can still use `apply()` directly. This is lighter weight but requires you to cover all relevant variables yourself — see the Available CSS Variables table.

```
const palette = await spindle.theme.extractColors(character.image_id)
const hue = palette.dominantHsl.h
const sat = Math.max(35, Math.min(70, palette.dominantHsl.s))

await spindle.theme.apply({
  variables: {
    '--lumiverse-primary': `hsl(${hue}, ${sat}%, 58%)`,
    '--lumiverse-primary-hover': `hsl(${hue}, ${sat + 5}%, 52%)`,
    '--lumiverse-prose-dialogue': `hsl(${hue}, ${Math.min(sat + 10, 80)}%, 72%)`,
  },
  variablesByMode: {
    dark: {
      '--lumiverse-bg': `hsl(${hue}, 12%, 10%)`,
      '--lumiverse-bg-elevated': `hsl(${hue}, 12%, 13%)`,
      '--lcs-glass-bg': `hsla(${hue}, 12%, 6%, 0.55)`,
    },
    light: {
      '--lumiverse-bg': `hsl(${hue}, 18%, 96%)`,
      '--lumiverse-bg-elevated': `hsl(${hue}, 18%, 100%)`,
      '--lcs-glass-bg': `hsla(${hue}, 18%, 92%, 0.55)`,
    },
  },
})
```

### Example: Time-Based Theme

```
declare const spindle: import('lumiverse-spindle-types').SpindleAPI

async function applyTimeTheme() {
  const hour = new Date().getHours()
  const isNight = hour < 6 || hour >= 20
  const isDusk = hour >= 17 && hour < 20

  if (isNight) {
    await spindle.theme.apply({
      variables: {
        '--lumiverse-primary': 'hsl(230, 50%, 55%)',
      },
      variablesByMode: {
        dark: {
          '--lumiverse-bg': 'hsl(230, 15%, 8%)',
          '--lumiverse-bg-elevated': 'hsl(230, 15%, 11%)',
          '--lcs-glass-bg': 'hsla(230, 15%, 5%, 0.6)',
        },
        light: {
          '--lumiverse-bg': 'hsl(230, 20%, 94%)',
          '--lumiverse-bg-elevated': 'hsl(230, 20%, 98%)',
          '--lcs-glass-bg': 'hsla(230, 20%, 90%, 0.6)',
        },
      },
    })
  } else if (isDusk) {
    await spindle.theme.apply({
      variables: {
        '--lumiverse-primary': 'hsl(25, 70%, 55%)',
      },
      variablesByMode: {
        dark: {
          '--lumiverse-bg': 'hsl(25, 10%, 12%)',
          '--lumiverse-bg-elevated': 'hsl(25, 10%, 15%)',
        },
        light: {
          '--lumiverse-bg': 'hsl(25, 18%, 95%)',
          '--lumiverse-bg-elevated': 'hsl(25, 18%, 98%)',
        },
      },
    })
  } else {
    await spindle.theme.clear()
  }
}

// Apply on start, then every 15 minutes
applyTimeTheme()
setInterval(applyTimeTheme, 15 * 60 * 1000)
```

---

# 21. Storage

Source: https://docs.lumiverse.chat/backend-api/storage/

Description: Build extensions for Lumiverse using Spindle

## Storage

Each extension gets a private, scoped storage directory. All paths are relative to your extension's storage root. Path traversal is blocked.

### Basic Operations

```
// Write
await spindle.storage.write('config.json', JSON.stringify({ theme: 'dark' }))

// Read
const data = await spindle.storage.read('config.json')
const config = JSON.parse(data)

// List files
const files = await spindle.storage.list()          // all files
const logs = await spindle.storage.list('logs/')     // files under logs/

// Delete
await spindle.storage.delete('config.json')
```

### Advanced Operations

```
// Binary I/O
const imgBytes = await spindle.storage.readBinary('images/logo.png')
await spindle.storage.writeBinary('images/logo.png', new Uint8Array([...]))

// File system operations
const exists = await spindle.storage.exists('config.json')
await spindle.storage.mkdir('logs/2024')
await spindle.storage.move('old.json', 'archive/old.json')

// File metadata
const info = await spindle.storage.stat('config.json')
// { exists: true, isFile: true, isDirectory: false, sizeBytes: 1234, modifiedAt: "2024-01-01T..." }

// JSON convenience (handles parse/serialize + fallback)
const config = await spindle.storage.getJson('config.json', { fallback: { theme: 'dark' } })
await spindle.storage.setJson('config.json', { theme: 'light' }, { indent: 2 })
```

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| read(path) | Promise<string> | Read a file as UTF-8 text |
| write(path, data) | Promise<void> | Write a UTF-8 text file (creates directories as needed) |
| readBinary(path) | Promise<Uint8Array> | Read a file as raw bytes |
| writeBinary(path, data) | Promise<void> | Write raw bytes to a file |
| delete(path) | Promise<void> | Delete a file |
| list(prefix?) | Promise<string[]> | List files, optionally under a prefix/directory |
| exists(path) | Promise<boolean> | Check if a file or directory exists |
| mkdir(path) | Promise<void> | Create a directory (recursive) |
| move(from, to) | Promise<void> | Move or rename a file |
| stat(path) | Promise<StatResult> | Get file metadata (see below) |
| getJson<T>(path, options?) | Promise<T> | Read and parse a JSON file. Options: { fallback?: T } |
| setJson(path, value, options?) | Promise<void> | Serialize and write a JSON file. Options: { indent?: number } |

### StatResult

```
{
  exists: boolean
  isFile: boolean
  isDirectory: boolean
  sizeBytes: number
  modifiedAt: string  // ISO 8601
}
```

**Storage location:** `{DATA_DIR}/extensions/{identifier}/storage/`

Path traversal is blocked — paths like `../../etc/passwd` will throw.

---

### User Storage

Per-user isolated storage that keeps each user's data separate — even when the extension is installed globally (`install_scope: "operator"`). Regular `spindle.storage` routes to a single shared directory for operator-scoped extensions; `spindle.userStorage` always routes to `{DATA_DIR}/users/{userId}/extensions/{identifier}/`.

For **user-scoped** extensions, the `userId` is inferred automatically from the extension owner. For **operator-scoped** extensions, you must pass `userId` explicitly.

```
// Write per-user config
await spindle.userStorage.setJson('config.json', { theme: 'dark' }, { userId })

// Read per-user config
const config = await spindle.userStorage.getJson('config.json', {
  fallback: { theme: 'light' },
  userId,
})

// Write raw text
await spindle.userStorage.write('notes.txt', 'Hello world', userId)

// Read raw text
const text = await spindle.userStorage.read('notes.txt', userId)

// List files
const files = await spindle.userStorage.list(undefined, userId)

// Check existence
const exists = await spindle.userStorage.exists('config.json', userId)

// Create directory
await spindle.userStorage.mkdir('cache/', userId)

// Delete
await spindle.userStorage.delete('notes.txt', userId)
```

#### User Storage Methods

| Method | Returns | Description |
| --- | --- | --- |
| read(path, userId?) | Promise<string> | Read a file as UTF-8 text |
| write(path, data, userId?) | Promise<void> | Write a UTF-8 text file (creates directories as needed) |
| delete(path, userId?) | Promise<void> | Delete a file |
| list(prefix?, userId?) | Promise<string[]> | List files, optionally under a prefix/directory |
| exists(path, userId?) | Promise<boolean> | Check if a file or directory exists |
| mkdir(path, userId?) | Promise<void> | Create a directory (recursive) |
| getJson<T>(path, options?) | Promise<T> | Read and parse a JSON file. Options: { fallback?: T; userId?: string } |
| setJson(path, value, options?) | Promise<void> | Serialize and write a JSON file. Options: { indent?: number; userId?: string } |

**Storage location:** `{DATA_DIR}/users/{userId}/extensions/{identifier}/`

Path traversal is blocked — paths like `../../etc/passwd` will throw.

---

# 22. Shared RPC Pool

Source: https://docs.lumiverse.chat/backend-api/shared-rpc-pool/

Description: Build extensions for Lumiverse using Spindle

## Shared RPC Pool

Expose lightweight cross-extension state behind stable endpoint names.

No permission is required. This is a free-tier API.

Use `spindle.rpcPool` when one extension needs to publish the latest value for some state and other extensions need to read it without sharing direct in-memory references across the process isolation boundary.

### Endpoint Rules

- every readable endpoint is fully qualified as `<extension_id>.<channel>`
- owner-side methods accept either a bare channel suffix like `status.current` or a fully-qualified endpoint
- the host always normalizes owner endpoints so they stay under the current extension's prefix
- reader-side `read()` requires a fully-qualified endpoint
- invalid endpoint names reject cleanly
- reads against missing or unregistered endpoints reject cleanly

Channel segments after the extension ID may contain lowercase letters, numbers, `_`, and `-`.

### Quick Start

```
// Publisher extension
const statusEndpoint = spindle.rpcPool.sync('status.current', {
  online: true,
  updatedAt: Date.now(),
})

spindle.rpcPool.handle('status.live', async ({ requesterExtensionId }) => {
  return {
    requestedBy: requesterExtensionId,
    online: true,
    updatedAt: Date.now(),
  }
})

spindle.log.info(`Published ${statusEndpoint}`)

// Reader extension
const current = await spindle.rpcPool.read<{
  online: boolean
  updatedAt: number
}>('publisher_ext.status.current')
```

### Two Modes

#### Sync Mode

`sync()` stores the latest value in the host-side shared registry.

Use this when:

- the value changes occasionally
- readers should get the newest snapshot immediately
- you do not need per-request logic

```
spindle.rpcPool.sync('presence.state', {
  activeChatId,
  openPanel,
  ts: Date.now(),
})
```

Each call replaces the previous value for that endpoint.

#### On-Demand Mode

`handle()` registers a callback that runs when another extension reads the endpoint.

Use this when:

- computing the value is expensive
- the result should be generated at read time
- you want to tailor the response to the requesting extension

```
spindle.rpcPool.handle('tokens.estimate', async ({ requesterExtensionId }) => {
  const estimate = await spindle.tokens.countText('hello world')

  return {
    requesterExtensionId,
    total: estimate.total_tokens,
  }
}, { requires: [] })
```

Registering a handler replaces any previously synced value for the same endpoint. Calling `sync()` later replaces the handler again.

### Methods

### Permission Delegation

By default, shared RPC keeps the legacy safe behavior: a reader must have every gated permission currently granted to the endpoint owner. This prevents an extension from using another extension as a confused deputy.

For endpoints that intentionally expose a narrower surface, pass an explicit policy:

```
spindle.rpcPool.sync('presence.state', status, { requires: [] })

spindle.rpcPool.handle('images.caption', async () => {
  // Gated API calls inside this handler are limited to the declared permissions.
  return await buildCaption()
}, { requires: ['images'] })
```

Policy rules:

- omit the policy to require full owner-permission inheritance
- `requires: []` makes the endpoint readable without delegating gated permissions
- `requires: ['images']` requires both owner and requester to have `images`
- on-demand handlers run with only the declared permissions, so unrelated owner permissions do not bleed into the request

#### spindle.rpcPool.sync(endpoint, value, policy?)

Publish the latest value for an endpoint.

```
const endpoint = spindle.rpcPool.sync('status.current', { ok: true }, { requires: [] })
// endpoint === 'my_extension.status.current'
```

| Parameter | Type | Description |
| --- | --- | --- |
| endpoint | string | Bare channel suffix or fully-qualified owned endpoint |
| value | unknown | Structured-cloneable value to expose to readers |
| policy | { requires?: string[] } | Optional read policy. Omit for legacy owner-permission inheritance. |

Returns the fully-qualified endpoint string.

#### spindle.rpcPool.handle(endpoint, handler, policy?)

Register an on-demand endpoint handler.

```
spindle.rpcPool.handle('status.live', async ({ requesterExtensionId, effectivePermissions }) => {
  return { requesterExtensionId, now: Date.now() }
}, { requires: [] })
```

The handler receives:

| Field | Type | Description |
| --- | --- | --- |
| endpoint | string | Fully-qualified endpoint being read |
| requesterExtensionId | string | Identifier of the extension performing the read |
| effectivePermissions | readonly string[] | Gated permissions available to this delegated handler call |

Returns the fully-qualified endpoint string.

If the handler throws, the reader receives a rejected promise with that error message.

#### spindle.rpcPool.read(endpoint)

Read a value from another extension.

```
const result = await spindle.rpcPool.read<{ ok: boolean }>('publisher_ext.status.current')
```

| Parameter | Type | Description |
| --- | --- | --- |
| endpoint | string | Fully-qualified endpoint in the form <extension_id>.<channel> |

This rejects when:

- the endpoint name is invalid
- the target endpoint has not been registered
- the target handler throws
- the target handler times out

#### spindle.rpcPool.unregister(endpoint)

Remove an endpoint owned by the current extension.

```
spindle.rpcPool.unregister('status.current')
```

Owner-side input follows the same normalization rules as `sync()` and `handle()`.

### Lifecycle Notes

- shared RPC endpoints live in the host, not inside your worker's memory
- all endpoints owned by an extension are removed automatically when that extension unloads
- this is an in-memory sharing mechanism, not persistent storage

If you need durable state, keep the source of truth in `spindle.storage`, `spindle.userStorage`, or another persisted system and use `spindle.rpcPool` as the current-process sharing layer.

### Patterns

#### Publish Latest Snapshot

```
async function refreshStatus() {
  const status = await buildStatusSnapshot()
  spindle.rpcPool.sync('status.current', status)
}
```

#### Combine Persistence With Fast Reads

```
async function publishConfig(userId: string) {
  const config = await spindle.userStorage.getJson('config.json', {
    fallback: { enabled: false },
    userId,
  })

  spindle.rpcPool.sync('config.latest', config)
}
```

#### Graceful Reader Fallback

```
async function tryReadPublisherState() {
  try {
    return await spindle.rpcPool.read('publisher_ext.status.current')
  } catch (err) {
    spindle.log.warn(`Shared RPC unavailable: ${(err as Error).message}`)
    return null
  }
}
```

---

# 23. Ephemeral Storage

Source: https://docs.lumiverse.chat/backend-api/ephemeral-storage/

Description: Build extensions for Lumiverse using Spindle

## Ephemeral Storage

> **Permission required: ephemeral_storage**

Temporary storage with TTL (time-to-live), automatic expiration, and per-extension memory pooling. Use this for caches, intermediate computation results, or any data that doesn't need to survive restarts.

Ephemeral storage lives in memory and on disk under `{DATA_DIR}/ephemeral/{identifier}/`. Unlike regular storage, files can auto-expire and are subject to quota limits.

### Basic Usage

```
// Write with a 5-minute TTL
await spindle.ephemeral.write('cache/scene.json', JSON.stringify(scene), {
  ttlMs: 5 * 60 * 1000,
})

// Read (throws if expired or missing)
const data = await spindle.ephemeral.read('cache/scene.json')

// Binary I/O
await spindle.ephemeral.writeBinary('cache/image.webp', imageBytes, { ttlMs: 600_000 })
const bytes = await spindle.ephemeral.readBinary('cache/image.webp')

// List and delete
const files = await spindle.ephemeral.list('cache/')
await spindle.ephemeral.delete('cache/scene.json')

// File metadata (includes expiration)
const info = await spindle.ephemeral.stat('cache/scene.json')
// { sizeBytes: 1234, createdAt: "2024-...", expiresAt: "2024-..." }

// Housekeeping: remove all expired files
const removedCount = await spindle.ephemeral.clearExpired()
```

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| read(path) | Promise<string> | Read a text file |
| write(path, data, options?) | Promise<void> | Write a text file. Options: { ttlMs?, reservationId? } |
| readBinary(path) | Promise<Uint8Array> | Read raw bytes |
| writeBinary(path, data, options?) | Promise<void> | Write raw bytes. Options: { ttlMs?, reservationId? } |
| delete(path) | Promise<void> | Delete a file |
| list(prefix?) | Promise<string[]> | List files, optionally under a prefix |
| stat(path) | Promise<EphemeralStatResult> | Get file metadata including expiration |
| clearExpired() | Promise<number> | Remove all expired files, returns count removed |
| getPoolStatus() | Promise<PoolStatus> | Get quota usage for your extension and the global pool |
| requestBlock(sizeBytes, options?) | Promise<Reservation> | Reserve a quota block before writing large data. Options: { ttlMs?, reason? } |
| releaseBlock(reservationId) | Promise<void> | Release a previously reserved quota block |

### Quota System

Each extension has a quota (default 50 MB, configurable by the server admin). The global pool across all extensions is capped too (default 500 MB). Files are also capped at 250 per extension.

For large writes, **reserve a quota block first** to avoid hitting the limit mid-operation:

```
// Reserve 10 MB for a batch operation
const reservation = await spindle.ephemeral.requestBlock(10 * 1024 * 1024, {
  ttlMs: 60_000,  // reservation expires in 1 minute if unused
  reason: 'batch image cache',
})

// Write using the reservation
await spindle.ephemeral.writeBinary('cache/big-file.bin', data, {
  reservationId: reservation.reservationId,
})

// Release the reservation when done (unused space is freed)
await spindle.ephemeral.releaseBlock(reservation.reservationId)
```

### Pool Status

```
const status = await spindle.ephemeral.getPoolStatus()
// {
//   globalMaxBytes, globalUsedBytes, globalReservedBytes, globalAvailableBytes,
//   extensionMaxBytes, extensionUsedBytes, extensionReservedBytes, extensionAvailableBytes,
//   fileCount, fileCountMax
// }
```

---

# 24. Variables

Source: https://docs.lumiverse.chat/backend-api/variables/

Description: Build extensions for Lumiverse using Spindle

## Variables

Read and write **local**, **global**, and **chat** variables. All three namespaces share storage with the built-in macro engine, so values set by your extension are immediately visible in prompt assembly and vice versa.

No permission is required — variables are free tier.

| Namespace | Macro family | Storage | Persists? |
| --- | --- | --- | --- |
| local | {{getvar}} / {{setvar}} (no prefix) | chat.metadata.macro_variables.local | Per-chat scratchpad. Persisted via the spindle API; cleared by in-prompt mutations. |
| chat | {{getchatvar}} / {{setchatvar}} (@ prefix) | chat.metadata.chat_variables | Persisted across generations within the same chat. Use this for state you want to survive turns (HP, counters, flags). |
| global | {{getgvar}} / {{setgvar}} ($ prefix) | macro_variables_global setting | Persisted user-wide, across all chats. |

> **Which one should I use?**
>
> Reach for `chat` whenever you want game-state-style values — turn counters, hit points, flags — that should survive across regens, swipes, and message edits. `local` is best understood as a per-evaluation scratchpad that the spindle API can also write to. `global` is for cross-chat user preferences.

### Local Variables (per-chat scratchpad)

Local variables are stored per-chat in `chat.metadata.macro_variables.local`. They correspond to the unprefixed `{{getvar}}` / `{{setvar}}` macro family. Mutations made through this API are persisted to the chat record, but in-prompt macro mutations (`{{setvar::x::5}}` inside a prompt block) are evaluation-scoped only.

```
const chatId = '...' // the chat to operate on

// Set a variable
await spindle.variables.local.set(chatId, 'mood', 'happy')

// Get a variable (returns empty string if not set)
const mood = await spindle.variables.local.get(chatId, 'mood')

// Check existence
const exists = await spindle.variables.local.has(chatId, 'mood')

// List all local variables for a chat
const allVars = await spindle.variables.local.list(chatId)
// { mood: 'happy', score: '42', ... }

// Delete a variable
await spindle.variables.local.delete(chatId, 'mood')
```

### Chat Variables (persisted per-chat)

Chat variables live in `chat.metadata.chat_variables` and **persist across generations within the same chat**. They correspond to the `@`-prefixed macro family — `{{@hp}}`, `{{@turn++}}`, `{{setchatvar::flag::true}}`, `{{getchatvar::flag}}`, `{{incchatvar::turn}}`, etc. When a generation runs and the assembled prompt mutates a chat variable, the new value is flushed back to chat metadata after assembly so subsequent turns see it.

This is the right namespace for game-loop state: HP, turn counters, inventory flags, story milestones — anything you want to survive regens, swipes, and message edits.

```
const chatId = '...'

// Initialize state for a new chat
await spindle.variables.chat.set(chatId, 'hp', '100')
await spindle.variables.chat.set(chatId, 'turn', '0')

// Read current state (returns "" if unset)
const hp = await spindle.variables.chat.get(chatId, 'hp')

// Check existence
const hasInventory = await spindle.variables.chat.has(chatId, 'inventory')

// Snapshot all chat variables
const state = await spindle.variables.chat.list(chatId)
// { hp: '100', turn: '7', flag_met_villain: 'true' }

// Clear a single key
await spindle.variables.chat.delete(chatId, 'temporary_buff')
```

These values are visible to prompt assembly via `{{@key}}` / `{{getchatvar::key}}`, so you can write a single variable from your extension and have it appear inside character cards, world books, or system prompts on the very next turn.

### Global Variables (cross-chat)

Global variables are stored in the user's settings under the `macro_variables_global` key. They persist across all chats.

```
// Set a global variable
await spindle.variables.global.set('user_level', '5')

// Get a global variable
const level = await spindle.variables.global.get('user_level')

// Check existence
const exists = await spindle.variables.global.has('user_level')

// List all global variables
const allGlobals = await spindle.variables.global.list()
// { user_level: '5', theme_preference: 'dark', ... }

// Delete a global variable
await spindle.variables.global.delete('user_level')
```

### Methods

#### spindle.variables.local

| Method | Returns | Description |
| --- | --- | --- |
| get(chatId, key) | Promise<string> | Get a local variable value. Returns "" if not set. |
| set(chatId, key, value) | Promise<void> | Set a local variable. |
| delete(chatId, key) | Promise<void> | Delete a local variable. |
| list(chatId) | Promise<Record<string, string>> | Get all local variables for a chat. |
| has(chatId, key) | Promise<boolean> | Check if a local variable exists. |

#### spindle.variables.chat

| Method | Returns | Description |
| --- | --- | --- |
| get(chatId, key) | Promise<string> | Get a chat-persisted variable. Returns "" if not set. |
| set(chatId, key, value) | Promise<void> | Set a chat-persisted variable. |
| delete(chatId, key) | Promise<void> | Delete a chat-persisted variable. |
| list(chatId) | Promise<Record<string, string>> | Get all chat-persisted variables for a chat. |
| has(chatId, key) | Promise<boolean> | Check if a chat-persisted variable exists. |

#### spindle.variables.global

| Method | Returns | Description |
| --- | --- | --- |
| get(key) | Promise<string> | Get a global variable value. Returns "" if not set. |
| set(key, value) | Promise<void> | Set a global variable. |
| delete(key) | Promise<void> | Delete a global variable. |
| list() | Promise<Record<string, string>> | Get all global variables. |
| has(key) | Promise<boolean> | Check if a global variable exists. |

### Macro Compatibility

All values are strings, matching the macro system's behavior:

- `spindle.variables.local.set(chatId, 'score', '42')` ↔ `{{setvar::score::42}}` (unprefixed)
- `spindle.variables.local.get(chatId, 'score')` ↔ `{{getvar::score}}`
- `spindle.variables.chat.set(chatId, 'hp', '100')` ↔ `{{setchatvar::hp::100}}` or `{{@hp = 100}}` (`@` prefix)
- `spindle.variables.chat.get(chatId, 'hp')` ↔ `{{getchatvar::hp}}` or `{{@hp}}`
- `spindle.variables.global.set('theme', 'dark')` ↔ `{{setgvar::theme::dark}}` or `{{$theme = dark}}` (`$` prefix)

The full chat-variable macro family also includes `{{incchatvar::key}}`, `{{decchatvar::key}}`, `{{addchatvar::key::value}}`, `{{haschatvar::key}}`, and `{{deletechatvar::key}}`, along with the inline `{{@key++}}` / `{{@key--}}` / `{{@key += n}}` shorthand.

> **Note**
>
> For user-scoped extensions, the user context is inferred automatically. For operator-scoped extensions, global variable methods use the `userId` resolved from the extension context. Chat-scoped methods always derive their owner from the chat record.

---

# 25. Tokens

Source: https://docs.lumiverse.chat/backend-api/tokens/

Description: Build extensions for Lumiverse using Spindle

## Tokens

Request token counts from the Lumiverse server using the same tokenizer-resolution logic the backend uses for prompt assembly and generation breakdowns.

No permission is required. This is a free-tier API.

### Usage

```
// Count plain text against an explicit model id
const textCount = await spindle.tokens.countText('Hello from my extension', {
  model: 'gpt-4o-mini',
})

// Count a message array against the selected sidecar model
const messages = await spindle.chat.getMessages(chatId)
const messageCount = await spindle.tokens.countMessages(messages, {
  modelSource: 'sidecar',
})

// Count the live stored chat directly on the server
const chatCount = await spindle.tokens.countChat(chatId)

spindle.log.info(
  `Chat uses ${chatCount.total_tokens} tokens on ${chatCount.model} (${chatCount.tokenizer_name})`
)
```

### Model Resolution

All three methods accept two optional knobs:

- `options.model` — explicit model ID override
- `options.modelSource` — resolve from the user's configured main or sidecar selection

Resolution precedence is:

1. `options.model`
2. `options.modelSource`
3. default to `'main'`

#### modelSource

All three methods accept an optional `options.modelSource`:

- `'main'` — use the user's default main connection profile model
- `'sidecar'` — use the user's selected sidecar model, or fall back to that sidecar connection's configured model when the sidecar model override is empty

If omitted, `modelSource` defaults to `'main'`.

#### Explicit model

If your extension already knows which model it wants to count against, pass it directly:

```
const conn = await spindle.connections.get(connectionId)
if (!conn) throw new Error('Connection not found')

const result = await spindle.tokens.countMessages(messages, {
  model: conn.model,
})
```

When `model` is supplied, the result reports `modelSource: 'explicit'`.

### Methods

#### spindle.tokens.countText(text, options?)

Count tokens for a raw string.

```
const result = await spindle.tokens.countText('Summarize this paragraph', {
  modelSource: 'main',
})
```

**Returns:** `Promise<TokenCountResultDTO>`

#### spindle.tokens.countMessages(messages, options?)

Count tokens for an array of `{ role, content }` messages.

This accepts the normalized output of `spindle.chat.getMessages(chatId)` directly because those message objects already expose compatible `role` and `content` fields.

```
const messages = await spindle.chat.getMessages(chatId)

const result = await spindle.tokens.countMessages(messages, {
  modelSource: 'sidecar',
})
```

**Returns:** `Promise<TokenCountResultDTO>`

#### spindle.tokens.countChat(chatId, options?)

Count tokens for the current stored contents of a Lumiverse chat.

The host reads the chat messages from the database, normalizes their roles the same way `spindle.chat.getMessages()` does, flattens them into the token-count wire format, and then runs the resolved tokenizer.

```
const result = await spindle.tokens.countChat(chatId, {
  modelSource: 'main',
})
```

**Returns:** `Promise<TokenCountResultDTO>`

### Result Shape

```
type TokenCountResultDTO = {
  total_tokens: number
  model: string
  modelSource: 'main' | 'sidecar' | 'explicit'
  tokenizer_id: string | null
  tokenizer_name: string
  approximate: boolean
}
```

| Field | Type | Description |
| --- | --- | --- |
| total_tokens | number | Computed token count for the supplied text or messages |
| model | string | Model ID that was actually used to resolve the tokenizer |
| modelSource | 'main' \\| 'sidecar' \\| 'explicit' | Which configuration source supplied the model |
| tokenizer_id | string \\| null | Matched tokenizer ID, or null when no exact tokenizer mapping was found |
| tokenizer_name | string | Human-readable tokenizer label |
| approximate | boolean | true when Lumiverse fell back to the approximate char/4 heuristic |

### Error Cases

These helpers reject when the server cannot resolve the requested model context. Common examples:

- no default connection is configured and `modelSource` is `'main'`
- the default connection exists but does not have a model configured
- no sidecar connection is configured and `modelSource` is `'sidecar'`
- the selected sidecar connection no longer exists
- `model` is supplied but is an empty string
- `countChat(chatId)` is called for a chat the extension cannot access

### Notes

- The count reflects Lumiverse's tokenizer mapping for the resolved model, not the upstream provider's eventual billing counters.
- When no tokenizer pattern matches the resolved model, Lumiverse falls back to an approximate `chars / 4` heuristic and sets `approximate: true`.
- `countMessages()` flattens messages as `role + newline + content`, matching the backend's shared token-count helper for chat-style message arrays.

> **Note**
>
> For user-scoped extensions, the user context is inferred automatically. For operator-scoped extensions, pass `options.userId` when counting text or message arrays. `countChat(chatId)` derives ownership from the chat itself and rejects if you provide a mismatched `userId`. Passing an explicit `model` does not require connection access permissions because token counting only uses Lumiverse's tokenizer mapping, not API keys or live provider calls.

---

# 26. Characters

Source: https://docs.lumiverse.chat/backend-api/characters/

Description: Build extensions for Lumiverse using Spindle

## Characters

> **Permission required: characters**

Full CRUD access to the user's character cards. Use this for extensions that manage, analyze, or batch-edit characters.

### Usage

```
// List characters (paginated)
const { data, total } = await spindle.characters.list({ limit: 20, offset: 0 })

// Get a single character
const char = await spindle.characters.get('character-id')
if (char) {
  spindle.log.info(`Found: ${char.name}`)
}

// Create a character (name is required)
const newChar = await spindle.characters.create({
  name: 'Alice',
  description: 'A curious adventurer.',
  personality: 'Brave, curious, kind.',
  first_mes: 'Hello! Ready for an adventure?',
  tags: ['adventure', 'fantasy'],
})

// Update a character (all fields optional)
const updated = await spindle.characters.update(newChar.id, {
  personality: 'Brave, curious, kind, and a bit reckless.',
  tags: ['adventure', 'fantasy', 'action'],
})

// Attach world books to a character (replaces the current set)
await spindle.characters.update(newChar.id, {
  world_book_ids: ['lore-book-id', 'glossary-book-id'],
})

// Detach all world books
await spindle.characters.update(newChar.id, { world_book_ids: [] })

// Store extension-specific data (shallow-merged into existing extensions)
await spindle.characters.update(newChar.id, {
  extensions: {
    'my-extension': { questStage: 3, affinity: 72 },
  },
})

// Read extension data back
const char = await spindle.characters.get(newChar.id)
const myData = char?.extensions['my-extension']

// Delete a character
const deleted = await spindle.characters.delete(newChar.id)
```

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| list(options?) | Promise<{ data: CharacterDTO[], total: number }> | List characters. Options: { limit?, offset? }. Defaults: limit 50, max 200. |
| get(characterId) | Promise<CharacterDTO \\| null> | Get a character by ID. Returns null if not found. |
| create(input) | Promise<CharacterDTO> | Create a new character. name is required. |
| update(characterId, input) | Promise<CharacterDTO> | Update a character. All fields are optional. |
| delete(characterId) | Promise<boolean> | Delete a character. Returns true if deleted. |

### CharacterDTO

```
{
  id: string
  name: string
  description: string
  personality: string
  scenario: string
  first_mes: string
  mes_example: string
  creator_notes: string
  system_prompt: string
  post_history_instructions: string
  tags: string[]
  alternate_greetings: string[]
  creator: string
  image_id: string | null
  /** IDs of world books attached directly to this character. */
  world_book_ids: string[]
  /** Raw extensions object. Extensions should namespace their keys. */
  extensions: Record<string, any>
  created_at: number   // unix epoch seconds
  updated_at: number
}
```

### CharacterCreateDTO

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| name | string | Yes | Character name |
| description | string | No | Character description |
| personality | string | No | Personality summary |
| scenario | string | No | Scenario/setting |
| first_mes | string | No | First message (greeting) |
| mes_example | string | No | Example dialogue |
| creator_notes | string | No | Creator notes |
| system_prompt | string | No | System prompt override |
| post_history_instructions | string | No | Post-history instructions |
| tags | string[] | No | Tags for organization |
| alternate_greetings | string[] | No | Alternative first messages |
| creator | string | No | Creator name |
| world_book_ids | string[] | No | World books to attach to the character on creation |
| extensions | Record<string, any> | No | Initial extension data to store on the character |

### CharacterUpdateDTO

Same fields as `CharacterCreateDTO`, but all are optional (including `name`).

- Passing `world_book_ids` **replaces** the entire attached-book set; pass `[]` to detach all books, or omit the field to leave the existing attachments unchanged.
- Passing `extensions` **shallow-merges** the provided object into the character's existing extensions. Extension-provided keys overwrite existing ones; omitting a key leaves it untouched. Pass an empty object to make no changes, or omit the field entirely.

### Extension Data

The full `extensions` blob is exposed on `CharacterDTO` so extensions can read and write their own namespaced keys. This is the same object that stores Lumiverse-internal extension state (world books, alternate fields, expressions, etc.).

**Best practices:**

- **Namespace your keys.** Use your extension's identifier or a unique prefix to avoid collisions with other extensions or future Lumiverse features.
- **Keep values JSON-serializable.** The object is stored as JSON in the database.
- **Shallow-merge on update.** When you pass `extensions` to `update()`, only the top-level keys you provide are overwritten. Deeply nested objects are replaced wholesale at the top level, not recursively merged.

```
// Good: namespaced key
await spindle.characters.update(char.id, {
  extensions: { 'com.example.quest-mod': { stage: 2 } },
})

// Risky: generic key might collide
await spindle.characters.update(char.id, {
  extensions: { metadata: { stage: 2 } },
})
```

### World Book Attachments

`world_book_ids` exposes the array of world books attached directly to a character — the same list the built-in world book selector edits inside Lumiverse. The legacy single-id form is auto-migrated, so consumers can rely on the array form unconditionally.

Non-string and duplicate IDs in `world_book_ids` are silently filtered server-side.

Reading the attached world book _contents_ still goes through the regular `spindle.world_books.*` API — `world_book_ids` is just the linkage layer.

> **Note**
>
> For user-scoped extensions, the user context is inferred automatically. For operator-scoped extensions, the user ID is resolved from the extension context. Characters are always scoped to a single user.

---

# 27. Chats

Source: https://docs.lumiverse.chat/backend-api/chats/

Description: Build extensions for Lumiverse using Spindle

## Chats

> **Permission required: chats**

List, inspect, update, and delete chat sessions. This operates on chat entities (metadata, name, lifecycle). For reading and modifying individual _messages_ within a chat, see [Chat Mutation](https://docs.lumiverse.chat/backend-api/chat-mutation/).

### Usage

```
// List all chats (paginated)
const { data, total } = await spindle.chats.list({ limit: 20, offset: 0 })

// List chats for a specific character
const characterChats = await spindle.chats.list({ characterId: 'char-id' })

// Get a single chat
const chat = await spindle.chats.get('chat-id')
if (chat) {
  spindle.log.info(`Chat "${chat.name}" with character ${chat.character_id}`)
}

// Get the user's currently active chat
const active = await spindle.chats.getActive()
if (active) {
  spindle.log.info(`User is in chat: ${active.name}`)
} else {
  spindle.log.info('No active chat')
}

// Update a chat's name or metadata
const updated = await spindle.chats.update('chat-id', {
  name: 'Renamed Chat',
  metadata: { custom_field: 'value' },
})

// Delete a chat (cascades all messages)
const deleted = await spindle.chats.delete('chat-id')
```

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| list(options?) | Promise<{ data: ChatDTO[], total: number }> | List chats. Options: { characterId?, limit?, offset? }. Defaults: limit 50, max 200. |
| get(chatId) | Promise<ChatDTO \\| null> | Get a chat by ID. Returns null if not found. |
| getActive() | Promise<ChatDTO \\| null> | Get the user's currently active chat. Returns null if none is open. |
| update(chatId, input) | Promise<ChatDTO> | Update a chat's name or metadata. |
| delete(chatId) | Promise<boolean> | Delete a chat and all its messages. Returns true if deleted. |

### ChatDTO

```
{
  id: string
  character_id: string
  name: string
  metadata: Record<string, unknown>
  created_at: number   // unix epoch seconds
  updated_at: number
}
```

### ChatUpdateDTO

| Field | Type | Description |
| --- | --- | --- |
| name | string | New chat name |
| metadata | Record<string, unknown> | Replace the chat's metadata object |

Both fields are optional. Only provided fields are updated.

### Active Chat

`getActive()` reads the `activeChatId` setting that the frontend persists whenever the user opens or closes a chat. This lets extensions discover the current chat without subscribing to events.

You can also react to chat switches in real time by subscribing to the `CHAT_SWITCHED` event:

```
spindle.on('CHAT_SWITCHED', (payload) => {
  if (payload.chatId) {
    spindle.log.info(`User switched to chat ${payload.chatId}`)
  } else {
    spindle.log.info('User returned to the home screen')
  }
})
```

```
// React to the active chat
const active = await spindle.chats.getActive()
if (active) {
  // Combine with chat mutation to read messages
  const messages = await spindle.chat.getMessages(active.id)
  spindle.log.info(`Active chat has ${messages.length} messages`)
}
```

---

### Chat Memories

Retrieve long-term memory chunks for a chat via vector search. This is the same memory system that powers the `{{memories}}` macro during prompt assembly — semantic search over vectorized chat history using embeddings.

#### spindle.chats.getMemories(chatId, options?)

```
const memories = await spindle.chats.getMemories('chat-id')

if (memories.enabled && memories.count > 0) {
  spindle.log.info(`Retrieved ${memories.count} memory chunks`)
  spindle.log.info(`Available: ${memories.chunksAvailable}, Pending: ${memories.chunksPending}`)

  for (const chunk of memories.chunks) {
    spindle.log.info(`Score: ${chunk.score} — ${chunk.content.slice(0, 80)}...`)
  }

  // The formatted string is ready to inject (uses the user's template settings)
  spindle.log.info(`Formatted output:\n${memories.formatted}`)
} else {
  spindle.log.info('Chat memory is not enabled or no chunks available')
}
```

Override the number of chunks retrieved with `topK`:

```
// Get the top 8 most relevant memories instead of the default (usually 4)
const memories = await spindle.chats.getMemories('chat-id', { topK: 8 })
```

#### Options

| Field | Type | Description |
| --- | --- | --- |
| topK | number | Override the number of chunks to retrieve (default comes from user's chat memory settings, usually 4). Range: 1-24. |
| userId | string | For operator-scoped extensions only. |

#### ChatMemoryResultDTO

| Field | Type | Description |
| --- | --- | --- |
| chunks | ChatMemoryChunkDTO[] | The retrieved memory chunks, sorted by relevance. |
| formatted | string | Pre-formatted output using the user's memoryHeaderTemplate and chunkTemplate settings. Ready to inject. |
| count | number | Number of chunks retrieved. |
| enabled | boolean | Whether chat memory is enabled (requires embedding config + vectorized chat messages). |
| queryPreview | string | Truncated query text built from recent messages (for debugging). |
| settingsSource | string | "global" or "per_chat" — where the memory settings came from. |
| chunksAvailable | number | Total vectorized chunks in the store for this chat. |
| chunksPending | number | Chunks awaiting vectorization. If > 0, results may be incomplete. |

#### ChatMemoryChunkDTO

| Field | Type | Description |
| --- | --- | --- |
| content | string | The chunk text (concatenated messages from a conversation segment). |
| score | number | Similarity score (lower = more similar in cosine distance). |
| metadata | Record<string, unknown> | Chunk metadata (may include startIndex, endIndex, etc.). |

> **Prerequisites**
>
> Chat memories require the user to have embedding/vectorization configured (an embedding provider with an API key) and `vectorize_chat_messages` enabled. When not configured, the method returns `{ enabled: false, chunks: [], count: 0, ... }` without error.

> **Memories vs Chat Mutation**
>
> - **`getMemories()`** — retrieves semantically relevant _past_ conversation segments via vector search. Read-only, no side effects.
> - **`spindle.chat.getMessages()`** ([Chat Mutation](https://docs.lumiverse.chat/backend-api/chat-mutation/)) — returns the full raw message list for a chat.

> **Need more than retrieval?**
>
> `getMemories()` is the lightweight entry point under the `chats` permission. The richer surface — listing vectorized chunks, warming a chat, invalidating the cache, plus the full Memory Cortex (entities, relations, vaults, consolidations, salience) — lives under [`spindle.memories`](https://docs.lumiverse.chat/backend-api/memories/) and the dedicated `memories` permission. The same retrieval call is mirrored there as `spindle.memories.chatMemory.get()`.

---

> **Chats vs Chat Mutation**
>
> - **`spindle.chats`** (this page) — CRUD on chat _sessions_ (list, get, rename, delete). Permission: `chats`.
> - **`spindle.chat`** ([Chat Mutation](https://docs.lumiverse.chat/backend-api/chat-mutation/)) — read and modify _messages_ within a chat. Permission: `chat_mutation`.
>
> These are separate permissions so extensions can request only the access they need.

> **Note**
>
> For user-scoped extensions, the user context is inferred automatically. For operator-scoped extensions, the user ID is resolved from the extension context.

---

# 28. Presets

Source: https://docs.lumiverse.chat/backend-api/presets/

Description: Build extensions for Lumiverse using Spindle

## Presets

> **Permission required: presets**

Full CRUD access to the user's generation presets and their prompt blocks. Use this for extensions that manage Loom presets, inspect prompt assembly structure, or batch-edit blocks and categories.

### Shape

Presets are stored as one record with several JSON fields:

- `parameters` stores sampler/custom-body settings and other provider parameters.
- `prompt_order` stores the ordered prompt block list.
- `prompts` stores prompt behavior, completion settings, and advanced prompt settings.
- `metadata` stores Loom metadata such as description, source, model profiles, default status, and prompt variable values.

Prompt categories are not separate records. A category is a structural prompt block where `marker === 'category'`. Its children are the following non-category prompt blocks until the next category block. Use `spindle.presets.categories.list()` when you want this grouping precomputed by the host.

### Usage

```
// List presets (paginated)
const { data, total } = await spindle.presets.list({ limit: 20, offset: 0 })

// Get a single preset
const preset = await spindle.presets.get('preset-id')
if (preset) {
  spindle.log.info(`Found preset: ${preset.name}`)
}

// Create a minimal Loom-style preset
const newPreset = await spindle.presets.create({
  name: 'My Extension Preset',
  provider: 'loom',
  engine: 'classic',
  parameters: {},
  prompt_order: [],
  prompts: {},
  metadata: { description: 'Created by my extension' },
})

// Update the preset metadata
const updated = await spindle.presets.update(newPreset.id, {
  metadata: {
    ...newPreset.metadata,
    description: 'Updated description',
  },
})

// Delete the preset
const deleted = await spindle.presets.delete(newPreset.id)
```

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| list(options?) | Promise<{ data: UserPresetDTO[], total: number }> | List presets. Options: { limit?, offset? }. Defaults: limit 50, max 200. |
| get(presetId) | Promise<UserPresetDTO \\| null> | Get a preset by ID. Returns null if not found. |
| create(input) | Promise<UserPresetDTO> | Create a new preset. name and provider are required. |
| update(presetId, input) | Promise<UserPresetDTO> | Update a preset. All fields are optional. |
| delete(presetId) | Promise<boolean> | Delete a preset. Returns true if deleted. |

### UserPresetDTO

```
{
  id: string
  name: string
  provider: string
  engine: string
  parameters: Record<string, unknown>
  prompt_order: PromptBlockDTO[]
  prompts: Record<string, unknown>
  metadata: Record<string, unknown>
  created_at: number   // unix epoch seconds
  updated_at: number
}
```

### UserPresetCreateDTO

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| name | string | Yes | Preset name |
| provider | string | Yes | Preset provider, usually loom for native Lumiverse presets |
| engine | string | No | Engine identifier. Defaults to classic |
| parameters | Record<string, unknown> | No | Provider parameters and Loom sampler/custom-body settings |
| prompt_order | PromptBlockDTO[] | No | Ordered prompt blocks, including structural category markers |
| prompts | Record<string, unknown> | No | Prompt behavior, completion settings, and advanced settings |
| metadata | Record<string, unknown> | No | Preset metadata and extension-specific data |

### UserPresetUpdateDTO

Same fields as `UserPresetCreateDTO`, but all are optional, including `name` and `provider`.

> **Prompt variable cleanup**
>
> When `prompt_order` or `metadata` is updated, Lumiverse prunes stale `metadata.promptVariables` entries that no longer correspond to a variable definition on a block. This matches the built-in preset editor behavior.

---

### Prompt Blocks

Prompt blocks are managed through `spindle.presets.blocks`. Block operations update the parent preset's `prompt_order` and trigger the normal preset update flow.

#### Block Usage

```
// List blocks in order
const blocks = await spindle.presets.blocks.list('preset-id')

// Get a single block
const block = await spindle.presets.blocks.get('preset-id', 'block-id')

// Append a new system block
const newBlock = await spindle.presets.blocks.create('preset-id', {
  name: 'Style Guide',
  content: 'Write with concise, vivid prose.',
  role: 'system',
  position: 'pre_history',
  enabled: true,
})

// Insert a category marker at the start of the preset
const category = await spindle.presets.blocks.create(
  'preset-id',
  {
    name: 'Tone',
    marker: 'category',
    categoryMode: 'radio',
    content: '',
  },
  { index: 0 },
)

// Update a block
const updatedBlock = await spindle.presets.blocks.update('preset-id', newBlock.id, {
  enabled: false,
})

// Delete a block
const blockDeleted = await spindle.presets.blocks.delete('preset-id', newBlock.id)
```

#### Block Methods

| Method | Returns | Description |
| --- | --- | --- |
| list(presetId) | Promise<PromptBlockDTO[]> | Return the preset's ordered prompt blocks. |
| get(presetId, blockId) | Promise<PromptBlockDTO \\| null> | Get a block by ID. Returns null if not found. |
| create(presetId, input, options?) | Promise<PromptBlockDTO> | Create a prompt block. options.index inserts at a specific zero-based position; omitted appends. |
| update(presetId, blockId, input) | Promise<PromptBlockDTO> | Update a block. All fields except id are optional. |
| delete(presetId, blockId) | Promise<boolean> | Delete a block. Returns true if deleted. |

#### PromptBlockDTO

```
{
  id: string
  name: string
  content: string
  role: 'system' | 'user' | 'assistant' | 'user_append' | 'assistant_append'
  enabled: boolean
  position: 'pre_history' | 'post_history' | 'in_history'
  depth: number
  marker: string | null
  isLocked: boolean
  color: string | null
  injectionTrigger: string[]
  group: string | null
  categoryMode?: 'radio' | 'checkbox' | null
  variables?: PromptVariableDefDTO[]
}
```

#### PromptBlockCreateDTO / PromptBlockUpdateDTO

`PromptBlockCreateDTO` accepts any subset of `PromptBlockDTO`. Missing fields are defaulted by the host. `PromptBlockUpdateDTO` accepts any subset except `id`; the existing block ID is preserved.

Common fields:

| Field | Type | Description |
| --- | --- | --- |
| name | string | Human-readable block label |
| content | string | Prompt text for normal blocks; usually empty for marker blocks |
| role | 'system' \\| 'user' \\| 'assistant' \\| 'user_append' \\| 'assistant_append' | Message role or append injection tag |
| enabled | boolean | Whether the block participates in prompt assembly |
| position | 'pre_history' \\| 'post_history' \\| 'in_history' | Where the block injects relative to chat history |
| depth | number | Depth when position is in_history |
| marker | string \\| null | Structural marker. Use 'category' for category headers |
| categoryMode | 'radio' \\| 'checkbox' \\| null | Category selection mode; meaningful only on category marker blocks |
| variables | PromptVariableDefDTO[] | Prompt variable definitions for this block |

---

### Categories

Use `spindle.presets.categories.list()` to get category grouping without reimplementing Lumiverse's grouping rules.

```
const groups = await spindle.presets.categories.list('preset-id')

for (const group of groups) {
  const label = group.categoryBlock?.name ?? 'Uncategorized'
  spindle.log.info(`${label}: ${group.children.length} blocks`)
}
```

#### Category Methods

| Method | Returns | Description |
| --- | --- | --- |
| list(presetId) | Promise<PromptBlockCategoryGroupDTO[]> | Return category groups derived from the preset's ordered blocks. |

#### PromptBlockCategoryGroupDTO

```
{
  categoryBlock: PromptBlockDTO | null
  children: PromptBlockDTO[]
}
```

The first group can have `categoryBlock: null` when normal blocks appear before the first category marker.

### User Scoping

For user-scoped extensions, the user context is inferred automatically. For operator-scoped extensions, pass `userId` as the final argument or inside the options object where supported.

```
// Operator-scoped extension targeting a specific user
const { data } = await spindle.presets.list({ userId: 'user-id' })
const block = await spindle.presets.blocks.create(
  'preset-id',
  { name: 'Operator Note', content: '...' },
  { userId: 'user-id' },
)
```

### Best Practices

- Treat `parameters`, `prompts`, and `metadata` as owned by the preset editor unless you intentionally manage those fields.
- Namespace extension-specific metadata under your extension identifier to avoid collisions.
- Prefer block CRUD for localized prompt edits instead of rewriting the entire `prompt_order` array.
- Use `categories.list()` for UI or analytics; create/update/delete category headers through `blocks.*`.
- Check `spindle.permissions.has('presets')` before showing preset-management UI.

---

# 29. World Books

Source: https://docs.lumiverse.chat/backend-api/world-books/

Description: Build extensions for Lumiverse using Spindle

## World Books

> **Permission required: world_books**

Full CRUD access to the user's world books and their entries. Use this for extensions that manage, analyze, or batch-edit World Info / lorebook data.

### Usage

```
// List world books (paginated)
const { data, total } = await spindle.world_books.list({ limit: 20, offset: 0 })

// Get a single world book
const book = await spindle.world_books.get('world-book-id')
if (book) {
  spindle.log.info(`Found: ${book.name} (${book.description})`)
}

// Create a world book
const newBook = await spindle.world_books.create({
  name: 'My Lorebook',
  description: 'Character knowledge base',
})

// Update a world book
const updated = await spindle.world_books.update(newBook.id, {
  description: 'Updated description',
})

// Delete a world book (cascades all entries)
const deleted = await spindle.world_books.delete(newBook.id)
```

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| list(options?) | Promise<{ data: WorldBookDTO[], total: number }> | List world books. Options: { limit?, offset? }. Defaults: limit 50, max 200. |
| get(worldBookId) | Promise<WorldBookDTO \\| null> | Get a world book by ID. Returns null if not found. |
| create(input) | Promise<WorldBookDTO> | Create a new world book. name is required. |
| update(worldBookId, input) | Promise<WorldBookDTO> | Update a world book. All fields are optional. |
| delete(worldBookId) | Promise<boolean> | Delete a world book and all its entries. Returns true if deleted. |

### WorldBookDTO

```
{
  id: string
  name: string
  description: string
  metadata: Record<string, unknown>
  created_at: number   // unix epoch seconds
  updated_at: number
}
```

### WorldBookCreateDTO

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| name | string | Yes | World book name |
| description | string | No | Description |
| metadata | Record<string, unknown> | No | Arbitrary metadata |

### WorldBookUpdateDTO

Same fields as `WorldBookCreateDTO`, but all are optional (including `name`).

---

### Entries

World book entries are managed via `spindle.world_books.entries`. Each entry belongs to a world book and contains keywords, content, and activation settings used by the World Info system during prompt assembly.

#### Entry Usage

```
// List entries in a world book (paginated)
const { data, total } = await spindle.world_books.entries.list('world-book-id', {
  limit: 50, offset: 0,
})

// Get a single entry
const entry = await spindle.world_books.entries.get('entry-id')
if (entry) {
  spindle.log.info(`Entry: ${entry.comment} — keys: ${entry.key.join(', ')}`)
}

// Create an entry
const newEntry = await spindle.world_books.entries.create('world-book-id', {
  key: ['dragon', 'dragons'],
  keysecondary: ['fire', 'scales'],
  content: 'Dragons are ancient creatures that breathe fire.',
  comment: 'Dragon lore',
  position: 0,
  selective: true,
})

// Update an entry
const updatedEntry = await spindle.world_books.entries.update(newEntry.id, {
  content: 'Dragons are ancient, intelligent creatures that breathe fire.',
  disabled: false,
})

// Delete an entry
const entryDeleted = await spindle.world_books.entries.delete(newEntry.id)
```

#### Entry Methods

| Method | Returns | Description |
| --- | --- | --- |
| list(worldBookId, options?) | Promise<{ data: WorldBookEntryDTO[], total: number }> | List entries in a world book. Options: { limit?, offset? }. Defaults: limit 50, max 200. |
| get(entryId) | Promise<WorldBookEntryDTO \\| null> | Get an entry by ID. Returns null if not found. |
| create(worldBookId, input) | Promise<WorldBookEntryDTO> | Create a new entry in a world book. All fields are optional. |
| update(entryId, input) | Promise<WorldBookEntryDTO> | Update an entry. All fields are optional. |
| delete(entryId) | Promise<boolean> | Delete an entry. Returns true if deleted. |

#### WorldBookEntryDTO

```
{
  id: string
  world_book_id: string
  uid: string
  key: string[]                // primary activation keywords
  keysecondary: string[]       // secondary keywords (for selective mode)
  content: string              // the injected text
  comment: string              // human-readable label
  position: number             // injection position (0=before, 1=after, 4=depth, etc.)
  depth: number                // depth for position-based injection
  role: string | null          // "system", "user", or "assistant"
  order_value: number          // sort order within position bucket
  selective: boolean           // require secondary keys to match too
  constant: boolean            // always active (skip keyword check)
  disabled: boolean            // entry is disabled
  group_name: string           // mutual exclusion group
  group_override: boolean      // override group competition
  group_weight: number         // weight for group selection
  probability: number          // activation probability (0-100)
  scan_depth: number | null    // how many messages to scan for keywords
  case_sensitive: boolean      // case-sensitive keyword matching
  match_whole_words: boolean   // match whole words only
  automation_id: string | null // automation identifier
  use_regex: boolean           // treat keys as regex patterns
  prevent_recursion: boolean   // prevent recursive activation
  exclude_recursion: boolean   // exclude from recursion scanning
  delay_until_recursion: boolean
  priority: number             // activation priority
  sticky: number               // stay active for N turns after match
  cooldown: number             // cooldown turns after deactivation
  delay: number                // delay N turns before first activation
  selective_logic: number      // 0=AND, 1=NOT, 2=OR for secondary keys
  use_probability: boolean     // whether probability field is active
  vectorized: boolean          // entry has vector embeddings
  extensions: Record<string, unknown>
  created_at: number           // unix epoch seconds
  updated_at: number
}
```

#### WorldBookEntryCreateDTO / WorldBookEntryUpdateDTO

All fields are optional. Common fields you'll typically set:

| Field | Type | Description |
| --- | --- | --- |
| key | string[] | Primary activation keywords |
| keysecondary | string[] | Secondary keywords (used with selective) |
| content | string | The text to inject into the prompt |
| comment | string | Human-readable label/name |
| position | number | Injection position (0=WI Before, 1=WI After, 4=at depth) |
| depth | number | Depth for position-based injection (default 4) |
| selective | boolean | Require secondary keys to also match |
| constant | boolean | Always active regardless of keywords |
| disabled | boolean | Disable this entry |
| order_value | number | Sort order within position bucket (default 100) |
| priority | number | Activation priority (default 10) |

See `WorldBookEntryDTO` above for the full list of supported fields.

---

### World Info Activation

Query which world info entries would activate for a given chat — without running a full generation. This runs the complete activation pipeline: keyword matching, selective logic, probability rolls, sticky/cooldown/delay state, group competition, budget enforcement, and vector-based activation (if embeddings are configured).

#### spindle.world_books.getActivated(chatId, userId?)

```
const activated = await spindle.world_books.getActivated('chat-id')

spindle.log.info(`${activated.length} entries activated`)

for (const entry of activated) {
  const source = entry.source === 'vector'
    ? `vector (score: ${entry.score?.toFixed(4)})`
    : 'keyword'
  spindle.log.info(`[${source}] ${entry.comment} — keys: ${entry.keys.join(', ')}`)
}
```

This is useful for:

- **Debugging** — see exactly which WI entries fire for the current conversation state
- **Analytics** — track which lorebook entries are used most often
- **Dynamic content** — react to activated entries in interceptors or context handlers
- **Validation** — verify that entry keywords are triggering as expected

#### Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| chatId | string | Required. The chat to evaluate activation against. |
| userId | string | For operator-scoped extensions only. |

#### Returns

`Promise<ActivatedWorldInfoEntryDTO[]>` — an array of activated entries from all sources (character world book, persona world book, global world books).

#### ActivatedWorldInfoEntryDTO

| Field | Type | Description |
| --- | --- | --- |
| id | string | The world book entry ID. Can be used with spindle.world_books.entries.get() to fetch the full entry. |
| comment | string | The entry's human-readable label. |
| keys | string[] | The entry's primary activation keywords. |
| source | "keyword" \\| "vector" | How the entry was activated — via keyword matching or vector similarity search. |
| score | number | Optional. For vector-activated entries, the similarity score (lower = more similar in cosine distance). Not present for keyword-activated entries. |

> **What gets scanned**
>
> The activation pipeline evaluates entries from all world books attached to the current context:
>
> - The character's attached world book (from `character.extensions.world_book_id`)
> - The active persona's attached world book (from `persona.attached_world_book_id`)
> - All global world books (from the `globalWorldBooks` setting)
>
> Entries are scanned against the chat's message history using the same logic as prompt assembly.

> **Note**
>
> For user-scoped extensions, the user context is inferred automatically. For operator-scoped extensions, the user ID is resolved from the extension context. World books are always scoped to a single user.

---

# 30. Regex Scripts

Source: https://docs.lumiverse.chat/backend-api/regex-scripts/

Description: Build extensions for Lumiverse using Spindle

## Regex Scripts

> **Permission required: regex_scripts**

Full CRUD access to the user's regex scripts plus a context-aware active-rule resolver. Use this for extensions that manage, analyze, or batch-edit find/replace rules — card-format compatibility shims, regex analytics, debug tooling, or anything that needs to mirror the resolution Lumiverse uses internally during prompt assembly, response baking, and display rendering.

### Usage

```
// List regex scripts (paginated)
const { data, total } = await spindle.regex_scripts.list({ limit: 50, offset: 0 })

// List only character-scoped rules attached to a specific character
const charRules = await spindle.regex_scripts.list({
  scope: 'character',
  scopeId: 'character-id',
})

// List only display-target rules
const displayRules = await spindle.regex_scripts.list({ target: 'display' })

// Get a single script
const script = await spindle.regex_scripts.get('script-id')
if (script) {
  spindle.log.info(`${script.name}: /${script.find_regex}/${script.flags}`)
}

// Create a script
const newScript = await spindle.regex_scripts.create({
  name: 'Strip OOC blocks',
  find_regex: '\\(\\(.*?\\)\\)',
  replace_string: '',
  flags: 'g',
  placement: ['ai_output'],
  target: 'display',
  scope: 'character',
  scope_id: 'character-id',
})

// Update a script
const updated = await spindle.regex_scripts.update(newScript.id, {
  disabled: true,
})

// Delete a script
const deleted = await spindle.regex_scripts.delete(newScript.id)

// Resolve the rules that would actually fire for a given context
const active = await spindle.regex_scripts.getActive({
  target: 'display',
  characterId: 'character-id',
  chatId: 'chat-id',
})
```

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| list(options?) | Promise<{ data: RegexScriptDTO[], total: number }> | List scripts with strict scope filtering. Options: { scope?, scopeId?, target?, limit?, offset?, userId? }. Defaults: limit 50, max 200. |
| get(scriptId) | Promise<RegexScriptDTO \\| null> | Get a script by ID. Returns null if not found. |
| create(input) | Promise<RegexScriptDTO> | Create a new regex script. name and find_regex are required. |
| update(scriptId, input) | Promise<RegexScriptDTO> | Update a script. All fields are optional. Throws if the script is not found. |
| delete(scriptId) | Promise<boolean> | Delete a script. Returns true if deleted. |
| getActive(options) | Promise<RegexScriptDTO[]> | Resolve enabled scripts that would fire for a given target plus character/chat context. Merges global + character + chat scopes and orders them by scope tier then sort_order. |

### RegexScriptListOptionsDTO

| Field | Type | Description |
| --- | --- | --- |
| scope | "global" \\| "character" \\| "chat" | Filter to a single scope. Omit to include all scopes. |
| scopeId | string | Required when scope is character or chat to narrow to a single entity. Ignored otherwise. |
| target | "prompt" \\| "response" \\| "display" | Filter by execution target. |
| limit | number | Page size. Default 50, max 200. |
| offset | number | Pagination offset. |
| userId | string | For operator-scoped extensions only. |

### RegexScriptActiveOptionsDTO

| Field | Type | Description |
| --- | --- | --- |
| target | "prompt" \\| "response" \\| "display" | Required. The execution target to resolve for. |
| characterId | string | Include character-scoped rules attached to this character. |
| chatId | string | Include chat-scoped rules attached to this chat. |
| userId | string | For operator-scoped extensions only. |

`getActive` always includes global rules. Disabled rules are excluded.

### RegexScriptCreateDTO

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| name | string | Yes | Display name shown in the regex panel. |
| find_regex | string | Yes | Pattern compiled with the JavaScript regex engine. Validated at create time. |
| replace_string | string | No | Replacement template. Supports $1 / $& / $<name> capture references. Default "". |
| flags | string | No | Any subset of dgimsuvy (full JS regex flag set: d hasIndices, g global, i ignore-case, m multiline, s dotAll, u unicode, v unicodeSets, y sticky). No duplicates. Default "gi". |
| placement | RegexPlacementDTO[] | No | Which message roles the rule applies to. Default ["ai_output"]. |
| scope | "global" \\| "character" \\| "chat" | No | Default "global". |
| scope_id | string \\| null | No | Required when scope is non-global. |
| target | "prompt" \\| "response" \\| "display" | No | When the rule fires. Default "response". |
| min_depth | number \\| null | No | Lower bound on chat-history depth (0 = latest). |
| max_depth | number \\| null | No | Upper bound on chat-history depth. |
| trim_strings | string[] | No | Additional substrings stripped from output after the regex pass. |
| run_on_edit | boolean | No | Re-run the rule when a message is edited. |
| substitute_macros | "none" \\| "raw" \\| "escaped" \\| "after" | No | How CBS / {{...}} macros inside the rule resolve. Prefer "after" for any rule whose replace_string contains macros — see "Macro substitution modes" below. Default "none". |
| disabled | boolean | No | Create as disabled. |
| sort_order | number | No | Lower values run earlier within the same scope tier. Default 0. |
| description | string | No | Free-form note. |
| folder | string | No | Folder label shown in the regex panel. |
| metadata | Record<string, unknown> | No | Arbitrary metadata namespaced to your extension. |
| script_id | string | No | Stable identifier (normalized to lowercase + underscores) for cross-instance references. |

### RegexScriptUpdateDTO

Same fields as `RegexScriptCreateDTO`, all optional.

### RegexScriptDTO

```
{
  id: string
  name: string
  script_id: string             // stable, normalized identifier (lowercase, _-only)
  find_regex: string
  replace_string: string
  flags: string                 // any subset of "dgimsuvy" (full JS regex flag set)
  placement: ("user_input" | "ai_output" | "world_info" | "reasoning")[]
  scope: "global" | "character" | "chat"
  scope_id: string | null       // character ID or chat ID when scoped
  target: "prompt" | "response" | "display"
  min_depth: number | null      // chat-history depth bound, or null
  max_depth: number | null
  trim_strings: string[]        // additional substrings stripped from output
  run_on_edit: boolean
  substitute_macros: "none" | "raw" | "escaped" | "after"
  disabled: boolean
  sort_order: number            // lower runs earlier within the same scope tier
  description: string
  folder: string
  metadata: Record<string, unknown>
  created_at: number            // unix epoch seconds
  updated_at: number
}
```

#### Macro substitution modes

`substitute_macros` controls **when** macros inside `replace_string` evaluate relative to capture-group substitution. The mode you pick is mostly a performance decision — all four are correct, but their cost and capability profiles differ.

- **`"none"`** — no macro evaluation. `replace_string` is substituted as-is by the regex engine; capture refs (`$1`, `$&`, `$<name>`) work, but any `{{...}}` survives literal in the output. Use when you don't need macros.
- **`"raw"`** — substitute captures into `replace_string` first, then evaluate the result **per match**. Macros can reference captures (e.g. `{{lower::$1}}`). Cost: N `evaluate()` calls for N matches.
- **`"escaped"`** — evaluate `replace_string` **once before** substitution, then double-escape `$` so capture refs do not fire. Cost: one `evaluate()` call per render. Cannot use captures (`$1` is dead).
- **`"after"`** — substitute captures literally with native `String.replace`, then run one `evaluate()` over the **entire result body**. Cost: one `evaluate()` call per render. Macros can reference captures (they appear as plain text by the time evaluation runs).

**Prefer `"after"` whenever your `replace_string` contains macros.** It collapses N evaluation calls to one (matching `"escaped"` performance) while keeping capture support (matching `"raw"` capability). It also matches how single-pass parsers in upstream regex pipelines already work, so ported rules behave the same.

The one observable difference from `"raw"`: stateful macros (`{{counter::*}}`, `{{addvar::*::1}}{{getvar::*}}` patterns, etc.) accumulate left-to-right across matches in `"after"` mode rather than running in isolation per match. A counter that emitted `1, 1, 1, 1` under `"raw"` emits `1, 2, 3, 4` under `"after"`. The `"after"` behavior is almost always what you actually want; stay on `"raw"` only if you specifically need per-match isolation.

> **Targets and where they fire**
>
> - **`prompt`** rules run during prompt assembly, against each message before it goes to the LLM. They do not modify stored content.
> - **`response`** rules run once after the LLM stream ends, against the full assistant message. The result is written back to chat storage.
> - **`display`** rules run per render in the frontend. They do not modify stored content.

> **What getActive returns**
>
> `getActive` mirrors the resolution Lumiverse uses internally during a generation: only enabled rules, only rules whose `target` matches, and only rules whose scope applies to the supplied context. Use `list` instead when you need the raw, unfiltered view (including disabled rules) for management or analytics.

---

### Reacting to changes

Users can edit, reorder, enable, disable, and delete regex scripts at any time through the regex panel. Subscribe to the script lifecycle events to keep extension-side caches in sync.

```
spindle.on('REGEX_SCRIPT_CHANGED', (payload) => {
  // payload: { id: string, script: RegexScriptDTO }
  // fires on create, update, duplicate, reorder, and enable/disable.
})

spindle.on('REGEX_SCRIPT_DELETED', (payload) => {
  // payload: { id: string }
})
```

A common pattern: cache `spindle.regex_scripts.getActive(...)` per chat, invalidate the cache on either event, and re-fetch lazily on the next read.

---

# 31. Databanks

Source: https://docs.lumiverse.chat/backend-api/databanks/

Description: Build extensions for Lumiverse using Spindle

## Databanks

> **Permission required: databanks**

Full CRUD access to the user's databanks and their documents. Use this for extensions that manage imported knowledge sources, attach reference material to chats or characters, or build document-driven workflows on top of Lumiverse's chunking and vectorization pipeline.

### Usage

```
// List databanks (optionally filter by scope)
const { data, total } = await spindle.databanks.list({
  limit: 20,
  offset: 0,
  scope: 'character',
  scopeId: 'character-id',
})

// Get a single databank
const bank = await spindle.databanks.get('databank-id')
if (bank) {
  spindle.log.info(`Found: ${bank.name} (${bank.scope})`)
}

// Create a databank
const newBank = await spindle.databanks.create({
  name: 'Session Notes',
  description: 'Imported notes for the active campaign',
  scope: 'chat',
  scope_id: 'chat-id',
})

// Update a databank
await spindle.databanks.update(newBank.id, {
  description: 'Imported notes and clues for this campaign',
  enabled: true,
})

// Upload a document (processed asynchronously after creation)
const bytes = new TextEncoder().encode('# Session Recap\n\nThe party entered the ruins...')
const doc = await spindle.databanks.documents.create(newBank.id, {
  filename: 'session-recap.md',
  mime_type: 'text/markdown',
  data: bytes,
})

// Poll the document until processing finishes
const refreshed = await spindle.databanks.documents.get(doc.id)
spindle.log.info(`Document status: ${refreshed?.status}`)

// Read extracted content once ready
const content = await spindle.databanks.documents.getContent(doc.id)
if (content) {
  spindle.log.info(content.content)
}

// Reprocess a document
await spindle.databanks.documents.reprocess(doc.id)

// Delete the document, then the databank
await spindle.databanks.documents.delete(doc.id)
await spindle.databanks.delete(newBank.id)
```

### Methods

#### Databanks

| Method | Returns | Description |
| --- | --- | --- |
| list(options?) | Promise<{ data: DatabankDTO[], total: number }> | List databanks. Options: { limit?, offset?, scope?, scopeId? }. Defaults: limit 50, max 200. |
| get(databankId) | Promise<DatabankDTO \\| null> | Get a databank by ID. Returns null if not found. |
| create(input) | Promise<DatabankDTO> | Create a new databank. name and scope are required. scope_id is required for character and chat scopes. |
| update(databankId, input) | Promise<DatabankDTO> | Update a databank. name, description, and enabled are optional. Scope cannot be changed after creation. |
| delete(databankId) | Promise<boolean> | Delete a databank and all of its documents/chunks. Associated vectors are removed first. Returns true if deleted. |

#### Documents

| Method | Returns | Description |
| --- | --- | --- |
| documents.list(databankId, options?) | Promise<{ data: DatabankDocumentDTO[], total: number }> | List documents in a databank. Options: { limit?, offset? }. Defaults: limit 50, max 200. |
| documents.get(documentId) | Promise<DatabankDocumentDTO \\| null> | Get a document by ID. Returns null if not found. |
| documents.create(databankId, input) | Promise<DatabankDocumentDTO> | Upload a new document into the databank. Processing starts asynchronously after creation. |
| documents.update(documentId, input) | Promise<DatabankDocumentDTO> | Rename a document. Updates the human-readable name and the derived slug. |
| documents.delete(documentId) | Promise<boolean> | Delete a document, its parsed chunks, and its vectors. Returns true if deleted. |
| documents.getContent(documentId) | Promise<{ content: string } \\| null> | Get the parsed, stitched document text. Returns null if the document does not exist or has not finished processing yet. |
| documents.reprocess(documentId) | Promise<{ success: true, status: "processing" }> | Reset a document to pending, delete its old vectors, and queue it for reprocessing. |

### DatabankDTO

```
{
  id: string
  name: string
  description: string
  scope: 'global' | 'character' | 'chat'
  scope_id: string | null
  enabled: boolean
  metadata: Record<string, unknown>
  document_count?: number
  created_at: number   // unix epoch seconds
  updated_at: number
}
```

### DatabankCreateDTO

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| name | string | Yes | Databank name |
| description | string | No | Human-readable description |
| scope | 'global' \\| 'character' \\| 'chat' | Yes | Activation scope |
| scope_id | string \\| null | Conditionally | Required for character and chat scopes; omit for global |

### DatabankUpdateDTO

| Field | Type | Description |
| --- | --- | --- |
| name | string | Rename the databank |
| description | string | Update the description |
| enabled | boolean | Enable or disable the databank without deleting it |

> **List filter naming**
>
> `spindle.databanks.list()` uses `scopeId` in its options object, while `DatabankCreateDTO` uses `scope_id` to match the serialized DTO shape.

---

### Documents

Documents live under `spindle.databanks.documents`. Each uploaded file is stored on disk, parsed into plain text, chunked, and then vectorized asynchronously.

#### Document Lifecycle

Document status moves through these states:

- `pending` — uploaded and waiting for processing
- `processing` — currently being parsed/chunked/vectorized
- `ready` — parsed content and chunks are available
- `error` — processing failed; see `error_message`

The `create()` call returns immediately after the database row is created. Use `documents.get()` to poll `status`, or call `documents.getContent()` once the document reaches `ready`.

#### Supported Formats

Text-oriented uploads only. The current supported extensions are:

```
.txt, .md, .markdown, .csv, .tsv, .json, .xml, .html, .htm, .yaml, .yml, .log, .rst, .rtf
```

Uploads larger than 10 MB are rejected.

#### DatabankDocumentDTO

```
{
  id: string
  databank_id: string
  name: string
  slug: string
  mime_type: string
  file_size: number
  content_hash: string
  total_chunks: number
  status: 'pending' | 'processing' | 'ready' | 'error'
  error_message: string | null
  metadata: Record<string, unknown>
  created_at: number   // unix epoch seconds
  updated_at: number
}
```

#### DatabankDocumentCreateDTO

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| data | Uint8Array | Yes | Raw file bytes |
| filename | string | Yes | Original filename, including extension |
| mime_type | string | No | MIME type to record on the document |
| name | string | No | Display name override. Defaults to filename without the extension |

#### DatabankDocumentUpdateDTO

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| name | string | Yes | New display name |

#### Parsed Content

`documents.getContent()` returns the parsed plain-text content assembled from the document's stored chunks:

```
const parsed = await spindle.databanks.documents.getContent(doc.id)
if (!parsed) {
  spindle.log.warn('Document is still processing, missing, or failed before chunks were created')
} else {
  spindle.log.info(parsed.content)
}
```

#### Reprocessing

Reprocessing is useful after replacing your own parsing assumptions, changing embeddings configuration, or recovering from a prior ingestion failure:

```
await spindle.databanks.documents.reprocess(doc.id)
```

This deletes the document's existing vectors, resets the status to `pending`, and queues the full ingestion pipeline again.

### Scope and Activation

Databank scope controls where Lumiverse treats a databank as active during retrieval:

- `global` — available everywhere for that user
- `character` — active when the matching character is in context
- `chat` — active when the matching chat is in context

This API manages databank records and documents directly. If your extension also wants to link databanks through character extensions or chat metadata, that linkage still lives on the `characters` and `chats` surfaces.

> **Note**
>
> For user-scoped extensions, the user context is inferred automatically. For operator-scoped extensions, pass `userId` to scope calls to a specific user. Databanks and their documents are always scoped to a single user.

---

# 32. Memories

Source: https://docs.lumiverse.chat/backend-api/memories/

Description: Build extensions for Lumiverse using Spindle

## Memories

> **Permission required: memories**

Full CRUD access to Lumiverse's hybrid memory architecture, exposed under a single namespace:

- **Memory Cortex** — entity graph (characters, locations, items, factions, concepts, events), typed relations, narrative arc consolidations, salience records, vault snapshots, and live chat-to-chat interlinks. Includes the retrieval pipeline that fuses semantic search with salience, recency, reinforcement, emotional and entity context into a ranked `CortexResultDTO`.
- **Long-Term Chat Memory** — the vectorized chat-chunk store that powers the `{{memories}}` macro during prompt assembly: list chunks, run top-K hybrid retrieval, warm a chat (rebuild + queue vectorization), invalidate the cached retrieval.

Use this permission for extensions that visualise, edit, or augment what Lumiverse remembers about a chat — entity dashboards, relation editors, vault management UIs, alternate retrieval strategies, custom consolidation drivers, memory-aware sidebars, etc.

### Usage

#### Cortex retrieval

```
// Top-K fused memories for a chat — the same shape the host uses internally
// during prompt assembly.
const result = await spindle.memories.cortex.query({
  chatId: 'chat-id',
  queryText: 'recent conflict with Selene',
  topK: 8,
  emotionalContext: ['betrayal', 'fury'],
  includeConsolidations: true,
  includeRelationships: true,
})

for (const memory of result.memories) {
  spindle.log.info(`${memory.finalScore.toFixed(2)}  ${memory.content}`)
}
spindle.log.info(`Entities in context: ${result.entityContext.map(e => e.name).join(', ')}`)
spindle.log.info(`Active arc: ${result.arcContext ?? 'none'}`)

// Read whatever the most recent generation saw — zero roundtrip.
const cached = await spindle.memories.cortex.getCached('chat-id')

// Linked cortex: every vault attached to the chat + every bidirectional
// interlink target, all queried in parallel.
const linked = await spindle.memories.cortex.queryLinked('chat-id', {
  queryText: 'who else knows about the dagger?',
})
```

#### Entity graph

```
const entities = await spindle.memories.entities.list('chat-id')        // active only
const all     = await spindle.memories.entities.list('chat-id', { activeOnly: false })
const selene  = await spindle.memories.entities.findByName('chat-id', 'Selene')

// Upsert is a smart merge — matches against canonical name + known aliases.
const upserted = await spindle.memories.entities.upsert('chat-id', {
  name: 'Selene',
  type: 'character',
  aliases: ['the Lady of Ashes'],
  confidence: 0.95,
})

await spindle.memories.entities.addFacts(upserted.id, [
  "Carries a dagger inscribed with her mother's name",
  'Allergic to silver',
])
await spindle.memories.entities.updateStatus(upserted.id, { status: 'deceased' })
await spindle.memories.entities.updateEmotionalValence(upserted.id, {
  betrayal: 0.6,
  grief: 0.4,
})
```

#### Relations

```
// Use entity names (not IDs); the host resolves canonical IDs server-side.
await spindle.memories.relations.upsert('chat-id', {
  source: 'Selene',
  target: 'Marcus',
  type: 'rival',
  label: 'duel pending',
  sentiment: -0.4,
})

const activeEdges = await spindle.memories.relations.list('chat-id')
const everyEdge   = await spindle.memories.relations.listAll('chat-id') // includes superseded
const seleneEdges = await spindle.memories.relations.forEntity('chat-id', selene!.id)
```

#### Consolidations & salience

```
const arcs    = await spindle.memories.consolidations.list('chat-id')
const tier2   = await spindle.memories.consolidations.list('chat-id', { tier: 2 })
const current = await spindle.memories.consolidations.latestArc('chat-id')

// Fire-and-forget; new arcs become visible via list() once the background
// pass completes. Runs in extractive / heuristic mode only.
await spindle.memories.consolidations.run('chat-id')

const salience = await spindle.memories.salience.list('chat-id', { limit: 50 })
```

#### Vaults & links

```
// Snapshot a chat's cortex state for later reuse. Copies entities + relations
// synchronously and starts a background LanceDB chunk copy.
const vault = await spindle.memories.vaults.create({
  chatId: 'chat-id',
  name: 'Campaign — Act 1',
  description: 'Frozen state at the end of the first arc',
})

const { vault: meta, entities: vaultEntities, relations: vaultRelations } =
  (await spindle.memories.vaults.get(vault.id))!

// Attach the vault as read-only knowledge to another chat.
await spindle.memories.links.attach({
  chatId: 'another-chat-id',
  linkType: 'vault',
  vaultId: vault.id,
})

// Interlink two chats so each sees the other's live entities/relations.
await spindle.memories.links.attach({
  chatId: 'chat-a',
  linkType: 'interlink',
  targetChatId: 'chat-b',
  bidirectional: true,
})

// Re-run the LanceDB chunk copy after an embedding model swap.
await spindle.memories.vaults.reindex(vault.id)
```

#### Long-term chat memory

```
// Inspect the raw chunk index used by the {{memories}} macro.
const chunks = await spindle.memories.chatMemory.listChunks('chat-id')

// Top-K hybrid (vector + BM25) retrieval — same call as
// `spindle.chats.getMemories()` but under the memories permission.
const memoryPayload = await spindle.memories.chatMemory.get('chat-id', { topK: 6 })

// Rebuild chunks if stale and queue any pending vectorizations.
const warm = await spindle.memories.chatMemory.warm('chat-id', { force: false })
spindle.log.info(`Warmup: ${warm.status} (${warm.reason ?? 'n/a'})`)

await spindle.memories.chatMemory.invalidate('chat-id')
```

#### Telemetry

```
const stats     = await spindle.memories.stats.usage('chat-id')
const phase     = await spindle.memories.stats.ingestionStatus('chat-id')
const timings   = await spindle.memories.stats.ingestionTelemetry('chat-id')

spindle.log.info(`${stats.entityCount} entities, ${stats.relationCount} relations`)
if (phase?.status === 'processing') {
  spindle.log.info(`Phase: ${phase.phase} (${phase.pendingJobs} job(s) queued)`)
}
spindle.log.info(`Avg ingestion: ${timings.averages.totalMs.toFixed(1)}ms over ${timings.samples} samples`)
```

### Surface

#### memories.cortex — config, retrieval, cache

| Method | Mutates | Description |
| --- | --- | --- |
| getConfig(userId?) | — | Get the user's Memory Cortex configuration |
| putConfig(patch, userId?) | ✓ | Patch the user's Memory Cortex configuration (deep merge) |
| query(CortexQueryDTO) | — | Fused-score retrieval (semantic + salience + recency + reinforcement + emotional + entity) |
| queryLinked(chatId, { queryText?, userId? }) | — | Resolve every attached vault + interlink target in parallel |
| getCached(chatId) | — | Read the warm cache without re-running retrieval. Returns null if no cached result |
| getCachedLinked(chatId) | — | Same as getCached for linked-cortex data |
| invalidateCache(chatId) | ✓ | Drop the warm cortex cache for a chat |
| invalidateLinkedCache(chatId) | ✓ | Drop the warm linked-cortex cache for a chat |

#### memories.entities — entity graph CRUD

| Method | Mutates | Description |
| --- | --- | --- |
| list(chatId, { activeOnly?, limit?, userId? }) | — | Defaults to activeOnly: true, ordered by salience |
| get(entityId, userId?) | — | Returns null if not found or not owned |
| findByName(chatId, name, userId?) | — | Matches canonical name + known aliases |
| upsert(chatId, MemoryEntityUpsertDTO, { chunkId?, createdAt?, userId? }) | ✓ | Smart merge against canonical name + aliases |
| updateStatus(entityId, { status, statusChangedAt? }, userId?) | ✓ | Status: active / inactive / deceased / destroyed / unknown |
| addFacts(entityId, facts, userId?) | ✓ | Deduplicated; keeps the most recent 20 |
| getFacts(entityId, userId?) | — | Tagged branch facts are stripped for display |
| updateEmotionalValence(entityId, valence, userId?) | ✓ | Replaces the running emotional valence map |

#### memories.relations — relation graph

| Method | Mutates | Description |
| --- | --- | --- |
| list(chatId, userId?) | — | Active edges only (excludes superseded / merged) |
| listAll(chatId, userId?) | — | Every edge including diagnostics rows |
| forEntity(chatId, entityId, userId?) | — | Active edges incident to one entity |
| forEntities(chatId, entityIds, { limit?, userId? }) | — | Active edges across a set of entities |
| upsert(chatId, MemoryRelationUpsertDTO, { chunkId?, userId? }) | ✓ | Both endpoints must already exist in the graph |

#### memories.consolidations — narrative arcs

| Method | Mutates | Description |
| --- | --- | --- |
| list(chatId, { tier?, userId? }) | — | Tier filter optional; ordered most-recent first |
| latestArc(chatId, userId?) | — | Most recent arc across all tiers |
| run(chatId, userId?) | ✓ | Background extractive consolidation (no sidecar LLM call) |

#### memories.salience — per-chunk salience

| Method | Mutates | Description |
| --- | --- | --- |
| list(chatId, { limit?, offset?, userId? }) | — | Ordered by scoredAt desc; max 500 per page |

#### memories.vaults — frozen cortex snapshots

| Method | Mutates | Description |
| --- | --- | --- |
| list(userId?) | — | All vaults owned by the resolved user |
| get(vaultId, userId?) | — | Vault metadata + entities + relations |
| getChunks(vaultId, userId?) | — | The chunk snapshot copied at creation time |
| create(VaultCreateDTO, userId?) | ✓ | Snapshots a chat; LanceDB chunks copy asynchronously |
| rename(vaultId, name, userId?) | ✓ | — |
| delete(vaultId, userId?) | ✓ | Removes vault + chunks + attached links |
| reindex(vaultId, userId?) | ✓ | Re-runs the LanceDB chunk copy from the source chat |

#### memories.links — vault attaches + chat interlinks

| Method | Mutates | Description |
| --- | --- | --- |
| list(chatId, userId?) | — | All links attached to a chat |
| attach(ChatLinkAttachDTO, userId?) | ✓ | Vault attach or interlink (pass bidirectional: true for the reverse edge) |
| remove(chatId, linkId, userId?) | ✓ | — |
| toggle(chatId, linkId, enabled, userId?) | ✓ | Enable / disable without removing |

#### memories.chatMemory — long-term chat memory (the {{memories}} macro)

| Method | Mutates | Description |
| --- | --- | --- |
| listChunks(chatId, userId?) | — | All vectorized chunks for a chat, oldest first |
| get(chatId, { topK?, userId? }) | — | Top-K hybrid vector + BM25 retrieval (ChatMemoryResultDTO) |
| warm(chatId, { force?, userId? }) | ✓ | Rebuild stale chunks and queue pending vectorizations |
| invalidate(chatId, userId?) | ✓ | Drop the cached {{memories}} retrieval result |

#### memories.stats — telemetry

| Method | Mutates | Description |
| --- | --- | --- |
| usage(chatId, userId?) | — | Entity / relation / consolidation / salience counts |
| ingestionStatus(chatId, userId?) | — | Live phase + pending job count; null when never ingested |
| ingestionTelemetry(chatId, userId?) | — | Last sample + per-phase averages over recent ingestions |

### Ownership & scoping

Every chat-scoped call verifies chat ownership against the resolved user before reading or mutating cortex state. Entity-scoped and vault-scoped calls do the same via the owning chat / vault row. Extensions cannot read or mutate memories for chats they do not own — calls referencing other users' chats return `null` (for reads) or throw `Chat not found` / `Vault not found` / `Entity not owned by caller` (for writes).

For user-scoped extensions, `userId` is inferred from the extension owner. For operator-scoped extensions, pass `userId` explicitly on each call.

### Permission denials

Calls without the `memories` permission throw a structured error prefixed with `PERMISSION_DENIED:`:

```
try {
  await spindle.memories.entities.list('chat-id')
} catch (err) {
  if (err.message.startsWith('PERMISSION_DENIED:')) {
    spindle.toast.warning('Enable the "Memories" permission to use this feature.')
  } else {
    throw err
  }
}
```

See [Permissions](https://docs.lumiverse.chat/getting-started/permissions/#handling-permission-denials) for the broader pattern.

### Notes

- **`consolidations.run()`** runs in extractive / heuristic mode only (no sidecar LLM call). Sidecar-driven consolidation is owned by the host and is triggered automatically during ingestion; it is not exposed to extensions because it needs route-layer connection plumbing that doesn't belong in the worker host.
- **`relations.upsert`** silently drops edges whose endpoints aren't in the graph yet — call `entities.upsert` for both endpoints first. The method returns the newly-created or reinforced row, or `null` if it was dropped.
- **Caches** are keyed per chat with a 5-minute TTL. `getCached` / `getCachedLinked` return `null` when no result is available; they never trigger a re-query.
- **Vault `create`** writes the entity + relation snapshot synchronously and copies LanceDB chunks in the background. Use `reindex` to re-run the chunk copy after an embedding model swap or LanceDB reset. The vault remains queryable in structural-only mode until the chunk copy finishes.
- **`chatMemory.warm`** is a no-op when chat vectorization is disabled (returns `{ status: 'skipped', reason: 'chat_vectorization_disabled' }`). Check the user's embedding configuration first.
- The host does **not** expose `processChunk`, `runMaintenance`, or `debouncedVectorize`. Those are pipeline-internal and would let an extension inject synthetic chunks; cortex ingestion stays the host's responsibility.

### See also

- [Chats — `getMemories()`](https://docs.lumiverse.chat/backend-api/chats/#chat-memories) — the lightweight retrieval-only alias under the `chats` permission, equivalent to `memories.chatMemory.get()`.
- [Permissions](https://docs.lumiverse.chat/getting-started/permissions/) — how permission grants and revocations are handled at runtime.

---

# 33. Personas

Source: https://docs.lumiverse.chat/backend-api/personas/

Description: Build extensions for Lumiverse using Spindle

## Personas

> **Permission required: personas**

Full CRUD access to the user's personas (identity profiles), plus active persona switching and attached world book retrieval.

### Usage

```
// List personas (paginated)
const { data, total } = await spindle.personas.list({ limit: 20, offset: 0 })

// Get a single persona
const persona = await spindle.personas.get('persona-id')
if (persona) {
  spindle.log.info(`Found: ${persona.name} (${persona.title})`)
}

// Get the default persona (is_default = true)
const defaultPersona = await spindle.personas.getDefault()

// Get the currently active persona
const active = await spindle.personas.getActive()
if (active) {
  spindle.log.info(`Active persona: ${active.name}`)
} else {
  spindle.log.info('No active persona')
}

// Create a persona (name is required)
const newPersona = await spindle.personas.create({
  name: 'Narrator',
  title: 'Omniscient storyteller',
  description: 'A neutral narrator who observes everything.',
  folder: 'Roleplay',
})

// Update a persona (all fields optional)
const updated = await spindle.personas.update(newPersona.id, {
  title: 'Omniscient but sarcastic storyteller',
  is_default: true,
})

// Switch the active persona
await spindle.personas.switchActive(newPersona.id)

// Deactivate (no active persona)
await spindle.personas.switchActive(null)

// Get the world book attached to a persona
const worldBook = await spindle.personas.getWorldBook(newPersona.id)
if (worldBook) {
  spindle.log.info(`Attached world book: ${worldBook.name}`)
}

// Delete a persona
const deleted = await spindle.personas.delete(newPersona.id)
```

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| list(options?) | Promise<{ data: PersonaDTO[], total: number }> | List personas. Options: { limit?, offset? }. Defaults: limit 50, max 200. |
| get(personaId) | Promise<PersonaDTO \\| null> | Get a persona by ID. Returns null if not found. |
| getDefault() | Promise<PersonaDTO \\| null> | Get the user's default persona (is_default = true). Returns null if none set. |
| getActive() | Promise<PersonaDTO \\| null> | Get the user's currently active persona. Returns null if none is active. |
| create(input) | Promise<PersonaDTO> | Create a new persona. name is required. |
| update(personaId, input) | Promise<PersonaDTO> | Update a persona. All fields are optional. |
| delete(personaId) | Promise<boolean> | Delete a persona. Returns true if deleted. |
| switchActive(personaId) | Promise<void> | Switch the active persona. Pass null to deactivate. |
| getWorldBook(personaId) | Promise<WorldBookDTO \\| null> | Get the world book attached to a persona. Returns null if none attached. |

### PersonaDTO

```
{
  id: string
  name: string
  title: string                         // short tagline
  description: string
  image_id: string | null               // avatar via Images API
  attached_world_book_id: string | null // linked world book
  folder: string                        // organizational grouping
  is_default: boolean
  metadata: Record<string, unknown>
  created_at: number                    // unix epoch seconds
  updated_at: number
}
```

### PersonaCreateDTO

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| name | string | Yes | Persona name |
| title | string | No | Short description/tagline |
| description | string | No | Full persona description |
| folder | string | No | Organizational folder label |
| is_default | boolean | No | Set as the default persona (clears previous default) |
| attached_world_book_id | string | No | World book ID to attach |
| metadata | Record<string, unknown> | No | Custom metadata |

### PersonaUpdateDTO

Same fields as `PersonaCreateDTO`, but all are optional (including `name`).

### Active Persona

`getActive()` reads the `activePersonaId` setting that the frontend persists when the user selects a persona. `switchActive()` writes to the same setting and emits a `SETTINGS_UPDATED` event, so the frontend updates immediately.

```
// Contextual persona switching
const active = await spindle.personas.getActive()
if (active?.folder === 'Roleplay') {
  spindle.log.info('User is in roleplay mode')
}

// Switch and notify
await spindle.personas.switchActive('new-persona-id')
spindle.toast.success('Persona switched!')
```

### Attached World Books

Each persona can have one world book attached via `attached_world_book_id`. The `getWorldBook()` method is a convenience that reads the persona, checks the attachment, and returns the full `WorldBookDTO` — all in a single call. Only `personas` permission is required (not `world_books`).

```
const persona = await spindle.personas.getActive()
if (persona) {
  const wb = await spindle.personas.getWorldBook(persona.id)
  if (wb) {
    spindle.log.info(`Persona "${persona.name}" uses world book "${wb.name}"`)
  }
}
```

> **Note**
>
> For user-scoped extensions, the user context is inferred automatically. For operator-scoped extensions, the user ID is resolved from the extension context. Personas are always scoped to a single user.

---

# 34. Council

Source: https://docs.lumiverse.chat/backend-api/council/

Description: Build extensions for Lumiverse using Spindle

## Council

**Permission Required:** None (Free tier)

The `spindle.council` namespace provides read-only access to the user's active Council configuration, their currently assigned Council Members, and all Lumia items available for use on the council.

This allows your extension to understand the narrative directors active in the chat, adjust tool outputs to match specific assigned personas, or retrieve details about the broader pack ecosystem the user has installed.

### API Reference

#### getSettings

Retrieve the full Council settings for a user, including tool execution modes, sidecar context window settings, and member assignments.

```
// Get settings for the current user
const settings = await spindle.council.getSettings();

// In operator mode, you can specify a userId
const userSettings = await spindle.council.getSettings({ userId: "user-uuid" });
```

#### getMembers

Retrieve the full context of the user's currently assigned Council Members.

This returns an array of `CouncilMemberContext` objects, which merge the user's role and probability assignments (`CouncilMember`) with the underlying Lumia item's full definition (personality, physical description, behavior, and avatar URL).

This is particularly useful when you need to tailor an extension's narrative behavior to the active directors.

```
const activeMembers = await spindle.council.getMembers();

for (const member of activeMembers) {
  console.log(`Member: ${member.name}`);
  console.log(`Role: ${member.role}`);
  console.log(`Chance to participate: ${member.chance}%`);
  console.log(`Personality: ${member.personality}`);
  console.log(`Avatar URL: ${member.avatarUrl}`);
}
```

**Note:** If your extension provides a Council tool via `spindle.registerTool`, the active `CouncilMemberContext` is automatically delivered to your `TOOL_INVOCATION` handler as `payload.councilMember`. You only need to call `getMembers()` if you need to inspect the _entire_ council outside of a tool execution cycle.

#### getAvailableLumiaItems

Retrieve all Lumia items available to the user across all of their installed packs. This represents the total pool of characters/entities that could be assigned to the Council.

```
const allItems = await spindle.council.getAvailableLumiaItems();

console.log(`The user has ${allItems.length} total Lumia items available.`);

for (const item of allItems) {
  console.log(`- ${item.name} (from pack: ${item.pack_id})`);
}
```

### Type Definitions

Refer to the `lumiverse-spindle-types` package for complete type structures.

#### CouncilSettings

Contains the overarching council configuration.

```
interface CouncilSettings {
  councilMode: boolean;
  members: CouncilMember[];
  toolsSettings: CouncilToolsSettings;
}
```

#### CouncilMemberContext

A rich snapshot combining a member's council assignment with their source Lumia traits.

```
interface CouncilMemberContext {
  memberId: string;
  itemId: string;
  packId: string;
  packName: string;
  name: string;
  role: string;
  chance: number;
  avatarUrl: string | null;
  definition: string;
  personality: string;
  behavior: string;
  genderIdentity: 0 | 1 | 2 | 3; // 0=feminine, 1=masculine, 2=neutral, 3=any
}
```

#### LumiaItemDTO

The full data transfer object for a single Lumia item definition.

```
interface LumiaItemDTO {
  id: string;
  pack_id: string;
  name: string;
  avatar_url: string | null;
  author_name: string;
  definition: string;
  personality: string;
  behavior: string;
  gender_identity: 0 | 1 | 2 | 3;
  version: string;
  sort_order: number;
  created_at: number;
  updated_at: number;
}
```

---

# 35. Chat Mutation

Source: https://docs.lumiverse.chat/backend-api/chat-mutation/

Description: Build extensions for Lumiverse using Spindle

## Chat Mutation

> **Permission required: chat_mutation**

Read and modify chat messages directly. Use this for extensions that need to inject context, annotate messages, or manage conversation flow programmatically.

### Usage

```
// Read all messages in a chat
const messages = await spindle.chat.getMessages(chatId)
// [{ id, role, content, extra, metadata, swipe_id, swipes, swipe_dates }, ...]

// Append a new message
const { id } = await spindle.chat.appendMessage(chatId, {
  role: 'system',
  content: '[Extension note] Scene context updated.',
  metadata: { source: 'my_extension' },
})

// Append a user message and trigger a normal chat generation
const { id: messageId, generationId } = await spindle.chat.appendMessage(
  chatId,
  {
    role: 'user',
    content: 'What happens next?',
    metadata: { source: 'my_extension' },
  },
  true,
)

// Append and generate with explicit generation options
await spindle.chat.appendMessage(chatId, { role: 'user', content: 'Your turn.' }, {
  triggerGeneration: true,
  generation: {
    connection_id: 'connection-id',
    persona_id: 'persona-id',
    preset_id: 'preset-id',
    target_character_id: 'character-id',
  },
})

// Update an existing message's content (mirrors into swipes[swipe_id])
await spindle.chat.updateMessage(chatId, messageId, {
  content: 'Updated content here.',
  metadata: { edited_by: 'my_extension' },
})

// Rewrite the entire swipe array (dates auto-pad with `now` for new slots)
await spindle.chat.updateMessage(chatId, messageId, {
  swipes: ['first variant', 'second variant', 'third variant'],
  swipe_id: 2,
})

// Navigate to a different swipe without rewriting content
await spindle.chat.updateMessage(chatId, messageId, { swipe_id: 1 })

// Set or clear reasoning / reasoning_duration independently
await spindle.chat.updateMessage(chatId, messageId, {
  reasoning: { text: 'Chain-of-thought transcript…', duration: 1842 },
})
await spindle.chat.updateMessage(chatId, messageId, {
  reasoning: { text: null, duration: null }, // clear both
})

// Advanced: persist a maintenance rewrite without rebuilding chat chunks
await spindle.chat.updateMessage(chatId, messageId, {
  content: '<tracker type="sim">...</tracker>',
  skipChunkRebuild: true,
})

// Delete a message
await spindle.chat.deleteMessage(chatId, messageId)

// Hide a message from chat memory embeddings
await spindle.chat.setMessageHidden(chatId, messageId, true)

// Bulk-hide a batch of messages (capped at 500 per call)
await spindle.chat.setMessagesHidden(chatId, [id1, id2, id3], true)

// Read the hidden flag for a single message
const isHidden = await spindle.chat.isMessageHidden(chatId, messageId)
```

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| getMessages(chatId) | Promise<ChatMessage[]> | Get all messages in a chat |
| appendMessage(chatId, message, options?) | Promise<{ id: string; generationId?: string }> | Add a new message. Fields: { role, content, metadata? }. Pass true or { triggerGeneration: true } as options to start a normal reply. |
| updateMessage(chatId, messageId, patch) | Promise<void> | Edit a message. See Update Patch Shape. |
| deleteMessage(chatId, messageId) | Promise<void> | Remove a message |
| setMessageHidden(chatId, messageId, hidden) | Promise<void> | Toggle the hidden flag on one message |
| setMessagesHidden(chatId, messageIds, hidden) | Promise<void> | Bulk variant. Up to 500 IDs per call. |
| isMessageHidden(chatId, messageId) | Promise<boolean> | Read the current hidden flag |

### Append And Generate

`appendMessage()` can start the same normal chat-generation pipeline used by the built-in chat input. This is useful when an extension wants to programmatically send a user turn and let Lumiverse stream the assistant response into the chat.

```
const result = await spindle.chat.appendMessage(
  chatId,
  { role: 'user', content: 'Continue the scene.' },
  { triggerGeneration: true },
)

console.log(result.id)           // created user message id
console.log(result.generationId) // generation id for the streamed reply
```

Generation options mirror the normal `/generate` request fields that are safe for this path:

```
type AppendGenerationOptions = {
  connection_id?: string
  persona_id?: string
  persona_addon_states?: Record<string, boolean>
  preset_id?: string
  force_preset_id?: boolean
  parameters?: Record<string, unknown>
  target_character_id?: string
  retain_council?: boolean
}
```

> **Additional permission required: generation**
>
> Appending a message only requires `chat_mutation`. Starting generation from `appendMessage()` also requires the `generation` permission. If generation cannot start, the call fails before writing the message.

The generated assistant reply is delivered through the normal generation event stream (`GENERATION_STARTED`, token events, and `GENERATION_ENDED`). Use [`spindle.generate.observe(chatId)`](https://docs.lumiverse.chat/backend-api/generation/#spindlegenerateobservechatid) if your extension needs to watch the result.

### Update Patch Shape

```
type UpdateMessagePatch = {
  content?: string
  metadata?: Record<string, unknown>
  swipes?: string[]
  swipe_id?: number
  swipe_dates?: number[]
  reasoning?: {
    text?: string | null       // null clears extra.reasoning
    duration?: number | null   // null clears extra.reasoning_duration
  }
  skipChunkRebuild?: boolean
}
```

All fields are optional; `undefined` leaves the field untouched. Precedence rules:

- **`content` wins.** If you supply `content`, it overwrites both `message.content` and `swipes[swipe_id]` (the active slot).
- **Swipes without content.** Supply `swipes` alone and the new active content is derived from `swipes[swipe_id]` (either the supplied `swipe_id` or the existing one if you didn't patch it).
- **Navigation-only.** Supply `swipe_id` alone to cycle the active slot; content is re-derived from the existing `swipes` array.
- **`swipe_dates` auto-align.** If you rewrite `swipes` without supplying `swipe_dates`, the host pads new slots with the current timestamp and truncates trailing dates if the array shrank. If you want precise control, supply both.
- **Reasoning is independent.** `reasoning.text` and `reasoning.duration` are cleared independently with `null` — they are not forced to move together.
- **Chunk rebuilds are default behavior.** When the active message content changes, the host invalidates chat-memory cache and rebuilds `chat_chunks` so retrieval stays aligned with canonical stored content.
- **`skipChunkRebuild` is an advanced escape hatch.** Set `skipChunkRebuild: true` only for extension/host maintenance rewrites where you intentionally do not want that content edit to churn chat chunks.

#### Validation

The host throws a per-request error (surfaced to the caller) if:

- `swipes` is empty after the patch is applied
- `swipe_id` is out of range (`< 0` or `>= swipes.length`, or non-finite)
- `swipes.length !== swipe_dates.length` after the patch and auto-align

These throw rather than silently clamp — partial writes would drift `swipes` / `swipe_dates` / `swipe_id` out of sync, and recovery is easier when the call fails loudly.

#### Events emitted

- **Always:** `MESSAGE_EDITED { chatId, message }`.
- **Additionally:** `SWIPE_EDITED { chatId, message, previousSwipeId }` when any of `swipes` / `swipe_id` / `swipe_dates` was explicitly supplied. Plain content-only edits that mirror into the active slot do **not** emit `SWIPE_EDITED`.

`SWIPE_EDITED` is intentionally coarser than `MESSAGE_SWIPED` — the latter fires from the dedicated REST swipe routes (`addSwipe`, `updateSwipe`, `deleteSwipe`, `cycleSwipe`) with an `action` discriminator. Subscribe to `SWIPE_EDITED` when you need to react to extension-driven rewrites of the swipe array itself; subscribe to `MESSAGE_SWIPED` when you need `added` / `updated` / `deleted` / `navigated` semantics.

#### Reasoning patch

`reasoning` targets the host-owned `extra.reasoning` (text) and `extra.reasoning_duration` (ms) fields that the LLM pipeline populates during generation. Supplying `reasoning: { text: "..." }` overwrites the text without touching the duration; supplying `reasoning: { duration: null }` clears the duration without touching the text.

A reasoning patch with no `metadata` patch still persists — the host writes the mutated `extra` bag whenever either `metadata` or `reasoning` touched it.

#### Chat-chunk side effects

By default, `spindle.chat.updateMessage()` keeps retrieval data in sync with canonical chat content:

- If the active message content changes, the host invalidates chat-memory caches.
- It then rebuilds the chat's stored `chat_chunks` from canonical messages.
- Hidden messages remain excluded from chunk generation as usual.

`skipChunkRebuild: true` suppresses that rebuild path for the current update only. This is intended for advanced maintenance scenarios such as extension-owned normalization, metadata-preserving rewrites, or legacy-format repair where the canonical stored message must change but retrieval should remain untouched.

Use it sparingly. If you suppress rebuilds for semantic content edits, retrieval and memory-cortex data can drift away from the stored transcript until some later operation rebuilds the chat.

### Hidden Messages

> **Tip**
>
> `spindle.chat.getMessages(chatId)` returns normalized `{ role, content }` fields, so you can pass its result directly to [`spindle.tokens.countMessages()`](https://docs.lumiverse.chat/backend-api/tokens/#spindletokenscountmessagesmessages-options) when you want a server-side token count for the current chat transcript.

The `hidden` flag is the same field that the built-in chat UI's "exclude from context" toggle controls. It lives on `message.extra.hidden` and is mirrored on every chat message event (`MESSAGE_SENT` / `MESSAGE_EDITED` / `MESSAGE_SWIPED`) inside the message's `extra` bag.

**What hiding currently does:**

- ✅ **Excludes the message from chat-memory embeddings.** Hidden messages are filtered out before chunking and never contribute to vector retrieval results.
- ❌ **Does NOT currently exclude the message from prompt-assembly chat history.** A hidden message is still visible to the LLM during normal generation. This asymmetry is intentional in the current build — hiding a message hides it from _retrieval_ search but leaves the linear chat history alone.

If you need a guarantee that the LLM never sees a message, use `deleteMessage` or rewrite its `content` via `updateMessage`. Toggling `hidden` is the right tool for retrieval-side curation (e.g. an extension that flags noisy or off-topic messages so they stop polluting recall) but not for hard removal from prompts.

The bulk variant cap of 500 IDs per call mirrors the underlying service limit and exists to keep the SQLite transaction bounded.

### ChatMessage

```
{
  id: string
  role: "system" | "user" | "assistant"
  content: string
  /**
   * The raw `extra` bag minus `spindle_metadata` (which is surfaced separately
   * on `metadata`). Carries reasoning text/duration, attachments, hidden flag,
   * and any host-owned housekeeping fields.
   */
  extra: Record<string, unknown>
  metadata?: Record<string, unknown>
  /** Active swipe index. `0` for messages with no alternates. */
  swipe_id: number
  /** All swipe variants for this message. `swipes[swipe_id]` equals `content`. */
  swipes: string[]
  /** Per-swipe creation timestamps (unix epoch seconds), aligned with `swipes`. */
  swipe_dates: number[]
}
```

### Role Mapping

Messages created via `appendMessage` use the `role` field to set `is_user` and `name`:

| Role | is_user | name |
| --- | --- | --- |
| "user" | true | From active persona |
| "assistant" | false | From chat's character |
| "system" | false | "System" |

Extension metadata is stored in the message's `extra.spindle_metadata` field.

---

# 36. Event Tracking

Source: https://docs.lumiverse.chat/backend-api/event-tracking/

Description: Build extensions for Lumiverse using Spindle

## Event Tracking

> **Permission required: event_tracking**

A structured telemetry system for logging, debugging, and analytics within your extension. Events are persisted in the database with timestamps, severity levels, and optional chat association.

### Usage

```
// Track an event
await spindle.events.track('user_action', { action: 'clicked_button', value: 42 }, {
  level: 'info',
  chatId: 'optional-chat-id',
  retentionDays: 30,
})

// Query events with filters
const events = await spindle.events.query({
  eventName: 'user_action',
  since: '2024-01-01T00:00:00Z',
  level: 'info',
  limit: 100,
})
// [{ id, ts, eventName, level, chatId?, payload? }, ...]

// Replay events (same as query, for re-processing)
const replay = await spindle.events.replay({ chatId: 'some-chat-id' })

// Get latest state — extracts the most recent payload for each key
const state = await spindle.events.getLatestState(['player_score', 'current_scene'])
// { player_score: { score: 100 }, current_scene: { name: "forest" } }
```

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| track(eventName, payload?, options?) | Promise<void> | Log an event. Options: { level?, chatId?, retentionDays? } |
| query(filter?) | Promise<TrackedEvent[]> | Query stored events with filters |
| replay(filter?) | Promise<TrackedEvent[]> | Replay events (same interface as query) |
| getLatestState(keys) | Promise<Record<string, unknown>> | Extract the latest payload for each named event key |

### Track Options

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| level | "debug" \\| "info" \\| "warn" \\| "error" | "info" | Severity level |
| chatId | string | — | Associate the event with a specific chat |
| retentionDays | number | — | How long to keep the event (server-enforced) |

### Query/Replay Filter

| Field | Type | Description |
| --- | --- | --- |
| eventName | string | Filter by event name |
| chatId | string | Filter by chat ID |
| since | string | ISO 8601 start time |
| until | string | ISO 8601 end time |
| level | "debug" \\| "info" \\| "warn" \\| "error" | Filter by severity |
| limit | number | Maximum number of results |

### TrackedEvent

```
{
  id: string
  ts: string              // ISO 8601
  eventName: string
  level: "debug" | "info" | "warn" | "error"
  chatId?: string
  payload?: Record<string, unknown>
}
```

---

# 37. Secure Enclave

Source: https://docs.lumiverse.chat/backend-api/secure-enclave/

Description: Build extensions for Lumiverse using Spindle

## Secure Enclave

Encrypted at-rest secret storage for API keys, OAuth tokens, and other sensitive credentials. Secrets are encrypted with AES-256-GCM and stored per-user in the Lumiverse secrets database — they are never written to disk as plaintext.

No permission is required (free tier).

For **user-scoped** extensions, the `userId` is inferred automatically. For **operator-scoped** extensions, you must pass `userId` explicitly.

### Usage

```
// Store a secret
await spindle.enclave.put('spotify_token', accessToken, userId)

// Retrieve a secret
const token = await spindle.enclave.get('spotify_token', userId)
if (token) {
  // use the token
}

// Check if a secret exists (without retrieving it)
const hasToken = await spindle.enclave.has('spotify_token', userId)

// List all secret keys for this extension
const keys = await spindle.enclave.list(userId)
// -> ['spotify_token', 'refresh_token', 'client_secret']

// Delete a secret
await spindle.enclave.delete('spotify_token', userId)
```

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| put(key, value, userId?) | Promise<void> | Store or update an encrypted secret |
| get(key, userId?) | Promise<string \\| null> | Retrieve a decrypted secret, or null if not found |
| delete(key, userId?) | Promise<boolean> | Delete a secret. Returns true if it existed |
| has(key, userId?) | Promise<boolean> | Check if a secret exists (without decrypting) |
| list(userId?) | Promise<string[]> | List all secret keys for this extension and user |

### Key Constraints

- **Pattern:** `^[a-zA-Z0-9_\-.]{1,128}$` — alphanumeric, underscore, dash, and dot only
- **Max length:** 128 characters

### Value Constraints

- Must be a string
- **Max size:** 64 KB
- **Allowed characters:** printable ASCII (`0x20`-`0x7E`) plus `\t`, `\n`, `\r` — no binary or control characters

### Namespacing

Keys are automatically namespaced as `spindle:{identifier}:{key}` in the underlying secrets table. Extensions cannot read each other's secrets. The `list()` method only returns the bare key names (without the namespace prefix).

### When to Use Enclave vs. Storage

| Use case | Use |
| --- | --- |
| OAuth tokens, API keys, client secrets | spindle.enclave |
| User preferences, UI state, cached data | spindle.userStorage or spindle.storage |
| Shared config for all users (operator-scoped) | spindle.storage |
| Per-user config (operator-scoped) | spindle.userStorage |

---

# 38. CORS Proxy

Source: https://docs.lumiverse.chat/backend-api/cors-proxy/

Description: Build extensions for Lumiverse using Spindle

## CORS Proxy

> **Permission required: cors_proxy**

Make HTTP requests through the Lumiverse server, bypassing browser CORS restrictions.

### Usage

```
const response = await spindle.cors('https://api.example.com/data', {
  method: 'GET',
  headers: { 'Authorization': 'Bearer token123' },
})
// response: { status, statusText, headers, body }
```

### RequestInitDTO

| Field | Type | Description |
| --- | --- | --- |
| method | string | HTTP method. Default: "GET" |
| headers | Record<string, string> | Request headers |
| body | string | Request body (for POST/PUT/PATCH) |
| responseType | "text" \\| "arraybuffer" | Return text or transparent binary media data |
| mediaType | "image" \\| "audio" \\| "font" | Restrict transparent binary responses to image, audio, or web font data |

### Response Shape

```
{
  status: number        // 200, 404, etc.
  statusText: string    // "OK", "Not Found", etc.
  headers: Record<string, string>
  body: string          // Response body as text
}
```

### Sandboxed Widgets

Extensions that render sandboxed widgets (via `ctx.dom.createSandboxFrame()` or `ctx.messages.renderWidget()`) can also use the CORS proxy directly from inside the iframe. Sandboxed widgets run with `connect-src 'none'` in their CSP, so they cannot make direct `fetch()` calls. Instead, they can call:

```
const response = await window.spindleSandbox.corsProxy('https://api.example.com/image.png')
// response: { status, statusText, headers, body }
```

The `corsProxy` method is only available when:

1. The extension has the `cors_proxy` permission granted.
2. The widget is rendered inside a host-managed sandbox frame.

Requests from sandboxed widgets flow through the same host-side CORS proxy pipeline (`spindle.cors()`), so the same URL validation, SSRF protection, timeout, and body-size limits apply.

#### Binary media responses

When `corsProxy()` is used from inside a sandbox frame for binary media, the host sets `responseType: "arraybuffer"`. The backend then:

1. Validates that the remote server's `Content-Type` matches the requested `mediaType`.
2. For images, validates magic bytes for PNG, JPEG, GIF, WebP, BMP, or SVG.
3. For audio, validates common browser-playable formats such as MP3, WAV, Ogg/Opus/Vorbis, FLAC, M4A/MP4, WebM, and MIDI.
4. For fonts, validates magic bytes for WOFF, WOFF2, TTF, OTF, and TTC, and accepts `font/*`, `application/font-woff*`, `application/x-font-*`, and `application/vnd.ms-fontobject` Content-Types.
5. Returns the body as a **base64-encoded string** (`encoding: "base64"`) so it can safely cross the WebSocket boundary.

The frontend decodes the base64 payload back into a `Uint8Array` before delivering it to the sandbox:

```
const bytes = await window.spindleSandbox.corsProxy('https://example.com/photo.png')
// bytes is a Uint8Array
const blob = new Blob([bytes], { type: 'image/png' })
const url = URL.createObjectURL(blob)
img.src = url
```

Sandboxed widgets can use the dedicated audio helpers instead of manually building blobs:

```
const audio = await window.spindleSandbox.createAudio('https://example.com/bgm.mp3', {
  controls: true,
  loop: true,
})
document.body.appendChild(audio.element)
```

For web fonts the same pattern applies via `fetchFont`. The returned blob URL plugs straight into a dynamically built `@font-face`:

```
const font = await window.spindleSandbox.fetchFont('https://fonts.gstatic.com/s/inter/v13/UcC73FwrK3iLTeHuS_fvQtMwCp50KnMa1pL7SUc.woff2')
const style = document.createElement('style')
style.textContent = `@font-face { font-family: 'Inter'; src: url("${font.url}") format("woff2"); }`
document.head.appendChild(style)
```

If the fetched resource does not match the requested media type, the promise rejects with an error such as:

```
CORS proxy transparent proxy only serves image data (received Content-Type: application/json)
```

---

# 39. OAuth Callbacks

Source: https://docs.lumiverse.chat/backend-api/oauth/

Description: Build extensions for Lumiverse using Spindle

## OAuth Callbacks

> **Permission required: oauth**

Register a callback handler to receive OAuth authorization redirects from external services (Spotify, Google, Discord, etc.). This enables extensions to implement full OAuth flows using PKCE without requiring a separate backend server.

### spindle.oauth.getCallbackUrl()

Returns the relative callback URL path for this extension: `/api/spindle-oauth/{identifier}/callback`

Use this to construct the `redirect_uri` for your OAuth authorization request.

```
const callbackUrl = spindle.oauth.getCallbackUrl()
// => "/api/spindle-oauth/my_extension/callback"
```

### spindle.oauth.onCallback(handler)

Register a handler invoked when the OAuth callback URL is hit. The handler receives all query parameters from the redirect. Return `{ html }` to customize the response page shown to the user, or return nothing for a default "Authorization Complete" page.

```
spindle.oauth.onCallback(async (params) => {
  // params contains all query parameters from the OAuth redirect
  // e.g. { code: "abc123", state: "xyz" }

  const { code, state } = params

  // Exchange the authorization code for tokens
  const tokens = await spindle.cors('https://accounts.example.com/token', {
    method: 'POST',
    headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
    body: `grant_type=authorization_code&code=${code}&redirect_uri=...`,
  })

  await spindle.storage.setJson('tokens.json', tokens)

  return { html: '<html><body>Connected! You can close this window.</body></html>' }
})
```

### Full OAuth PKCE Example

```
declare const spindle: import('lumiverse-spindle-types').SpindleAPI

let pendingVerifier: string | null = null

// Handle the callback
spindle.oauth.onCallback(async (params) => {
  if (!pendingVerifier) return { html: 'No pending authorization.' }

  const verifier = pendingVerifier
  pendingVerifier = null

  const res = await spindle.cors('https://accounts.example.com/api/token', {
    method: 'POST',
    headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
    body: new URLSearchParams({
      grant_type: 'authorization_code',
      code: params.code,
      redirect_uri: serverBaseUrl + spindle.oauth.getCallbackUrl(),
      code_verifier: verifier,
      client_id: 'YOUR_CLIENT_ID',
    }).toString(),
  })

  await spindle.storage.setJson('tokens.json', JSON.parse(res.body))
  return { html: '<html><body><h1>Connected!</h1><script>setTimeout(()=>window.close(),2000)</script></body></html>' }
})

// Start the OAuth flow (triggered by frontend message)
spindle.onFrontendMessage(async (msg: any, userId) => {
  if (msg.type === 'connect') {
    const verifier = generateCodeVerifier()
    const challenge = await generateCodeChallenge(verifier)
    pendingVerifier = verifier

    const redirectUri = msg.serverBaseUrl + spindle.oauth.getCallbackUrl()
    const authUrl = `https://accounts.example.com/authorize?response_type=code&client_id=${msg.clientId}&redirect_uri=${encodeURIComponent(redirectUri)}&code_challenge=${challenge}&code_challenge_method=S256`

    spindle.sendToFrontend({ type: 'auth_url', url: authUrl }, userId)
  }
})
```

> **Note**
>
> The callback route is unauthenticated (outside `/api/v1/*`), so external OAuth servers can redirect to it without session cookies.

---

# 40. Logging

Source: https://docs.lumiverse.chat/backend-api/logging/

Description: Build extensions for Lumiverse using Spindle

## Logging

Write to the Lumiverse server console. Messages are prefixed with `[Spindle:your_identifier]`.

```
spindle.log.info('Extension loaded successfully')
spindle.log.warn('Config file not found, using defaults')
spindle.log.error('Failed to connect to API')
```

### Log Levels

| Method | Description |
| --- | --- |
| spindle.log.info(message) | General informational messages |
| spindle.log.warn(message) | Warning conditions |
| spindle.log.error(message) | Error conditions |

---

# 41. Toast Notifications

Source: https://docs.lumiverse.chat/backend-api/toast/

Description: Build extensions for Lumiverse using Spindle

## Toast Notifications

Show native toast notifications in the Lumiverse frontend. Toasts appear as temporary pop-up messages — useful for confirming actions, reporting errors, or surfacing status updates to the user.

No permission is required. This is a free-tier utility like [Logging](https://docs.lumiverse.chat/backend-api/logging/).

### Usage

```
spindle.toast.success('Character imported!')
spindle.toast.warning('API rate limit approaching')
spindle.toast.error('Failed to connect to external service')
spindle.toast.info('Processing complete — 42 entries updated')
```

#### With Options

```
// Custom title
spindle.toast.success('All changes saved', {
  title: 'Auto-Save',
})

// Custom duration (milliseconds)
spindle.toast.info('Syncing data...', {
  duration: 10000,  // 10 seconds
})

// Both
spindle.toast.error('Connection timed out', {
  title: 'Network Error',
  duration: 12000,
})
```

### Methods

| Method | Description |
| --- | --- |
| spindle.toast.success(message, options?) | Green success notification |
| spindle.toast.warning(message, options?) | Yellow warning notification |
| spindle.toast.error(message, options?) | Red error notification |
| spindle.toast.info(message, options?) | Blue informational notification |

All methods are **fire-and-forget** — they return `void`, not a Promise. The toast is displayed asynchronously in the frontend.

### Options

| Field | Type | Description |
| --- | --- | --- |
| title | string | Custom title shown above the message |
| duration | number | Display time in milliseconds (clamped to 1,000–30,000ms) |

If no `duration` is provided, the frontend uses its defaults: 4s for success, 5s for info, 6s for warning, 8s for error.

### Attribution

Every toast is automatically prefixed with your extension's name (from `spindle.json`). Users always know which extension triggered the notification.

- No custom title: toast title shows **"Your Extension Name"**
- With custom title: toast title shows **"Your Extension Name: Your Title"**

The extension name is set by the host from your manifest and cannot be spoofed.

### Rate Limiting

Toasts are rate-limited to **5 per 10 seconds** per extension. If you exceed the limit, additional toasts are silently dropped (a warning is logged to the server console). The limit uses a sliding window — once older toasts age out of the 10-second window, new ones are accepted again.

> **Best practices**
>
> - Use toasts for user-facing feedback, not debugging — use `spindle.log` for that
> - Keep messages short and actionable
> - Prefer `success` and `info` for routine confirmations; reserve `error` for real failures
> - Don't spam toasts in loops — batch results into a single message

### Example: Operation Feedback

```
try {
  const result = await doExpensiveOperation()
  spindle.toast.success(`Processed ${result.count} items`, {
    title: 'Batch Complete',
  })
} catch (err) {
  spindle.toast.error(err.message, {
    title: 'Operation Failed',
    duration: 10000,
  })
}
```

---

# 42. Text Editor

Source: https://docs.lumiverse.chat/backend-api/text-editor/

Description: Build extensions for Lumiverse using Spindle

## Text Editor

Open the native Lumiverse expanded text editor modal on the user's frontend. The editor provides full-screen editing with macro syntax highlighting (`{{macros}}` are color-coded and auto-completed). The call blocks until the user closes the editor.

No permission is required. This is a free-tier utility like [Toast Notifications](https://docs.lumiverse.chat/backend-api/toast/).

### Usage

```
const result = await spindle.textEditor.open({
  title: 'Edit System Prompt',
  value: currentText,
})

if (!result.cancelled) {
  currentText = result.text
  spindle.toast.success('Prompt updated')
}
```

The returned Promise resolves when the user either confirms (closes normally) or cancels (presses Escape or clicks outside). It never rejects.

#### Minimal Call

All options are optional — calling with no arguments opens an empty editor with the default title:

```
const { text, cancelled } = await spindle.textEditor.open()
```

#### With Placeholder

```
const result = await spindle.textEditor.open({
  title: 'Author\'s Note',
  placeholder: 'Write context that should be injected near the end of the prompt...',
})
```

### Options

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| title | string | "Edit Text" | Modal title displayed at the top of the editor |
| value | string | "" | Initial text content pre-filled in the editor |
| placeholder | string | "" | Placeholder text shown when the editor is empty |
| userId | string | — | Target user ID. Only needed for operator-scoped extensions that serve multiple users. User-scoped extensions can omit this. |

### Result

| Field | Type | Description |
| --- | --- | --- |
| text | string | The editor contents when the user closed it. If cancelled, this is the original value. |
| cancelled | boolean | true if the user dismissed the editor without confirming |

### Behavior

- The editor opens as a **full-screen modal** in the Lumiverse frontend, overlaying the chat view.
- **Macro highlighting** is enabled by default — `{{user}}`, `{{char}}`, `{{random}}` etc. are syntax-colored.
- Only **one text editor** can be open at a time across all extensions. If another extension already has an editor open, the call will wait until the previous editor is closed.
- The editor is rendered by the Lumiverse host — it automatically inherits the user's theme, font scale, and glass mode settings.

### Example: Editable Configuration

```
spindle.onFrontendMessage(async (msg) => {
  if (msg.type === 'edit-template') {
    const current = await spindle.userStorage.getText('template.txt', {
      fallback: 'Default template with {{char}} and {{user}}',
    })

    const result = await spindle.textEditor.open({
      title: 'Edit Response Template',
      value: current,
      placeholder: 'Enter your template. Macros like {{char}} will be resolved at runtime.',
    })

    if (!result.cancelled) {
      await spindle.userStorage.setText('template.txt', result.text)
      spindle.toast.success('Template saved')
    }
  }
})
```

> **When to use the text editor**
>
> Use the text editor for any multi-line text that the user might want to carefully compose — prompt templates, system instructions, custom formatting rules, notes. For simple single-line values (names, keys, numbers), a regular HTML `<input>` in your frontend module is more appropriate.

---

# 43. Modal

Source: https://docs.lumiverse.chat/backend-api/modal/

Description: Build extensions for Lumiverse using Spindle

## Modal

Open a system-themed modal overlay on the user's frontend from the backend. Lumiverse renders the chrome — backdrop, header with title and close button, animations, Escape key handling — and displays structured content items in the body. The call blocks until the user closes the modal.

No permission is required. This is a free-tier utility like [Text Editor](https://docs.lumiverse.chat/backend-api/text-editor/) and [Toast Notifications](https://docs.lumiverse.chat/backend-api/toast/).

For full DOM control over the modal body, use the frontend `ctx.ui.showModal()` API instead — see [UI Placement](https://docs.lumiverse.chat/frontend-api/ui-placement/#modal-free-no-permission-needed).

### Usage

```
const result = await spindle.modal.open({
  title: 'Recent Nudges',
  items: [
    { type: 'text', content: 'Here are the last few nudges sent to the user.' },
    { type: 'divider' },
    { type: 'card', items: [
      { type: 'text', content: 'Hey, I noticed you haven\'t been around lately...' },
      { type: 'key_value', label: 'Sent', value: '2 hours ago' },
    ]},
    { type: 'card', items: [
      { type: 'text', content: 'I\'ve been thinking about what you said earlier.' },
      { type: 'key_value', label: 'Sent', value: 'Yesterday' },
    ]},
  ],
})

if (result.dismissedBy === 'user') {
  spindle.log.info('User closed the modal')
}
```

The returned Promise resolves when the modal is dismissed. It never rejects.

#### Minimal Call

```
const result = await spindle.modal.open({
  title: 'Status',
  items: [
    { type: 'text', content: 'All systems operational.' },
  ],
})
```

### Options

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| title | string | required | Title displayed in the modal header |
| items | SpindleModalItemDTO[] | required | Structured body content items rendered by the host (see below) |
| width | number | 420 | Width in pixels. Clamped to viewport. |
| maxHeight | number | 520 | Maximum height in pixels. Clamped to viewport. |
| persistent | boolean | false | When true, clicking the backdrop does not dismiss the modal. The user must use the close button. |
| userId | string | — | Target user ID. Only needed for operator-scoped extensions. User-scoped extensions can omit this. |

### Result

| Field | Type | Description |
| --- | --- | --- |
| dismissedBy | 'user' \\| 'extension' \\| 'cleanup' | How the modal was dismissed. user = close button or backdrop click. extension = programmatic dismissal. cleanup = extension was disabled/unloaded. |

### Content Items

The `items` array accepts a mix of content item types. The host renders them sequentially into the modal body using the system theme.

#### text

A block of text. Supports multiline content via newlines.

```
{ type: 'text', content: 'Hello, world!' }
{ type: 'text', content: 'Muted helper text', muted: true }
```

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| content | string | required | Text to display |
| muted | boolean | false | Render in the muted/dim text color |

#### heading

A section heading within the modal body.

```
{ type: 'heading', content: 'Configuration' }
```

| Field | Type | Description |
| --- | --- | --- |
| content | string | Heading text |

#### divider

A horizontal separator line. Takes no additional fields.

```
{ type: 'divider' }
```

#### key_value

A label-value pair displayed in a horizontal row — useful for metadata, timestamps, and stats.

```
{ type: 'key_value', label: 'Status', value: 'Active' }
{ type: 'key_value', label: 'Last Sent', value: '3 hours ago' }
```

| Field | Type | Description |
| --- | --- | --- |
| label | string | Left-aligned label text |
| value | string | Right-aligned value text |

#### card

A themed container that groups child items. Cards render with a subtle background, border, and border radius matching the system theme. Useful for visually separating repeating entries like history items or list results.

```
{
  type: 'card',
  items: [
    { type: 'text', content: 'Hey, where did you go?' },
    { type: 'key_value', label: 'Sent', value: '2 hours ago' },
  ],
}
```

| Field | Type | Description |
| --- | --- | --- |
| items | SpindleModalItemDTO[] | Child content items rendered inside the card |

Cards can be nested, but keep nesting shallow (1 level) for readability.

### Stack Limit

Extensions may have at most **2 stacked modals** open simultaneously — for example, one modal opened via `spindle.modal.open()` and one text editor opened via `spindle.textEditor.open()`. Attempting to open a third modal rejects with an error.

This limit is enforced per extension. Different extensions can each have their own modals open independently.

### Behavior

- The modal opens as an **overlay** in the Lumiverse frontend, centered on screen with a dimmed backdrop.
- The modal is rendered by the Lumiverse host — it automatically inherits the user's theme, font scale, accent color, and glass mode settings.
- The user can dismiss the modal by clicking the close button, clicking the backdrop (unless `persistent` is `true`), or pressing Escape.
- The call **blocks** until the modal is dismissed. Only one `spindle.modal.open()` call can be pending per extension at a time.
- On mobile, the modal adapts to smaller viewports and is touch-friendly.

### Example: Character Nudge History

```
spindle.onFrontendMessage(async (payload, userId) => {
  if (payload.type === 'show_history') {
    const history = await loadNudgeHistory(payload.characterId, userId)
    const character = await spindle.characters.get(payload.characterId, userId)

    const items: import('lumiverse-spindle-types').SpindleModalItemDTO[] = []

    if (history.length === 0) {
      items.push({ type: 'text', content: 'No nudges have been sent yet.', muted: true })
    } else {
      for (const entry of history.reverse()) {
        items.push({
          type: 'card',
          items: [
            { type: 'text', content: entry.text },
            { type: 'key_value', label: 'Sent', value: formatTime(entry.timestamp) },
          ],
        })
      }
    }

    await spindle.modal.open({
      title: `${character?.name ?? 'Character'} — Nudge History`,
      items,
      userId,
    })
  }
})
```

> **Backend modal vs. frontend modal**
>
> - **`spindle.modal.open()`** (backend) — use when the backend already has the data and you want a quick structured display without writing any frontend code. The host renders the content items for you.
> - **`ctx.ui.showModal()`** (frontend) — use when you need full DOM control over the modal body: custom layouts, interactive elements, live updates, event handlers.

### Confirmation

Show a system-themed confirmation dialog and wait for the user's response. The host renders a modal with a message, a variant-colored confirm button, and a cancel button.

```
const { confirmed } = await spindle.modal.confirm({
  title: 'Clear History',
  message: 'This will delete all nudge history for this character. This action cannot be undone.',
  variant: 'danger',
  confirmLabel: 'Delete',
})

if (confirmed) {
  await clearNudgeHistory(characterId, userId)
  spindle.toast.success('History cleared')
}
```

The returned Promise resolves when the user clicks confirm, clicks cancel, or dismisses the modal. It never rejects. Counts toward the **2 stacked modals** limit per extension.

#### Options

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| title | string | required | Title displayed in the modal header |
| message | string | required | Body text explaining what the user is confirming |
| variant | 'info' \\| 'warning' \\| 'danger' \\| 'success' | 'info' | Visual style for the confirm button (see variants below) |
| confirmLabel | string | "Confirm" | Label for the primary action button |
| cancelLabel | string | "Cancel" | Label for the secondary dismiss button |
| userId | string | — | Target user ID. Only needed for operator-scoped extensions. |

#### Result

| Field | Type | Description |
| --- | --- | --- |
| confirmed | boolean | true if the user clicked confirm, false if they cancelled or dismissed |

#### Variants

The `variant` option controls the confirm button's accent color to signal intent:

| Variant | Button Color | Use For |
| --- | --- | --- |
| 'info' | Neutral / blue (default) | General confirmations, informational prompts |
| 'warning' | Yellow / amber | Actions with side effects the user should be aware of |
| 'danger' | Red | Destructive or irreversible actions (delete, clear, reset) |
| 'success' | Green | Positive confirmations (enable, activate, approve) |

#### Example: Guarding a Destructive Backend Action

```
spindle.onFrontendMessage(async (payload, userId) => {
  if (payload.type === 'clear_history') {
    const { confirmed } = await spindle.modal.confirm({
      title: 'Clear Nudge History',
      message: `This will permanently delete all ${payload.count} nudge entries for this character.`,
      variant: 'danger',
      confirmLabel: 'Clear All',
      userId,
    })

    if (confirmed) {
      await spindle.userStorage.setJson(
        `nudge-history/${payload.characterId}.json`,
        [],
        { userId },
      )
      spindle.toast.success('Nudge history cleared')
      spindle.sendToFrontend({ type: 'history_cleared', characterId: payload.characterId }, userId)
    }
  }
})
```

For frontend-initiated confirmations, see [Confirmation Modal](https://docs.lumiverse.chat/frontend-api/ui-placement/#confirmation-modal-free-no-permission-needed) in the Frontend API docs.

---

### Input Prompt

Present a text input modal to the user and wait for their response. The host renders a themed dialog with a title, optional message, a text input (single-line or multiline), and submit/cancel buttons. The call blocks until the user submits or cancels.

```
const { value, cancelled } = await spindle.prompt.input({
  title: 'Rename Preset',
  placeholder: 'Enter a name...',
  defaultValue: currentName,
})

if (!cancelled && value) {
  await renamePreset(value)
  spindle.toast.success(`Renamed to "${value}"`)
}
```

The returned Promise resolves when the user submits or cancels. It never rejects. Counts toward the **2 stacked modals** limit per extension.

#### Options

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| title | string | required | Title displayed in the modal header |
| message | string | — | Description shown below the title |
| placeholder | string | — | Placeholder text for the input field |
| defaultValue | string | "" | Pre-filled value |
| submitLabel | string | "Submit" | Label for the primary action button |
| cancelLabel | string | "Cancel" | Label for the dismiss button |
| multiline | boolean | false | Render a multi-line textarea instead of a single-line input |
| userId | string | — | Target user ID. Only needed for operator-scoped extensions. |

#### Result

| Field | Type | Description |
| --- | --- | --- |
| value | string \\| null | The submitted text, or null if the user cancelled |
| cancelled | boolean | true if the user cancelled or dismissed the prompt |

#### Behavior

- The input auto-focuses when the modal opens.
- **Single-line** (`multiline: false`): pressing Enter submits. Ctrl/Cmd+Enter also submits.
- **Multi-line** (`multiline: true`): Enter inserts a newline. Ctrl/Cmd+Enter submits.
- The submit button is disabled until the input has non-whitespace content.
- The modal can be dismissed by clicking cancel, clicking the backdrop, or pressing Escape — all of these resolve with `cancelled: true`.

#### Example: Collecting Feedback Before an Action

```
spindle.commands.register([{
  id: 'send-feedback',
  label: 'Send Feedback to Character',
  scope: 'chat',
}])

spindle.commands.onInvoked(async (commandId, context) => {
  if (commandId !== 'send-feedback') return

  const { value, cancelled } = await spindle.prompt.input({
    title: 'Character Feedback',
    message: 'This will be injected as an OOC instruction in the next generation.',
    placeholder: 'e.g. Be more descriptive, focus on the environment...',
    multiline: true,
    submitLabel: 'Send',
  })

  if (cancelled || !value) return

  // Store feedback for the next generation cycle
  await spindle.variables.local.set(context.chatId!, 'pending_feedback', value)
  spindle.toast.info('Feedback queued for next generation')
})
```

#### Example: Single-Line Rename

```
const { value } = await spindle.prompt.input({
  title: 'Rename Profile',
  defaultValue: profile.name,
  placeholder: 'Profile name',
  submitLabel: 'Rename',
})

if (value) {
  profile.name = value
  await saveProfile(profile)
}
```

---

# 44. Push Notifications

Source: https://docs.lumiverse.chat/backend-api/push-notifications/

Description: Build extensions for Lumiverse using Spindle

## Push Notifications

> **Permission required: push_notification**
>
> This is a privileged permission. The user must explicitly grant it from the Extensions panel.

Send OS-level push notifications to users' devices. Notifications are delivered even when the Lumiverse app is closed or backgrounded — ideal for alerting users to completed tasks, character activity, or time-sensitive events.

Notifications are automatically **suppressed** when the user is actively viewing the app (the service worker checks for focused clients), so you won't double-notify alongside in-app toasts.

### Usage

```
// Send a push notification
const { sent } = await spindle.push.send({
  title: 'Task Complete',
  body: 'Your character analysis is ready!',
})

spindle.log.info(`Push sent to ${sent} device(s)`)
```

#### With Options

```
// Tag collapses rapid notifications (same tag = single notification)
await spindle.push.send({
  title: 'New Message',
  body: 'Alice sent you a reply',
  tag: 'chat-update',
  url: '/#/chat/abc123',    // Where the notification click navigates
})
```

### Methods

#### spindle.push.send(input, userId?)

Send a push notification to a user's registered devices.

| Parameter | Type | Description |
| --- | --- | --- |
| input.title | string | Notification title (max 100 chars, auto-prefixed with extension name) |
| input.body | string | Notification body text (max 500 chars) |
| input.tag | string? | Dedup key — notifications with the same tag replace each other |
| input.url | string? | URL to navigate to when the notification is clicked (default: /) |
| input.icon | string? | Relative URL path to an icon image (must start with /). Falls back to the app icon. |
| input.image | string? | Relative URL path to a large image displayed in the notification body (must start with /). Works with image gen results: /api/v1/image-gen/results/{id}?size=lg. |
| input.rawTitle | boolean? | When true, the title is used as-is without the extension name prefix. |
| userId | string? | Target user (operator-scoped extensions only; user-scoped infers from owner) |

**Returns:** `Promise<{ sent: number }>` — number of devices the notification was delivered to.

#### spindle.push.getStatus(userId?)

Check if push notifications are available for a user.

| Parameter | Type | Description |
| --- | --- | --- |
| userId | string? | Target user (operator-scoped extensions only) |

**Returns:** `Promise<{ available: boolean; subscriptionCount: number }>`

- `available`: `true` if the user has at least one registered push subscription
- `subscriptionCount`: number of registered devices

### Attribution

Every push notification title is automatically prefixed with your extension name: **"Your Extension: Your Title"**. This ensures users always know which extension triggered the notification and cannot be spoofed.

### Checking Before Sending

Always check if push is available before relying on it for critical workflows:

```
const status = await spindle.push.getStatus()
if (!status.available) {
  // Fall back to in-app toast
  spindle.toast.info('Task complete! (Enable push notifications for background alerts)')
  return
}

await spindle.push.send({
  title: 'Task Complete',
  body: 'Your analysis is ready',
})
```

### Example: Image Generation + Push Notification

```
// Generate an image and send it as a rich push notification
const result = await spindle.imageGen.generate({
  prompt: 'A cozy campfire scene under a starry night sky',
})

if (result.imageUrl) {
  await spindle.push.send({
    title: 'Scene Generated',
    body: 'A new background image is ready',
    image: result.imageUrl,               // large image in notification body
    url: '/#/gallery',                     // click navigates to gallery
    tag: 'scene-gen',
  })
}
```

The `imageUrl` returned from `spindle.imageGen.generate()` is a public (unauthenticated) relative URL like `/api/v1/image-gen/results/{id}`. You can append `?size=sm` or `?size=lg` for thumbnails:

```
image: `${result.imageUrl}?size=lg`   // ~700px thumbnail
```

### Example: Character "Bugging" the User

```
// An extension that makes a character ping the user after inactivity
spindle.on('GENERATION_ENDED', async (payload) => {
  const chatId = payload.chatId

  // Wait 5 minutes, then send a "nudge" push
  setTimeout(async () => {
    const status = await spindle.push.getStatus()
    if (!status.available) return

    await spindle.push.send({
      title: 'Missing You',
      body: 'Hey, are you still there? I was thinking about what you said...',
      tag: `nudge-${chatId}`,
      url: `/#/chat/${chatId}`,
    })
  }, 5 * 60 * 1000)
})
```

### Example: Background Task Completion

```
async function runLongAnalysis(chatId: string) {
  spindle.toast.info('Analysis started — you can close the app, we\'ll notify you when done.')

  // Do expensive work...
  const result = await analyzeChat(chatId)

  // Notify via push (works even if user closed the tab)
  await spindle.push.send({
    title: 'Analysis Complete',
    body: `Found ${result.insights.length} insights across ${result.messagesScanned} messages`,
    tag: `analysis-${chatId}`,
    url: `/#/chat/${chatId}`,
  })
}
```

> **Best Practices**
>
> - Check `getStatus()` before sending — don't assume push is available
> - Use `tag` to avoid notification spam (rapid updates collapse into one)
> - Fall back to `spindle.toast` when push isn't available
> - Keep titles short and bodies actionable
> - Use `url` so clicking the notification takes the user somewhere useful

---

# 45. Web Search

Source: https://docs.lumiverse.chat/backend-api/web-search/

Description: Build extensions for Lumiverse using Spindle

## Web Search

> **Permission required: web_search**
>
> This is a privileged permission. The user must explicitly grant it from the Extensions panel.

Execute searches via the user's configured web search provider (currently SearXNG; additional providers will be added over time) and read the safe view of their web search settings. Useful for grounding generations in fresh information, enriching chat context, or building RAG-style "look it up" workflows.

The host enforces all upstream limits — engine list, max result count, max pages to scrape, request timeout, language, and safesearch. Extensions cannot supply their own endpoint or API key; everything runs against the connection the user configured in **Settings → Web Search**.

### Usage

```
// Full enriched query — scrapes the top-N results and assembles a
// prompt-ready context block.
const result = await spindle.webSearch.query({
  query: 'latest LLM benchmark results',
  count: 5,
})

spindle.log.info(`Got ${result.results.length} results`)
spindle.log.info(result.context)   // ready to inject into a prompt
```

#### Lightweight Query (No Scraping)

When you only need titles, URLs, and snippets — for autocomplete, link previews, or "did you mean" suggestions — pass `scrape: false` to skip the per-page fetch + extraction step entirely:

```
const quick = await spindle.webSearch.query({
  query: 'who won the 2026 world cup',
  scrape: false,
})

for (const row of quick.results) {
  spindle.log.info(`${row.title} — ${row.url}`)
}
// quick.documents and quick.context are omitted in this mode
```

This is significantly faster — no HTML fetch, no DOM extraction, no context-block assembly — and uses no upstream bandwidth beyond the search API call itself.

### Methods

#### spindle.webSearch.query(input)

Run a search against the user's configured provider.

| Parameter | Type | Description |
| --- | --- | --- |
| input.query | string | The search query. Trimmed by the host; empty values are rejected. |
| input.count | number? | Desired number of results. Clamped to WebSearchSettingsDTO.maxResultCount on the host. Omit to use the user's defaultResultCount. |
| input.scrape | boolean? | When true (default), scrapes up to maxPagesToScrape results and assembles a context block. When false, returns only the raw results array — documents and context are omitted from the response. |
| input.userId | string? | Target user (operator-scoped extensions only; user-scoped infers from the extension owner). |

**Returns:** `Promise<WebSearchResponseDTO>`

```
interface WebSearchResponseDTO {
  query: string                       // the (trimmed) executed query
  results: WebSearchResultDTO[]       // raw normalized results
  documents?: WebSearchDocumentDTO[]  // scraped page content (omitted when scrape: false)
  context?: string                    // prompt-ready context block (omitted when scrape: false)
}

interface WebSearchResultDTO {
  title: string
  url: string
  snippet: string
  engine?: string   // provider-reported engine, e.g. "google", "bing"
  score?: number    // provider-reported relevance score
}

interface WebSearchDocumentDTO {
  title: string
  url: string
  snippet: string
  sourceType?: string   // e.g. "html", "pdf"
  content?: string      // extracted page text, clipped to maxCharsPerPage
  contentLength?: number
  error?: string        // populated when scraping failed; content will be absent
}
```

**Throws:**

- `Error("Search query is required")` when `query` is empty after trimming.
- `Error("Web search is disabled")` when the user has not enabled web search in Settings.
- `Error("Web search API URL is not configured")` when the upstream endpoint is missing.
- `Error("SearXNG returned HTTP NNN")` (or equivalent for future providers) on upstream failures.
- `PERMISSION_DENIED: web_search — ...` when the permission has not been granted.

#### spindle.webSearch.getSettings(userId?)

Read the safe view of the user's web search configuration. The raw API key is **never** exposed — only `hasApiKey` indicates whether one is on file.

| Parameter | Type | Description |
| --- | --- | --- |
| userId | string? | Target user (operator-scoped extensions only). |

**Returns:** `Promise<WebSearchSettingsDTO>`

```
interface WebSearchSettingsDTO {
  enabled: boolean
  provider: 'searxng'           // additional providers will be added over time
  apiUrl: string
  requestTimeoutMs: number
  defaultResultCount: number
  maxResultCount: number
  maxPagesToScrape: number
  maxCharsPerPage: number
  language: string              // e.g. "all", "en", "ja"
  safeSearch: 0 | 1 | 2         // 0=off, 1=moderate, 2=strict
  engines: string[]             // filtered engine list (empty = all)
  hasApiKey: boolean
}
```

### Checking Before Searching

Always confirm web search is configured before relying on it for critical workflows:

```
const settings = await spindle.webSearch.getSettings()

if (!settings.enabled) {
  spindle.toast.warning(
    'Configure a web search provider in Settings → Web Search to enable this feature.'
  )
  return
}

const result = await spindle.webSearch.query({ query: '...' })
```

You can also use the synchronous permission check up front:

```
if (!spindle.permissions.has('web_search')) {
  spindle.toast.warning(
    'Enable the "Web Search" permission in the Extensions panel to use this feature.'
  )
  return
}
```

### Attribution

Every search runs against the user's own configured provider and API key — extensions cannot redirect the query elsewhere. The host:

- Resolves the effective user from the extension scope (or from the explicit `userId` for operator-scoped extensions).
- Loads that user's `WebSearchSettings` and API key from the secure enclave.
- Enforces the user's `maxResultCount`, `maxPagesToScrape`, `maxCharsPerPage`, `requestTimeoutMs`, `language`, `safeSearch`, and `engines` filters.

Extensions never see the API key and cannot supply their own endpoint.

### Example: Grounding a Generation in Fresh Results

```
async function groundedReply(chatId: string, userQuestion: string) {
  // Pull up to 3 results and assemble the prompt-ready context block.
  const search = await spindle.webSearch.query({
    query: userQuestion,
    count: 3,
  })

  const result = await spindle.generate.quiet({
    messages: [
      {
        role: 'system',
        content: `Use the following web search context to answer the user. Cite source URLs.\n\n${search.context ?? '(no results)'}`,
      },
      { role: 'user', content: userQuestion },
    ],
  })

  await spindle.chat.appendMessage(chatId, {
    role: 'assistant',
    content: String((result as any)?.content ?? ''),
  })
}
```

### Example: Fast-Path Autocomplete

Skip scraping entirely when you only need link previews — the response comes back in a single upstream round-trip.

```
async function autocomplete(prefix: string): Promise<Array<{ label: string; url: string }>> {
  if (prefix.trim().length < 3) return []

  const quick = await spindle.webSearch.query({
    query: prefix,
    count: 8,
    scrape: false,
  })

  return quick.results.map((r) => ({ label: r.title, url: r.url }))
}
```

### Example: Tool-Driven Lookup

Register a Council-eligible tool that lets the model run a web search on demand:

```
spindle.registerTool({
  name: 'web_lookup',
  display_name: 'Web Lookup',
  description: 'Search the web and return short result snippets.',
  parameters: {
    type: 'object',
    properties: {
      query: { type: 'string', description: 'Search terms' },
      count: { type: 'integer', minimum: 1, maximum: 5, default: 3 },
    },
    required: ['query'],
  },
  council_eligible: true,
  inline_available: true,
})

spindle.on('TOOL_INVOCATION', async (payload) => {
  if (payload.toolName !== 'web_lookup') return

  const { query, count = 3 } = payload.args as { query: string; count?: number }

  try {
    const search = await spindle.webSearch.query({ query, count, scrape: false })
    return search.results
      .map((r, i) => `${i + 1}. ${r.title}\n   ${r.url}\n   ${r.snippet}`)
      .join('\n\n')
  } catch (err) {
    if ((err as Error).message.startsWith('PERMISSION_DENIED:')) {
      return 'Web search permission not granted.'
    }
    if ((err as Error).message === 'Web search is disabled') {
      return 'Web search is not configured for this user.'
    }
    return `Search failed: ${(err as Error).message}`
  }
})
```

### Example: Bulk Reference Material

Combine `scrape: true` with `getSettings()` to discover the user's per-page cap before issuing a large query:

```
async function buildResearchBrief(topic: string): Promise<string> {
  const settings = await spindle.webSearch.getSettings()
  if (!settings.enabled) throw new Error('Web search disabled')

  const search = await spindle.webSearch.query({
    query: topic,
    count: settings.maxResultCount,   // request the user's allowed maximum
  })

  return [
    `# Research brief: ${topic}`,
    '',
    `Sources scraped: ${search.documents?.length ?? 0}`,
    `Per-page cap: ${settings.maxCharsPerPage.toLocaleString()} chars`,
    '',
    search.context ?? '(no results)',
  ].join('\n')
}
```

> **Best Practices**
>
> - Call `getSettings()` once at startup (or on `PERMISSION_CHANGED`) to cache the user's caps, rather than per-query.
> - Use `scrape: false` whenever you only need titles/URLs/snippets — it's faster and cheaper for both you and the user.
> - Wrap calls in a try/catch and degrade gracefully when web search is disabled, mis-configured, or upstream fails.
> - For tool-driven lookups, prefer `inline_available: true` so the model can chain searches inside a single generation.
> - Don't dump `result.context` into chat without framing — it's optimized for prompt injection, not for end-user reading.

---

# 46. User Context

Source: https://docs.lumiverse.chat/backend-api/user-presence/

Description: Build extensions for Lumiverse using Spindle

## User Context

Read lightweight user context from backend extensions, including app visibility and account role. This is useful for extensions that want to avoid interrupting active users, defer background tasks until a user is away, or target operator/admin-only notices.

No permission is required. This is a free-tier utility.

### Usage

```
const visible = await spindle.users.isVisible()
const role = await spindle.users.getRole()

if (visible) {
  spindle.log.info('User is actively viewing the app')
} else if (role === 'operator') {
  spindle.log.info('User is away — safe to send a push notification')
}
```

### Methods

#### spindle.users.isVisible(userId?)

Returns `true` if the user has the app visible in at least one browser tab or PWA window. Returns `false` if all sessions are hidden/backgrounded, or the user has no active WebSocket connections.

| Parameter | Type | Description |
| --- | --- | --- |
| userId | string? | Target user (operator-scoped extensions only; user-scoped infers from owner) |

**Returns:** `Promise<boolean>`

#### spindle.users.getRole(userId?)

Returns the target user's Lumiverse role as exposed to extensions.

| Parameter | Type | Description |
| --- | --- | --- |
| userId | string? | Target user (operator-scoped extensions only; user-scoped infers from owner) |

**Returns:** `Promise<'operator' | 'admin' | 'user'>`

Lumiverse's internal owner account is reported as `operator`. Admin accounts are reported as `admin`, and standard accounts are reported as `user`.

### How It Works

The Lumiverse frontend automatically reports page visibility to the backend over the WebSocket connection using the [Page Visibility API](https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API). The backend tracks visibility per-user, per-session:

- When a tab/window gains focus or becomes visible, the session is marked **visible**
- When a tab/window is hidden or backgrounded, the session is marked **hidden**
- When a WebSocket disconnects (tab closed, app quit), the session is removed

`isVisible()` returns `true` if **any** of the user's sessions are currently visible. This correctly handles multiple tabs, multiple devices, and PWA windows.

### Example: Deferred Push Notification

```
async function sendNudgeIfAway(userId: string, message: string) {
  const visible = await spindle.users.isVisible(userId)

  if (visible) {
    // User is here — use an in-app toast instead
    spindle.toast.info(message)
  } else {
    // User is away — send a push notification
    await spindle.push.send({
      title: 'Hey!',
      body: message,
    }, userId)
  }
}
```

### Example: Skip Background Work While Active

```
async function runMaintenanceTask() {
  const visible = await spindle.users.isVisible()

  if (visible) {
    spindle.log.info('User is active, deferring maintenance')
    setTimeout(runMaintenanceTask, 5 * 60 * 1000)
    return
  }

  // Safe to do expensive background work
  await performMaintenance()
}
```

### Example: Operator-Only Update Toast

```
async function notifyIfOperator(userId: string, hasUpdate: boolean) {
  if (!hasUpdate) return

  const role = await spindle.users.getRole(userId)
  if (role !== 'operator') return

  spindle.toast.info('A new extension update is available.', {
    title: 'Update available',
    userId,
  })
}
```

> **Combining with Push Notifications**
>
> Push notifications are automatically suppressed by the service worker when the app is focused. However, `isVisible()` lets you make smarter decisions _before_ generating the notification content — avoiding unnecessary LLM calls, database queries, or other expensive work when the user is right there in the app.

> **Note**
>
> For user-scoped extensions, the user context is inferred automatically. For operator-scoped extensions, pass `userId` explicitly.

---

# 47. Backend-to-Frontend Communication

Source: https://docs.lumiverse.chat/backend-api/frontend-communication/

Description: Build extensions for Lumiverse using Spindle

## Backend-to-Frontend Communication

Send arbitrary messages between your backend runtime and frontend module.

For supervised, long-lived frontend work with startup acknowledgement and heartbeat watchdogs, use [Frontend Process Lifecycle](https://docs.lumiverse.chat/backend-api/frontend-processes/) instead.

### Sending to Frontend

```
// Targeted send — delivered only to the given user.
spindle.sendToFrontend({ type: 'update', data: { count: 42 } }, userId)

// Broadcast — delivered to every connected user (operator-scoped only).
spindle.sendToFrontend({ type: 'announcement', text: 'Server restarting' })
```

> ⚠️ **Targeted vs broadcast.** When `userId` is omitted on an
> **operator-scoped** extension the payload is broadcast to **every connected user**, which is rarely what you want. Always pass the originating `userId`
> when replying to a specific user. **User-scoped** extensions ignore the
> argument and always deliver to their installer.

### Receiving from Frontend

```
const unsub = spindle.onFrontendMessage((payload, userId) => {
  spindle.log.info(`Got from user ${userId}: ${JSON.stringify(payload)}`)
})
```

The `userId` parameter identifies which user's frontend sent the message. For user-scoped extensions this is always the owner; for operator-scoped extensions it identifies the specific connected user.

Messages are JSON-serializable objects — you can use any structure you like. A common pattern is to use a `type` field for routing, echoing the sender's `userId` back so the reply only reaches that user:

```
spindle.onFrontendMessage(async (payload: any, userId) => {
  switch (payload.type) {
    case 'fetch_data':
      const data = await loadData(payload.query)
      spindle.sendToFrontend({ type: 'data_result', data }, userId)
      break
    case 'save_settings':
      await spindle.storage.setJson('settings.json', payload.settings)
      spindle.sendToFrontend({ type: 'settings_saved' }, userId)
      break
  }
})
```

---

# 48. Frontend Process Lifecycle

Source: https://docs.lumiverse.chat/backend-api/frontend-processes/

Description: Build extensions for Lumiverse using Spindle

## Frontend Process Lifecycle

Spawn and supervise long-lived frontend-side controllers from your backend runtime.

This is the structured version of backend/frontend messaging: the backend owns the lifecycle, the frontend acknowledges startup, emits heartbeats, and can send process-scoped messages back.

No permission is required. This is a free-tier API.

### When To Use This

Use `spindle.frontendProcesses` when you need frontend work that is:

- long-lived rather than one-shot
- user-scoped
- observable from the backend
- restartable or replaceable
- protected by a startup or heartbeat watchdog

Examples:

- sync loops
- watchdog-monitored DOM observers
- route-aware UI coordinators
- stateful frontend workers that need backend supervision

For simple request/response messaging, use [Frontend Communication](https://docs.lumiverse.chat/backend-api/frontend-communication/) instead.

### Quick Start

```
const process = await spindle.frontendProcesses.spawn({
  kind: 'sync-loop',
  key: `chat:${chatId}`,
  userId,
  payload: { chatId },
  startupTimeoutMs: 10_000,
  heartbeatTimeoutMs: 15_000,
  replaceExisting: true,
})

const unsubLifecycle = spindle.frontendProcesses.onLifecycle((event) => {
  if (event.processId !== process.processId) return

  if (event.state === 'timed_out') {
    spindle.log.warn(`Frontend process timed out: ${event.kind}`)
  }

  if (event.state === 'failed') {
    spindle.log.error(event.error ?? 'Frontend process failed')
  }
})

const unsubMessages = spindle.frontendProcesses.onMessage((event) => {
  if (event.processId !== process.processId) return

  if ((event.payload as any)?.type === 'tick') {
    spindle.log.info(`Tick from ${event.userId}`)
  }
})

process.send({ type: 'set_interval', ms: 2000 })

// Later
await process.stop({ reason: 'chat_changed' })
unsubLifecycle()
unsubMessages()
```

### Methods

#### spindle.frontendProcesses.spawn(options)

Spawn a frontend process and wait for the frontend handler to call `process.ready()`.

If the frontend never acknowledges readiness before `startupTimeoutMs`, the spawn rejects and the process transitions to `timed_out`.

```
const process = await spindle.frontendProcesses.spawn({
  kind: 'presence-loop',
  userId,
  payload: { chatId: 'abc' },
})
```

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| kind | string | required | Frontend handler key registered with ctx.processes.register(kind, handler) |
| key | string | — | Optional stable dedupe key |
| payload | unknown | — | Arbitrary spawn payload delivered to the frontend handler |
| metadata | Record<string, unknown> | — | Host-tracked metadata snapshot |
| userId | string | installer for user-scoped extensions | Required for operator-scoped extensions |
| startupTimeoutMs | number | 15000 | Time budget for process.ready() |
| heartbeatTimeoutMs | number | 15000 | Max allowed gap between heartbeats after ready |
| replaceExisting | boolean | false | Replace an existing process with the same kind + key for the target user |

The returned handle exposes:

| Property / Method | Returns | Description |
| --- | --- | --- |
| processId | string | Host-assigned process ID |
| kind | string | Spawned frontend kind |
| key | string? | Optional stable key |
| info | FrontendProcessInfoDTO | Snapshot returned at spawn time |
| send(payload) | void | Send a process-scoped message to the frontend instance |
| stop(options?) | Promise<void> | Request graceful termination |
| refresh() | Promise<FrontendProcessInfoDTO \\| null> | Fetch the latest snapshot |

#### spindle.frontendProcesses.list(filter?)

List tracked frontend processes for this extension.

```
const running = await spindle.frontendProcesses.list({
  userId,
  kind: 'sync-loop',
  state: 'running',
})
```

#### spindle.frontendProcesses.get(processId)

Fetch one process by ID.

```
const info = await spindle.frontendProcesses.get(processId)
if (info?.state === 'running') {
  spindle.log.info(`Heartbeat at ${info.lastHeartbeatAt}`)
}
```

#### spindle.frontendProcesses.send(processId, payload, userId?)

Send a process-scoped message directly to a running frontend process.

```
spindle.frontendProcesses.send(processId, {
  type: 'config_update',
  config: { mode: 'fast' }
});
```

#### spindle.frontendProcesses.stop(processId, options?)

Request graceful termination for a process.

```
await spindle.frontendProcesses.stop(processId, {
  userId,
  reason: 'panel_closed',
})
```

#### spindle.frontendProcesses.onLifecycle(handler)

Receive lifecycle transitions for every tracked frontend process owned by the extension.

```
const unsub = spindle.frontendProcesses.onLifecycle((event) => {
  spindle.log.info(`${event.kind} -> ${event.state}`)
})
```

Lifecycle states:

- `starting`
- `running`
- `stopping`
- `stopped`
- `completed`
- `failed`
- `timed_out`

Common exit reasons:

- `completed`
- `failed`
- `stopped`
- `timed_out`
- `frontend_unloaded`
- `backend_unloaded`
- `replaced`

#### spindle.frontendProcesses.onMessage(handler)

Receive process-scoped messages sent from the frontend side.

```
const unsub = spindle.frontendProcesses.onMessage((event) => {
  if (event.processId !== processId) return
  spindle.log.info(JSON.stringify(event.payload))
})
```

### Multi-User Behavior

- **User-scoped extensions** always target their installer.
- **Operator-scoped extensions** must pass `userId` when spawning user-specific processes.
- `replaceExisting` is scoped by `userId + kind + key`.

### Watchdog Model

`spawn()` waits for the frontend to call `process.ready()`.

After that, the host expects periodic `process.heartbeat()` calls if `heartbeatTimeoutMs` is greater than `0`.

If the frontend:

- never becomes ready, the process times out during startup
- stops heartbeating, the process transitions to `timed_out`
- unloads because the extension frontend is torn down, the process transitions to `frontend_unloaded`

### Recommended Pattern

Use ordinary backend/frontend messaging for stateless UI requests, and use frontend processes for stateful loops.

Typical split:

- `spindle.sendToFrontend()` / `ctx.sendToBackend()` for one-shot messages
- `spindle.frontendProcesses.spawn()` for supervised, user-scoped long-running work

### Related Docs

- [Frontend Process Lifecycle](https://docs.lumiverse.chat/frontend-api/processes/)
- [Frontend Communication](https://docs.lumiverse.chat/backend-api/frontend-communication/)
- [Frontend-to-Backend Communication](https://docs.lumiverse.chat/frontend-api/backend-communication/)

---

# 49. Backend Process Lifecycle

Source: https://docs.lumiverse.chat/backend-api/backend-processes/

Description: Build extensions for Lumiverse using Spindle

## Backend Process Lifecycle

Spawn and supervise isolated backend subprocesses from your main backend runtime.

This is the backend-to-backend counterpart to [Frontend Process Lifecycle](https://docs.lumiverse.chat/backend-api/frontend-processes/): the host owns the child lifecycle, the child acknowledges startup, emits heartbeats, and exchanges process-scoped messages with its parent backend runtime.

No permission is required. This is a free-tier API.

### When To Use This

Use `spindle.backendProcesses` when one slice of backend logic should run outside the main extension runtime because it is:

- long-lived rather than one-shot
- potentially blocking or risky
- observable from the parent backend runtime
- restartable or replaceable
- protected by a startup or heartbeat watchdog

Examples:

- watchdog-monitored parsers or transforms
- risky loops that could wedge a worker-thread runtime
- isolated background controllers with explicit stop behavior
- backend-side supervisors that should be killable without unloading the whole extension

For normal backend logic, keep using your main `backend.ts`. For frontend work, use [Frontend Process Lifecycle](https://docs.lumiverse.chat/backend-api/frontend-processes/).

### Important Constraints

- `entry` must point at a built JavaScript file under `dist/`
- the child entry must export either a default function or a named `run` function
- the child entry does **not** receive the full `spindle` API
- child and parent communicate only through process-scoped messaging

That narrower surface is intentional: it keeps the isolation boundary small and lets the host terminate a wedged child without having to proxy the entire backend API through a second runtime.

### Quick Start

```
const process = await spindle.backendProcesses.spawn({
  entry: 'dist/backend-processes/watchdog.js',
  kind: 'watchdog',
  key: `chat:${chatId}`,
  userId,
  payload: { chatId },
  startupTimeoutMs: 10_000,
  heartbeatTimeoutMs: 15_000,
  replaceExisting: true,
})

const unsubLifecycle = spindle.backendProcesses.onLifecycle((event) => {
  if (event.processId !== process.processId) return

  if (event.state === 'timed_out') {
    spindle.log.warn(`Backend process timed out: ${event.kind}`)
  }

  if (event.state === 'failed') {
    spindle.log.error(event.error ?? 'Backend process failed')
  }
})

const unsubMessages = spindle.backendProcesses.onMessage((event) => {
  if (event.processId !== process.processId) return

  spindle.log.info(JSON.stringify(event.payload))
})

process.send({ type: 'start' })

// Later
await process.stop({ reason: 'chat_changed' })
unsubLifecycle()
unsubMessages()
```

### Child Entry Shape

The child entry receives a `process` context object:

```
export default function (process) {
  process.ready()

  const timer = setInterval(() => {
    process.heartbeat()
    process.send({ type: 'tick', at: Date.now() })
  }, 1000)

  const unsubStop = process.onStop(() => {
    clearInterval(timer)
    process.complete()
  })

  return () => {
    unsubStop()
    clearInterval(timer)
  }
}
```

The context exposes:

| Method / Property | Returns | Description |
| --- | --- | --- |
| processId | string | Host-assigned process ID |
| entry | string | Spawned built entry path |
| kind | string | Logical process kind |
| key | string? | Optional stable dedupe key |
| payload | unknown | Spawn payload from the parent runtime |
| metadata | Record<string, unknown>? | Host-tracked metadata snapshot |
| userId | string? | Target user for operator-scoped spawns |
| ready() | void | Acknowledge startup success |
| heartbeat() | void | Refresh the host-side watchdog |
| send(payload) | void | Send a process-scoped message to the parent runtime |
| onMessage(handler) | () => void | Receive process-scoped messages from the parent runtime |
| complete() | void | Mark the child as completed |
| fail(error) | void | Mark the child as failed |
| onStop(handler) | () => void | React to graceful stop requests from the parent |

### Methods

#### spindle.backendProcesses.spawn(options)

Spawn an isolated backend subprocess and wait for the child entry to call `process.ready()`.

If the child never acknowledges readiness before `startupTimeoutMs`, the spawn rejects and the process transitions to `timed_out`.

```
const process = await spindle.backendProcesses.spawn({
  entry: 'dist/backend-processes/indexer.js',
  kind: 'indexer',
  userId,
  payload: { databankId: 'abc' },
})
```

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| entry | string | required | Built child entry under dist/ |
| kind | string | entry | Logical label used for filtering and dedupe |
| key | string | — | Optional stable dedupe key |
| payload | unknown | — | Arbitrary spawn payload delivered to the child entry |
| metadata | Record<string, unknown> | — | Host-tracked metadata snapshot |
| userId | string | installer for user-scoped extensions | Required for operator-scoped extensions |
| startupTimeoutMs | number | 15000 | Time budget for process.ready() |
| heartbeatTimeoutMs | number | 15000 | Max allowed gap between heartbeats after ready |
| replaceExisting | boolean | false | Replace an existing process with the same kind + key for the target user |

The returned handle exposes:

| Property / Method | Returns | Description |
| --- | --- | --- |
| processId | string | Host-assigned process ID |
| entry | string | Spawned built entry path |
| kind | string | Logical process kind |
| key | string? | Optional stable key |
| info | BackendProcessInfoDTO | Snapshot returned at spawn time |
| send(payload) | void | Send a process-scoped message to the child subprocess |
| stop(options?) | Promise<void> | Request graceful termination |
| refresh() | Promise<BackendProcessInfoDTO \\| null> | Fetch the latest snapshot |

#### spindle.backendProcesses.list(filter?)

List tracked backend subprocesses for this extension.

```
const running = await spindle.backendProcesses.list({
  userId,
  kind: 'indexer',
  state: 'running',
})
```

#### spindle.backendProcesses.get(processId)

Fetch one process by ID.

```
const info = await spindle.backendProcesses.get(processId)
if (info?.state === 'running') {
  spindle.log.info(`Heartbeat at ${info.lastHeartbeatAt}`)
}
```

#### spindle.backendProcesses.send(processId, payload, userId?)

Send a process-scoped message directly to a running backend subprocess.

```
spindle.backendProcesses.send(processId, {
  type: 'config_update',
  config: { mode: 'fast' }
});
```

#### spindle.backendProcesses.stop(processId, options?)

Request graceful termination for a process.

```
await spindle.backendProcesses.stop(processId, {
  userId,
  reason: 'panel_closed',
})
```

#### spindle.backendProcesses.onLifecycle(handler)

Receive lifecycle transitions for every tracked backend subprocess owned by the extension.

```
const unsub = spindle.backendProcesses.onLifecycle((event) => {
  spindle.log.info(`${event.kind} -> ${event.state}`)
})
```

Lifecycle states:

- `starting`
- `running`
- `stopping`
- `stopped`
- `completed`
- `failed`
- `timed_out`

Common exit reasons:

- `completed`
- `failed`
- `stopped`
- `timed_out`
- `backend_unloaded`
- `replaced`

#### spindle.backendProcesses.onMessage(handler)

Receive process-scoped messages sent from the child subprocess.

```
const unsub = spindle.backendProcesses.onMessage((event) => {
  if (event.processId !== processId) return
  spindle.log.info(JSON.stringify(event.payload))
})
```

### Multi-User Behavior

- **User-scoped extensions** always target their installer.
- **Operator-scoped extensions** must pass `userId` when spawning user-specific backend processes.
- `replaceExisting` is scoped by `userId + kind + key`.

### Watchdog Model

`spawn()` waits for the child entry to call `process.ready()`.

After that, the host expects periodic `process.heartbeat()` calls if `heartbeatTimeoutMs` is greater than `0`.

If the child:

- never becomes ready, the process times out during startup
- stops heartbeating, the host terminates it and marks it `timed_out`
- exits unexpectedly, the process transitions to `failed`

This is the key distinction from ordinary in-process backend code: the host can still fire watchdog timers and kill the child even if the child has blocked its own event loop.

### Recommended Pattern

Use your main backend runtime for normal `spindle.*` work, and move only narrowly risky or long-running loops into `spindle.backendProcesses` child entries.

Typical split:

- `backend.ts` for events, storage, Lumiverse API calls, and orchestration
- `spindle.backendProcesses.spawn()` for watchdog-supervised child work that must remain killable

### Related Docs

- [Runtime Modes](https://docs.lumiverse.chat/getting-started/runtime/)
- [Frontend Process Lifecycle](https://docs.lumiverse.chat/backend-api/frontend-processes/)
- [Backend Communication](https://docs.lumiverse.chat/frontend-api/backend-communication/)
- [Backend Process Watchdog](https://docs.lumiverse.chat/examples/backend-process-watchdog/)

---

# 50. Command Palette Commands

Source: https://docs.lumiverse.chat/backend-api/commands/

Description: Build extensions for Lumiverse using Spindle

## Command Palette Commands

Register custom commands that appear in the Lumiverse command palette (Cmd/Ctrl+K). When users search and select your command, the extension receives the invocation with full UI context.

No permission is required. This is a free-tier API.

### Quick Start

```
// Register commands
spindle.commands.register([
  {
    id: 'summarize-chat',
    label: 'Summarize Chat',
    description: 'Generate a summary of the current conversation',
    keywords: ['summary', 'recap', 'tldr'],
    scope: 'chat',
  },
  {
    id: 'export-notes',
    label: 'Export Notes',
    description: 'Export conversation notes as markdown',
    keywords: ['export', 'download', 'markdown', 'notes'],
    scope: 'chat-idle',
  },
])

// Handle invocations
spindle.commands.onInvoked((commandId, context) => {
  switch (commandId) {
    case 'summarize-chat':
      summarizeChat(context.chatId)
      break
    case 'export-notes':
      exportNotes(context.chatId)
      break
  }
})
```

### Methods

#### spindle.commands.register(commands)

Register (or replace) all command palette entries for this extension. Each call **replaces the full set** — pass the complete list of commands you want visible.

```
spindle.commands.register([
  {
    id: 'my-command',
    label: 'Do Something',
    description: 'Performs a useful action',
    keywords: ['do', 'action'],
    scope: 'global',
  },
])
```

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| id | string | Yes | Unique identifier within your extension (max 100 chars) |
| label | string | Yes | Display name shown in the palette (max 80 chars) |
| description | string | No | Help text shown below the label (max 200 chars) |
| keywords | string[] | No | Search keywords for fuzzy matching (max 10, 30 chars each) |
| scope | string | No | Visibility restriction (default: 'global') |

**Limits:** Maximum **20 commands per extension**. Excess commands are silently truncated.

#### spindle.commands.unregister(commandIds?)

Remove specific commands by ID, or all commands if no IDs are given.

```
// Remove specific commands
spindle.commands.unregister(['export-notes'])

// Remove all commands
spindle.commands.unregister()
```

#### spindle.commands.onInvoked(handler)

Register a handler called when the user selects one of your commands. Returns an unsubscribe function.

```
const unsub = spindle.commands.onInvoked((commandId, context) => {
  // commandId: the `id` from your registration
  // context: snapshot of the frontend's current state
})

// Later, stop listening:
unsub()
```

**Context object:**

| Field | Type | Description |
| --- | --- | --- |
| route | string | Current URL path (e.g. "/chat/abc-123", "/") |
| chatId | string? | Active chat ID, if in a chat view |
| characterId | string? | Active character ID, if available |
| isGroupChat | boolean? | Whether the active chat is a group chat |

### Scopes

Scopes control when a command is visible in the palette, based on the user's current page:

| Scope | Visible When |
| --- | --- |
| 'global' | Always (default) |
| 'chat' | User is viewing any chat |
| 'chat-idle' | User is in a chat and not currently streaming |
| 'landing' | User is on the home page |
| 'character' | User is on a character page |

If `scope` is omitted, the command defaults to `'global'`.

### Contextual Commands

Commands are designed to be **contextual**. You can re-register with different sets of commands based on the current state of the app. Subscribe to Lumiverse events and call `register()` again whenever your command set should change:

```
// Start with a base set
spindle.commands.register([
  { id: 'configure', label: 'Configure Extension', description: 'Open settings', scope: 'global' },
])

// Add chat-specific commands when a chat becomes active
spindle.on('CHAT_CHANGED', (payload) => {
  const baseCommands = [
    { id: 'configure', label: 'Configure Extension', description: 'Open settings', scope: 'global' },
  ]

  if (payload?.chatId) {
    baseCommands.push({
      id: 'analyze-chat',
      label: 'Analyze Conversation',
      description: 'Run sentiment analysis on the current chat',
      scope: 'chat',
    })
  }

  spindle.commands.register(baseCommands)
})
```

### Presentation

Extension commands appear in the **Extensions** group in the command palette, alongside any drawer tabs your extension registers. They are searchable by label, description, keywords, and your extension name.

Your extension name (from `spindle.json`) is automatically included as a search keyword — users can always find your commands by searching for your extension name.

### Example: Translation Extension

```
const LANGUAGES = ['Spanish', 'French', 'Japanese', 'German']

// Register a translate command for each language
spindle.commands.register(
  LANGUAGES.map((lang) => ({
    id: `translate-${lang.toLowerCase()}`,
    label: `Translate to ${lang}`,
    description: `Translate the last message to ${lang}`,
    keywords: ['translate', 'language', lang.toLowerCase()],
    scope: 'chat-idle',
  }))
)

spindle.commands.onInvoked(async (commandId, context) => {
  const lang = commandId.replace('translate-', '')
  if (!context.chatId) return

  const messages = await spindle.chat.getMessages(context.chatId)
  const lastMessage = messages[messages.length - 1]
  if (!lastMessage) return

  const result = await spindle.generate.quiet({
    type: 'quiet',
    messages: [
      { role: 'system', content: `Translate the following text to ${lang}. Output only the translation.` },
      { role: 'user', content: lastMessage.content },
    ],
  })

  spindle.toast.success(`Translation complete`)
})
```

### Cleanup

Commands are automatically unregistered when your extension is unloaded or disabled. You don't need to clean up manually — but you can call `spindle.commands.unregister()` at any time to remove your commands proactively.

---

# 51. UI Automation

Source: https://docs.lumiverse.chat/backend-api/ui-automation/

Description: Build extensions for Lumiverse using Spindle

## UI Automation

Enumerate and drive Lumiverse's built-in navigation surfaces — drawer tabs, settings tabs, and the command palette — from your backend worker. Same primitives the Command Palette uses, but exposed to extensions so agents and onboarding flows can steer the user to the right surface.

No permission is required. This is a free-tier utility like [Toast Notifications](https://docs.lumiverse.chat/backend-api/toast/).

### Quick Start

```
// List what's available
const drawerTabs = await spindle.ui.getDrawerTabs({ userId })
const settingsTabs = await spindle.ui.getSettingsTabs({ userId })

// Take the user straight to a tab
await spindle.ui.openDrawerTab('connections', { userId })

// Open settings on a specific view
await spindle.ui.openSettings('webSearch', { userId })

// Surface the command palette
await spindle.ui.openCommandPalette({ userId })
```

### When to use

- **Onboarding flows** — an extension that needs an API key can open the **Connections** drawer for the user instead of telling them to find it.
- **AI agents** — a Lumia member can navigate the user to a setting it's about to ask them to change, or surface a relevant panel for context.
- **Custom command palettes** — pair `getDrawerTabs()` + `getSettingsTabs()` with [`spindle.modal.open()`](https://docs.lumiverse.chat/backend-api/modal/) to build your own searchable picker that targets the same surfaces.

For _adding_ command palette entries (rather than navigating to existing ones), see [Commands](https://docs.lumiverse.chat/backend-api/commands/).

### Methods

#### spindle.ui.getDrawerTabs(options?)

Read the drawer tabs visible to the resolved user. Returns built-in tabs and any extension-contributed tabs the user's frontend has registered.

```
const tabs = await spindle.ui.getDrawerTabs({ userId })
// [
//   { id: 'profile',     shortName: 'Profile', tabName: 'Profile', ..., source: 'builtin' },
//   { id: 'connections', shortName: 'Connect', tabName: 'Connections', ..., source: 'builtin' },
//   { id: 'my-ext-tab',  tabName: 'My Panel', ..., source: 'extension', extensionId: 'com.acme.tools' },
//   ...
// ]
```

| Field | Type | Description |
| --- | --- | --- |
| id | string | Stable id used by openDrawerTab(id) |
| shortName | string | Short label under the sidebar icon (max ~8 chars) |
| tabName | string | Full title shown in menus and the command palette |
| tabDescription | string | One-line description |
| keywords | string[] | Search keywords used by the command palette |
| source | 'builtin' \\| 'extension' | Origin of the tab |
| extensionId | string? | Set when source === 'extension' |

> **Extension tabs may lag**
>
> Extension drawer tabs are synced from the user's frontend over the WebSocket. While a fresh tab loads, the snapshot may briefly show only built-ins. Built-in tabs are always present.

#### spindle.ui.getSettingsTabs(options?)

Read the settings tabs visible to the resolved user. Restricted tabs (`role: 'admin'` or `'owner'`) are filtered to match the user's role.

```
const tabs = await spindle.ui.getSettingsTabs({ userId })
// [
//   { id: 'account',     tabName: 'Account Settings',  ... },
//   { id: 'display',     tabName: 'Display & Layout',  ... },
//   { id: 'webSearch',   tabName: 'Web Search',        ... },
//   { id: 'operator',    tabName: 'Operator Panel', role: 'owner', ... },  // owners only
//   ...
// ]
```

| Field | Type | Description |
| --- | --- | --- |
| id | string | Stable id used by openSettings(id) |
| shortName | string | Short label shown in the settings sidebar |
| tabName | string | Full title shown in the header and command palette |
| tabDescription | string | One-line description |
| keywords | string[] | Search keywords used by the command palette |
| role | 'admin' \\| 'owner'? | Present when the tab is role-gated |

#### spindle.ui.openDrawerTab(tabId, options?)

Open the drawer to a specific tab. The id is forwarded verbatim, so extension-contributed tab ids (anything reported by `getDrawerTabs()`) work just as well as built-ins.

```
await spindle.ui.openDrawerTab('lorebook', { userId })
```

If the drawer is already open it just switches tabs. Resolves once the navigation event is dispatched — the frontend applies it asynchronously.

#### spindle.ui.closeDrawer(options?)

Close the drawer if it is currently open.

```
await spindle.ui.closeDrawer({ userId })
```

#### spindle.ui.openSettings(viewId?, options?)

Open the settings modal and switch to the specified tab in a single step.

```
// Land on the Connections settings tab
await spindle.ui.openSettings('webSearch', { userId })

// Open settings (falls back to the 'display' tab when no view id is supplied)
await spindle.ui.openSettings(undefined, { userId })
```

If you pass an unknown id, the frontend still flips the modal open with that id as the active view; the picker will simply not match a known tab.

#### spindle.ui.closeSettings(options?)

Close the settings modal if it is currently open.

```
await spindle.ui.closeSettings({ userId })
```

#### spindle.ui.openCommandPalette(options?) / spindle.ui.closeCommandPalette(options?)

Show or hide the command palette overlay (the same surface as Cmd/Ctrl+K).

```
await spindle.ui.openCommandPalette({ userId })
```

### User scoping

`options.userId` follows the standard Spindle scoping rules — same as [Toast Notifications](https://docs.lumiverse.chat/backend-api/toast/) and [Modal](https://docs.lumiverse.chat/backend-api/modal/):

- **User-scoped extensions:** `userId` is inferred from the installer and the option is ignored.
- **Operator-scoped extensions:** pass the `userId` from the event/handler that triggered the navigation (e.g. the `userId` argument on an `onFrontendMessage` callback). Omitting `userId` on an operator-scoped extension is allowed but broadcasts navigation events to **every connected user**, which is rarely what you want.

For `getDrawerTabs()` / `getSettingsTabs()`, omitting `userId` returns:

- Drawer tabs: built-ins only (no per-user extension tab data is loaded).
- Settings tabs: every tab including role-gated entries, since role gating cannot be applied without a user.

### Patterns

#### Onboarding nudge

```
spindle.on('CHAT_CHANGED', async (_, userId) => {
  const connections = await spindle.connections.list(userId)
  if (connections.length === 0) {
    spindle.toast.info('No API connection configured yet — opening Connections.', { userId })
    await spindle.ui.openDrawerTab('connections', { userId })
  }
})
```

#### Build a custom picker

```
const tabs = await spindle.ui.getDrawerTabs({ userId })

const { dismissedBy, openRequestId } = await spindle.modal.open({
  title: 'Jump to…',
  items: tabs.map((t) => ({
    type: 'key_value',
    label: t.tabName,
    value: t.tabDescription,
  })),
  userId,
})

if (dismissedBy === 'user') {
  // (Real implementations would render selectable buttons via a custom widget.)
}
```

#### Agent-driven setting walkthrough

```
async function walkUserTo(viewId: string, userId: string, hint: string) {
  spindle.toast.info(hint, { userId, duration: 8_000 })
  await spindle.ui.openSettings(viewId, { userId })
}

await walkUserTo(
  'webSearch',
  userId,
  'Set your SearXNG URL here, then re-run the council tool.',
)
```

### Behavior notes

- Navigation calls are **fire-and-forget** from the frontend's perspective. The returned promise resolves once the host has dispatched the event, not when the UI animation completes.
- Unknown `tabId` / `viewId` values won't throw. The drawer/settings modal still toggles open and the unknown id sits as the active view — useful while iterating, but worth guarding against in production code.
- Navigation events are scoped through the WebSocket bus, so an open palette / drawer / settings modal on **another** device for the same user will also react.
- There is no rate limit on navigation calls, but stacking many opens in quick succession will simply land the user on whatever tab the last call requested.

---

# 52. Version

Source: https://docs.lumiverse.chat/backend-api/version/

Description: Build extensions for Lumiverse using Spindle

## Version

Read the semantic versions of the running Lumiverse backend server and shipped frontend bundle. Useful for feature gating, compatibility checks, diagnostics, and telemetry.

No permission is required. This is a free-tier API.

### Usage

```
const backend = await spindle.version.getBackend()
const frontend = await spindle.version.getFrontend()

spindle.log.info(`Running against Lumiverse backend ${backend} / frontend ${frontend}`)
```

### Methods

#### spindle.version.getBackend()

Returns the `version` field from the backend server's `package.json`.

**Returns:** `Promise<string>` — a semantic version string (e.g. `"0.8.8"`).

#### spindle.version.getFrontend()

Returns the `version` field from the frontend bundle's `package.json`.

**Returns:** `Promise<string>` — a semantic version string (e.g. `"0.8.8"`).

### How It Works

The host reads each version from its `package.json` on the first call and caches the result for the lifetime of the process. Subsequent calls are effectively free — no disk I/O, no JSON parsing.

The backend and frontend are versioned independently. During normal releases they track the same number, but a staging backend may temporarily run ahead of the deployed frontend (or vice versa). Always compare both if you need to know whether a given capability is available end-to-end.

### Example: Feature Gate Against a Minimum Version

```
function gte(version: string, minimum: string): boolean {
  const a = version.split('.').map(Number)
  const b = minimum.split('.').map(Number)
  for (let i = 0; i < 3; i++) {
    if ((a[i] ?? 0) > (b[i] ?? 0)) return true
    if ((a[i] ?? 0) < (b[i] ?? 0)) return false
  }
  return true
}

const backend = await spindle.version.getBackend()

if (gte(backend, '0.8.8')) {
  registerModernFeature()
} else {
  spindle.log.warn(`Backend ${backend} is below the 0.8.8 minimum — skipping feature`)
}
```

### Example: Attach Versions to Telemetry

```
const [backend, frontend] = await Promise.all([
  spindle.version.getBackend(),
  spindle.version.getFrontend(),
])

await spindle.events.track('extension_started', {
  backendVersion: backend,
  frontendVersion: frontend,
})
```

> **Note**
>
> The returned strings are whatever is in the corresponding `package.json` — don't assume any particular format beyond the `MAJOR.MINOR.PATCH` convention Lumiverse follows today. Parse defensively if you need numeric comparisons.

---

# 53. DOM Helper

Source: https://docs.lumiverse.chat/frontend-api/dom-helper/

Description: Build extensions for Lumiverse using Spindle

## DOM Helper

Frontend modules run in the browser and can render UI in two ways:

- direct host DOM rendering through `ctx.dom.*` and `ctx.ui.*` roots
- isolated iframe rendering through `ctx.dom.createSandboxFrame(...)` or `ctx.messages.renderWidget(...)`

Use the direct host DOM path for ordinary extension UI. Use sandbox frames when you need scriptable HTML that should run in its own isolated document.

### ctx.dom.inject(target, html, position?)

Inject sanitized HTML into the host document.

```
const card = ctx.dom.inject(
  '[data-spindle-mount="sidebar"]',
  `
    <section class="demo-card">
      <h2>My Panel</h2>
      <p>Rendered directly into the host DOM.</p>
    </section>
  `,
)
```

Injected HTML is sanitized with DOMPurify before insertion.

### ctx.dom.addStyle(css)

Add a `<style>` element to the host document. Returns a removal function.

```
const removeStyle = ctx.dom.addStyle(`
  .demo-card {
    color: var(--lumiverse-text);
    padding: 12px;
  }
`)

removeStyle()
```

For direct host DOM rendering, this is usually the simplest way to style your injected UI.

### ctx.dom.createElement(tag, attrs?)

Create an element in the host document.

```
const button = ctx.dom.createElement('button', { type: 'button' })
button.textContent = 'Click me'
```

Raw `iframe`, `frame`, `object`, and `embed` tags are blocked. Use `ctx.dom.createSandboxFrame(...)` when you need an isolated child document.

### ctx.dom.createSandboxFrame(options)

Create a host-managed sandboxed iframe for isolated scriptable content.

```
const frame = ctx.dom.createSandboxFrame({
  html: `
    <style>
      body { margin: 0; padding: 12px; color: white; background: #111; }
      button { padding: 8px 12px; }
    </style>
    <button id="ping">Ping host</button>
    <script>
      document.getElementById('ping').addEventListener('click', () => {
        window.spindleSandbox.postMessage({ type: 'ping' })
      })
    </script>
  `,
  minHeight: 48,
})

frame.onMessage((payload) => {
  console.log('frame message', payload)
})

someRoot.appendChild(frame.element)
```

Use this when the child content needs its own document, inline scripts, or stricter isolation than the normal host DOM path.

#### window.spindleSandbox API

Inside a sandbox frame, the host injects a minimal API on `window.spindleSandbox`:

| Method | Description |
| --- | --- |
| postMessage(payload) | Send a message to the host extension |
| onMessage(handler) | Listen for messages from the host extension |
| requestResize(height?) | Ask the host to resize the iframe |
| corsProxy(url, options?) | Fetch a URL through the extension's CORS proxy (requires cors_proxy permission) |
| fetchAudio(url, options?) | Fetch remote audio through the CORS proxy and return a sandbox-local blob URL |
| createAudio(url, options?) | Fetch remote audio through the CORS proxy and return a configured HTMLAudioElement handle |
| fetchFont(url, options?) | Fetch a remote web font through the CORS proxy and return a sandbox-local blob URL usable in @font-face src: url(...) |

```
// Inside the sandboxed iframe HTML
const bytes = await window.spindleSandbox.corsProxy('https://example.com/avatar.png')
// bytes is a Uint8Array containing the raw image data
const blob = new Blob([bytes], { type: 'image/png' })
const url = URL.createObjectURL(blob)
document.getElementById('avatar').src = url
```

`corsProxy`, `fetchAudio`, `createAudio`, and `fetchFont` are only available if the extension has the `cors_proxy` permission. They route requests through the backend worker's existing `spindle.cors()` path, so the same SSRF validation, timeouts, and response-size limits apply.

**Important:** the transparent proxy only serves approved **image**, **audio**, or **web font** content. The backend validates both the `Content-Type` header and file magic bytes before returning data. Other requests are rejected.

```
// Inside the sandboxed iframe HTML
const bgm = await window.spindleSandbox.createAudio('https://example.com/bgm.mp3', {
  controls: true,
  loop: true,
  volume: 0.6,
})
document.body.appendChild(bgm.element)
```

```
// Inside the sandboxed iframe HTML
const font = await window.spindleSandbox.fetchFont('https://fonts.gstatic.com/s/inter/v13/UcC73FwrK3iLTeHuS_fvQtMwCp50KnMa1pL7SUc.woff2')
const style = document.createElement('style')
style.textContent = `@font-face { font-family: 'Inter'; src: url("${font.url}") format("woff2"); } body { font-family: 'Inter', sans-serif; }`
document.head.appendChild(style)
```

### ctx.dom.query(selector) / ctx.dom.queryAll(selector)

Query inside the extension-owned host DOM.

```
const button = ctx.dom.query('button')
const items = ctx.dom.queryAll('[data-item]')
```

### ctx.dom.cleanup()

Remove DOM created by the helper.

```
ctx.dom.cleanup()
```

### Message Widgets

Use `ctx.messages.renderWidget(...)` to render interactive card UI inside a message-scoped sandbox frame.

```
const cleanup = ctx.messages.renderWidget(
  {
    messageId: payload.messageId,
    widgetId: 'my-card-widget',
    html: `
      <style>button { padding: 8px 12px; }</style>
      <button id="send">Send event</button>
      <script>
        document.getElementById('send').addEventListener('click', () => {
          window.spindleSandbox.postMessage({ type: 'clicked' })
        })
      </script>
    `,
  },
  (message) => {
    console.log('widget event', message)
  },
)

cleanup()
```

Message widgets use the isolated iframe path. They are host-created iframes with:

- `sandbox="allow-scripts"` only
- no `allow-same-origin`
- strict child CSP, including `connect-src 'none'`
- host-managed auto-resize
- a per-frame `window.spindleSandbox` message bridge
- optional `window.spindleSandbox.corsProxy()` when the `cors_proxy` permission is granted

### Lumiverse CSS Variables

Use these variables in widget HTML to match the current theme:

| Variable | Description |
| --- | --- |
| --lumiverse-text | Primary text color |
| --lumiverse-text-muted | Muted text color |
| --lumiverse-text-dim | Dim text color |
| --lumiverse-fill | Primary fill/background |
| --lumiverse-fill-subtle | Subtle fill/background |
| --lumiverse-border | Border color |
| --lumiverse-border-hover | Border hover color |
| --lumiverse-accent | Accent color |
| --lumiverse-accent-fg | Accent foreground color |
| --lumiverse-radius | Border radius |
| --lumiverse-transition-fast | Fast transition duration |

---

# 54. UI Events Helper

Source: https://docs.lumiverse.chat/frontend-api/ui-events-helper/

Description: Build extensions for Lumiverse using Spindle

## UI Events Helper

The `ctx.ui.events` object provides reactive subscriptions to Lumiverse UI state (keyboard, drawer, settings) and a generic DOM event delegation helper. This is particularly useful for tracking mobile keyboard dimensions and for binding interactions on extension-injected or mounted DOM elements without leaking global event listeners.

### Keyboard State

Access the virtual keyboard presence and safe-area inset (especially on iOS PWA or Android Chrome where the window resizing or visual viewport varies).

```
export interface SpindleUIKeyboardState {
  /** True when the host believes a virtual keyboard is currently visible. */
  visible: boolean;
  /** Safe bottom inset in CSS pixels that keeps content above the keyboard. */
  insetBottom: number;
  /** Current visual viewport width in CSS pixels. */
  viewportWidth: number;
  /** Current visual viewport height in CSS pixels. */
  viewportHeight: number;
}
```

```
export function setup(ctx: SpindleFrontendContext) {
  // Read synchronously
  const state = ctx.ui.events.getKeyboardState()

  // Subscribe to changes (returns an unsubscribe function)
  const unsub = ctx.ui.events.onKeyboardChange((newState) => {
    if (newState.visible) {
      console.log(`Keyboard opened. Safe inset bottom: ${newState.insetBottom}px`)
    }
  })
}
```

### Drawer State

Track when the side portrait drawer is opened, closed, or switched to a different tab.

```
export interface SpindleUIDrawerState {
  open: boolean;
  tabId: string | null;
}
```

```
export function setup(ctx: SpindleFrontendContext) {
  const unsub = ctx.ui.events.onDrawerChange(({ open, tabId }) => {
    if (open && tabId === 'my-extension-tab') {
      console.log('User opened my drawer tab!')
    }
  })
}
```

### Settings State

Track when the settings modal is opened, closed, or switched to a different view.

```
export interface SpindleUISettingsState {
  open: boolean;
  view: string;
}
```

```
export function setup(ctx: SpindleFrontendContext) {
  const unsub = ctx.ui.events.onSettingsChange(({ open, view }) => {
    if (open && view === 'my-extension-settings') {
      console.log('User opened my extension settings panel!')
    }
  })
}
```

### DOM Action Delegation

`bindActionHandlers` is a helper for binding generic interaction events (click, pointer down, etc.) onto extension-owned DOM, such as elements injected via `ctx.dom.inject()`, mounted via `ctx.ui.mount()`, or returned by `ctx.ui.showModal()`.

Instead of adding dozens of individual `.addEventListener()` calls, you can define a dictionary of action handlers. The helper binds a single delegating event listener to the root container and maps events back to your callbacks.

#### Usage

```
export function setup(ctx: SpindleFrontendContext) {
  // 1. Create your extension-owned DOM
  const root = ctx.ui.mount('sidebar')
  root.innerHTML = `
    <div id="btn-approve" class="btn">Approve</div>
    <div id="btn-reject" class="btn">Reject</div>
  `

  // 2. Bind action handlers
  // The dictionary keys map to the "id" attribute of descendants by default.
  const unbind = ctx.ui.events.bindActionHandlers(root, {
    'btn-approve': (detail) => {
      console.log('Approved!', detail.element, detail.originalEvent)
    },
    'btn-reject': () => {
      console.log('Rejected!')
    }
  })
}
```

#### Advanced Binding

You can override the matching attribute and listen to different pointer events.

```
const root = ctx.dom.inject('body', `
  <button data-action="swipe-left">Left</button>
  <button data-action="swipe-right">Right</button>
`)

const unbind = ctx.ui.events.bindActionHandlers(root, {
  'swipe-left': (detail) => { /* ... */ },
  'swipe-right': (detail) => { /* ... */ }
}, {
  attribute: 'data-action',
  events: ['pointerdown', 'pointerup']
})
```

_Note: The target root element must be owned by the calling extension (e.g. marked with `data-spindle-extension-root` internally). The helper will throw an error if you attempt to bind action listeners to system UI or another extension's DOM._

---

# 55. Frontend Events

Source: https://docs.lumiverse.chat/frontend-api/events/

Description: Build extensions for Lumiverse using Spindle

## Frontend Events

### ctx.events.on(event, handler)

Subscribe to Lumiverse WebSocket events in the browser.

```
const unsub = ctx.events.on('GENERATION_ENDED', (payload) => {
  const widget = ctx.dom.query('.my-widget')
  if (widget) {
    widget.textContent = `Last generation: ${payload.content?.slice(0, 50)}...`
  }
})

// Unsubscribe later
unsub()
```

Event names match the backend EventType enum values (e.g., `'GENERATION_STARTED'`, `'MESSAGE_SENT'`). See [Backend Events](https://docs.lumiverse.chat/backend-api/events/) for the full list.

### ctx.events.emit(event, payload)

Emit a custom event for inter-extension communication or to trigger built-in host actions.

```
ctx.events.emit('my_extension_data_ready', { items: [...] })
```

Custom events are dispatched as browser `CustomEvent`s with the name `spindle:{event}`.

### Built-in Events

The host app responds to the following events emitted by extensions:

| Event | Payload | Description |
| --- | --- | --- |
| open-settings | { view?: string } | Opens the Settings modal. Pass view to navigate to a specific tab (e.g. "extensions", "general"). Defaults to "extensions" if omitted. |

```
// Open the Settings modal to the Extensions tab
ctx.events.emit('open-settings', { view: 'extensions' })
```

This is useful when your extension has configurable options in the `settings_extensions` mount and you want to direct the user there from a context menu or button.

---

# 56. UI Placement API

Source: https://docs.lumiverse.chat/frontend-api/ui-placement/

Description: Build extensions for Lumiverse using Spindle

## UI Placement API

Beyond the basic `ctx.ui.mount()` for fixed mount points, extensions can request richer screen placements.

These placement APIs return normal host DOM roots. Render directly into those roots for ordinary extension UI.

If a placement needs an isolated child document with inline scripts, create and append a `ctx.dom.createSandboxFrame(...)` inside the returned root instead of replacing the placement path itself.

### Drawer Tabs (free — no permission needed)

Register a tab in the ViewportDrawer sidebar. Max 4 per extension, 8 global.

Drawer tabs are managed by Lumiverse's central tab registry. When you register a tab, it automatically appears in the sidebar **and** the command palette (`Ctrl+K`). The metadata you provide controls how the tab looks and how users find it.

```
const tab = ctx.ui.registerDrawerTab({
  id: 'stats',
  title: 'Character Stats',
  shortName: 'Stats',                        // sidebar icon label (max ~8 chars)
  description: 'View character performance metrics and trends',  // command palette subtitle
  keywords: ['analytics', 'metrics', 'data', 'charts'],         // fuzzy search terms
  headerTitle: 'Stats',                       // panel header (shorter than full title)
  iconSvg: '<svg>...</svg>',                  // 20x20 inline SVG
})

// Render into the tab's content area
const h2 = document.createElement('h2')
h2.textContent = 'Hello from my extension!'
tab.root.appendChild(h2)

// Update badge
tab.setBadge('3')

// Update the sidebar label at runtime
tab.setShortName('Stats!')

// Programmatically switch to this tab
tab.activate()

// Listen for activation
const unsub = tab.onActivate(() => {
  console.log('User switched to my tab')
})

// Cleanup
tab.destroy()
```

#### SpindleDrawerTabOptions

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| id | string | required | Unique identifier within your extension |
| title | string | required | Full display title. Shown in the panel header and command palette listing. |
| shortName | string | truncated title | Short label rendered beneath the sidebar icon. Keep to ~8 characters. Longer values are truncated with an ellipsis. |
| description | string | "Open {title} extension tab" | One-line description shown below the title in the command palette. |
| keywords | string[] | [] | Additional terms for command palette fuzzy search. Your extension name is always included automatically. |
| headerTitle | string | title | Title shown in the panel header navbar. Useful when the header should be shorter than the full command palette entry. |
| iconSvg | string | — | Inline SVG string for the tab icon. Rendered at 20x20. Sanitized via DOMPurify. |
| iconUrl | string | — | URL to an icon image (16x16 or 24x24). Mutually exclusive with iconSvg. |

#### SpindleDrawerTabHandle

| Method / Property | Returns | Description |
| --- | --- | --- |
| root | HTMLElement | The tab's content container. Render your UI into this element. |
| tabId | string | The scoped tab ID assigned by the host. |
| setTitle(title) | void | Update the full title (affects command palette and panel header). |
| setShortName(shortName) | void | Update the sidebar icon label. |
| setBadge(text) | void | Show a badge next to the tab icon. Pass null to clear. |
| activate() | void | Programmatically switch the drawer to this tab. |
| destroy() | void | Remove the tab and all event listeners. |
| onActivate(handler) | () => void | Register a callback fired when the user switches to this tab. Returns an unsubscribe function. |

#### Command Palette Integration

Every registered drawer tab is automatically available in the command palette. Users can open your tab by pressing `Ctrl+K` (or `Cmd+K`) and typing any of these:

- The tab `title` or `shortName`
- Any word from `description`
- Any entry in `keywords`
- Your extension's identifier

No extra code needed. The registry handles the wiring.

### Float Widgets (requires ui_panels)

Create a small draggable widget overlaying the UI. Max 2 per extension, 8 global.

```
const widget = ctx.ui.createFloatWidget({
  width: 48,
  height: 48,
  initialPosition: { x: 100, y: 100 },
  snapToEdge: true,
  tooltip: 'My Widget',
  chromeless: true,   // strip default chrome — extension owns all styling
})

// Render into the widget
widget.root.innerHTML = '<button>Click</button>'

// Move programmatically
widget.moveTo(200, 200)

// Read current position
const pos = widget.getPosition() // { x: number, y: number }

// Show/hide
widget.setVisible(false)
widget.setVisible(true)
console.log(widget.isVisible()) // false

// Listen for drag end
widget.onDragEnd((pos) => {
  console.log('Widget dropped at', pos.x, pos.y)
})

widget.destroy()
```

#### SpindleFloatWidgetOptions

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| width | number | — | Widget width in pixels |
| height | number | — | Widget height in pixels |
| initialPosition | { x, y } | — | Starting position in viewport coordinates |
| snapToEdge | boolean | — | Snap to the nearest screen edge after drag |
| tooltip | string | — | Hover tooltip text |
| chromeless | boolean | false | Strip the default container chrome (border, background, shadow, border-radius). The extension fully owns the visual presentation. |

### Dock Panels (requires ui_panels)

Create an always-visible panel fixed to a screen edge. Max 1 per edge per extension, 2 per edge global.

```
const panel = ctx.ui.requestDockPanel({
  edge: 'right',
  title: 'My Panel',
  size: 300,            // width in px (for left/right edges)
  minSize: 200,
  maxSize: 600,
  resizable: true,
  startCollapsed: false,
})

// Render into the panel
panel.root.innerHTML = '<div>Panel content</div>'

// Collapse / expand
panel.collapse()
panel.expand()
console.log(panel.isCollapsed())

// Listen for visibility changes
panel.onVisibilityChange((visible) => {
  console.log('Panel is now', visible ? 'visible' : 'collapsed')
})

panel.destroy()
```

On mobile, left/right dock panels become full-width bottom sheets.

### App Mounts (requires app_manipulation)

Mount an unrestricted portal into `document.body` that persists across route changes. Max 1 per extension, 4 global.

```
const mount = ctx.ui.mountApp({
  className: 'my-ext-overlay',
  position: 'end',     // 'start' | 'end' (body) | 'app-overlay'
})

// Full control over the mount
mount.root.innerHTML = '<div class="my-fullscreen-overlay">...</div>'

// Show/hide
mount.setVisible(false)

mount.destroy()
```

`'app-overlay'` mounts inside the app shell, layered below the sidebar drawer and modals. `position: fixed` children still anchor to the viewport, but app chrome covers the overlay through normal stacking instead of you hiding it manually.

### Input Bar Actions (free — no permission needed)

Register action buttons inside the **Extras** popover on the chat input bar. Extension actions are visually grouped under a teal-badged header with the extension name. Max 4 per extension, 12 global.

```
const action = ctx.ui.registerInputBarAction({
  id: 'quick-translate',        // unique within your extension
  label: 'Translate Last Reply',
  iconSvg: '<svg>...</svg>',    // optional 14x14 inline SVG
  // iconUrl: '/icon.png',      // alternative: URL to an icon image
  enabled: true,                // default true — disabled actions are hidden
})

// React to clicks
const unsub = action.onClick(() => {
  console.log('User clicked my action!')
})

// Update label dynamically
action.setLabel('Translate to Spanish')

// Temporarily disable (hides from popover)
action.setEnabled(false)
action.setEnabled(true)

// Remove click listener
unsub()

// Cleanup — removes the action from the popover entirely
action.destroy()
```

#### SpindleInputBarActionOptions

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| id | string | required | Unique identifier within your extension |
| label | string | required | Display label shown in the popover row |
| iconSvg | string | — | Inline SVG string (sanitized via DOMPurify). Rendered at 14x14. |
| iconUrl | string | — | URL to an icon image. Takes precedence over iconSvg if both are set. |
| enabled | boolean | true | When false, the action is hidden from the popover. |

#### SpindleInputBarActionHandle

| Method | Returns | Description |
| --- | --- | --- |
| actionId | string | The scoped ID assigned to this action |
| setLabel(label) | void | Update the display label |
| setEnabled(enabled) | void | Show/hide the action in the popover |
| onClick(handler) | () => void | Register a click handler. Returns an unsubscribe function. Multiple handlers are supported. |
| destroy() | void | Remove the action and all handlers |

Clicking an extension action in the Extras popover fires all registered `onClick` handlers and automatically closes the popover.

### Context Menu (free — no permission needed)

Show a themed context menu at any screen position and wait for the user's selection. The menu is rendered by Lumiverse using the system theme — it automatically matches the user's accent color, glass mode, and dark/light preference. On mobile, pair this with a long-press gesture to replace right-click.

```
const { selectedKey } = await ctx.ui.showContextMenu({
  position: { x: event.clientX, y: event.clientY },
  items: [
    { key: 'small', label: 'Small', active: currentSize === 'small' },
    { key: 'medium', label: 'Medium', active: currentSize === 'medium' },
    { key: 'large', label: 'Large', active: currentSize === 'large' },
    { key: 'div', label: '', type: 'divider' },
    { key: 'reset', label: 'Reset Position' },
    { key: 'delete', label: 'Delete Widget', danger: true },
  ],
})

if (selectedKey === 'small') {
  // handle selection
} else if (selectedKey === null) {
  // user dismissed the menu without selecting
}
```

The method returns a Promise that resolves when the user selects an item or dismisses the menu.

#### SpindleContextMenuOptions

| Field | Type | Description |
| --- | --- | --- |
| position | { x: number, y: number } | Screen coordinates to anchor the menu |
| items | SpindleContextMenuItemDef[] | Menu entries (see below) |

#### SpindleContextMenuItemDef

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| key | string | required | Unique key returned when this item is selected |
| label | string | required | Display text (ignored for dividers) |
| type | 'item' \\| 'divider' | 'item' | Set to 'divider' for a visual separator |
| disabled | boolean | false | Greyed out and not clickable |
| danger | boolean | false | Rendered in red/danger style |
| active | boolean | false | Highlighted to indicate current selection |

#### SpindleContextMenuResult

| Field | Type | Description |
| --- | --- | --- |
| selectedKey | string \\| null | The key of the chosen item, or null if the menu was dismissed |

#### Mobile Support

The context menu is triggered by `contextmenu` events (right-click on desktop), but mobile browsers don't reliably fire this event. To support mobile users, add a long-press (touch-and-hold) gesture:

```
let longPressTimer: ReturnType<typeof setTimeout> | null = null
let longPressFired = false
let longPressStart = { x: 0, y: 0 }

element.addEventListener('touchstart', (e) => {
  longPressFired = false
  const touch = e.touches[0]
  longPressStart = { x: touch.clientX, y: touch.clientY }
  longPressTimer = setTimeout(() => {
    longPressFired = true
    navigator.vibrate?.(50) // haptic feedback
    showContextMenu(touch.clientX, touch.clientY)
  }, 500)
}, { passive: true })

element.addEventListener('touchmove', (e) => {
  if (!longPressTimer) return
  const touch = e.touches[0]
  const dx = Math.abs(touch.clientX - longPressStart.x)
  const dy = Math.abs(touch.clientY - longPressStart.y)
  if (dx > 10 || dy > 10) {
    clearTimeout(longPressTimer)
    longPressTimer = null
  }
}, { passive: true })

element.addEventListener('touchend', (e) => {
  if (longPressTimer) { clearTimeout(longPressTimer); longPressTimer = null }
  if (longPressFired) { e.preventDefault(); longPressFired = false }
})
```

> **Why use the system context menu?**
>
> - **Themed automatically** — matches the user's accent color, glass blur, dark/light mode
> - **Viewport-clamped** — the menu repositions itself to stay on screen
> - **Keyboard accessible** — dismisses on Escape
> - **Consistent UX** — users get the same look and feel across all extensions
> - **No CSS to maintain** — no need to ship your own menu styles

### Modal (free — no permission needed)

Open a system-themed modal overlay. Lumiverse renders the chrome — backdrop, header with title and close button, animations, Escape key handling — and the extension fully owns the body content via the returned handle's `root` element.

Modals automatically inherit the user's theme, accent color, glass mode, and dark/light preference. No CSS is required from the extension for the modal chrome itself.

```
const modal = ctx.ui.showModal({
  title: 'Nudge History',
})

// Build content into the modal body
const list = document.createElement('ul')
list.innerHTML = '<li>First nudge</li><li>Second nudge</li>'
modal.root.appendChild(list)

// Update title dynamically
modal.setTitle('Nudge History (2 items)')

// Listen for dismissal
modal.onDismiss(() => {
  console.log('Modal was closed')
})

// Close programmatically
modal.dismiss()
```

#### SpindleModalOptions

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| title | string | required | Title displayed in the modal header |
| width | number | 420 | Width in pixels. Clamped to viewport. |
| maxHeight | number | 520 | Maximum height in pixels. Clamped to viewport. |
| persistent | boolean | false | When true, clicking the backdrop does not dismiss the modal. The user must use the close button or the extension must call dismiss(). |

#### SpindleModalHandle

| Method / Property | Returns | Description |
| --- | --- | --- |
| root | HTMLElement | The body container element. The extension fully owns this element's contents. |
| modalId | string | Unique modal ID assigned by the host |
| dismiss() | void | Programmatically close the modal |
| setTitle(title) | void | Update the header title |
| onDismiss(handler) | () => void | Register a callback invoked when the modal is dismissed (by the user, by dismiss(), or by extension cleanup). Returns an unsubscribe function. |

#### Stack Limit

Extensions may have at most **2 stacked modals** open simultaneously — for example, one primary modal and one nested text editor or confirmation prompt. Attempting to open a third modal throws an error.

This limit is enforced per extension. Different extensions can each have their own modals open independently.

#### Backend-Initiated Modals

Backend extensions can also open modals via `spindle.modal.open()`. Since the backend can't inject DOM, it provides structured content items that the host renders into the modal body. See [Modal](https://docs.lumiverse.chat/backend-api/modal/) in the Backend API docs.

#### Example: History Viewer

```
// Fetch data from backend, then present in a modal
ctx.onBackendMessage((payload: any) => {
  if (payload.type === 'history_loaded') {
    const modal = ctx.ui.showModal({ title: 'Recent Activity' })

    if (payload.entries.length === 0) {
      modal.root.innerHTML = '<p style="text-align:center;color:var(--lumiverse-text-dim)">No activity yet.</p>'
      return
    }

    for (const entry of payload.entries) {
      const card = document.createElement('div')
      card.style.cssText = `
        padding: 10px 12px;
        margin-bottom: 8px;
        background: var(--lumiverse-fill-subtle);
        border: 1px solid var(--lumiverse-border);
        border-radius: var(--lumiverse-radius);
      `
      card.innerHTML = `
        <div style="font-size:12.5px;color:var(--lumiverse-text)">${entry.text}</div>
        <div style="margin-top:6px;font-size:11px;color:var(--lumiverse-text-dim)">${entry.time}</div>
      `
      modal.root.appendChild(card)
    }
  }
})
```

> **When to use a modal vs. a drawer tab**
>
> - **Modal** — transient content the user views and dismisses: history, previews, confirmations, detail views. The user's attention is focused on the modal content.
> - **Drawer tab** — persistent UI the user returns to repeatedly: configuration panels, dashboards, settings. The tab stays available in the sidebar.

### Confirmation Modal (free — no permission needed)

Show a system-themed confirmation dialog and wait for the user's response. The host renders a modal with a message, a variant-colored confirm button, and a cancel button. Useful for gating destructive actions, confirming settings changes, or requiring explicit user consent.

```
const { confirmed } = await ctx.ui.showConfirm({
  title: 'Delete History',
  message: 'This will permanently erase all nudge history for this character. This action cannot be undone.',
  variant: 'danger',
  confirmLabel: 'Delete',
})

if (confirmed) {
  ctx.sendToBackend({ type: 'delete_history', characterId })
}
```

The method returns a Promise that resolves when the user clicks confirm, clicks cancel, or dismisses the modal. Counts toward the **2 stacked modals** limit per extension.

#### Variants

The `variant` option controls the visual style of the confirm button to signal intent:

| Variant | Button Color | Use For |
| --- | --- | --- |
| 'info' | Neutral / blue (default) | General confirmations, informational prompts |
| 'warning' | Yellow / amber | Actions with side effects the user should be aware of |
| 'danger' | Red | Destructive or irreversible actions (delete, clear, reset) |
| 'success' | Green | Positive confirmations (enable, activate, approve) |

#### SpindleConfirmOptions

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| title | string | required | Title displayed in the modal header |
| message | string | required | Body text explaining what the user is confirming |
| variant | 'info' \\| 'warning' \\| 'danger' \\| 'success' | 'info' | Visual style for the confirm button |
| confirmLabel | string | "Confirm" | Label for the primary action button |
| cancelLabel | string | "Cancel" | Label for the secondary dismiss button |

#### SpindleConfirmResult

| Field | Type | Description |
| --- | --- | --- |
| confirmed | boolean | true if the user clicked confirm, false if they cancelled or dismissed |

#### Backend-Initiated Confirmations

Backend extensions can also show confirmations via `spindle.modal.confirm()`. See [Modal](https://docs.lumiverse.chat/backend-api/modal/#confirmation) in the Backend API docs.

#### Example: Guarding a Destructive Action

```
const resetBtn = document.createElement('button')
resetBtn.textContent = 'Reset All Settings'
resetBtn.addEventListener('click', async () => {
  const { confirmed } = await ctx.ui.showConfirm({
    title: 'Reset Settings',
    message: 'All per-character configurations will be reset to defaults. Global defaults will not be affected.',
    variant: 'warning',
    confirmLabel: 'Reset',
  })
  if (confirmed) {
    ctx.sendToBackend({ type: 'reset_all_configs' })
  }
})
```

### Capacity Limits

| Placement | Per Extension | Global |
| --- | --- | --- |
| Drawer Tab | 4 | 8 |
| Float Widget | 2 | 8 |
| Dock Panel | 1 per edge | 2 per edge |
| App Mount | 1 | 4 |
| Input Bar Action | 4 | 12 |
| Modal | 2 stacked | — |

Exceeding limits throws an error. All placements are automatically cleaned up when an extension is disabled or removed.

### User Control

Users can show/hide individual extension UI elements from the **Extension UI** control panel in the Extensions drawer tab. Right-clicking a float widget also provides hide and reset-position options.

---

# 57. Shared Components

Source: https://docs.lumiverse.chat/frontend-api/shared-components/

Description: Build extensions for Lumiverse using Spindle

## Shared Components

Lumiverse's first-party React components — model pickers, form atoms, searchable selects, pagination, collapsible sections — are exposed to extensions via `ctx.components.*`. The host renders the real component into a DOM node you control. You never need to depend on React, ship the component CSS, or replicate the look in plain HTML.

Mounted components automatically inherit the active Lumiverse theme (accent color, glass mode, dark/light, density), so they visually match the rest of the host UI without any styling work on your part.

```
import type { SpindleFrontendContext } from 'lumiverse-spindle-types'

export function setup(ctx: SpindleFrontendContext) {
  const tab = ctx.ui.registerDrawerTab({ id: 'demo', title: 'Demo' })

  const wrap = document.createElement('div')
  wrap.style.cssText = 'display:flex;flex-direction:column;gap:12px;padding:12px'
  tab.root.appendChild(wrap)

  const labelEl = document.createElement('div')
  wrap.appendChild(labelEl)

  const modelSlot = document.createElement('div')
  wrap.appendChild(modelSlot)

  const enabledSlot = document.createElement('div')
  wrap.appendChild(enabledSlot)

  // Mount a model picker bound to the user's active LLM connection
  const model = ctx.components.mountModelCombobox(modelSlot, {
    value: '',
    connection: { kind: 'llm' },
    appearance: 'standard',
    onChange: (m) => { labelEl.textContent = `Selected: ${m}` },
  })

  // Mount a switch
  const toggle = ctx.components.mountSwitch(enabledSlot, {
    checked: true,
    onChange: (on) => ctx.sendToBackend({ type: 'set_enabled', value: on }),
  })

  return () => {
    model.destroy()
    toggle.destroy()
    tab.destroy()
  }
}
```

### How mounting works

Every `mountX(target, options)` call:

1. **Resolves the target** — pass either an `HTMLElement` or a CSS selector string scoped to your extension's DOM.
2. **Renders the real component** into that element.
3. **Returns a handle** with `update()`, `getValue()`, `destroy()`, and component-specific helpers.

The handle is the only thing you need to keep alive. Mounted components are auto-destroyed when your extension is disabled or unloaded — but you should still call `destroy()` yourself when you reuse the target for something else, to avoid leaking memory.

#### Shared handle shape

Every handle implements `SpindleMountedComponent<TOptions>`:

| Method / Property | Returns | Description |
| --- | --- | --- |
| componentId | string | Host-assigned ID, unique per extension. Useful in logs. |
| element | HTMLElement | The target element the component was mounted into. |
| update(patch) | void | Merge a partial of the original options into the live component. Pass only the fields you want to change. |
| destroy() | void | Unmount the React tree and release host resources. The target element is left in place. |

Form components add `getValue()` so you can read the current value at any time:

```
const handle = ctx.components.mountTextInput(target, { value: 'hello' })
console.log(handle.getValue())     // → 'hello'
handle.update({ value: 'world' })  // programmatic value change
handle.update({ disabled: true })  // any partial option works
```

#### Controlled vs. auto-controlled

Components are **auto-controlled** by the host. You supply an initial value and an `onChange` callback — the host owns internal state across user interactions. To force the value from your code, call `handle.update({ value })`. To read the current value, call `handle.getValue()`.

You do **not** need to mirror state into your own variables and call `update()` on every change — that's already happening inside the host.

### Component catalog

| Helper | What it mounts |
| --- | --- |
| mountTextInput | Single-line text field |
| mountTextArea | Multi-line text editor |
| mountNumericInput | Validated number input with optional empty state |
| mountNumberStepper | Number input with +/− buttons |
| mountRangeSlider | Touch-friendly slider with optional label, hint, and formatted value display |
| mountCheckbox | Standard checkbox with optional label and hint |
| mountSwitch | Toggle switch |
| mountSelect | Searchable single-select dropdown |
| mountMultiSelect | Searchable multi-select dropdown |
| mountModelCombobox | LLM/image/TTS model picker, connection-aware |
| mountFolderDropdown | Folder picker with inline "create folder" affordance |
| mountBadge | Inline status/label badge |
| mountSpinner | Loading spinner |
| mountCollapsibleSection | Titled, expandable container — see body slot |
| mountPagination | Page navigation with per-page selector |
| mountCloseButton | Themed X button |

### Text inputs

```
const note = ctx.components.mountTextArea(target, {
  value: '',
  rows: 6,
  placeholder: 'Notes…',
  onChange: (text) => ctx.sendToBackend({ type: 'save_note', text }),
})

// Save on a hotkey from elsewhere in your extension
function flush() {
  ctx.sendToBackend({ type: 'save_note', text: note.getValue() })
}

// Programmatically focus
note.focus()
```

#### SpindleTextInputOptions / SpindleTextAreaOptions

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| value | string | "" | Initial value |
| onChange | (v: string) => void | — | Fired on every user change |
| placeholder | string | — | Placeholder text |
| autoFocus | boolean | false | Focus on mount (text input only) |
| rows | number | 4 | Visible rows (text area only) |
| disabled | boolean | false | Disable user interaction |
| className | string | — | Additional CSS class |
| ariaLabel | string | — | Accessible label |

Both handles expose `getValue()`, `focus()`, and `blur()` in addition to the shared methods.

### Numeric inputs

```
const temperature = ctx.components.mountNumberStepper(target, {
  value: 0.7,
  min: 0,
  max: 2,
  step: 0.1,
  onChange: (v) => ctx.sendToBackend({ type: 'set_temp', value: v }),
})
```

#### SpindleNumericInputOptions

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| value | number \\| null | null | Initial value. null means empty. |
| onChange | (v: number \\| null) => void | — | Fired on every user change |
| allowEmpty | boolean | false | Allow null as a valid value |
| integer | boolean | false | Restrict to integers |
| min / max | number | — | Bounds |
| step | number | — | Native step size |
| placeholder | string | — | Placeholder text |
| disabled | boolean | false | Disable user interaction |

`SpindleNumberStepperOptions` accepts the same fields except `integer`, and uses `step: 1` by default.

#### Range slider

A touch-first slider with horizontal drag. Vertical scroll passes through the slider on mobile (the host does JS direction detection and only claims horizontal gestures), and mid-drag interruptions don't kill the gesture — the slider commits the last live value if the touch is cancelled after movement. The built-in header tracks the live drag value in real time; `onCommit` only fires once when the gesture ends.

```
const opacity = ctx.components.mountRangeSlider(target, {
  label: 'Opacity',
  min: 0,
  max: 100,
  step: 5,
  integer: true,
  value: 35,
  format: { suffix: '%' },
  onCommit: (v) => ctx.sendToBackend({ type: 'set_opacity', value: v / 100 }),
})

// Programmatically jump to a value
opacity.update({ value: 80 })

// Read the latest committed value
const current = opacity.getValue()
```

Omit `label` to render the bare track without a header — useful when you want to lay out your own label/value display alongside other content. In that case, use `onDragValue` to mirror the live value into your own UI:

```
const valueLabel = document.createElement('span')
container.appendChild(valueLabel)

ctx.components.mountRangeSlider(track, {
  min: 0, max: 1, step: 0.05, value: 0.5,
  onDragValue: (v) => { valueLabel.textContent = v === null ? '0.50' : v.toFixed(2) },
  onCommit: (v) => { valueLabel.textContent = v.toFixed(2); ctx.sendToBackend({ type: 'set_strength', value: v }) },
})
```

##### SpindleRangeSliderOptions

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| min | number | — | Required. Inclusive lower bound. |
| max | number | — | Required. Inclusive upper bound. |
| value | number | min | Initial committed value. |
| step | number | 1 | Snap increment. |
| integer | boolean | false | Round to integers regardless of step formatting. |
| onCommit | (v: number) => void | — | Fired once when a drag ends or the user taps the track. Not fired during the drag. |
| onDragValue | (v: number \\| null) => void | — | Fired with the live value during a drag, and with null if the gesture ends without committing. |
| label | string | — | If set, renders a header above the track with the label and live value. |
| hint | string | — | Helper text under the header. Ignored if label is omitted. |
| format | SpindleRangeSliderFormat | — | Declarative formatting for the value in the header (see below). Ignored if label is omitted. |
| disabled | boolean | false | Dim the track and ignore input. |
| className | string | — | Additional CSS class merged onto the track area. |

##### SpindleRangeSliderFormat

| Field | Type | Description |
| --- | --- | --- |
| decimals | number | Number of decimal places to show. Defaults to whatever step implies (or 0 for integer sliders). |
| prefix | string | Prepended before the value, e.g. "$". |
| suffix | string | Appended after the value, e.g. "%" or "ms". |

##### SpindleRangeSliderHandle

In addition to the shared handle methods:

| Method | Returns | Description |
| --- | --- | --- |
| getValue() | number | The current committed value. |

### Boolean inputs

```
const showAdvanced = ctx.components.mountCheckbox(target, {
  checked: false,
  label: 'Show advanced controls',
  hint: 'Reveal sampler and routing options',
  onChange: (on) => detailsRow.style.display = on ? 'block' : 'none',
})
```

#### SpindleCheckboxOptions

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| checked | boolean | false | Initial state |
| onChange | (checked: boolean) => void | — | Fired on every toggle |
| label | string | — | Label rendered next to the checkbox |
| hint | string | — | Helper text rendered under the label |
| disabled | boolean | false | Disable user interaction |

#### SpindleSwitchOptions

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| checked | boolean | false | Initial state |
| onChange | (checked: boolean) => void | — | Fired on every toggle |
| size | 'sm' \\| 'md' | 'md' | Visual size |
| disabled | boolean | false | Disable user interaction |
| ariaLabel | string | — | Accessible label |

### Selects

`mountSelect` (single) and `mountMultiSelect` share the same option surface except for value/onChange types. Both support search, grouped options, themed dropdowns, leading cells (icons / avatars / swatches), and portal rendering.

```
const picker = ctx.components.mountSelect(target, {
  value: '',
  placeholder: 'Pick a tone…',
  searchPlaceholder: 'Search tones…',
  onChange: (v) => ctx.sendToBackend({ type: 'set_tone', value: v }),
  options: [
    { value: 'casual', label: 'Casual', group: 'Conversational' },
    { value: 'witty', label: 'Witty',   group: 'Conversational' },
    { value: 'formal', label: 'Formal', group: 'Professional' },
    { value: 'dry',    label: 'Dry',    group: 'Professional' },
  ],
})
```

#### SpindleSelectOption

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| value | string | required | Stable value emitted to onChange |
| label | string | required | Display label |
| sublabel | string | — | Secondary text rendered beneath the label |
| group | string | — | Group key. Options sharing a group cluster under a shared header. |
| leading | SpindleSelectOptionLeading | — | Leading-cell content (avatar / icon / swatch / initial). See below. |
| disabled | boolean | false | Render as disabled |

#### SpindleSelectOptionsBase (shared by single & multi)

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| options | SpindleSelectOption[] | [] | Available choices |
| placeholder | string | — | Placeholder text when no value is selected |
| searchPlaceholder | string | — | Placeholder for the search input |
| searchThreshold | number | 8 | Minimum option count before the search input is shown |
| emptyMessage | string | — | Message when no options were supplied |
| noResultsMessage | string | — | Message when the search query has no matches |
| triggerLabel | string | — | Force a trigger label (e.g. "+ Add"), ignoring current selection |
| triggerIcon | SpindleSelectOptionLeading | — | Custom icon shown on the trigger |
| triggerClassName | string | — | Additional CSS class on the trigger button |
| ariaLabel | string | — | Accessible label for the trigger |
| portal | boolean | true | Render the dropdown into document.body so it escapes overflow:hidden ancestors |
| align | 'left' \\| 'right' | 'left' | Dropdown horizontal alignment relative to the trigger |
| maxHeight | number | — | Maximum dropdown height in CSS pixels |
| minWidth | number | — | Minimum dropdown width in CSS pixels |
| disabled | boolean | false | Disable interaction |
| className | string | — | Additional CSS class on the wrapper |

Single-select also accepts:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| clearable | boolean | false | Show a pinned "None" option at the top of the dropdown that emits onChange("") |
| clearLabel | string | "None" | Label for the clear option |

Both handles expose `getValue()`, `open()`, and `close()` in addition to the shared methods.

#### Leading cells: avatars, icons, swatches, initials

`SpindleSelectOptionLeading` is a declarative union for the small slot rendered before each option label (and on the trigger when an option is selected). Use it for persona avatars, provider brand marks, category swatches, or letter bubbles. Extensions describe what they want — no React, no `<img>` tags, no styling required.

Image with initial fallback

Inline SVG icon

Icon URL

Color swatch

Initial bubble

The same pattern used by Lumiverse's own persona picker. If the image is missing or fails to load, the host falls back to the supplied initial bubble.

```
leading: {
  type: 'image',
  src: persona.avatarUrl,
  rounded: true,
  fallback: {
    text: persona.name.charAt(0).toUpperCase(),
    background: 'var(--lumiverse-fill-subtle)',
  },
}
```

Best for brand marks or chevron-like glyphs. The SVG is host-sanitized before insertion.

```
leading: {
  type: 'icon-svg',
  svg: '<svg viewBox="0 0 16 16">...</svg>',
  color: 'var(--lumiverse-accent)',
}
```

Same as image, but without the avatar-style rounded fallback semantics.

```
leading: { type: 'icon-url', url: '/icons/openai.png' }
```

Small filled circle for category tags and palette pickers.

```
leading: { type: 'swatch', color: '#7e57c2' }
```

Plain text bubble — works well with single characters or short labels.

```
leading: {
  type: 'initial',
  text: 'A',
  background: '#3a3a3a',
  color: '#fff',
}
```

##### Full example: persona picker

```
ctx.components.mountSelect(target, {
  value: currentPersonaId,
  triggerLabel: currentPersonaId ? undefined : '+ Choose persona',
  searchPlaceholder: 'Search personas…',
  noResultsMessage: 'No personas match your search.',
  clearable: true,
  clearLabel: 'Unassign',
  options: personas.map((p) => ({
    value: p.id,
    label: p.name,
    sublabel: p.title,
    leading: p.avatarUrl
      ? {
          type: 'image',
          src: p.avatarUrl,
          fallback: { text: p.name.charAt(0).toUpperCase() },
        }
      : { type: 'initial', text: p.name.charAt(0).toUpperCase() },
  })),
  onChange: (id) => ctx.sendToBackend({ type: 'set_persona', personaId: id || null }),
})
```

### Model combobox

`mountModelCombobox` is the same picker Lumiverse uses for selecting LLM, image-gen, and TTS models. It has two operating modes.

#### Connection-bound mode (recommended)

Supply a `connection` reference and the host wires up everything for you — the model list, the refresh affordance, the loading spinner, and live updates when the user switches their active connection.

```
ctx.components.mountModelCombobox(target, {
  value: '',
  // Follow the user's currently-active LLM connection
  connection: { kind: 'llm' },
  appearance: 'standard',
  onChange: (model) => ctx.sendToBackend({ type: 'set_model', model }),
})
```

To pin to a specific connection instead of the active one:

```
connection: { kind: 'image', id: profileId }
```

Supported `kind` values:

| Kind | Source | Active connection follows |
| --- | --- | --- |
| 'llm' | LLM connection profiles | activeProfileId |
| 'image' | Image-gen connection profiles | activeImageGenConnectionId |
| 'tts' | TTS connection profiles + their voice catalogs | voiceSettings.ttsConnectionId |
| 'embedding' | Not yet supported in connection-bound mode — use manual mode. | — |

The host fetches via Lumiverse's authenticated API on your behalf, so you don't need `cors_proxy` or any backend wiring for the model list. Call `handle.refresh()` to force a re-fetch (e.g. after the user adds a new model in your extension's settings).

#### Manual mode

Supply `models`, `loading`, and `onRefresh` yourself when you maintain the catalog. Useful for OpenRouter-style listings, custom proxies, or filtered subsets.

```
let models: string[] = []
let loading = false

const picker = ctx.components.mountModelCombobox(target, {
  value: '',
  models,
  loading,
  onRefresh: () => {
    loading = true
    picker.update({ loading: true })
    fetchModelsFromBackend().then((next) => {
      loading = false
      picker.update({ models: next, loading: false })
    })
  },
  onChange: (m) => ctx.sendToBackend({ type: 'set_model', model: m }),
})
```

If both `connection` and `models` are supplied, `connection` wins and the manual fields are ignored.

#### SpindleModelComboboxOptions

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| value | string | "" | Currently entered model ID |
| onChange | (v: string) => void | — | Fired on every change |
| connection | { kind, id? } | — | Bind to a host-managed connection. See above. |
| models | string[] | [] | Manual mode: explicit model list |
| modelLabels | Record<string, string> | {} | Manual mode: ID → human label |
| loading | boolean | false | Manual mode: show the spinner in the refresh affordance |
| onRefresh | () => void | — | Manual mode: invoked when the user clicks refresh |
| autoRefreshOnFocus | boolean | false | Auto-refresh once the first time the input gains focus |
| refreshKey | string | — | Opaque key — when it changes, re-arms autoRefreshOnFocus |
| appearance | 'compact' \\| 'standard' \\| 'editor' | 'compact' | Visual density to match the surrounding form |
| placeholder | string | "gpt-4o" | Placeholder text |
| emptyMessage | string | — | Message when the list is empty |
| loadingMessage | string | "Loading models..." | Message shown in the dropdown while loading |
| browseHint | string | — | Optional hint shown beneath the input |
| disabled | boolean | false | Disable interaction |

The handle exposes `refresh()` in addition to `getValue()` and the shared methods.

### Folder dropdown

```
ctx.components.mountFolderDropdown(target, {
  folders: ['Personal', 'Work', 'Drafts'],
  value: 'Personal',
  placeholder: 'No folder',
  onChange: (folder) => ctx.sendToBackend({ type: 'move_to', folder }),
  onCreateFolder: (name) => ctx.sendToBackend({ type: 'create_folder', name }),
})
```

#### SpindleFolderDropdownOptions

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| folders | string[] | [] | Available folder names |
| value | string | "" | Currently selected folder |
| onChange | (folder: string) => void | — | Fired when the user picks a folder |
| onCreateFolder | (name: string) => void | — | Fired when the user creates a new folder inline |
| placeholder | string | — | Placeholder shown when no folder is selected |
| disabled | boolean | false | Disable interaction |

### Collapsible sections (with host-managed chrome)

Unlike other components, `mountCollapsibleSection` gives you back a **`body` element** — the host renders the header/chevron chrome, and you fully own the body contents. Append your own elements to `handle.body` exactly as you would to a `tab.root` or `panel.root`.

```
const section = ctx.components.mountCollapsibleSection(target, {
  title: 'Advanced',
  iconSvg: '<svg>...</svg>',
  badge: '3',
  defaultExpanded: false,
  onToggle: (open) => console.log('section is now', open ? 'open' : 'closed'),
})

// Build whatever you want into the body
section.body.innerHTML = '<p>Body content owned by the extension.</p>'

// Imperative controls
section.expand()
section.collapse()
section.toggle()
console.log(section.isExpanded())
```

#### SpindleCollapsibleSectionOptions

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| title | string | required | Header text |
| iconSvg | string | — | Inline SVG icon shown next to the title |
| iconUrl | string | — | Icon image URL. Mutually exclusive with iconSvg. |
| badge | string \\| number | — | Optional badge text rendered next to the title |
| defaultExpanded | boolean | true | Initial expanded state |
| onToggle | (expanded: boolean) => void | — | Fired whenever the user toggles the section |

#### SpindleCollapsibleSectionHandle

Adds to the shared shape:

| Method / Property | Returns | Description |
| --- | --- | --- |
| body | HTMLElement | Container the extension owns. Append your own child elements here. |
| isExpanded() | boolean | Current expanded state |
| expand() | void | Open the section |
| collapse() | void | Close the section |
| toggle() | void | Flip the section |

### Display utilities

```
const status = ctx.components.mountBadge(target, { text: 'Beta', color: 'warning', size: 'pill' })
status.update({ color: 'success', text: 'Ready' })

const spinner = ctx.components.mountSpinner(target, { size: 16 })
spinner.destroy()

const closeBtn = ctx.components.mountCloseButton(target, {
  onClick: () => panel.collapse(),
  size: 'sm',
  variant: 'subtle',
})
```

#### SpindleBadgeOptions

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| text | string | "" | Badge text |
| color | 'neutral' \\| 'primary' \\| 'success' \\| 'warning' \\| 'danger' \\| 'info' | 'neutral' | Accent color |
| size | 'sm' \\| 'md' \\| 'pill' | 'md' | Visual size |

#### SpindleSpinnerOptions

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| size | number | 16 | Diameter in CSS pixels |
| fast | boolean | false | Use the faster rotation variant |

#### SpindleCloseButtonOptions

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| onClick | () => void | — | Click handler |
| size | 'sm' \\| 'md' | 'md' | Visual size |
| variant | 'subtle' \\| 'solid' | 'subtle' | Visual variant |
| position | 'static' \\| 'absolute' | 'static' | Positioning behavior |
| iconSize | number | — | Icon size override in CSS pixels |

### Pagination

```
let page = 1

const pager = ctx.components.mountPagination(target, {
  currentPage: page,
  totalPages: 12,
  totalItems: 234,
  perPage: 20,
  perPageOptions: [10, 20, 50],
  onPageChange: (p) => {
    page = p
    pager.update({ currentPage: p })
    ctx.sendToBackend({ type: 'list_page', page: p })
  },
  onPerPageChange: (n) => ctx.sendToBackend({ type: 'set_page_size', size: n }),
})
```

#### SpindlePaginationOptions

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| currentPage | number | required | Current page index (1-based) |
| totalPages | number | required | Total page count |
| onPageChange | (p: number) => void | required | Fired when the user clicks a page |
| perPage | number | — | Current per-page selection (omit to hide the selector) |
| perPageOptions | number[] | — | Page-size choices |
| onPerPageChange | (n: number) => void | — | Fired when the user changes per-page |
| totalItems | number | — | Total item count for the "Showing X–Y of N" summary |

Pagination is fully controlled — call `pager.update({ currentPage: next })` after each navigation to keep the UI in sync.

### Lifecycle & cleanup

| Event | What the host does |
| --- | --- |
| You call handle.destroy() | The React tree is unmounted. The target element remains in place. |
| You replace the target's contents (e.g. el.innerHTML = '') | Don't. Destroy the handle first. Replacing the DOM under React's feet leaks memory. |
| Your extension is disabled / unloaded | All mounted components are destroyed automatically as part of cleanup, alongside drawer tabs, dock panels, and other placements. |
| The extension reloads (dev/manifest change) | New mounts are created against fresh targets. Stale handles from the previous load are unmounted by the host. |

> **Pairing with placement APIs**
>
> Shared components are designed to live inside extension-owned containers — drawer tab roots, dock panel roots, app mount roots, modal bodies, float widget roots. Build your container with `ctx.dom.createElement()`, append it to the placement root, then mount a shared component into it.

### Theming & styling

You generally do not need to style mounted components. They consume the same CSS variables as Lumiverse's own UI:

- Accent colors via `--lumiverse-accent` and friends
- Surface/border/text colors via `--lumiverse-fill-subtle`, `--lumiverse-border`, `--lumiverse-text`, `--lumiverse-text-dim`
- Radius via `--lumiverse-radius`

If you need to tweak spacing or alignment around a mounted component, do it on the **wrapper element you own** (the target you passed to `mount*`). Avoid trying to override component internals with `!important` rules — those internals are not part of the public contract and can change.

### Capacity limits

Mounting shared components has no per-extension cap — they are scoped to whatever container you already own (a drawer tab, a dock panel, a modal body, an app mount), and those placements already enforce their own [capacity limits](https://docs.lumiverse.chat/frontend-api/ui-placement/#capacity-limits).

---

# 58. Frontend-to-Backend Communication

Source: https://docs.lumiverse.chat/frontend-api/backend-communication/

Description: Build extensions for Lumiverse using Spindle

## Frontend-to-Backend Communication

### ctx.sendToBackend(payload)

Send a message to your backend runtime.

For backend-spawned, long-lived frontend loops with `ready()`, `heartbeat()`, and graceful stop handling, use [Frontend Process Lifecycle](https://docs.lumiverse.chat/frontend-api/processes/) instead.

```
ctx.sendToBackend({ type: 'fetch_data', query: 'hello' })
```

### ctx.onBackendMessage(handler)

Receive messages from your backend runtime.

```
const unsub = ctx.onBackendMessage((payload) => {
  console.log('Got from backend:', payload)
})
```

Messages are JSON-serializable objects. A common pattern is to use a `type` field for routing on both sides.

The transport is runtime-mode independent: `process`, `sandbox`, and `worker` all use the same extension messaging API.

---

# 59. Frontend Process Lifecycle

Source: https://docs.lumiverse.chat/frontend-api/processes/

Description: Build extensions for Lumiverse using Spindle

## Frontend Process Lifecycle

Register frontend handlers that can be spawned and supervised by your backend runtime.

This API is for long-lived frontend-side controllers such as sync loops, DOM observers, and route-aware coordinators. The backend starts them with `spindle.frontendProcesses.spawn(...)`; the frontend acknowledges readiness, emits heartbeats, and reacts to graceful stop requests.

No permission is required. This is a free-tier API.

### Quick Start

```
import type { SpindleFrontendContext } from 'lumiverse-spindle-types'

export function setup(ctx: SpindleFrontendContext) {
  const unregister = ctx.processes.register('sync-loop', (process) => {
    let timer: ReturnType<typeof setInterval> | null = null

    process.ready()

    timer = setInterval(() => {
      process.heartbeat()
      process.send({ type: 'tick', at: Date.now() })
    }, 5000)

    const unsubStop = process.onStop(() => {
      if (timer) clearInterval(timer)
      timer = null
      process.complete()
    })

    return () => {
      unsubStop()
      if (timer) clearInterval(timer)
    }
  })

  return () => {
    unregister()
  }
}
```

### ctx.processes.register(kind, handler)

Register a frontend process handler under a `kind` string.

```
const unregister = ctx.processes.register('presence-loop', (process) => {
  process.ready()
})
```

The backend later spawns it with the same `kind`:

```
// backend runtime
await spindle.frontendProcesses.spawn({
  kind: 'presence-loop',
  userId,
})
```

The returned function unregisters the handler.

If your handler returns a cleanup function, Lumiverse calls it when the process is stopped, replaced, or the frontend extension unloads.

### Process Context

Your handler receives a `process` controller object.

#### Properties

| Field | Type | Description |
| --- | --- | --- |
| processId | string | Host-assigned process ID |
| kind | string | Registered process kind |
| key | string? | Optional stable dedupe key from the backend |
| payload | unknown | Arbitrary spawn payload |
| metadata | Record<string, unknown>? | Host-tracked metadata snapshot |

#### process.ready()

Signal that startup completed successfully.

The backend `spawn()` call does not resolve until this is called.

```
ctx.processes.register('panel-sync', (process) => {
  attachObservers()
  process.ready()
})
```

Call it exactly once, after your process is ready to run.

#### process.heartbeat()

Refresh the backend watchdog timer for long-lived processes.

```
const timer = setInterval(() => {
  process.heartbeat()
}, 5000)
```

If the backend configured `heartbeatTimeoutMs`, failing to heartbeat in time transitions the process to `timed_out`.

#### process.send(payload)

Send a process-scoped message back to the backend runtime.

```
process.send({ type: 'tick', route: location.pathname })
```

The backend receives it via `spindle.frontendProcesses.onMessage(...)`.

#### process.onMessage(handler)

Receive process-scoped messages from the backend. The backend uses `spindle.frontendProcesses.send(processId, payload)` to target specific process instances.

```
const unsub = process.onMessage((payload) => {
  if ((payload as any)?.type === 'set_interval') {
    updateInterval((payload as any).ms)
  }
})
```

#### process.complete(result?)

Mark the process as finished successfully and release host tracking.

```
process.complete()
```

Use this when the process has done its job or after handling a stop request.

#### process.fail(error)

Mark the process as failed.

```
try {
  startDangerousThing()
} catch (err) {
  process.fail(err instanceof Error ? err.message : String(err))
}
```

#### process.onStop(handler)

Receive graceful stop requests from the backend.

```
const unsub = process.onStop(({ reason }) => {
  console.log('Stopping because:', reason)
  teardownLoop()
  process.complete()
})
```

The handler should clean up timers/listeners and usually call `process.complete()` when teardown is done.

### Recommended Pattern

For a long-lived process:

1. initialize resources
2. call `process.ready()`
3. emit `process.heartbeat()` on a stable cadence
4. handle backend messages with `process.onMessage(...)`
5. handle shutdown with `process.onStop(...)`
6. finish with `process.complete()` or `process.fail(...)`

### Stateless vs Stateful Messaging

Use:

- `ctx.sendToBackend()` / `ctx.onBackendMessage()` for ordinary one-shot messages
- `ctx.processes.register(...)` when the backend needs a supervised frontend-side lifecycle

### Related Docs

- [Frontend-to-Backend Communication](https://docs.lumiverse.chat/frontend-api/backend-communication/)
- [Backend Frontend Process Lifecycle](https://docs.lumiverse.chat/backend-api/frontend-processes/)
- [Runtime Modes](https://docs.lumiverse.chat/getting-started/runtime/)

---

# 60. Message Tag Interceptors

Source: https://docs.lumiverse.chat/frontend-api/message-tags/

Description: Build extensions for Lumiverse using Spindle

## Message Tag Interceptors

Extensions can intercept custom XML-like tags embedded in chat messages. This lets you build inline interactive elements — for example, a `<spotify-search query="...">` tag that triggers a search when rendered.

### ctx.messages.registerTagInterceptor(options, handler)

Register a handler that fires whenever a matching tag appears in a rendered message. Returns an unsubscribe function.

```
const unsub = ctx.messages.registerTagInterceptor(
  { tagName: 'my-action' },
  (payload) => {
    console.log('Tag found:', payload.tagName, payload.attrs, payload.content)
    console.log('In message:', payload.messageId, 'chat:', payload.chatId)
  }
)

// Unsubscribe later
unsub()
```

### SpindleMessageTagInterceptorOptions

| Field | Type | Description |
| --- | --- | --- |
| tagName | string | The tag name to match (e.g. 'my-action' matches <my-action>) |
| attrs | Record<string, string> | Optional. Only match tags that have these exact attribute values |
| removeFromMessage | boolean | Optional. If true, the matched tag is stripped from the rendered message output. During streaming, content is hidden as soon as the matching opening tag appears and replaced with a subtle inline "extension is processing" indicator. Normal rendering resumes after the closing tag arrives. |

### SpindleMessageTagIntercept (handler payload)

| Field | Type | Description |
| --- | --- | --- |
| extensionId | string | Your extension's ID |
| tagName | string | The matched tag name |
| attrs | Record<string, string> | All attributes on the tag |
| content | string | Inner text content of the tag |
| fullMatch | string | The full matched tag string |
| messageId | string? | ID of the message containing the tag |
| chatId | string? | ID of the chat containing the message |
| isUser | boolean? | Whether the message is from the user |
| isStreaming | boolean? | Whether the message is still streaming |

### Example: Inline Search Tag

```
// Intercept <spotify-search query="..."> tags in messages
const unsub = ctx.messages.registerTagInterceptor(
  { tagName: 'spotify-search' },
  (payload) => {
    const query = payload.attrs.query
    if (query) {
      ctx.sendToBackend({ type: 'search', query })
    }
  }
)
```

When an LLM or user includes `<spotify-search query="chill vibes">` in a message, the handler fires and can trigger extension logic.

---

# 61. File Uploads

Source: https://docs.lumiverse.chat/frontend-api/file-uploads/

Description: Build extensions for Lumiverse using Spindle

## File Uploads

### ctx.uploads.pickFile(options?)

Open the browser's native file picker and return the selected file(s) as typed arrays. Useful for importing configuration files, images, or other user data into your extension.

```
const files = await ctx.uploads.pickFile({
  accept: ['.json', 'application/json'],  // file type filters
  multiple: false,                         // allow multiple selection
  maxSizeBytes: 1024 * 1024,              // 1 MB limit
})

for (const file of files) {
  console.log(file.name)      // "config.json"
  console.log(file.mimeType)  // "application/json"
  console.log(file.sizeBytes) // 1234
  // file.bytes is a Uint8Array of the file contents
  const text = new TextDecoder().decode(file.bytes)
}
```

### Options

| Field | Type | Description |
| --- | --- | --- |
| accept | string[] | Optional. File type filters (extensions or MIME types) |
| multiple | boolean | Optional. Allow selecting multiple files. Default: false |
| maxSizeBytes | number | Optional. Maximum file size in bytes. Throws if a selected file exceeds this limit |

### SpindleUploadFile (returned)

| Field | Type | Description |
| --- | --- | --- |
| name | string | Original file name |
| mimeType | string | MIME type (falls back to "application/octet-stream") |
| sizeBytes | number | File size in bytes |
| bytes | Uint8Array | Raw file contents |

---

# 62. Minimal Backend Extension

Source: https://docs.lumiverse.chat/examples/minimal-backend/

Description: Build extensions for Lumiverse using Spindle

## Minimal Backend Extension

A simple extension that counts messages and exposes a `{{msg_count}}` macro.

### spindle.json

```
{
  "version": "1.0.0",
  "name": "Message Logger",
  "identifier": "message_logger",
  "author": "Dev",
  "github": "https://github.com/dev/message-logger",
  "homepage": "https://github.com/dev/message-logger",
  "permissions": []
}
```

### src/backend.ts

```
declare const spindle: import('lumiverse-spindle-types').SpindleAPI

let messageCount = 0

spindle.registerMacro({
  name: 'msg_count',
  category: 'extension:message_logger',
  description: 'Total messages sent this session',
  returnType: 'integer',
  handler: '',
})
spindle.updateMacroValue('msg_count', '0')

spindle.on('MESSAGE_SENT', (payload: any) => {
  messageCount++
  spindle.updateMacroValue('msg_count', String(messageCount))
  spindle.log.info(`Message #${messageCount}: ${payload.message?.content?.slice(0, 80)}`)
})

spindle.log.info('Message Logger loaded!')
```

### How It Works

1. Registers a `msg_count` macro using the push model (empty handler)
2. Subscribes to `MESSAGE_SENT` events
3. On each message, increments the counter and pushes the new value
4. Users can include `{{msg_count}}` in prompts to inject the current count

---

# 63. Prompt Interceptor Extension

Source: https://docs.lumiverse.chat/examples/prompt-interceptor/

Description: Build extensions for Lumiverse using Spindle

## Prompt Interceptor Extension

An extension that prepends a tone directive to every generation, configurable from the frontend.

### spindle.json

```
{
  "version": "1.0.0",
  "name": "Tone Adjuster",
  "identifier": "tone_adjuster",
  "author": "Dev",
  "github": "https://github.com/dev/tone-adjuster",
  "homepage": "https://github.com/dev/tone-adjuster",
  "permissions": ["interceptor"],
  "entry_backend": "dist/backend.js"
}
```

### src/backend.ts

```
declare const spindle: import('lumiverse-spindle-types').SpindleAPI

// Load saved tone from storage, default to 'neutral'
let currentTone = 'neutral'

;(async () => {
  try {
    currentTone = await spindle.storage.read('tone.txt')
  } catch {
    // File doesn't exist yet, use default
  }
})()

spindle.registerInterceptor(async (messages, context) => {
  if (currentTone === 'neutral') return messages

  const injected = {
    role: 'system' as const,
    content: `[Tone directive] Respond in a ${currentTone} tone.`,
  }

  // Prepend a system instruction about tone and expose it in Prompt Breakdown
  return {
    messages: [injected, ...messages],
    breakdown: [
      {
        messageIndex: 0,
        name: 'Tone Directive',
      },
    ],
  }
}, 10) // Low priority = runs early

// Listen for tone changes from the frontend
spindle.onFrontendMessage(async (payload: any, userId) => {
  if (payload.type === 'set_tone') {
    currentTone = payload.tone
    await spindle.storage.write('tone.txt', currentTone)
    spindle.sendToFrontend({ type: 'tone_updated', tone: currentTone }, userId)
    spindle.log.info(`Tone set to: ${currentTone}`)
  }
})

spindle.log.info('Tone Adjuster loaded!')
```

### How It Works

1. Loads the saved tone preference from storage on startup
2. Registers an interceptor with priority `10` (runs early in the chain)
3. If tone is not `neutral`, prepends a system message with the tone directive
4. Marks that injected message as a Prompt Breakdown block so users can see it in dry-run and saved breakdown views
5. Listens for `set_tone` messages from the frontend to update the tone
6. Persists the tone choice to storage so it survives restarts

---

## Structured Prefill Interceptor

An extension that injects `response_format` into the user's normal chat generation to enforce structured output via an interceptor.

### spindle.json

```
{
  "version": "1.0.0",
  "name": "Structured Prefill",
  "identifier": "structured_prefill",
  "author": "Dev",
  "github": "https://github.com/dev/structured-prefill",
  "homepage": "https://github.com/dev/structured-prefill",
  "permissions": ["interceptor", "generation_parameters"],
  "entry_backend": "dist/backend.js"
}
```

### src/backend.ts

```
declare const spindle: import('lumiverse-spindle-types').SpindleAPI

spindle.registerInterceptor(async (messages, context) => {
  // Look for an assistant prefill at the end of the prompt
  const last = messages[messages.length - 1]
  if (!last || last.role !== 'assistant') {
    // No prefill — pass through unchanged
    return messages
  }

  const prefillText = last.content

  // Remove the prefill message from the prompt
  const filtered = messages.slice(0, -1)

  // Inject a json_schema that forces the model to start with the prefill text
  return {
    messages: filtered,
    parameters: {
      response_format: {
        type: 'json_schema',
        json_schema: {
          name: 'prefilled_response',
          strict: true,
          schema: {
            type: 'object',
            properties: {
              text: {
                type: 'string',
                pattern: `^${escapeRegex(prefillText)}`,
              },
            },
            required: ['text'],
          },
        },
      },
    },
  }
}, 200) // High priority number = runs late, after other interceptors

function escapeRegex(str: string): string {
  return str.replace(/[.*+?^${}()|[\]\\]/g, '\\$&')
}

spindle.log.info('Structured Prefill loaded!')
```

### How It Works

1. Registers an interceptor with priority `200` (runs late so other interceptors process first)
2. Checks if the last message is an assistant-role prefill
3. If found, removes the prefill message and returns an `InterceptorResultDTO` with a `response_format` parameter that forces the LLM output to begin with the prefill text
4. The `generation_parameters` permission allows the `parameters` field to be merged into the outgoing request
5. Works with any OpenAI-compatible provider that supports `response_format: { type: "json_schema" }`

---

# 64. Frontend-Only UI Extension

Source: https://docs.lumiverse.chat/examples/frontend-only/

Description: Build extensions for Lumiverse using Spindle

## Frontend-Only UI Extension

A word counter badge that tracks total words generated in the current session.

### spindle.json

```
{
  "version": "1.0.0",
  "name": "Word Counter",
  "identifier": "word_counter",
  "author": "Dev",
  "github": "https://github.com/dev/word-counter",
  "homepage": "https://github.com/dev/word-counter",
  "permissions": [],
  "entry_frontend": "dist/frontend.js"
}
```

### src/frontend.ts

```
import type { SpindleFrontendContext } from 'lumiverse-spindle-types'

export function setup(ctx: SpindleFrontendContext) {
  const removeStyle = ctx.dom.addStyle(`
    .wc-badge {
      position: fixed;
      bottom: 16px;
      right: 16px;
      padding: 6px 12px;
      background: var(--lumiverse-fill-subtle);
      border: 1px solid var(--lumiverse-border);
      border-radius: var(--lumiverse-radius);
      font-size: 11px;
      color: var(--lumiverse-text-muted);
      z-index: 100;
      pointer-events: none;
    }
  `)

  ctx.dom.inject('body', '<div class="wc-badge">Words: 0</div>')

  let totalWords = 0

  const unsub = ctx.events.on('GENERATION_ENDED', (payload: any) => {
    if (payload.content) {
      totalWords += payload.content.split(/\s+/).filter(Boolean).length
      const badge = ctx.dom.query('.wc-badge')
      if (badge) badge.textContent = `Words: ${totalWords.toLocaleString()}`
    }
  })

  // Return cleanup function
  return () => {
    unsub()
    removeStyle()
    ctx.dom.cleanup()
  }
}
```

### How It Works

1. Injects a small fixed badge in the bottom-right corner using Lumiverse CSS variables for theming
2. Subscribes to `GENERATION_ENDED` events
3. Counts words in each generation and updates the badge
4. Returns a cleanup function that removes the event listener, styles, and DOM elements

---

# 65. Full-Stack Extension (Backend + Frontend)

Source: https://docs.lumiverse.chat/examples/full-stack/

Description: Build extensions for Lumiverse using Spindle

## Full-Stack Extension (Backend + Frontend)

An external API bridge that fetches data through the CORS proxy and displays results in the UI.

### spindle.json

```
{
  "version": "1.0.0",
  "name": "External API Bridge",
  "identifier": "api_bridge",
  "author": "Dev",
  "github": "https://github.com/dev/api-bridge",
  "homepage": "https://github.com/dev/api-bridge",
  "permissions": ["cors_proxy", "generation"],
  "entry_backend": "dist/backend.js",
  "entry_frontend": "dist/frontend.js"
}
```

### src/backend.ts

```
declare const spindle: import('lumiverse-spindle-types').SpindleAPI

spindle.onFrontendMessage(async (payload: any, userId) => {
  if (payload.type === 'fetch_external') {
    try {
      const result = await spindle.cors(payload.url, {
        method: 'GET',
        headers: { 'Accept': 'application/json' },
      })
      spindle.sendToFrontend({
        type: 'external_result',
        requestId: payload.requestId,
        data: result,
      }, userId)
    } catch (err: any) {
      spindle.sendToFrontend({
        type: 'external_error',
        requestId: payload.requestId,
        error: err.message,
      }, userId)
    }
  }
})

spindle.log.info('API Bridge loaded!')
```

### src/frontend.ts

```
import type { SpindleFrontendContext } from 'lumiverse-spindle-types'

export function setup(ctx: SpindleFrontendContext) {
  const removeStyle = ctx.dom.addStyle(`
    .api-bridge-panel {
      padding: 12px;
      background: var(--lumiverse-fill-subtle);
      border-radius: var(--lumiverse-radius);
      margin: 8px;
    }
    .api-bridge-panel input {
      width: 100%;
      padding: 6px 10px;
      background: var(--lumiverse-fill);
      border: 1px solid var(--lumiverse-border);
      border-radius: var(--lumiverse-radius);
      color: var(--lumiverse-text);
      margin-bottom: 8px;
    }
    .api-bridge-result {
      font-size: 12px;
      color: var(--lumiverse-text-muted);
      white-space: pre-wrap;
      max-height: 200px;
      overflow-y: auto;
    }
  `)

  ctx.dom.inject('body', `
    <div class="api-bridge-panel">
      <input class="api-bridge-input" placeholder="Enter URL to fetch..." />
      <div class="api-bridge-result">Results appear here</div>
    </div>
  `)

  const input = ctx.dom.query('.api-bridge-input') as HTMLInputElement
  const result = ctx.dom.query('.api-bridge-result')

  if (input) {
    input.addEventListener('keydown', (e) => {
      if (e.key === 'Enter' && input.value.trim()) {
        ctx.sendToBackend({
          type: 'fetch_external',
          url: input.value.trim(),
          requestId: crypto.randomUUID(),
        })
        if (result) result.textContent = 'Loading...'
      }
    })
  }

  const unsub = ctx.onBackendMessage((payload: any) => {
    if (result && payload.type === 'external_result') {
      result.textContent = JSON.stringify(payload.data, null, 2)
    } else if (result && payload.type === 'external_error') {
      result.textContent = `Error: ${payload.error}`
    }
  })

  return () => {
    unsub()
    removeStyle()
    ctx.dom.cleanup()
  }
}
```

### How It Works

1. **Frontend** injects a panel with a URL input and result display area
2. When the user presses Enter, the frontend sends a `fetch_external` message to the backend with a unique request ID
3. **Backend** receives the message, uses the CORS proxy to fetch the URL, and sends the result back
4. **Frontend** displays the JSON response or error message
5. Both modules coordinate via the `type` field in messages

---

# 66. Frontend Process Watchdog

Source: https://docs.lumiverse.chat/examples/frontend-process-watchdog/

Description: Build extensions for Lumiverse using Spindle

## Frontend Process Watchdog

A backend + frontend example that spawns a supervised frontend sync loop, heartbeats it, and reports lifecycle changes back into a drawer tab UI.

### spindle.json

```
{
  "version": "1.0.0",
  "name": "Frontend Watchdog Demo",
  "identifier": "frontend_watchdog_demo",
  "author": "Dev",
  "github": "https://github.com/dev/frontend-watchdog-demo",
  "homepage": "https://github.com/dev/frontend-watchdog-demo",
  "permissions": [],
  "entry_backend": "dist/backend.js",
  "entry_frontend": "dist/frontend.js"
}
```

### src/backend.ts

```
declare const spindle: import('lumiverse-spindle-types').SpindleAPI

const activeByUser = new Map<string, string>()

spindle.onFrontendMessage(async (payload: any, userId) => {
  switch (payload?.type) {
    case 'start_loop': {
      const intervalMs = Math.max(1000, Math.min(30_000, Number(payload.intervalMs) || 5000))

      const process = await spindle.frontendProcesses.spawn({
        kind: 'watchdog-loop',
        key: 'main',
        userId,
        payload: { intervalMs },
        startupTimeoutMs: 10_000,
        heartbeatTimeoutMs: intervalMs * 2 + 2000,
        replaceExisting: true,
      })

      activeByUser.set(userId, process.processId)

      spindle.sendToFrontend({
        type: 'watchdog_status',
        processId: process.processId,
        state: 'starting',
        intervalMs,
      }, userId)
      break
    }

    case 'stop_loop': {
      const processId = activeByUser.get(userId)
      if (!processId) return

      await spindle.frontendProcesses.stop(processId, {
        userId,
        reason: 'user_requested',
      })
      break
    }
  }
})

spindle.frontendProcesses.onMessage((event) => {
  if ((event.payload as any)?.type !== 'tick') return

  spindle.sendToFrontend({
    type: 'watchdog_tick',
    processId: event.processId,
    at: (event.payload as any).at,
    count: (event.payload as any).count,
  }, event.userId)
})

spindle.frontendProcesses.onLifecycle((event) => {
  if (event.userId) {
    if (activeByUser.get(event.userId) === event.processId) {
      if (['stopped', 'completed', 'failed', 'timed_out'].includes(event.state)) {
        activeByUser.delete(event.userId)
      }
    }

    spindle.sendToFrontend({
      type: 'watchdog_status',
      processId: event.processId,
      state: event.state,
      error: event.error,
      exitReason: event.exitReason,
    }, event.userId)
  }
})

spindle.log.info('Frontend watchdog demo loaded')
```

### src/frontend.ts

```
import type { SpindleFrontendContext } from 'lumiverse-spindle-types'

export function setup(ctx: SpindleFrontendContext) {
  const tab = ctx.ui.registerDrawerTab({
    id: 'watchdog-demo',
    title: 'Watchdog Demo',
    shortName: 'Watchdog',
    description: 'Start and stop a supervised frontend loop',
    keywords: ['watchdog', 'heartbeat', 'process'],
  })

  tab.root.innerHTML = `
    <div style="padding:16px; display:grid; gap:12px;">
      <label style="display:grid; gap:6px;">
        <span>Heartbeat interval (ms)</span>
        <input data-watchdog-interval type="number" min="1000" step="500" value="5000" />
      </label>
      <div style="display:flex; gap:8px;">
        <button data-watchdog-start>Start</button>
        <button data-watchdog-stop>Stop</button>
      </div>
      <div data-watchdog-status>Status: idle</div>
      <div data-watchdog-ticks>Ticks: 0</div>
    </div>
  `

  const intervalInput = tab.root.querySelector('[data-watchdog-interval]') as HTMLInputElement | null
  const startBtn = tab.root.querySelector('[data-watchdog-start]') as HTMLButtonElement | null
  const stopBtn = tab.root.querySelector('[data-watchdog-stop]') as HTMLButtonElement | null
  const statusEl = tab.root.querySelector('[data-watchdog-status]') as HTMLDivElement | null
  const ticksEl = tab.root.querySelector('[data-watchdog-ticks]') as HTMLDivElement | null

  let tickCount = 0

  const unregisterProcess = ctx.processes.register('watchdog-loop', (process) => {
    let counter = 0
    const intervalMs = Math.max(1000, Number((process.payload as any)?.intervalMs) || 5000)

    process.ready()

    const timer = setInterval(() => {
      counter += 1
      process.heartbeat()
      process.send({
        type: 'tick',
        count: counter,
        at: Date.now(),
      })
    }, intervalMs)

    const unsubStop = process.onStop(() => {
      clearInterval(timer)
      process.complete()
    })

    return () => {
      unsubStop()
      clearInterval(timer)
    }
  })

  startBtn?.addEventListener('click', () => {
    tickCount = 0
    if (ticksEl) ticksEl.textContent = 'Ticks: 0'

    ctx.sendToBackend({
      type: 'start_loop',
      intervalMs: Number(intervalInput?.value || 5000),
    })
  })

  stopBtn?.addEventListener('click', () => {
    ctx.sendToBackend({ type: 'stop_loop' })
  })

  const unsubBackend = ctx.onBackendMessage((payload: any) => {
    if (payload?.type === 'watchdog_status' && statusEl) {
      statusEl.textContent = `Status: ${payload.state}${payload.exitReason ? ` (${payload.exitReason})` : ''}${payload.error ? ` - ${payload.error}` : ''}`
    }

    if (payload?.type === 'watchdog_tick' && ticksEl) {
      tickCount = Number(payload.count) || tickCount + 1
      ticksEl.textContent = `Ticks: ${tickCount}`
    }
  })

  return () => {
    unregisterProcess()
    unsubBackend()
    tab.destroy()
  }
}
```

### How It Works

1. The frontend registers a `watchdog-loop` handler with `ctx.processes.register(...)`.
2. The user clicks **Start**, and the frontend sends a simple `start_loop` message to the backend.
3. The backend calls `spindle.frontendProcesses.spawn(...)` with startup and heartbeat timeouts.
4. The frontend process calls `process.ready()`, then emits `process.heartbeat()` on every interval tick.
5. Every tick is sent back to the backend with `process.send(...)`, and the backend forwards a UI update with `spindle.sendToFrontend(...)`.
6. If the user clicks **Stop**, the backend requests shutdown with `spindle.frontendProcesses.stop(...)`, the frontend receives `process.onStop(...)`, clears its timer, and calls `process.complete()`.
7. If the loop freezes and stops heartbeating, the host marks it `timed_out` and emits that lifecycle event back into the backend worker.

### Why This Pattern Matters

This gives you a backend-owned lifecycle for frontend work without exposing raw browser `process.*` semantics.

Use it when you need:

- a sync loop the backend can monitor
- a frozen-script watchdog
- graceful stop/restart behavior
- per-user frontend workers with explicit lifecycle events

For ordinary one-shot UI messages, the simpler `ctx.sendToBackend()` / `spindle.sendToFrontend()` path is still the right tool.

### Related Docs

- [Backend Frontend Process Lifecycle](https://docs.lumiverse.chat/backend-api/frontend-processes/)
- [Frontend Process Lifecycle](https://docs.lumiverse.chat/frontend-api/processes/)
- [Frontend-to-Backend Communication](https://docs.lumiverse.chat/frontend-api/backend-communication/)

---

# 67. Backend Process Watchdog

Source: https://docs.lumiverse.chat/examples/backend-process-watchdog/

Description: Build extensions for Lumiverse using Spindle

## Backend Process Watchdog

A backend-only example that spawns a supervised backend subprocess, heartbeats it, relays process-scoped messages, and shuts it down cleanly.

### spindle.json

```
{
  "version": "1.0.0",
  "name": "Backend Watchdog Demo",
  "identifier": "backend_watchdog_demo",
  "author": "Dev",
  "github": "https://github.com/dev/backend-watchdog-demo",
  "homepage": "https://github.com/dev/backend-watchdog-demo",
  "permissions": [],
  "entry_backend": "dist/backend.js"
}
```

### src/backend.ts

```
declare const spindle: import('lumiverse-spindle-types').SpindleAPI

const activeByUser = new Map<string, string>()

spindle.onFrontendMessage(async (payload: any, userId) => {
  switch (payload?.type) {
    case 'start_loop': {
      const intervalMs = Math.max(1000, Math.min(30_000, Number(payload.intervalMs) || 5000))

      const process = await spindle.backendProcesses.spawn({
        entry: 'dist/backend-processes/watchdog.js',
        kind: 'watchdog-loop',
        key: 'main',
        userId,
        payload: { intervalMs },
        startupTimeoutMs: 10_000,
        heartbeatTimeoutMs: intervalMs * 2 + 2000,
        replaceExisting: true,
      })

      activeByUser.set(userId, process.processId)

      spindle.sendToFrontend({
        type: 'watchdog_status',
        processId: process.processId,
        state: 'starting',
        intervalMs,
      }, userId)
      break
    }

    case 'stop_loop': {
      const processId = activeByUser.get(userId)
      if (!processId) return

      await spindle.backendProcesses.stop(processId, {
        userId,
        reason: 'user_requested',
      })
      break
    }
  }
})

spindle.backendProcesses.onMessage((event) => {
  if ((event.payload as any)?.type !== 'tick') return

  spindle.sendToFrontend({
    type: 'watchdog_tick',
    processId: event.processId,
    at: (event.payload as any).at,
    count: (event.payload as any).count,
  }, event.userId)
})

spindle.backendProcesses.onLifecycle((event) => {
  if (event.userId) {
    if (activeByUser.get(event.userId) === event.processId) {
      if (['stopped', 'completed', 'failed', 'timed_out'].includes(event.state)) {
        activeByUser.delete(event.userId)
      }
    }

    spindle.sendToFrontend({
      type: 'watchdog_status',
      processId: event.processId,
      state: event.state,
      error: event.error,
      exitReason: event.exitReason,
    }, event.userId)
  }
})

spindle.log.info('Backend watchdog demo loaded')
```

### src/backend-processes/watchdog.ts

```
import type { SpindleBackendProcessContext } from 'lumiverse-spindle-types'

export default function setup(process: SpindleBackendProcessContext) {
  let counter = 0
  const intervalMs = Math.max(1000, Number((process.payload as any)?.intervalMs) || 5000)

  process.ready()

  const timer = setInterval(() => {
    counter += 1
    process.heartbeat()
    process.send({
      type: 'tick',
      count: counter,
      at: Date.now(),
    })
  }, intervalMs)

  const unsubStop = process.onStop(() => {
    clearInterval(timer)
    process.complete()
  })

  return () => {
    unsubStop()
    clearInterval(timer)
  }
}
```

### Build Note

Your extension build must emit the child entry to the exact path you pass to `spawn()`.

In the example above, `src/backend-processes/watchdog.ts` needs to build to:

```
dist/backend-processes/watchdog.js
```

### How It Works

1. The user clicks **Start**, and the frontend sends a simple `start_loop` message to the backend.
2. The backend calls `spindle.backendProcesses.spawn(...)` with startup and heartbeat timeouts.
3. The child entry calls `process.ready()`, then emits `process.heartbeat()` on every interval tick.
4. Every tick is sent back to the parent backend runtime with `process.send(...)`, and the backend forwards a UI update with `spindle.sendToFrontend(...)`.
5. If the user clicks **Stop**, the backend requests shutdown with `spindle.backendProcesses.stop(...)`, the child receives `process.onStop(...)`, clears its timer, and calls `process.complete()`.
6. If the child freezes and stops heartbeating, the host marks it `timed_out` and terminates only that child subprocess.

### Why This Pattern Matters

This gives you host-owned kill authority for risky backend loops without unloading the whole extension runtime.

Use it when you need:

- a watchdog around potentially blocking backend code
- graceful stop/restart behavior for isolated child work
- a recoverable boundary around code that might wedge its own event loop
- parent/child backend messaging without exposing the full `spindle` API inside the child

For ordinary backend work, keep the logic in `backend.ts` and use the main `spindle.*` APIs directly.

### Related Docs

- [Backend Process Lifecycle](https://docs.lumiverse.chat/backend-api/backend-processes/)
- [Frontend Process Lifecycle](https://docs.lumiverse.chat/backend-api/frontend-processes/)
- [Runtime Modes](https://docs.lumiverse.chat/getting-started/runtime/)

---

# 68. Macro Interceptor

Source: https://docs.lumiverse.chat/backend-api/macro-interceptor/

Description: Build extensions for Lumiverse using Spindle

## Macro Interceptor

> **Permission required: macro_interceptor**

Macro interceptors run at the top of `MacroEvaluator.evaluate()`, once per fixed-point iteration, before Lumi parses the template. They receive the raw template plus a read-only env snapshot, and return a transformed template or `void` to pass through.

```
spindle.registerMacroInterceptor(async (ctx) => {
  if (!ctx.template.includes('{{my_macro')) return
  return myInWorkerEvaluator(ctx.template, ctx.env)
}, 100)
```

Use this when per-macro RPC cost dominates iteration-heavy templates (`{{#each LARGE_LIST}}…{{my_macro}}…{{/each}}`). For single macros, prefer `registerMacro`.

### Parameters

| Param | Type | Description |
| --- | --- | --- |
| handler | (ctx: MacroInterceptorCtx) => Promise<string \\| void> | Returns the transformed template, or void to pass through |
| priority | number | Optional. Lower values run first. Default: 100 |

One interceptor per extension; a second registration replaces the first.

### Context Object

```
interface MacroInterceptorCtx {
  template: string
  env: { commit, names, character, chat, system, variables: { local, global, chat }, dynamicMacros, extra }
  commit: boolean
  phase: "prompt" | "display" | "response" | "other"
  sourceHint?: string
  userId?: string
}
```

`env` is a structured-clone snapshot. Persist state via `spindle.variables.*`, not the snapshot.

`env.dynamicMacros` carries per-call macro overrides supplied by the caller (`Record<string, string>`). The display-regex pipeline (`phase: "display"`) sets `chat_index` to the rendered message's index in the chat, which lets handlers compute per-message context that registered macros cannot reach on their own. Other callers may set additional fields.

### Composition Order

Multiple interceptors run in priority order (lower first), with registration order as the tie-breaker. Each interceptor receives the previous one's returned template.

If a returned template no longer contains `{{`, the iteration's parse and dispatch are skipped.

### Timeout

Each interceptor runs inside a 10-second wall-clock budget. On timeout or thrown error: the chain logs the failure and forwards the previous template to the next handler. Macro evaluation itself never aborts.

> **Users notice the wait**
>
> The interceptor fires inside every macro evaluation, including prompt assembly. Slow handlers add visible latency before the first streamed token.

### Macro Interceptor vs Interceptor vs Context Handler

| Hook | When it fires | What it changes |
| --- | --- | --- |
| Macro Interceptor | Per template, before parse | The raw template |
| Context Handler | Before prompt assembly | The generation context |
| Interceptor | After assembly, before LLM call | The outgoing message array |

---

# 69. World Info Interceptor

Source: https://docs.lumiverse.chat/backend-api/world-info-interceptor/

Description: Build extensions for Lumiverse using Spindle

## World Info Interceptor

> **Permission required: generation**

World info interceptors run _before_ world info activation. They receive the candidate entries plus the current chat state, and return a list of entry IDs to disable for this turn and/or per-entry content overrides.

```
spindle.registerWorldInfoInterceptor(async (ctx) => {
  const disabled: string[] = []
  for (const entry of ctx.entries) {
    if (entry.constant && ctx.chatTurn < 5) disabled.push(entry.id)
  }
  return { disabled }
}, 100)
```

Use this when an entry's stored fields can't express the activation rule (turn-based gates, sticky flags, external state lookups, content rewrites driven by retrieval).

### Parameters

| Param | Type | Description |
| --- | --- | --- |
| handler | (ctx: WorldInfoInterceptorCtx) => Promise<WorldInfoInterceptorResult \\| void> | Returns disable + content-override decisions, or void to pass through |
| priority | number | Optional. Lower values run first. Default:100 |

One interceptor per extension; a second registration replaces the first.

### Context Object

```
interface WorldInfoInterceptorCtx {
  chatId: string
  characterId: string
  userId?: string
  entries: WorldInfoInterceptorEntry[]
  messages: WorldInfoInterceptorMessage[]
  chatTurn: number
  chatMetadata: Record<string, unknown>
}

interface WorldInfoInterceptorEntry {
  id: string
  world_book_id: string
  comment: string
  disabled: boolean
  constant: boolean
  extensions: Record<string, unknown>
  key: string[]
  keysecondary: string[]
  position: number
  depth: number
  priority: number
  probability: number
  use_probability: boolean
  content: string
  automation_id: string | null
  selective: boolean
  selective_logic: number
  match_whole_words: boolean
  case_sensitive: boolean
  use_regex: boolean
  prevent_recursion: boolean
  exclude_recursion: boolean
  delay_until_recursion: boolean
  scan_depth: number | null
  order_value: number
}

interface WorldInfoInterceptorMessage {
  id: string
  role: "system" | "user" | "assistant"
  content: string
  is_user: boolean
  is_greeting: boolean
  greeting_index?: number
  swipe_id: number
  index_in_chat: number
}
```

`entries` reflects the current state of the chain: each interceptor sees the previous one's mutations. `disabled: true` on an incoming entry can mean either "stored as disabled" or "an earlier interceptor disabled it"; use `extensions` to mark your own provenance if you need to tell them apart.

`chatMetadata` is the chat-level metadata blob. Persist cross-turn state here via `spindle.chats.update`; the snapshot is read-only.

### Return Value

```
interface WorldInfoInterceptorResult {
  disabled?: string[]
  enabled?: string[]
  forced?: string[]
  mutated?: { id: string; content?: string }[]
}
```

Return `void` (or omit all arrays) for a no-op pass-through. The four axes are independent:

| Field | Effect |
| --- | --- |
| disabled | Forces disabled: true. Wins against any enabled/forced vote anywhere in the chain. |
| enabled | Un-flips a stored disabled: true. No effect on entries already enabled or on entries any handler voted to disable. |
| forced | Sets constant: true for this turn (activates regardless of key match). No effect if any handler voted to disable. Independent of enabled. To force a stored-disabled entry, vote both enabled and forced. |
| mutated | Replaces content for this turn only; the stored entry is unchanged. Applies regardless of activation state. |

Mutating an entry that another interceptor disabled is allowed but inert.

### Composition Order

Multiple interceptors run in priority order (lower first), with registration order as the tie-breaker. Each interceptor receives the previous one's mutations applied to the entry list. There is no cap on chain depth.

Vote-off precedence is the chain's invariant: once any handler votes `disabled` for an entry, no later handler's `enabled` or `forced` can revive it. This makes per-handler reasoning order-independent on the disable axis.

Content overrides accumulate last-write-wins: if two handlers set `content` for the same entry, the higher-priority handler (later in the chain) wins.

### Permission Scope

`registerWorldInfoInterceptor` requires the `generation` permission — the same gate that covers `registerInterceptor` and `registerContextHandler`. No additional permission is needed for content overrides.

### Timeout

Each interceptor runs inside a 10-second wall-clock budget. On timeout or thrown error: the chain logs the failure and forwards the previous entry list to the next handler. World info activation itself never aborts.

> **Users notice the wait**
>
> The interceptor fires before activation, which fires before prompt assembly, which fires before the LLM call. Slow handlers add visible latency before the first streamed token.

### World Info Interceptor vs Context Handler vs Interceptor

| Hook | When it fires | What it changes |
| --- | --- | --- |
| World Info Interceptor | Before world info activation | Per-entry disable + content overrides |
| Context Handler | Before prompt assembly | The generation context |
| Interceptor | After assembly, before LLM call | The outgoing message array |

---

# 70. Message Content Processor

Source: https://docs.lumiverse.chat/backend-api/message-content-processor/

Description: Build extensions for Lumiverse using Spindle

## Message Content Processor

> **Permission required: chat_mutation**

Message content processors run before a user-initiated message write reaches the database. They can transform `content` and `extra` so the stored row and every WebSocket subscriber see the transformed version on first paint.

```
spindle.registerMessageContentProcessor(async (ctx) => {
  if (!ctx.content.includes('{{my_macro}}')) return

  return {
    content: ctx.content.replaceAll('{{my_macro}}', 'resolved value'),
  }
}, 50) // priority: lower runs first (default: 100)
```

Use this when the transform belongs on the stored message itself, not just on the in-flight LLM call.

### Parameters

| Param | Type | Description |
| --- | --- | --- |
| handler | (ctx: MessageContentProcessorCtx) => Promise<MessageContentProcessorResult \\| void> | Receives the about-to-be-committed content; returns a patch, or void to pass through |
| priority | number | Optional. Lower values run first. Default:100 |

### Context Object

```
interface MessageContentProcessorCtx {
  chatId: string
  messageId?: string                              // undefined for "create"
  content: string
  extra?: Record<string, unknown>                 // populated with { role, is_user } for "render"
  origin: "create" | "update" | "swipe_add" | "swipe_update" | "render"
  swipeIndex?: number                             // set for "swipe_update"
  userId: string                                  // pass to operator-scoped Spindle calls
}
```

#### Origin values

| Origin | Route | Notes |
| --- | --- | --- |
| "create" | POST /api/v1/chats/:chatId/messages | New message row. |
| "create" | POST /chats, POST /group, POST /:id/members/:characterId | Auto-inserted greeting. The chain fires after insert; a follow-up update is written if the handler modifies content or extra. |
| "update" | PUT /api/v1/chats/:chatId/messages/:id | Edits an existing message's content or extra. |
| "swipe_add" | POST /api/v1/chats/:chatId/messages/:id/swipe (with content) | Appends a new swipe. |
| "swipe_update" | PUT /api/v1/chats/:chatId/messages/:id/swipe/:idx | Rewrites the swipe at swipeIndex. |
| "render" | POST /api/v1/chats/:chatId/display-preprocess AND POST /api/v1/regex-scripts/apply | Per-render transform for display only. Output feeds the display-regex pass and final paint. Does not write to the message row. |

Returned `extra` is ignored on swipe origins: swipes share the parent message's `extra`, which `addSwipe` and `updateSwipe` cannot patch. Only `content` is honored.

Returned `extra` is also ignored on `render`. There is no row to mutate, so only `content` is honored.

Cycling through existing swipes (`{direction: "left"|"right"}`) does not fire the hook; no content changes.

#### Render origin

`render` is a non-persisting origin. The frontend calls `POST /api/v1/chats/:chatId/display-preprocess` once per visible message, the chain runs in the same priority order as write-time origins, and the returned content feeds into the display-regex pass before the host's `richHtmlSanitizer` paints it.

The transformed content is visible only on the rendered message. It is invisible to:

- `spindle.chat.getMessages()` and any other read of the stored row
- write-time origins (`create`, `update`, `swipe_add`, `swipe_update`)
- chat memory embeddings, prompt assembly, and exports

Use `render` for per-render rewrites that depend on transient or per-message context (chat-var values, the message's own position, etc.) and would pollute history if persisted. Use a write-time origin when the transform belongs on the stored message itself.

The render context populates `extra` with hints from the calling frontend:

| Field | Type | Description |
| --- | --- | --- |
| extra.role | string | "user", "assistant", or "system". |
| extra.is_user | boolean | Mirror of role === "user". |

`messageId` is set on the context when the rendered message has one. The route accepts an optional `messageIndex` body field that lands on `extra.messageIndex` if supplied by the caller.

> **The render origin fires twice per visible message**
>
> Both `/display-preprocess` and `/regex-scripts/apply` invoke the chain so the body the regex pipeline sees matches the body destined for the frontend. Both calls pass identical `(chatId, messageId, content)`. Handlers doing non-trivial work should dedupe with a small content-hash cache keyed by `(chatId, messageId, fnv1a(content))` so the second invocation is a Map lookup. Invalidate the cache on `CHAT_CHANGED` (var change), `MESSAGE_EDITED`, `MESSAGE_SWIPED`, and `MESSAGE_DELETED`.

### Return Value

```
interface MessageContentProcessorResult {
  content?: string
  extra?: Record<string, unknown>
}
```

Return `undefined` or `void` to pass through. Otherwise:

- `content`: if present, replaces the content for downstream processors and the database write.
- `extra`: if present, shallow-merges into the existing `extra` (omitted keys preserved, included keys overwrite).

### Composition Order

Multiple processors run in priority order (lower first, default `100`), with registration order as the tie-breaker. Each processor sees the previous one's returned patch.

### Timeout

Each processor runs inside a 10-second wall-clock budget. On timeout or thrown error: the chain logs the failure and forwards the previous content to the next handler. The write still proceeds.

> **Users notice the wait**
>
> The processor fires before the database write. Every millisecond of handler work is a millisecond of visible latency on send, edit, or swipe. Keep the hook tight.

### Message Content Processor vs Interceptor vs Context Handler

| Hook | When it fires | What it changes |
| --- | --- | --- |
| Context Handler | Before prompt assembly | The generation context |
| Interceptor | After assembly, before LLM call | The outgoing message array |
| Message Content Processor | Before the message row is written to the database | The content and extra of a user-initiated message write |

---

# 71. HTML Islands

Source: https://docs.lumiverse.chat/frontend-api/html-islands/

Description: Build extensions for Lumiverse using Spindle

## HTML Islands

Self-contained styled HTML in chat messages is auto-extracted into a Shadow DOM container ("island"). This isolates card `<style>` rules from the chat UI and prevents markdown from corrupting interactive markup.

### Detection

A block-level element (`<div>`, `<section>`, `<article>`, `<aside>`, `<nav>`, `<main>`, `<header>`, `<footer>`, `<form>`, `<fieldset>`, `<figure>`, `<details>`) or a full HTML wrapper (`<html>`, `<body>`) becomes an island when its content contains either a `<style>` tag or three or more `style="..."` attributes.

Standalone `<style>` blocks not inside a wrapper element are extracted together with any subsequent sibling HTML, including complete document-shaped markup.

### Markdown inside widget elements

Plain text inside `<button>`, `<h1>`–`<h6>`, `<select>`, `<option>`, `<textarea>`, `<label>`, and `<summary>` is not reparsed as block-level markdown — lines starting with `+`, `-`, `*`, or `#` render as the literal characters rather than being converted into lists or nested headings, while inline emphasis, inline code, and links still work as expected.

### Opting out with data-no-island

Add `data-no-island` to the outer block element's opening tag to render its content inline instead of inside a shadow root:

```
<div data-no-island>
  <style>
    .my-panel { color: red; }
  </style>
  <div class="my-panel">Inline with the rest of the message.</div>
</div>
```

Useful when content needs:

- document-level click delegation (e.g. `[data-extension-trigger]` listeners on `document`)
- CSS cascade into surrounding DOM
- access from a `MutationObserver` watching the message subtree

The attribute may appear anywhere on the opening tag, including across multiple lines. Standalone `<style>` blocks cannot be opted out directly. Wrap them in a `<div data-no-island>` if you need them inline.

> **You own scoping and safety**
>
> Opting out disables both style isolation and the markdown-safety wrapper. Scope your selectors with a unique class prefix to avoid collisions with the chat UI, and ensure markdown will not misinterpret your content.

---

# 72. Extension-Owned Character Gallery

Source: https://docs.lumiverse.chat/examples/character-gallery/

Description: Build extensions for Lumiverse using Spindle

## Extension-Owned Character Gallery

A small full-stack example that generates character-scoped images, stores them with extension ownership tags, and renders a thumbnail gallery using `spindle.images.list()`.

### spindle.json

```
{
  "version": "1.0.0",
  "name": "Character Gallery",
  "identifier": "character_gallery",
  "author": "Dev",
  "github": "https://github.com/dev/character-gallery",
  "homepage": "https://github.com/dev/character-gallery",
  "permissions": ["images", "image_gen", "chats"],
  "entry_backend": "dist/backend.js",
  "entry_frontend": "dist/frontend.js"
}
```

### src/backend.ts

```
declare const spindle: import('lumiverse-spindle-types').SpindleAPI

type GalleryRequest =
  | { type: 'gallery_refresh' }
  | { type: 'gallery_generate'; prompt: string }

async function getActiveCharacterGallery(userId?: string) {
  const activeChat = await spindle.chats.getActive(userId)
  if (!activeChat) {
    return {
      chatId: null,
      characterId: null,
      images: [],
    }
  }

  const result = await spindle.images.list({
    onlyOwned: true,
    characterId: activeChat.character_id,
    specificity: 'sm',
    limit: 24,
    userId,
  })

  return {
    chatId: activeChat.id,
    characterId: activeChat.character_id,
    images: result.data,
  }
}

async function sendGallery(userId?: string) {
  const gallery = await getActiveCharacterGallery(userId)
  spindle.sendToFrontend({ type: 'gallery_state', ...gallery }, userId)
}

spindle.onFrontendMessage(async (payload: GalleryRequest, userId) => {
  if (payload.type === 'gallery_refresh') {
    await sendGallery(userId)
    return
  }

  if (payload.type === 'gallery_generate') {
    const activeChat = await spindle.chats.getActive(userId)
    if (!activeChat) {
      spindle.sendToFrontend({
        type: 'gallery_error',
        error: 'Open a chat before generating gallery images.',
      }, userId)
      return
    }

    await spindle.imageGen.generate({
      prompt: payload.prompt,
      owner_character_id: activeChat.character_id,
      owner_chat_id: activeChat.id,
      userId,
    })

    await sendGallery(userId)
  }
})

spindle.on('CHAT_SWITCHED', async (_payload, userId) => {
  await sendGallery(userId)
})

spindle.log.info('Character Gallery loaded!')
```

### src/frontend.ts

```
import type { SpindleFrontendContext } from 'lumiverse-spindle-types'

export function setup(ctx: SpindleFrontendContext) {
  const removeStyle = ctx.dom.addStyle(`
    .cg-panel {
      margin: 12px;
      padding: 12px;
      border: 1px solid var(--lumiverse-border);
      border-radius: var(--lumiverse-radius);
      background: var(--lumiverse-fill-subtle);
    }
    .cg-row {
      display: flex;
      gap: 8px;
      margin-bottom: 10px;
    }
    .cg-row input {
      flex: 1;
      min-width: 0;
      padding: 8px 10px;
      border: 1px solid var(--lumiverse-border);
      border-radius: var(--lumiverse-radius);
      background: var(--lumiverse-fill);
      color: var(--lumiverse-text);
    }
    .cg-row button {
      padding: 8px 12px;
      border: 1px solid var(--lumiverse-border);
      border-radius: var(--lumiverse-radius);
      background: var(--lumiverse-fill);
      color: var(--lumiverse-text);
      cursor: pointer;
    }
    .cg-status {
      font-size: 12px;
      color: var(--lumiverse-text-muted);
      margin-bottom: 10px;
    }
    .cg-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(72px, 1fr));
      gap: 8px;
    }
    .cg-grid img {
      width: 100%;
      aspect-ratio: 1 / 1;
      object-fit: cover;
      border-radius: calc(var(--lumiverse-radius) - 2px);
      border: 1px solid var(--lumiverse-border);
      background: var(--lumiverse-fill);
    }
  `)

  ctx.dom.inject('body', `
    <div class="cg-panel">
      <div class="cg-row">
        <input class="cg-prompt" placeholder="Prompt a new character image..." />
        <button class="cg-generate">Generate</button>
      </div>
      <div class="cg-status">Loading gallery...</div>
      <div class="cg-grid"></div>
    </div>
  `)

  const promptInput = ctx.dom.query('.cg-prompt') as HTMLInputElement | null
  const generateBtn = ctx.dom.query('.cg-generate') as HTMLButtonElement | null
  const statusEl = ctx.dom.query('.cg-status')
  const gridEl = ctx.dom.query('.cg-grid')

  function renderGallery(payload: any) {
    if (!statusEl || !gridEl) return

    if (!payload.characterId) {
      statusEl.textContent = 'Open a chat to see this extension\'s character gallery.'
      gridEl.innerHTML = ''
      return
    }

    statusEl.textContent = `Character ${payload.characterId} · ${payload.images.length} extension-owned image(s)`
    gridEl.innerHTML = payload.images
      .map((image: any) => `<img src="${image.url}" alt="${image.original_filename || 'Gallery image'}" />`)
      .join('')
  }

  generateBtn?.addEventListener('click', () => {
    const prompt = promptInput?.value.trim() || ''
    if (!prompt) return

    statusEl && (statusEl.textContent = 'Generating image...')
    ctx.sendToBackend({ type: 'gallery_generate', prompt })
  })

  const unsub = ctx.onBackendMessage((payload: any) => {
    if (payload.type === 'gallery_state') {
      renderGallery(payload)
    } else if (payload.type === 'gallery_error' && statusEl) {
      statusEl.textContent = payload.error
    }
  })

  ctx.sendToBackend({ type: 'gallery_refresh' })

  return () => {
    unsub()
    removeStyle()
    ctx.dom.cleanup()
  }
}
```

### How It Works

1. The backend resolves the active chat, then uses `activeChat.character_id` as the gallery scope.
2. New generated images are saved with `owner_character_id`, `owner_chat_id`, and automatic `owner_extension_identifier` tagging.
3. `spindle.images.list({ onlyOwned: true, characterId, specificity: 'sm' })` returns only this extension's thumbnails for the active character.
4. The frontend renders `ImageDTO.url` directly, so it does not need to rebuild `/api/v1/images/...` paths manually.

### Why This Pattern Matters

- `onlyOwned: true` avoids pulling every image the user has ever uploaded.
- `characterId` keeps the gallery scoped to the current character.
- `specificity: 'sm'` returns thumbnail-sized image URLs that are better suited for lists and grids.
