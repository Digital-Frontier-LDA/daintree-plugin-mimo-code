# Evidence — digitalfrontier.mimo-code v0.1.0

Static authoring evidence for this draft. Every runtime claim about the CLI below is pinned to a checked-out revision; nothing was executed. Where behavior is not established from that pin, it is **held** — a scope policy of this plugin, not an observed rejection by Daintree or by the CLI.

## Evidence pin

| Item | Value |
| --- | --- |
| Upstream | Xiaomi MiMo Code, https://github.com/XiaomiMiMo/MiMo-Code |
| Evidence tag / commit | `c76be68bc47877aa923f20953328c97db731623d` |
| CLI release at the pin | `@mimo-ai/cli` **0.1.18** (npm `mimo` → `mimo.js`), release https://github.com/XiaomiMiMo/MiMo-Code/releases/tag/v0.1.18 |
| License | MIT upstream |
| Daintree manifest schema | `https://raw.githubusercontent.com/daintreehq/daintree/65dbea3a71e9cf6dc4f312cea5387f400000689e/schemas/plugin.schema.json` |
| Daintree engine floor | `>=0.54.0` |
| Authoring date | 2026-12-12 (UTC) |

The package declaration at the pin is verified at https://github.com/XiaomiMiMo/MiMo-Code/blob/c76be68bc47877aa923f20953328c97db731623d/packages/cli/package.json . Vendor integration docs: https://mimo.mi.com/docs/en-US/tokenplan/integration/mimo-code . MiMo Code is an independent product; this plugin copies no upstream assets (the icon is original) and has no vendor affiliation.

All source links below are immutable blob URLs at the pinned commit `c76be68bc47877aa923f20953328c97db731623d`.

## CLI facts used by the declaration

| Fact | Source at pin (immutable blob) | Consequence in `plugin.json` |
| --- | --- | --- |
| Bare `mimo` is the TUI; a plain positional in the root form is a **project path** plus `--prompt <string>` and `--continue`/`--session` selectors; no arbitrary prompt as a project operand | https://github.com/XiaomiMiMo/MiMo-Code/blob/c76be68bc47877aa923f20953328c97db731623d/packages/cli/src/cli/cmd/tui/thread.ts — lines 158–185 (docs), 64–69 (stdin combine), 312 (prior prompt parser), 360–373 (flag hand-off to TUI) | Bare base `args: []`; interactive prompt form is the `--prompt` string option, never a positional |
| Interactive prompt is the `--prompt` string option; yargs does not guarantee option-like separation for a string option | https://github.com/XiaomiMiMo/MiMo-Code/blob/c76be68bc47877aa923f20953328c97db731623d/packages/cli/src/cli/cmd/tui/thread.ts — lines 158–185, 360–373 | Interactive form `["--prompt", "{prompt}"]`; **no claim** of option-like separation or of an actual reply in a TUI |
| Native yargs `populate--` is enabled (root) | https://github.com/XiaomiMiMo/MiMo-Code/blob/c76be68bc47877aa923f20953328c97db731623d/packages/cli/src/index.ts — lines 78–80 | The tail after a literal `--` is collected as data and available to the CLI |
| `run [message..]` subcommand (subcommand) with resume selectors; the message is assembled from `args.message` and `args["--"]` | https://github.com/XiaomiMiMo/MiMo-Code/blob/c76be68bc47877aa923f20953328c97db731623d/packages/cli/src/cli/cmd/run.ts — lines 224–249 (registration), 312–315 (message assembly) | Headless form uses subcommand `{"name":"run","replaces":"run"}` with `["--","{prompt}"]` |
| `run` re-quotes/escapes internal spaces and quotes; non-TTY stdin is appended to the assembled message; an empty assembled message is refused | https://github.com/XiaomiMiMo/MiMo-Code/blob/c76be68bc47877aa923f20953328c97db731623d/packages/cli/src/cli/cmd/run.ts — lines 312–315, 352–356 | **No byte-for-byte message claim**; the fixture cases are labeled "argv Daintree assembles", not "message the CLI receives" |
| Vendor latest/explicit selectors exist with fork and new-session paths; the run subcommand passes the resulting message as the prompt when no command arg is given; default run branch rejects permission requests | https://github.com/XiaomiMiMo/MiMo-Code/blob/c76be68bc47877aa923f20953328c97db731623d/packages/cli/src/cli/cmd/run.ts — lines 383–396 (selectors), 537–556 (permission rejection), 660–680 (message as prompt) | Context for the holds only; no declaration is derived from these paths |

