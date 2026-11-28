# AI Workspace

[完整中文文档](README.md)

A starter workspace for AI capabilities shared across projects and clients. Keep one source checkout per capability, use project-level integration where supported, and record where each capability runs and how it was verified. Project-specific rules, data, and credentials belong with their project.

| Path | Contents |
|---|---|
| `AGENTS.md`, `CATALOG.md` | Agent entry point and capability inventory |
| `mcp/`, `driver/`, `skills/`, `tools/` | MCP servers, drivers, skills, CLI tools, and SDKs |
| `agents/`, `knowledge/`, `workflows/`, `hooks/` | Agent definitions, shared material, automations, and execution hooks |
| `integrations/`, `getStart/`, `examples/` | Client setup, onboarding skill, and runnable example |

## Quickstart

From the root of your clone on Linux or WSL, use Git and Python 3.9+ on a file system that supports symbolic links. The demo runs offline without an AI client or credentials.

```sh
workspace="$(pwd -P)"
demo="$(mktemp -d "$workspace/examples/.local-demo.XXXXXX")"
cp "$workspace/examples/hello-cli/check" "$demo/check"
git init -q "$demo"

"$workspace/integrations/connect-project" "$demo"
"$workspace/integrations/connect-project" --apply "$demo"
(cd "$demo" && ./check)
```

The first connection command previews the changes. Applying it adds the shared `get-start` skill link and documentation pointers to the demo project. The final command should print `hello from ai-workspace`. Use the [integration guide](integrations/README.md) when you are ready to check discovery and invoke the skill in an AI client.
