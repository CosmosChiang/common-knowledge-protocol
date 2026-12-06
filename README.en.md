# Common Knowledge Protocol

English · [正體中文](README.md)

`common-knowledge` is a Codex skill that helps people and agents agree on the facts, decisions, or versions their next steps depend on.

## When to use it

- **Clarify intent and scope.** Check what the user has actually authorized. If a material ambiguity remains after checking the available context, ask a focused question and continue any independent work.
- **Coordinate dependent work.** When one agent needs another to adopt a specific interface or version, check the evidence before starting the dependent task.
- **Hand off shared files.** Confirm the previous owner has stopped writing, then hand over the current changes and verification results.

For straightforward tasks such as a translation or a small wording change, proceed directly.

## Install

With Node.js and npm available, run this from the project where you want to use the skill.

```sh
npx skills add CosmosChiang/common-knowledge-protocol --skill common-knowledge -a codex --copy
```

If your local copy of `common-knowledge-protocol` sits next to the target project, run the following from the target project. Adjust the relative path if your directories are arranged differently.

```powershell
npx.cmd skills add "../common-knowledge-protocol" --skill common-knowledge -a codex --copy
```

The skill is installed under `.agents/skills/common-knowledge/` in the target project. Add `-g` to install it for your user account across projects. Run `npx skills list -a codex` to check a project installation.

## Use in Codex

Mention `$common-knowledge` when the next action depends on a decision, version, or handoff. For example:

> Use $common-knowledge to check whether the reviewer can start. Review depends on the worker adopting API v2. Identify the evidence we have and any missing confirmation.

The skill instructions and references are written in Traditional Chinese. See the [skill entry point](.agents/skills/common-knowledge/SKILL.md), the [human alignment guide](.agents/skills/common-knowledge/references/human-alignment.md), and the [multi-agent coordination guide](.agents/skills/common-knowledge/references/multi-agent.md).

## License

This project is licensed under the [MIT License](LICENSE).
