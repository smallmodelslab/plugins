# Turbotex

[Turbotex](https://turbotex.app) is a LaTeX editor. This plugin connects the
agent to your LaTeX projects on turbotex.app through Turbotex's MCP at
`https://turbotex.app/mcp`, which signs you in on turbotex.app the first time
it is used.

Its tools, `Read`, `Write`, `Edit`, `Glob`, `Grep` and `Move`, work as Claude
Code's do, with each project you can open as a folder. Edits land at once for
everyone with the file open, and History credits them to the agent. `Delete`
only asks: nothing is deleted until you choose Delete on turbotex.app.
`Compile` compiles a project's `.tex` file, or any `.tex` document sent whole,
to a PDF or JPEG pages. Without Turbotex Pro, an account has 50 compiles a week
through the MCP.

Claude Code:

```sh
claude plugin marketplace add smallmodelslab/plugins
claude plugin install turbotex@smallmodelslab
```

Then run `/mcp` and choose turbotex-cloud to sign in.

Codex:

```sh
codex plugin marketplace add smallmodelslab/plugins
codex plugin add turbotex@smallmodelslab
```

Disconnect the agent at any time under Agents in the account menu of the
projects page on turbotex.app.
