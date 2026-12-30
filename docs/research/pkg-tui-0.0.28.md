# Research: pinned `pkg/tui` 0.0.28 surface for `btd` (#41)

Sources (primary, pinned): Blood tag `v0.0.28` = commit
`c3b7430d145ebedb7248e0b92a86780d14c8c211` — the exact commit `package.lock` already
pins for `.Blood` deps (`bsqlite`, `verify`) in this repo. The installed toolchain at
`~/.local/share/mise/installs/http-blood/0.0.28/` ships **no `pkg/tui` source** (only
`share/guide`, `share/skill`, `std-store`); `~/.cache/blood/pkgs/` currently holds only
`bsqlite`/`verify`. So `tui` arrives the same way `bsqlite` did: a locked `.Blood` dep
fetched from `anomalyco/blood` at `refs/tags/v0.0.28`, `path: "pkg/tui"`. All citations
below are `pkg/tui/…` / `pkg/terminal/…` / `apps/bpm/…` **at v0.0.28** unless marked HEAD.

## Entry points

- `tui.run<S, Msg>(rt, state, config, wch, rx_ch, draw, on, on_event) -> i32`
  (`engine/settle.blood:765`), `needs { terminal.HostSys, terminal.TermWakeCtlSys,
  std.os.Libc, std.os.ExitCleanup, std.sys.Env }`. It opens its own host via
  `tui.open_host(config)` (`engine/host.blood:560`, same `needs` minus `TermWakeCtlSys`),
  then loops: drain ≤256 queued `rx_ch` messages → render/flush if dirty → `poll_host`
  with `min(tick_ms deadline, settle-retry 16ms, decoder deadline)` → decode → dispatch.
  `draw: |mut S, mut View<Msg>| -> ()`, `on: |mut S, move Msg| -> Action`,
  `on_event: |mut S, terminal.Event, [u8]| -> Action` (third arg = uncompacted `rt.rx`
  bytes, so `Event.Paste` spans stay valid during the callback).
- Caller must supply: a `Runtime` (`Runtime.new<Msg>(cols, rows, mode: ui.tokens.Theme,
  caps: terminal.Caps, config)` — `runtime.blood:102`), a `terminal.WakeChannel`
  (`terminal.WakeChannel.open()`, linear, `defer …close`), and a
  `std.sync.Channel<Msg>` inbox. Starting size is only a hint: `run` resizes from
  `host.size()` and follows resizes (`engine/settle.blood:794`).
- `Action` = `.None | .Redraw | .Quit` (`runtime.blood:7`). `.Redraw` marks dirty;
  `.Quit` exits through `terminal.Host.close` (restores modes/alt-screen, clears
  progress). **Unhandled Ctrl-C quits by default**: if an event routes to no widget
  message and `on_event` returns `.None` for a Ctrl-C key (`is_ctrl_c`, press/repeat,
  ctrl+`c`/`C`/byte 3), the loop quits (`engine/settle.blood:656,689`); returning
  `.Redraw` for it suppresses the quit. `q` is *not* built in — apps map it in
  `on_event` (README counter example; bpm `Ui.on_event`).
- Non-TTY: `run_with_host` checks `h.is_tty()` first and returns `Host.close(move h)`
  immediately (`engine/settle.blood:790`) — it will not render to a pipe, and the i32
  status is the host-close status (0 on a clean close of an inactive host), **not** a
  diagnostic. A guarded app must check TTY itself before calling it (see bpm below).
- `RunConfig` defaults (`runtime.blood:14`): `alt_screen: true, inline_rows: 0`
  (=12 when inline, `engine/host.blood:553`), `mouse: true` (auto-off when
  `alt_screen: false`), `kitty: true` (effective only if `caps.kitty_keyboard`),
  `probes: true, tick_ms: 0` (0 = no periodic tick; when >0, expiry just marks dirty —
  it does not itself call `on`), `title: ""`, `init_cap: 256`.

## Kit inventory for a list app (`tui.kit`, pinned)

