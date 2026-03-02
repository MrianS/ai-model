---
agent: agent
---
# AI tool workflow: Deploy Services

## Overview

This workflow automates the deployment process by creating pull requests to merge the develop branch to the main branch across all service repositories, and generates a team notification message with a summary table.

## Repositories

1. C:\repos\MD.DEX.Services.CustomerConfiguration
2. C:\repos\MD.DEX.Services.Notification
3. C:\repos\MD.XDR.Services.CaseManagement
4. C:\repos\MD.XDR.Services.DEXProxy
5. C:\repos\MD.XDR.Services.IncidentManagement
6. C:\repos\MD.XDR.Services.M365DEventHubConsumer
7. C:\repos\MD.DEX.Services.AutomationManager

## Steps

1. **Create Pull Requests**

   For each repository listed above:

   - Navigate to the repository directory
   - Create a pull request following #file:./create-pr-develop-to-main.prompt.md `create-pr-develop-to-main.md`.
   - Record the PR URL for each repository
   - Identify contributors for each PR (commits from develop that are not in main)

2. **Gather PR Information**

   For each created PR, collect:
   - PR Link (URL)
   - Repository name
   - List of contributors (authors of commits in develop not yet in main)

3. **Generate Team Notification Message**

   Create a message using the following template and write it to a file named `deployments-{date}.md` in the same directory, where `{date}` is formatted as `YYYY-MM-DD`:

   ```plaintext
    Hello team, please review and approve the weekly deployment PRs.

   | PR Link | Contributors |
   |---------|---------------|
   | [MD.DEX.Services.CustomerConfiguration](PR_URL_1) | Contributor1, Contributor2 |
   | [MD.DEX.Services.Notification](PR_URL_2) | Contributor3 |
   | [MD.XDR.Services.CaseManagement](PR_URL_3) | Contributor1, Contributor4 |
   | [MD.XDR.Services.DEXProxy](PR_URL_4) | Contributor2, Contributor5 |
   | [MD.XDR.Services.IncidentManagement](PR_URL_5) | Contributor3 |
   | [MD.XDR.Services.M365DEventHubConsumer](PR_URL_6) | Contributor1, Contributor6 |
   | [MD.DEX.Services.AutomationManager](PR_URL_7) | Contributor4, Contributor7 |
   ```
