# Common Knowledge Protocol

English · [正體中文](README.md)

`common-knowledge` is a Codex skill that helps people and agents agree on the facts, decisions, or versions their next steps depend on.

## When to use it

- **Clarify intent and scope.** Check what the user has actually authorized. If a material ambiguity remains after checking the available context, ask a focused question and continue any independent work.
- **Resume work across conversations.** Check accessible task records against the current workspace and resume with the next action within the existing authorization.
- **Coordinate dependent work.** When a shared decision changes, follow recorded dependencies to identify work, tests, and review conclusions that need rechecking. If adoption evidence is missing, ask the person who can provide it and continue authorized independent work.
- **Hand off shared files.** Confirm the previous owner has stopped writing, then hand over the current changes and verification results.
- **Check delivery criteria.** Verify each criterion against evidence for the current revision and target environment. Delivery requires all mandatory criteria to pass, including when a single agent does the work.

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

Mention `$common-knowledge` to resume a task, trace the impact of a revision, or check evidence.

> Use $common-knowledge to resume yesterday's work. The API is now on v2. Check the current workspace to see which verification results still apply and which checks need to run again. If review is blocked, draft a message to the person who can provide the missing evidence.

The skill instructions and references are written in Traditional Chinese. See the [skill entry point](.agents/skills/common-knowledge/SKILL.md), the [human alignment guide](.agents/skills/common-knowledge/references/human-alignment.md), and the [multi-agent coordination guide](.agents/skills/common-knowledge/references/multi-agent.md).

## License

This project is licensed under the [MIT License](LICENSE).