- `kit/table.blood`: `TableCol { title, width: Sizing, align, sortable=true }`,
  `TableSort { col, desc=true }`, `TableState { selected, offset, sort }` (`Copy`), with
  `new/clamp/select/move_by(delta,row_count,view_rows)->bool /
  toggle_sort(cols,col)->bool` (first press = descending, same column flips;
  non-sortable/out-of-range = no-op) / `visible_bounds` /
  `handle_key(ev,row_count,view_rows)->bool` — Up/`k`, Down/`j`, PageUp/Ctrl+U,
  PageDown/Ctrl+D, Home/`g`, End/`G`, via `tui.matches_chord`, ignores releases.
  Builders: `table_header(v,key,cols,st,gap)`, `table_row(v,row_idx,selected,gap,body)`
  (focusable row, index scope), `table_cell(v,text,col,fg,attrs)`.
  **Caveat:** `Sizing.Hug` columns size per-row (header and each row independently);
  call `table_resolve_widths[_with](cols,rows,st[,v.width_method])` first to align.
  The table does not sort your data — `TableState.sort` is state only.
- `kit/chrome.blood`: `status_bar(v,key,left,right)`, `key_hints(v,key,Vec<KeyHint>)`,
  `tabs(v,key,Vec<TabItem>,active)` (display-only; no click Msg — drive selection from
  `on_event`), `panel`/`card` (`@inline`, trailing body, defaulted `layout: Box`),
  `emit_title`, `resolve_panel_box`/`resolve_card_box`.
- `kit/dialog.blood`: `modal(v,key,title,options: Overlay,body)` (focus-trapping
  overlay), `confirm_dialog(v,key,title,prompt,on_ok,on_cancel,options=ConfirmOptions{})`
  — Cancel + primary-OK buttons, `trap_focus`, `backdrop: true`, and it reflows/stacks/
  truncates its buttons on narrow terminals (min usable ~4×4).
- `kit/feedback.blood`: `toast(v,key,kind: .Info|.Ok|.Warn|.Danger,msg)` (one row,
  `text_untrusted` inside), `spinner_glyph(frame, .Braille|.Ascii)`.
- Leaves (`leaves.blood`, all on `View<Msg>`, return `()`; read `v.last_id()` /
  `v.child_id(key)`): `text`, `text_with_suffix`, `text_untrusted` (the right leaf for
  user/DB strings — strips ESC/C0/C1/BiDi hazards), `span`/`link_span` (inside `rich`),
  `spacer`, `divider`, `button(key,label,on_press,options)` (focusable; Enter/Space/
  click dispatch; `disabled` drops the Msg), `badge`, `progress`, `canvas(key,options)`,
  `input_box(key,display_text,options)` + `input_span`. Attachments on the last node:
  `on_click(msg)`, `on_hover(msg)`, `on_backdrop_click(msg)`.
- Containers (`view.blood`): `box/row/col` (+`_keyed`), `scroll(key,Scroll,body)`,
  `overlay(key,Overlay,body)`, `rich`, `keyed`/`indexed` scopes, `open_*`/`end` linear
  tokens. Higher-level text editing is `tui.text_input`/`text_input_themed` over
  `TextInputState` (`input.blood`) — separate from the leaf `input_box`, which only
  displays text/cursor given to it.

## Event model & routing

- `terminal.Event` (`pkg/terminal/input.blood:100`, `Copy`): `Key { code, mods, kind,
  key=0, us_key=None }` (`kind`: `KEY_PRESS=1/REPEAT=2/RELEASE=3`; `mods`: shift/alt/
  ctrl/super/hyper/meta + lock bits stripped by default), `Mouse { kind, button(0=left),
  col, row, mods, sub_x/sub_y=128 }` (`PRESS/RELEASE/DRAG/MOVE/SCROLL_UP/DOWN/LEFT/RIGHT/
  LEAVE`), `Paste { span }` (bounded 4MiB span into the input buffer; streaming only via
  decoder options), `Focus { gained }`, `Resize { cols, rows, width, height, inband }`,
  plus terminal-answer variants (`Mode, KittyFlags, Background, Foreground, Palette,
  Truecolor, TermVersion, DeviceAttrs, Frames, Unknown, None`). Kitty protocol is
  decoded when negotiated; legacy VT fallback otherwise (README:82). Match keys with
  `tui.chord(code,mods)` + `tui.matches_chord` (`commands.blood:12`) rather than raw
  fields — it ignores releases and tolerates lock-mod noise.
