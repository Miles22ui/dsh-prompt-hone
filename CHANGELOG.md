# Changelog

## 0.13.0

Runs on DSH 0.4 again.

- DSH 0.4 renamed the Cordis associated service key `remote.commands` to `remote:commands`. The client
  captures the new key first and keeps the dotted key as a fallback, so one bundle spans 0.2.2-rc.5
  through the 0.4 line.
- `engines.dsh` is now `>=0.2.2-rc.5 <0.5.0-0`. The `-0` matters: DSH matches with prereleases included,
  so a plain `<0.5.0` would also admit `0.5.0-rc.1`. The old `<0.3.0` ceiling is what made the market
  refuse this bundle on DSH 0.4.0-rc.1.
- The Host and Client surfaces the bundle uses still exist in 0.4: `ctx.commands.register`, `ctx.llm.stream`,
  `agent.model.current()`, `InputActions`, `command/executed`, the composer slot and the bundle settings
  slot. No behavior, settings or stored data changed.


## 0.12.0

Back to one click: the 0.10 line is removed.

- **Preview-then-apply is gone.** Clicking ✨ rewrites the draft directly again, with the inline **撤销** to restore
  the previous text. Fewer states, fewer clicks.
- **History is gone.** No panel, no stored drafts.
- **Style presets stay gone** (removed in 0.11.0).
- What remains is the core: strength dial, selection polish, reference-chip guard, cancel/timeout, token usage,
  the settings card, and the bilingual interface.
- The one-time cleanup on load removes the `prompt-hone.history` and `prompt-hone.style` keys that 0.10 left in
  browsers — the history held draft text, so it should not linger.


## 0.11.1

- The preview panel sits directly under the composer again. The dock is shared with the cost meter, which registers
  at orders 5 and 9; at order 10 this panel rendered after them, below the session statistics strip. It now registers
  at order 1.


## 0.11.0

Narrowed back to the one job, after living with 0.10 for a few minutes.

- **Style presets removed.** Six presets for social posts, reports, code and teaching are noise for research work;
  the strength dial is the only knob again.
- **The preview is plain text.** The coloured line diff and the five-point structure score are gone: the panel now
  shows the rewrite as text with **Apply** / **Discard**, plus its character count.
- **The Apply button is visible.** It was a filled block keyed to a theme token that resolved to a pale colour,
  leaving the label unreadable; it is now an outlined button whose border follows the text colour, so it reads in
  every theme.


## 0.10.1

- The history panel gains **Clear**: the last eight rewrites are stored in this browser, text included, so they need
  a way to be forgotten. Also documents that in the README's known limits.


## 0.10.0

Four things borrowed from the tools that do this at scale.

- **Preview before apply.** A rewrite no longer lands on its own: it opens as a line diff under the composer with
  **Apply** / **Discard**. The inline undo chip is gone — the preview replaces it, and applied rewrites can be
  restored from history.
