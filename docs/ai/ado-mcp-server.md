# Azure DevOps Model Context Protocol (MCP) Server

## Overview

The Azure DevOps MCP Server is a powerful integration that enables AI assistants like Cline and GitHub Copilot to interact directly with Azure DevOps repositories, work items, builds, and other resources. This server provides a comprehensive set of tools for automating common Azure DevOps operations through natural language interactions.

## Repository and Documentation

- **GitHub Repository**: [microsoft/azure-devops-mcp](https://github.com/microsoft/azure-devops-mcp)
- [MCP Guidance for Microsoft Employees](https://eng.ms/docs/initiatives/ai-guidance-for-microsoft-developers/mcp)

## Prerequisites

Before setting up the ADO MCP Server, ensure you have:

- Azure CLI installed and configured
- Active Azure DevOps organization access
- Appropriate permissions for the operations you plan to perform
- Cline extension or GitHub Copilot installed

## Installation and Configuration

### Github Copilot installation

1. Open the following URL in Edge: `https://insiders.vscode.dev/redirect/mcp/install?name=microsoft/azure-devops-mcp&config={ "type": "stdio", "command": "npx", "args": ["-y", "@azure-devops/mcp@latest", "microsoft", "-d", "core","repositories", "work-items"]}`
    - If URL doesn't work follow official [docs](https://github.com/microsoft/azure-devops-mcp?tab=readme-ov-file#-installation--getting-started  )

2. **Restart VS Code Window**
   - Press `Ctrl + Shift + P` to open the command palette
   - Execute `Developer: Reload Window`

### Cline installation

1. **Access MCP Server Configuration**
   - Open the Cline extension panel in VS Code
   - Click on "MCP servers" in the top right corner
   - Select "Configure MCP Servers"

2. **Add ADO MCP Server Configuration**

   Add the following configuration to your MCP servers settings:

   ```text
   {
     "mcpServers": {
       "ado": {
         "command": "npx",
         "args": [
           "-y",
           "@azure-devops/mcp",
           "microsoft"
         ],
       }
     }
   }
   ```

3. **Restart VS Code Window**
   - Press `Ctrl + Shift + P` to open the command palette
   - Execute `Developer: Reload Window`

## Reusable Prompts

See [AI Reusable Prompts](reusable-prompts.md) for workflows that leverage the ADO MCP server.
