# psi-cli

<p align="center">
  <img src="./psi-cli_logo.png" alt="ψ-jelly — the psi-cli mascot" width="180">
</p>

An open-source CLI coding agent, developed by **Son Nguyen Manh**.
Default model from OpenRouter (`stealth/ox-alpha`), themed around the quantum wave function ψ:
every command you type *collapses* the wave function into concrete action.

```
┌─ ψ-cli v0.1.0 ──────────────────────────────────────────────────┐
│   ▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄         Welcome, <you>                       │
│  ▄█▀▀▀▀▀▀▀▀▀▀▀▀▀▀█▄        ~~~~~~~~~~~~~~~~~~~~~~~~~~           │
│ ██    ◉      ◉    ██                                            │
│ ██       ◡        ██       model   your model                   │
│  ▀█▄▄▄▄▄▄▄▄▄▄▄▄▄▄█▀        cwd     ~/your-project               │
│   ▐█▌  ▐█▌  ▐█▌  ▐█▌       billing ℏ-units · pay-per-collapse   │
│   ▀█▌  ▐█▌  ▐█▌  ▐█▀       ──────────────────────────────────   │
│    ▀    ▀█▌  ▐█▀  ▀        /figures --live · animated ψ gallery │
│          ▀█▌  ▐█▀          /help · all commands                 │
│           ▀    ▀           Esc interrupts · Ctrl+C twice exits  │
└─────────────────────────────────────────────────────────────────┘
|ψ⟩ _
```

The startup mascot is **ψ-jelly, the quantum medusa** — bell = |ψ| envelope, tentacles = worldlines.

## Features

- **Interactive REPL** with streaming responses, reasoning preview (`/thinking` for full), markdown + syntax-highlighted output, and a `|ψ⟩` prompt.
- **Tool suite**: `Read`, `Write`, `Edit` (exact-match with diffs), `Glob`, `Grep` (ripgrep fast-path), `Bash`, `TodoWrite`, `WebFetch`, `WebSearch`, `TaskOutput`, and `Agent` (depth-1 subagents).
- **Permission system**: shell commands and out-of-workspace writes ask for approval; "always allow" rules persist to config.
- **Sessions**: every conversation is persisted; `--resume` restores history, todos, and metadata.
- **Checkpoints**: each turn's file edits are snapshotted — `/undo` reverts the last turn, `/diff` shows what changed, `/checkpoints` lists history.
- **Plan mode** (`/plan`): read-only research turn, then `/plan run` implements the approved plan.
- **Goal mode** (`/goal <requirement>`): plan + execute rounds with verification and a judge loop until the requirement is met (capped by `goal.maxRounds`).
- **Background tasks**: long-running shell commands detach; `/tasks` lists them, completions drain between turns.
- **Context management**: `/compact` plus automatic compaction near the context limit; `[ctx n%]` meter after each turn.
- **Project memory**: `/init` writes `PSI.md` (injected into every future session); **lessons memory** records recurring failure signatures per project and injects them into the system prompt.
- **Self-healing verify**: after turns, an optional check command runs (`verify.mode: suggest|auto`) detected from config → `PSI.md verify:` line → `package.json`.
- **Quantum UX**: ψ figure gallery, live terminal animations, truecolor gradients with graceful 16-color/ASCII fallbacks, and font profiles.

## Quick start

Requires **Node.js ≥ 20**.

```bash
npm install -g psi-cli   # or: npx psi-cli
psi-cli
```

From source:

```bash
npm install
npm run dev              # tsx src/bin-entry.ts
# Windows PowerShell (execution policy blocks .ps1 shims):
npm.cmd run dev
```