- **Style presets** (from prompt-optimizer's modes): 通用 / 社媒 / 汇报 / 代码 / 翻译 / 教学. The chip after the strength
  dial cycles them; the Host appends the matching directive to the meta-prompt.
- **History** (from Langfuse-style traceability): the last 8 applied rewrites with timestamps, one click to restore
  the original.
- **Structure self-check** (from promptfoo's "assertions, not vibes"): the preview scores output format, constraints,
  acceptance, variables and length — no model call, so it costs nothing.

The typed `/polish` path now opens the same preview instead of writing straight into the draft.


## 0.9.1

Host failures speak the reader's language too.

- The Host prefixes every failure with a stable code — `[NO_MODEL]`, `[TIMEOUT]`, `[PROVIDER_FAILED]`, … — and
  keeps the Chinese text after it, so the Session log stays readable.
- The client strips the prefix and shows the message in the active language; an unknown code falls back to the
  original text rather than a raw code, so an older client never breaks on a newer Host.
- Provider codes survive the translation (`RATE_LIMIT` stays visible).
- 112 assertions: the suite now checks the code contract on both sides.


## 0.9.0

The interface speaks English too.

- **Interface language** (Auto / 中文 / English) on the plugin's page; Auto follows the browser. The choice
  applies immediately to the composer control and the card, and is remembered per browser.
- Every visible string is localized: tooltips, strength labels (轻/中/重 ↔ Light/Medium/Strong), undo,
  inline errors and the settings card.
- One throwaway scope bug is worth naming: the typed-command handler read a language variable declared in a
  sibling branch, which its own try/catch swallowed. The suite caught it by asserting the visible text, not
  just that nothing crashed.
- Docs are bilingual end to end: READMEs with a switcher, the plugin page carries an English section, and the
  skill README gained a Chinese one.


## 0.8.0

Renamed to avoid a collision in the plugin registry: an unrelated composer polisher already
publishes as `dsh-prompt-polisher`, and its npm name is taken as well.

- Package `dsh-prompt-polisher` → **`dsh-prompt-hone`**; the repository and its Pages site follow.
- Display name: **Prompt hone / 提示词打磨器** (the capability — polishing a composer draft — is unchanged).
- The four identity strings move together as always: `package.json`, `cordis.patch.yml`, the Web module id,
  and the Plugins-page card key.
- Install address changes: the market index URL now lives under the new Pages path.

Nothing changed in how the plugin behaves; upgrading is a reinstall rather than an in-place update,
because the package name is part of its identity.

## 0.7.0

First repository layout, renamed for publication.

- Package renamed `@local/prompt-polisher` → `dsh-prompt-polisher`. Three places move together: `cordis.patch.yml`, the Web module id, and the Plugins-page card key.
- Repository split into `plugin/` (the DSH bundle), `skill/` (portable `SKILL.md`), `test/`, and CI.
- Both test suites now resolve the plugin from the repository layout, so `npm test` runs anywhere.
- Added `LICENSE` (MIT), `engines.dsh`, and the bilingual READMEs.

## 0.6.1

- The configuration card no longer copies this machine's model route into the YAML snippet; it uses placeholders.
- A strength chosen in the card updates the composer chip immediately (same-document `CustomEvent`, because `storage` never fires for the writing tab).
- Switching Session aborts an in-flight rewrite instead of letting it run to the timeout.
- Thrown values are truncated to 200 characters: an error raised inside a `data:`-URL module carries its whole source in the stack and used to flood the console and the tooltip.

## 0.6.0

- **Settings card** on the plugin's Plugins page: default strength and client timeout are editable and saved; Host-only knobs are shown read-only with a copyable `cordis.patch.yml` snippet.
- **Token usage**: the Host remembers each call's usage per Session and answers `/polish --stats` without calling a model; hovering ✨ shows the last call's input/output tokens.

## 0.5.0

- **Timeout and cancel**: 60 s client deadline, 120 s Host backstop (`config.timeoutMs`), and a second click on ✨ cancels the in-flight request.
- **Typed failures are visible**: a failed `/polish` now reports on the control; a result that cannot be filled because the draft changed says so.
- **Selection polish**: select text and click ✨ to rewrite only that span, through the editor's own undoable edit.
- Trace file rotates at 1 MiB instead of growing forever.

## 0.4.1

- Removed the temporary `/ppprobe` diagnostic.
- A typed `/polish` now fills the composer with the result, via the local `command/executed` event.
- The menu entry describes what it does and advertises the flag syntax.

## 0.4.0

- Drafts containing reference chips are refused instead of having those chips silently dropped.
- Strength chip (轻 / 中 / 重) next to ✨, remembered across reloads.
- The client sends an explicit `--light|--medium|--strong` flag, so a draft starting with a word like `light` is never consumed as a dial.

## 0.3.0

- Client half: ✨ control in the composer tool row, in-place `setDraft`, undo.
- Remote access tries four paths in order (`inject`, `ctx.get('remote.commands')`, `ctx.get('remote').commands`, `ctx.remote.commands`), each behind its own catch.

## 0.2.0

- Client module loads through the Web module loader; the draft is replaced only when it is still the text that was sent.

## 0.1.0

- Host-only `/polish` command: one auxiliary model call on the Session's model, returning the rewrite as the command result.
