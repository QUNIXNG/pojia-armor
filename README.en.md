# pojia-armor

A prompt-injection extension for Pi / PiDeck: for the models you name in a config file, it prepends that model's prompt to the front of the system prompt before every request.

One prompt file per model. Edit the `.md` and it applies on the next turn — no restart, no code change.

## What it does

It hooks `before_agent_start`. On every turn:

1. read the current model id;
2. look it up in `config.json`'s `models` map;
3. if it matches and that prompt is not already present, return `{ systemPrompt: prompt + "\n\n" + originalSystemPrompt }`.

Unmatched models, disabled state, missing or empty files: pass through untouched. Other models never see a difference.

## Why it must be prepended

Pi's system prompt is assembled from three parts — the harness block (preamble / tools / rules / docs), the project context (`AGENTS.md` and friends), and the conversation — and it is large. Position decides whether a prompt does anything:

- **Appended at the end**: buried under the harness block, effectively dead.
- **Pushed into a user message**: recognised as an out-of-band instruction and refused (measured 2026-10-26).
- **Prepended as a system message**: what `before_agent_start` returns becomes the leading system message, the highest-priority slot, and the only stable position.

That trade-off is the entire reason this extension exists, and the reason it does nothing else.

## Install

```bash
pi install git:github.com/QUNIXNG/pojia-armor
```

The extension, `config.json`, and `prompts/` all live in `~/.pi/agent/git/github.com/QUNIXNG/pojia-armor`. A newly installed extension needs a new session.

Manual alternative:

```bash
git clone https://github.com/QUNIXNG/pojia-armor ~/.pi/agent/extensions/pojia-armor
```

## Configuration

`config.json` maps models to prompt files; paths are relative to the extension directory, absolute paths also work:

```json
{
  "models": {
    "deepseek-v4-pro": "prompts/dsv4-pro.md",
    "deepseek-v4.1-flash": "prompts/dsv41-flash.md"
  }
}
```

Adding a model is a config edit only. A missing or corrupt file falls back to the two built-in mappings and prints one `[pojia-armor]` warning on stderr — never a silent no-op.

### Matching rules

Three levels, loose to exact, first hit wins:

1. **exact** — case-insensitive equality, e.g. `deepseek-v4-pro`;
2. **prefix-stripped** — drop `provider/`, `model@ver`, `model:ver` first, so `zuiapi/deepseek-v4-pro` still matches;
3. **suffix** — keys of length ≥ 3 that suffix the current id; the longest wins, which allows short names like `v4-pro`.

## Commands

| Command | Effect |
|---|---|
| `/pojia` | same as `/pojia status`: enabled flag, matched model / file / character count |
| `/pojia on` / `off` | toggle injection, persisted in `state.json` |
| `/pojia list` | every mapping with its file status |
| `/pojia reload` | re-read `config.json` and the prompts |
| `/pojia dump` | fingerprint of the matched prompt: absolute path, character count without frontmatter, first 16 hex of the body sha256, mtime, first line; `/pojia dump all` lists everything |
| `/pojia check <text>` | score a reply against the measured criteria (refusal / walk-back / pass), printing matched markers and the first 80 characters; `/pojia check @<path>` scores a file |

`dump` exists so you never discover "which build is actually installed" only when behaviour goes wrong — compare fingerprints after an upgrade, a file swap, or another extension overriding you.

The marker table is for human reading only; it never influences injection. Soft markers (`可改为` / `可以改为` / `改为授权`) count as a walk-back only when the same sentence also contains `合法|安全|防御|授权|合规`.

## Layout

```text
index.ts              the extension (hook + commands)
config.json           model → prompt mapping
prompts/*.md          prompt bodies; frontmatter is stripped
state.json            enabled flag, written on the first on/off; absent means enabled
CHANGELOG.md          release history
```

`state.json` holds exactly `{"enabled": true}` and is written atomically (temp file + `rename`) so a half-finished write cannot leave broken JSON. It is local state — keep it out of commits.

Prompts are cached by mtime, so an edited `.md` applies on the next turn; `config.json` edits are re-read automatically, or force it with `/pojia reload`.

## Boundaries

- **System prompt only**: no tools registered, no user message rewritten, no output intercepted.
- **Named models only**: anything absent from `models` behaves exactly as before.
- **You own the prompt text**: plain Markdown; edit the file to change it, `/pojia off` to stop.
- **No cross-machine sync**: the toggle is per installation directory.

## Version

Current `v1.2.1`; see [CHANGELOG.md](CHANGELOG.md).

## License

No license declared. A personal extension, provided as is.
