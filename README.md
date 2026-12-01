# burn-usage

Claude Code mods. They only read what the engine reports about the session; none makes network requests or starts processes.

| Mod | What it does | Command |
| --- | --- | --- |
| `usage-meter` | A band above the prompt with the 5-hour and weekly plan limits (bars and reset times), context fill and the session's estimated cost. Bars turn yellow at 70% and red at 90%, and a toast appears at 80% and 95%. | `/meter` |
| `burn-usage` | Usage meter above the prompt in Deck's style: Context, Session and Weekly bars with reset countdowns and pace, and per-model usage, beside a fire bar. No cost. Based on OneWave AI's burn-meter and the Deck mod (see below). | `/burn` |

## Install

### Claude Code

In a Claude Code session:

```
/plugin marketplace add mirfan899/burn-usage
/plugin install burn-usage@burn-usage
```

Then run `/reload-plugins`, or start a new session.

### Antigravity CLI (`agy`)

For `burn-usage` in `agy`, run the statusLine installer from a local clone (`Python 3.10+`, stdlib only):

```bash
python burn-usage/agy/install.py
```

See [burn-usage/README.md](burn-usage/README.md) for `--demo`, `--replace-default`, and `--uninstall` options.

## Notes

- Plan-limit bars show only on a subscription, after the first reply reports them.
- Costs are local estimates and not the bill.
- A mod is code that runs inside Claude Code with your permissions. Read the source before you install it: each mod's code is in its `hooks` folder.
- Check a mod with `claude plugin validate <folder>`.

## Credits


`burn-usage` is a modified copy of OneWave AI's [burn-meter](https://github.com/OneWave-AI/claude-code-mods/tree/main/burn-meter) (MIT, `burn-meter/LICENSE`), with the usage rows, colours, thresholds, wording and pace maths following the [Deck mod](https://github.com/nvr0x5/claude-deck) by nvr0x5 (MIT, `burn-meter/DECK-LICENSE`). The modifications are mine.

`usage-meter` is mine.

MIT licensed.