First run starts a setup wizard: paste your [OpenRouter API key](https://openrouter.ai/settings/keys);
it is validated and stored in `~/.psi-cli/config.json`. An environment variable takes precedence:

```bash
export OPENROUTER_API_KEY=sk-or-v1-...
```

## Usage

```bash
psi-cli                  # start interactive REPL
psi-cli --resume [id]    # resume latest (or given) session in this directory
psi-cli --model <id>     # override model
psi-cli --help           # usage
```

Keys: `Esc` aborts the current turn · `Ctrl+C` twice exits · lines typed mid-turn are queued and drained afterwards.

## Slash commands

| Command | Description |
|---|---|
| `/help` | List commands |
| `/figures [name] [--live]` | ψ figure gallery · `--live` runs terminal animations |
| `/font [profile]` | Glyph profile: `jetbrains-mono` · `paper-mono` · `default` |
| `/clear` | Clear conversation |
| `/model [id]` | Show or switch model |
| `/compact [focus]` | Summarize conversation to free context |
| `/init` | Analyze project, create `PSI.md` project memory |
| `/permissions` | List/remove permission rules |
| `/todos` | Show current task list |
| `/stats` | Session stats |
| `/undo` | Revert file changes made by the last agent turn |
| `/checkpoints` | List checkpointed turns available for `/undo` |
| `/diff [session\|<file>]` | Show what changed · full diff of the last turn |
| `/review` | Self-review agent loop over files changed this session |
| `/tasks` | List background tasks and their status |
| `/thinking` | Toggle full streaming of model reasoning (default: brief preview) |
| `/goal <requirement>` | Plan + execute rounds until the requirement is met |
| `/plan [run\|off]` | Plan mode (read-only research) · `run` approves · `off` exits |
| `/exit` | Exit psi-cli |

## The ψ figure gallery

`/figures` renders a two-column gallery of computed ASCII art; `/figures <name>` shows one;
`/figures --live` plays animations (redrawn in place, then "collapsed" back to the REPL):

| Figure | What it is |
|---|---|
| `logo` | the ψ letterform |
| `mascot` | ψ-0 the observer cat |
| `jelly` | ψ-jelly the quantum medusa (startup mascot) |
| `wave` | Gaussian wave packet ψ(x,t) |
| `orbitals` | hydrogen \|ψ\|² cross-sections (2s / 2pₓ / 3dₓᵧ), computed from real wavefunctions |
| `bloch` | Bloch sphere of attention |
| `feynman` | tool-call scattering diagram |
| `slits` | double-slit review interference |
| `bell` | entangled pair \|Φ+⟩ |
| `cat` | Schrödinger build box |

Live animations: `wave` (packet propagation), `bloch` (state precession with θ/φ readout),
`slits` (single particles build up fringes one detection at a time), `tunnel` (E < V₀ barrier tunneling),
`jelly` (medusa drift with swaying tentacles and rising quantum-foam bubbles).

## Fonts & cross-platform rendering

psi-cli cannot change your terminal's font, so `/font` selects a **glyph profile** and every figure,
the welcome screen, and even the `|ψ⟩` prompt are translated to a repertoire your font covers:

- `jetbrains-mono` — full Unicode blocks & geometric shapes (richest art; recommended terminal font: JetBrains Mono)
- `paper-mono` — core block elements; soft glyphs elsewhere
- `default` — ASCII-safe repertoire (`▐█▌` → `]#[`, frames → `+---|`); works with any terminal font, even legacy raster fonts

Color handling degrades gracefully everywhere:

- non-TTY / `NO_COLOR=1` → plain text
- 16-color terminals → basic palette buckets
- truecolor detection via `COLORTERM`, `TERM_PROGRAM` (iTerm/WezTerm/VSCode/kitty), and win32 → 24-bit gradients

Paths are compared case-insensitively on Windows; the username greeting falls back to hostname in containers.

## Permissions

Shell commands always ask for approval unless a rule matches:

```
⚠ psi-cli wants to: run command: npm install left-pad
  a Allow once   A Always allow ("npm install *")   n Deny
```

Rules live in `~/.psi-cli/config.json` (`permissions.allow` / `permissions.deny`, wildcard `*`).
Manage them with `/permissions remove bash "npm *"`. File tools are confined to the working
directory; writes outside it require approval.

## Configuration reference

`~/.psi-cli/config.json` (all fields optional; defaults shown):

```jsonc
{
  "model": "stealth/ox-alpha",
  "apiBase": "https://openrouter.ai/api/v1",
  "apiKey": undefined,                 // prefer OPENROUTER_API_KEY env
  "permissions": { "allow": [], "deny": [] },
  "defaultReasoning": true,            // request reasoning by default
  "showThinking": false,               // /thinking: stream reasoning in full
  "maxIterations": 40,                 // agent loop cap per turn
  "verify": { "mode": "suggest", "tests": false, "command": undefined },
  "subagents": { "maxIterations": undefined },
  "goal": { "maxRounds": 5 },          // /goal hard cap
  "font": "jetbrains-mono"             // or "paper-mono" | "default"
}
```

## Development

```bash
npm install
npm run dev         # run from source (tsx)
npm test            # vitest unit tests
npm run typecheck   # tsc --noEmit
npm run build       # tsup -> dist/cli.js
```

### Project structure

```
src/
├── bin-entry.ts        # executable entry
├── cli.ts              # argv, config, wiring, REPL bootstrap
├── agent/              # loop, subagent, compaction, context meter, system prompt (PSI.md)
├── checkpoints/        # per-turn file snapshots, revert, GC
├── config/             # config load/save, onboarding wizard
├── goal/               # /goal plan+execute+judge runner
├── llm/                # OpenRouter client, SSE, stream accumulator, typed errors
├── memory/             # lessons memory (recurring failure signatures)
├── permissions/        # rule engine + terminal approval UI
├── session/            # session store, resume, listing
├── slash/              # slash command table
├── tasks/              # background task manager
├── tools/              # Read/Write/Edit/Glob/Grep/Bash/Todo/Web*/TaskOutput/Agent
├── ui/                 # REPL, markdown renderer, diff, figures, live animations, spinner
├── util/               # http (SSRF-guarded), html→text, paths, tokens, logger
└── verify/             # post-turn verification detection + runner
tests/                  # vitest suites
prototypes/             # early UI concepts (Python rich/textual + TypeScript)
```

### Prototypes

Design studies that shaped the final UI (not part of the build):

- Python (`rich`/`textual`): `psi_wave_terminal.py`, `quantum_state_dashboard.py`, `hilbert_navigator.py`, `schrodinger_particle_console.py` — run with `pip install -r requirements.txt`
- TypeScript: `prototypes/ts/gallery.ts` and friends — run with `npx tsx prototypes/ts/gallery.ts`

## Notes for Windows

- Use `npm.cmd` / `npx.cmd` in PowerShell if script execution is restricted.
- The Bash tool runs commands through PowerShell 5.1 (`&&` is not supported; the tool splits chains automatically).
- Config file permissions (`0600`) are mostly ignored on NTFS; your user profile ACLs apply.
- ANSI/truecolor colors work best in Windows Terminal (the default on Windows 11).

## License

MIT
