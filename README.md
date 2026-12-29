# ThinkProtocol

**Think deeper. Decide smarter. Move faster.**

An open-source thinking protocol for AI agents.

ThinkProtocol helps an agent turn a rough idea into a decision you can check. It looks for what you already have, challenges the strongest option, and saves questions for details that would change the answer.

> **You** — Should we add a connector to read build logs? Our CLI already reads them.
>
> **Agent** — Keep the CLI for now. A connector adds another permission surface and maintenance work. Reconsider if the people who need logs cannot use the CLI or need access inside their editor.

## Try it

Download `thinkprotocol-v0.1.0.zip` from the [release](https://github.com/Rizkysap-Dev/thinkprotocol/releases/tag/v0.1.0). Extract the inner `thinkprotocol` folder into your agent's supported skills directory. Keep `SKILL.md` and `references/` together. Reload skills if your host requires it.

Or clone the tagged source from your skills directory.

```sh
git clone --depth 1 --branch v0.1.0 https://github.com/Rizkysap-Dev/thinkprotocol.git thinkprotocol
```

Ask “Use ThinkProtocol to compare two ways to reduce support requests. We have one afternoon and no extra budget.” Check whether the answer respects the time limit and explains what would change the choice.

## How it works

| Depth | Best for | Typical output |
| --- | --- | --- |
| Quick | Reversible choices | One choice and a reason |
| Standard | Competing options | Recommendation, tradeoff and switching condition |
| Deep | High stakes or conflicting evidence | Evidence limits, risks and a safe next check |

The agent can select depth or you can request it. Ask in your own language. A deep review can still produce a short answer.

This is a Markdown skill. It needs no extra API key, service or executable. Tool access depends on your host. Without tools it relies on supplied evidence. Hosts vary in how they load references and apply instructions. Review sensitive actions yourself.

[Examples in English and Indonesian](examples/dialogues.md) · [Design notes](docs/design.md) · [Evaluation cases](evaluations/README.md) · [Release history](CHANGELOG.md)

[Contributions](CONTRIBUTING.md) and [security reports](SECURITY.md) are welcome. Released under the [MIT license](LICENSE).