- Routing order in `tui.run` (`engine/settle.blood` `route_key:485`, `route_mouse:517`,
  `dispatch_events:700`): per event, if layout is dirty the frame is re-settled first;
  then `route_event` — Tab/Shift+Tab = focus next/prev (consumed, no Msg); Enter/Space
  on the focused activatable node = its Msg (not for `Input` nodes); mouse press
  (left only) focuses the clicked focusable node *and* dispatches its Msg (bubbling to
  nearest clickable ancestor, stopped by disabled/overlay-trap); hover enters dispatch
  `on_hover` Msgs; resize/focus/background/caps are absorbed by the runtime.
  **Only if routing yields no Msg does `on_event(state, ev, rx)` fire** — so keyboard
  handling for a list lives in `on_event`, mouse-wheel/resize-armed logic too, while
  button/row clicks and Enter-on-focus arrive as `Msg` in `on`. `on_event` returning
  `.None` on an unhandled key changes nothing (except the Ctrl-C rule above).
- Focus auto-syncs after layout: first focusable node in scope gets focus when none is
  set; collapsed/disabled nodes are skipped. Overlay traps (`trap_focus`, modal/
  confirm_dialog) confine Tab and clicks.

## `TestApp` harness — what it can and cannot drive

`harness.blood`: `TestApp.new(cols,rows)` (truecolor/Ghostty caps) / `new_mono`
(dumb/ASCII). Methods: `draw(f:(mut View)->())` (mirrors render incl. settle passes),
`press(code,mods)->Option<u32>` and `click(col,row)->Option<u32>` — these only
`route_event` and hand back a **message index into `rt.view.msgs`**; the test must then
call its own `on(state, msg)` (README test example does exactly this). `feed_bytes(bytes)
-> Vec<Event>` decodes via `step_bytes` but does **not route or dispatch** — use it to
assert decoding, or feed events to `rt.route_event` yourself. `resize`, `tick(dt_ns)`
(virtual clock for `v.now()`), `text()/row(i)/contains(s)/ansi_str()/ansi_len()`,
`audit_frame(decl,laid,grid)` and `audit_focus(rt)` (layout/duplicate-Id/grid/focus
defects — keep off the render path). **It cannot drive `tui.run`**, hosts, channels, or
ticks-as-loop; and it provides no services — a test needing `TodoStore` must wrap its
own `on`/`on_event` dispatch (the harness seams are the draw closure + your update fn).
Service calls are therefore testable only at the app-logic layer bpm uses (pure
`on_event` + manual loop, below), not through `TestApp` itself.

## Dependency declaration for a consumer (`btd/package.blood`)

Pinned `pkg/tui/README.md:9` gives the exact stanza; `pkg/tui/package.blood` (pinned)
declares `caps: [.Env]`, deps `terminal(caps:[.Env],allow_ffi:true)`, `ui.tokens`,
`ui.doc`, `fuzzy`, and `ffi: Ffi {}` (no symbols of its own). For `btd`:

```blood
ffi: Ffi {}
deps: [
    Dep { name: "tui", source: .Blood, caps: [.Env], allow_ffi: true },
    // …existing bsqlite dep…
]
grants: [Grant { via: ["tui", "terminal"], source: .Blood, caps: [.Env], allow_ffi: true }]
```

