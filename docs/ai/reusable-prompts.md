# AI Reusable prompts

Reusable prompt files that define AI-assisted workflows for common development tasks. Creation and usage of reusable prompts will vary by AI tool:

- Github Copilot: [Use custom instructions in VS Code](https://code.visualstudio.com/docs/copilot/customization/custom-instructions)
- Cline: [Workflows overview](https://docs.cline.bot/features/slash-commands/workflows)

## Available reusable prompts

| Workflow | Description | Required MCP Servers |
| -------- | ----------- | -------------------- |
| [Create Pull Request](prompts/create-pr.prompt.md) | Compares HEAD with `origin/develop`, analyzes changes, and creates a PR with auto-generated title and description | [ADO MCP] |
| [Create PR Develop to Main](prompts/create-pr-develop-to-main.prompt.md) | Creates a timestamped branch and PR to merge `develop` into `main` for releases | [ADO MCP] |
| [Create Bug Work Item](prompts/create-bug.prompt.md) | Parses error logs/stack traces and creates ADO bug work items with relevant codebase context | [ADO MCP] |
| [XDR Deployments](prompts/xdr-deployments.prompt.md) | Automates weekly deployments by creating PRs across all XDR service repositories and generating team notifications | [ADO MCP] |

[ADO MCP]: https://github.com/microsoft/azure-devops-mcp
