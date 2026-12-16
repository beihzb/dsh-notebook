# @beihaizb/dsh-notebook v0.4.3

Compatibility release for DeepSeek Harness **0.3.0-rc.2**.

## Why

DSH 0.3.0-rc.2 refuses to load a plugin whose declared DSH requirements exclude
the running runtime. Notebook 0.4.2 declared
`@deepseek-ai/dsh-tools: ^0.1.0-rc.6 || ^0.2.0-rc.1` and had no `engines.dsh`,
so the launcher skipped the whole bundle at startup.

Once the declaration passes, a second 0.3.0 change is fatal to the old code:
`connection.requestRejection()` was removed (in 0.2.2-rc.3) and WebServer route
admission now defaults to `required`. Notebook's `/nb` prefix handler called
that removed function on every request, so every panel load, `/nb/cm.js`,
cell run and kernel call would have failed with HTTP 500 after the bundle
loaded.

## What changed

- **Declarations.** Added `engines.dsh: ^0.3.0-rc.2`; `@deepseek-ai/dsh-tools`
  peer is now `^0.3.0-rc.2`, `@deepseek-ai/cordis` is `~4.2.0`, and a
  `react: ^19.3.1` peer records the React 19 client runtime. `dsh.client.inject`
  also names `@deepseek-ai/dsh-client-ui-conversation` (the client row that
  provides `uiConversation` and declares the `conversation.view` /
  `conversation.input.dock` slots used here), alongside `ui-renderer`.
- **`/nb` authentication.** The `/nb` route is registered with
  `auth: "required"` and no longer calls `connection.requestRejection`
  (removed in DSH 0.3.0); `connection` is dropped from the plugin's `inject`
  list. The platform's route admission performs the same Host/Origin +
  login-cookie fence before the handler runs. Request-body cap (32 MB) is
  unchanged.
- **Client.** React 19 compatibility was audited: the hand-written client uses
  only `createElement` + hooks + an error boundary (`getDerivedStateFromError` /
  `componentDidCatch`) and has no removed React 18 APIs. `uiConversation`,
  `conversation.view`, `conversation.input.dock`, `SessionSnapshot.blank`,
  `inputActions`, `ConversationBinding.activate` and the blank-session
  `isActive: () => true` mechanism are all still present in 0.3.0. The view
  builder's `empty` field is now `null` instead of a function.
- **Host.** Tool registration (`ctx.tools.register(defineTool(...))`), the
  `session/disposed` cleanup, `session.id/header.parentSession/cwd`,
  `ctx.get("sandboxPolicy")`, `/nb` routes and the Python/R kernel sidecar are
  unchanged and compatible with 0.3.0-rc.2.
- **Docs.** Compatibility section, install pins and the `/nb` authentication
  note now describe 0.3.0-rc.2+; DSH 0.2.x and older lines stay on 0.4.2.

Not in this release: the worktree/`workingDirectory` projection cwd semantics
(`SessionHeader.cwd` remains the creation directory) and remote execution-host
use of `nb_*` tools (the tools stay local-host only, as before). Candidate
follow-ups, not regressions introduced here.

## Verification

- `node --check lib/index.js` and `node --check lib/client.js` pass;
  `pytest tests/test_kernel_introspection.py` passes (3 passed) in the
  `scRNAv2` environment; existing client/CPU/scroll static checks
  (`tmp/verify-0.3.1.mjs`, `tmp/verify-0.4.0.mjs`, `tmp/verify-scroll-restore.mjs`,
  `tmp/verify-cpu-hint.mjs`) pass.
- Isolated `dsh --profile web-dev` instance on 0.3.0-rc.2 (port 3099) with the
  local build:
  - the bundle loads with no compatibility skip; the blank-session
    "📓 Open Notebook in this session" entry and the View tabs appear;
  - unauthenticated `GET /nb/cm.js`, `POST /nb/get` and `POST /nb/save` return
    **401**; the page's same-origin requests succeed;
  - opening a 60-cell notebook, running a Python cell (`print(6*7)` → `42`),
    saving the `.ipynb` (valid 60-cell v4.5 file), and the `nb_get` model tool
    all work; `window.dnbCM` loads `/nb/cm.js`;
  - switching 对话 ↔ Notebook on the 60-cell notebook restores the exact scroll
    position (`scrollTop` 6000 → 6000; top cell `e2e-md-29` at `-127 px` before
    and after; `restored: true`), with the shell's real scroller resolved as
    `.wSkVaW_scrollBody`.

## Upgrade

```sh
dsh plugin --profile web add @beihaizb/dsh-notebook@0.4.3
```

Then restart `dsh web`.