Notes: `source: .Blood` is required for fetched deps (bpm is in-tree, so it omits it);
the `Grant` is needed because `terminal` is *transitive* via `tui` and needs `.Env` +
FFI pass-through — `blood pkg add tui` prints the precise `Dep`/`Grant` to paste, then
`blood pkg lock` (guide `packages.md:30`). `btd`'s root `caps` already include `.Env`.
`Ffi {}` on the consumer is required because `main` reaches C through the terminal host
even though `btd` bundles no C of its own. Runtime `provide` at the root must cover
`tui.run`'s `needs`: `terminal.HostSys, terminal.TermWakeCtlSys, std.os.Libc,
std.os.ExitCleanup` (+ `std.sys.Env` already needed); `WakeChannel` handles must be
opened/closed on the UI thread (single-owner per process). Root `caps` may also need
`.Tty` only if `btd` code itself needs `std.sys.Stdio.is_tty` beyond what `.Stdio`
covers — verify at lock/check time (open question for #42, not blocking).

## `apps/bpm` patterns worth copying (pinned)

bpm does **not** use `tui.run`: it hand-rolls the loop over `tui.open_host(cfg)` +
`Runtime` (pinned `apps/bpm/tui.blood:1024`), using `render_with_canvas` with a single
`v.canvas("bpm")` and painting a `terminal.Grid` directly. Copy-worthy regardless of
loop choice: (1) **non-TTY guard before any UI** — `std.sys.Stdio.is_tty(1)`
selects snapshot mode; forced-TUI + non-TTY prints a message and returns **exit 2**
after `Host.close` (`tui.blood:1031`); (2) **one shared config** object passed to both
`open_host` and `Runtime.new` so probes/mouse/kitty negotiation stay aligned
(`tui_config()`, `tui.blood:919`); (3) `clean exit on every path` — quit, lost TTY,
flush failure all funnel to `terminal.Host.close(move host).to_u8()` as the return
code, and the host registers an `ExitCleanup` hook so a signal-kill still restores the
terminal (comment `tui.blood:913`); (4) pure `Ui.on_event(ev)->Act` state machine kept
service-free and unit-tested headless, with the actual side-effecting call
(`send_checked`) only in the loop wrapper (`tui.blood:163,980`); (5) its **own**
minimum-size handling: `paint` shows “needs a bigger window” under 40×8
(`tui.blood:533`) — `pkg/tui` has none (below).

## Drift: pinned 0.0.28 vs local repo HEAD (`/home/mike/developer/blood`)

Local HEAD `a272ce95e` is an **ancestor** of v0.0.28 (1290 commits behind;
`git merge-base` = HEAD). So pinned is *newer*, and HEAD is not a reliable preview of
the pinned surface. Public-API drift is nevertheless small: `pkg/tui/package.blood`,
`runtime.blood`, `harness.blood`, `view.blood`, `kit/chrome|dialog|feedback.blood`,
`pkg/terminal/package.blood`, and `apps/bpm/package.blood|main.blood` are **identical**
between v0.0.28 and HEAD; `engine/host.blood` (host/flush/run plumbing) exists only in
pinned. Real (mostly internal/behavioral) differences in 43 files under
`pkg/tui`+`pkg/terminal`+`apps/bpm`: engine layout/focus/hit/measure/place/raster
rework, `pkg/terminal` host/input-stream/caps changes, `TextInputState` caret-on-undo
semantics (`input.blood`), and `TableState.select/move_by` clamping made explicit in
HEAD (pinned relies on `clamp` — same observable result), `on_backdrop_click` slot
rewrite, and bpm gaining a modifier-mask guard in `on_event`. **Architecture
implication:** design against the pinned signatures above; do not copy HEAD-only engine
internals or assume HEAD's `input.blood` caret behavior. Nothing usable at HEAD is
missing at pinned for a list app (table/kit/harness/`run` all present).

## Constraints confirmed for `btd`

- **Draw is repeatable and must be service-free.** Settlement re-invokes `draw` up to
  `RENDER_PASSES=4` times per frame and again between batched events
  (`engine/settle.blood:212,700`); README:125 says keep `draw` repeatable. Service
  calls (`TodoStore.*`) belong in `on`/`on_event` (and startup code), with results
  cached in app state that `draw` only reads. (Types may not stop you — the loop will
  just call the DB up to 4×/frame and interleave oddly.)
- **`tui.run` inside `provide { TodoStore.Sqlite }`:** sound. `run` takes `mut state`
  by borrow and returns after `Host.close`; the layer's `defer close_guarded` cannot
  run until `run` returns, and `on`/`on_event` execute on the loop thread inside the
  provide scope, so the Mutex-guarded `Database` is live for every service call.
  Open the DB (and fail *before* any UI / alt-screen) outside/above `run`, guarded
  `provide` around the whole `run` call.
- **No minimum-size handling in `tui`:** `Runtime.new`/`resize` clamp to
  `[1..1024]×[1..512]` (`runtime.blood:81`, `MAX_TERM_ROWS=512`); a 1×1 terminal just
  paints a 1×1 frame. `btd` needs its own floor (bpm: 40×8) rendered in `draw`, and
  `audit_frame` at small sizes will flag collapsed focusables by design.
- **Exit codes:** `tui.run` returns host-close/flush status (`i32`); bpm maps clean
  quit→0, forced-non-TTY→2, IO failure→1. `btd` should map `run` status itself and
  keep its CLI contract (non-TTY guard *before* opening the DB, so a piped invocation
  has no DB side effects).
