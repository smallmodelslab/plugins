# Turbotex

[Turbotex](https://turbotex.app) is a LaTeX editor. This plugin connects the
agent to your LaTeX projects on turbotex.app through Turbotex's MCP at
`https://turbotex.app/mcp`, which signs you in on turbotex.app the first time
it is used.

Its tools, `Read`, `Write`, `Edit`, `Glob`, `Grep` and `Move`, work as Claude
Code's do, with each project you can open as a folder. Edits land at once for
everyone with the file open, and History credits them to the agent. `Delete`
only asks: nothing is deleted until you choose Delete on turbotex.app.
`Compile` compiles a project's `.tex` file, or a self-contained `.tex` document
sent whole, to a PDF or JPEG pages. A free account has 50 compiles a week
through the MCP; in projects a Turbotex Pro account owns and in Lab Pack
projects, compiles have no limit.

Claude Code:

```sh
claude plugin marketplace add smallmodelslab/plugins
claude plugin install turbotex@smallmodelslab
```

Then run `/mcp` and choose plugin:turbotex:turbotex-cloud to sign in.

Codex:

```sh
codex plugin marketplace add smallmodelslab/plugins
codex plugin add turbotex@smallmodelslab
codex mcp login turbotex-cloud
```

Disconnect the agent at any time under Agents in the account menu of the
projects page on turbotex.app.
