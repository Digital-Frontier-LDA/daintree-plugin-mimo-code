# MiMo Code — Daintree agent plugin

Registers the [MiMo Code](https://github.com/XiaomiMiMo/MiMo-Code) CLI (`mimo`) as a named, launchable Daintree agent, resolved from `PATH`.

This is a Daintree user-scope package (`digitalfrontier.mimo-code` v0.1.0) maintained by Digital Frontier, contributing exactly one agent entry. `scope` is omitted, so the agent follows you across every project. The CLI it registers is `@mimo-ai/cli` — version `0.1.18` at the evidence pin; the plugin's version is separate from the CLI's.

**Declarative only**: the manifest teaches Daintree how to spawn and prompt the CLI. It ships no worker, no panels, no commands, no hooks, no permission bypass, and no MCP declaration.

## What the agent entry declares

| Field | Value | Why |
| --- | --- | --- |
| `id` / `command` | `mimo` | Bare executable name, resolved on `PATH` only. |
| `args` | `[]` | The bare base form. `mimo` with no arguments opens its native TUI; a plain positional in that root form is a **project path, not a prompt** — so a prompt must never ride a bare positional. |
| `executableNames` | `[]` | Claims no executable-name promotion. The default behavior (a bare lowercase `command` implicitly claims its own name) is intentionally not relied on; `mimo` run in a plain terminal is not treated as the agent. |
| `color` | `#ff6900` | Agent brand color. |
| `iconId` | `./icons/mimo-code.svg` | This plugin's own original mark (an "M" with a terminal caret), drawn for the agent's terminal tab. |

### First prompt form

`mimo` reads its prompt through options, and its positional is a project path, so `initialPromptForm` declares both launch modes explicitly:

- **Interactive:** `["--prompt", "{prompt}"]`. A launch with a prompt opens the native TUI with the prompt staged as the value of the `--prompt` string option. Quoting keeps the prompt one argv element; no option-like separation beyond that is claimed (it is a yargs string option), and no actual reply is claimed for a TUI.
- **Headless:** subcommand `{ "name": "run", "replaces": "run" }` with `["--", "{prompt}"]` and caveat `exits-after-reply`. A prompt-carrying headless launch runs the native `run` subcommand; the literal `--` terminator is intentional for the `run` operand, and the prompt is appended after it as one argument. `run` exits after answering, so `exits-after-reply` is the accurate caveat.

### How the message actually flows (and what is not claimed)

- The CLI enables native yargs `populate--` (`src/index.ts` 78–80), and `run.ts` (312–315) consumes the tail after the literal `--` as the message.
- `run` adds its own quoting around space-containing args and may combine non-TTY stdin into the assembled message (run.ts 312–356). **No byte-for-byte message guarantee is made**: the exact argv above is what Daintree assembles; the upstream *text transformation* of that argv into the final message is the CLI's own, and is described, not asserted.
- **Daintree caller suffixes land after the literal `--` and are message content in headless launches, never inferred options** — this is the reason the headless form is held to `["--", "{prompt}"]` and nothing is declared that would let a caller suffix be read as a flag. The caller-suffix shape is therefore marked **held (offline)** in the fixtures: the suffix becomes part of the message payload, so no runtime admission is claimed for it.
- **Dash-prefixed and literal `--` prompts in the headless slot** ride as data after the intentional terminator (`["mimo", "run", "--", "-x"]`, `["mimo", "run", "--", "--"]`): with `populate--` enabled and `run` consuming the tail after the terminator, those elements sit inside the message data — a distinct, source-backed native assembly from the interactive slot (see [EVIDENCE.md](./EVIDENCE.md)).
- **Trimming:** Daintree trims the prompt before any form, including the subcommand — a whitespace-only prompt becomes a no-prompt launch in either slot, so the bare base form (`mimo`) launches (see the fixture cases).
- The `run` subcommand form applies **only** to prompt-carrying launches; a headless launch with no prompt adds nothing from the form and stays the bare TUI.
- **Held:** option-like or `--`-prefixed prompts in the *interactive* TUI slot are marked **held (offline)** in the fixtures. Whether the TUI's `--prompt` string option accepts a value that itself begins with `-` or a literal `--` is not established from the checked-out source, so such prompts are deliberately out of scope for this declaration.

## What is deliberately NOT declared

Everything below is **held by policy** — a choice of this plugin's scope. These are offline policy decisions, **not** evidence that Daintree or the CLI would reject such a declaration:

- **`detection`** (working/waiting/completion output patterns) — the CLI's output grammar was not profiled; the agent runs as an untracked named terminal until a pattern set is proven.
- **`resume`** — the CLI's own session flags exist (native `--continue` for the latest session and `--session` for a named one, per its TUI docs) but are documented **separately** here, on purpose: declaring any `resume` block would make Daintree automatically capture and resume sessions, which is not claimed or supported by this plugin.
- **Cancellation, model selection, route, and provider settings** — nothing in the manifest touches which model or provider `mimo` uses, nor how Daintree might cancel a launch.
- **Authentication** — the plugin carries no tokens, no `${settings:…}` templates, and no credential handling; the CLI authenticates however it already does.
- **`permissionBypassArgs`** — no bypass flags are declared.
- **`launchMcp`** — no MCP flag injection; note the format would be refused beside the headless `--` anyway, since the agent would lose its tools.
- **`supportsContextInjection`** — left at its `false` default.
- **`nativePaths` / `packages`** — PATH-only by design: if `mimo` is not on `PATH`, the agent reads `missing`; no off-PATH discovery locations are declared.

## Repository contents

```
plugin.json            The manifest (schema version 1, user scope).
icons/mimo-code.svg    Original agent icon (in the plugin, per the custom-SVG rule).
.dntrignore            Excludes EVIDENCE.md and fixtures/ from any archive.
fixtures/launch-v1.json  Inert launch-shape fixtures; hand-authored, never executed.
EVIDENCE.md            Source-pinned evidence and the exact holds.
```

The fixtures are inert: hand-written data describing launch shapes against the contract, with placeholder message text only — no real file names, no secret values, no task-worthy data. They are documentation, not schema, not test inputs, and nothing loads or runs them.

## Requirements

- **Daintree `>= 0.54.0`** (`engines.daintree`, an open-ended lower bound). The agent contribution and the first-prompt form (`initialPromptForm`) are the newest surfaces used here; anything older may not serve them.
- **`agent:register` capability** — the single capability the manifest declares; it is surfaced to you at install time.
- **The CLI on `PATH`** — the `mimo` executable from `@mimo-ai/cli`, installed however you prefer.

## Verification

Offline, by construction:

1. The manifest is plain JSON against the pinned schema (the `$schema` URL in the file header); `daintree-plugin lint` / the manifest gate are the intended checkers on a machine with Daintree.
2. The launch shapes in `fixtures/launch-v1.json` are the exact argv the declaration produces per Daintree's own substitution rules (`{prompt}` replaces one entry, quoted as one argument; the subcommand word runs in place of the first `replaces` word among the base args, which is straight after the command here).
3. No executable was downloaded or run for this draft; runtime behavior beyond the cited source is held.

See [EVIDENCE.md](./EVIDENCE.md) for the pinned source revision and every hold, with file:line references.

## Upstream

- MiMo Code CLI: https://github.com/XiaomiMiMo/MiMo-Code (npm: `@mimo-ai/cli`, evidence pin `0.1.18` / tag `c76be68`)
- Integration docs: https://mimo.mi.com/docs/en-US/tokenplan/integration/mimo-code
- Daintree plugin contract: https://github.com/daintreehq/daintree — `docs/plugins/contribution-points.md` (Agents, First prompt)