## The headless terminator, stated plainly

1. Daintree appends the headless form's args **after** the base argv. With base `args: []`, the spawn is `mimo run -- <prompt>`.
2. The literal `--` is part of the *declared* form; with `populate--` enabled at the root (https://github.com/XiaomiMiMo/MiMo-Code/blob/c76be68bc47877aa923f20953328c97db731623d/packages/cli/src/index.ts lines 78–80), the tail is collected as data, and the `run` subcommand consumes that tail as the message (https://github.com/XiaomiMiMo/MiMo-Code/blob/c76be68bc47877aa923f20953328c97db731623d/packages/cli/src/cli/cmd/run.ts lines 312–315).
3. Anything a Daintree caller adds after the form — a caller suffix — lands **after the literal `--`** and is therefore **message content in headless mode, never inferred options**. The declaration holds for exactly this reason: nothing in it can read a suffix as a flag.
4. `run` then *transforms* that tail (re-quoting of space-containing args, possible stdin combine, https://github.com/XiaomiMiMo/MiMo-Code/blob/c76be68bc47877aa923f20953328c97db731623d/packages/cli/src/cli/cmd/run.ts lines 312–315, 352–356), so the plugin claims the argv, not the final message bytes.

## Exact mode/argv coverage (see `fixtures/launch-v1.json`)

The fixtures are inert documentation of the exact forms; each case is derivable from Daintree's substitution rules (`{prompt}` replaces one entry, quoted as one argument; the subcommand `name` runs in place of the first `replaces` word among the base args, which — with `args: []` — is straight after the command).

- **Ordinary, interactive, no prompt** → `["mimo"]` — bare TUI.
- **Ordinary, interactive, with prompt** → `["mimo", "--prompt", "<prompt>"]` — TUI with the prompt staged from the string option.
- **Whitespace-only prompt, either slot** → `["mimo"]`. Daintree trims the prompt before any form, **including the subcommand**: a trimmed-to-empty prompt is a no-prompt launch, the interactive form appends nothing, and the headless form appends nothing (no `run` subcommand, no `--` terminator). (The headless CLI-side refusal of an empty assembled message, `run.ts` 352–356, is runtime behavior and is **not** claimed here — the trimmed launch never reaches it.)
- **Quote-containing prompt, either slot** → stays one argv element; terminal-level quoting is the caller's business, and `run`'s own re-quoting is upstream text transformation (no byte claim).
- **Native headless, with prompt** → `["mimo", "run", "--", "<prompt>"]`, caveat `exits-after-reply`.
- **Dash-prefixed or literal `--` prompt, headless slot** → `["mimo", "run", "--", "-x"]` / `["mimo", "run", "--", "--"]`. The prompt rides as **data after the intentional terminator**: `populate--` at the root (https://github.com/XiaomiMiMo/MiMo-Code/blob/c76be68bc47877aa923f20953328c97db731623d/packages/cli/src/index.ts lines 78–80) collects the tail, and `run` consumes that tail as the message (https://github.com/XiaomiMiMo/MiMo-Code/blob/c76be68bc47877aa923f20953328c97db731623d/packages/cli/src/cli/cmd/run.ts lines 312–315). This is a **distinct native assembly** from the interactive slot — where the prompt is the value of a yargs string option — and carries no byte-for-byte claim (re-quoting 312–315; stdin combine 352–356).
- **Dash-prefixed or literal `--` prompt, interactive TUI slot** → **held (offline)**; the fixture projections `interactive-dash-prompt` and `interactive-double-dash-prompt` carry `status: "held-offline"`. The TUI's `--prompt` string option does not establish, at the pin, how a value beginning with `-` or a literal `--` parses, so no launch behavior is asserted.
- **TUI vs `run`** → the TUI form is the interactive slot; `run` is the headless subcommand. They are distinct native modes, and the declaration keeps them distinct.
- **No-prompt headless** → `["mimo"]`: the form appends nothing, the `run` subcommand never activates, and the bare TUI opens.
- **Caller suffix, headless** → structured in the fixtures (`headless-run-caller-suffix`) and **explicitly held at offline admission**: the suffix lands after the literal `--` and becomes part of the message payload `run` assembles (https://github.com/XiaomiMiMo/MiMo-Code/blob/c76be68bc47877aa923f20953328c97db731623d/packages/cli/src/cli/cmd/run.ts lines 312–315), so no runtime admission is claimed.
- **Passive discovery** → the agent is selectable once registered; without `executableNames`, no plain-terminal promotion is claimed, and without `detection` the pane is an untracked named terminal.

## Holds (policy, not rejection)

Each item below is **deliberately undeclared by this plugin's scope**. "Held" is a policy statement: it asserts nothing about whether a newer Daintree or a newer CLI would accept or run such a declaration, and nothing was executed to find out.

| Held | Stated fact (at the pin) | Why it stays out of `plugin.json` |
| --- | --- | --- |
| Option-like (`-x`) / literal `--` prompts in the **interactive TUI** slot | `--prompt` is a yargs string option; the checked-out TUI source does not establish how a value beginning with `-` or a literal `--` is parsed | Not established → not claimed; the fixture projections are marked `held-offline`. The interactive slot stays `["--prompt", "{prompt}"]` for ordinary prompts only. |
| **Headless caller suffix** | With the headless form, anything appended after the form lands after the literal `--` — the populated tail `run` assembles as the message (`run.ts` 312–315) | Structured in the fixtures and **explicitly held at offline admission**: because the suffix becomes part of the message, no runtime admission is claimed for it. |
| **`detection`** (output patterns) | The CLI's TUI/`run` output grammar was not profiled at the pin | Patterns would be guesses; the agent runs as a plain named terminal until proven patterns exist. |
| **`resume`** | Native selectors exist at the pin: `--continue` (latest) and `--session` (named) per `thread.ts` 158–185, plus `run` resume selectors at `run.ts` 224–249 | They are documented **separately** here, on purpose. Declaring a `resume` block would wire automatic Daintree session capture/resume onto the agent — not claimed, so not declared. |
| **Cancellation** | No CLI contract for external cancellation was established | No declaration implies one. |
| **Model / route / provider** | Not part of any declared launch argument | The manifest must not steer the CLI's model or provider choice. |
| **Authentication** | The CLI authenticates on its own; no credential surface was inspected | No tokens, no `${settings:…}` templates, no credential handling of any kind. |
| **`permissionBypassArgs`** | `run`'s default branch rejects permission requests (`run.ts` 537–556); bypass flags were not established | No bypass flags are declared; none are injected on any launch. |
| **`launchMcp`** (MCP declaration) | No `launchMcp` format flag injection exists for this CLI | None declared — and a format that adds flags would be refused beside the headless `--`, since the agent would lose its tools. |
| **`supportsContextInjection`** | Not evaluated | Left at the `false` default. |
| **Off-PATH discovery** (`nativePaths`, `packages`) | The CLI ships as npm `@mimo-ai/cli` with a `mimo` bin | PATH-only by design; a missing CLI reads `missing` and stays a gap the user fills, not a location the plugin guesses at. |

## Offline admission notes

- The draft is **pure fixture and schema proof**: the manifest is plain JSON against the pinned schema, and the fixtures document the exact argv. No executable was downloaded, no CLI was run, no Daintree instance was driven, and no auth, thread, or session data was read.
- The dash/`--` interactive projections and the headless caller suffix are **structured projections held at offline admission** — they name the exact argv that would be assembled, and nothing more.
- Runtime behavior, credential handling, and external use are held entirely to the user at install time.
- The Daintree-side contract facts (subcommand substitution, `{prompt}` quoting, prompt trimming before any form including the subcommand, `executableNames` claim rules, the `--` suffix rule, caveat semantics) come from the Daintree plugin docs' Agents / First-prompt sections as read for this draft; the schema URL in `plugin.json` pins the acceptance schema.
