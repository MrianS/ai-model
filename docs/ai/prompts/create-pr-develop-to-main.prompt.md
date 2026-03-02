---
agent: agent
---
# AI Tool Workflow: Merge Develop to Main via Remote Copy Branch

**Workflow Steps:**

1. **Request repository URL from user (if not provided):**

   Ask user to provide the Azure DevOps repository URL in format:

   ```text
   https://microsoft.visualstudio.com/{PROJECT}/_git/{REPOSITORY}
   ```

1. **Parse repository URL:**

   Extract components from the URL pattern:
   - `https://microsoft.visualstudio.com/{PROJECT}/_git/{REPOSITORY}`

   **Example:**
   - URL: `https://microsoft.visualstudio.com/Windows%20Defender/_git/MD.XDR.Services.M365DEventHubConsumer`
   - Project: "Windows Defender" (URL decode "Windows%20Defender")
   - Repository: "MD.XDR.Services.M365DEventHubConsumer"

1. **Get repository details using MCP tool:**

   **MCP Tool Call:**

   ```text
   use_mcp_tool(
     server_name: "ado",
     tool_name: "repo_get_repo_by_name_or_id",
     arguments: {
        "project": "{extracted_project_name}",
        "repositoryNameOrId": "{extracted_repository_name}"
     }
   )
   ```

   **Important:** Save the following fields from the response:
   - `id` - Repository ID needed for branch and PR creation
   - `defaultBranch` - To verify branch references
   - `project.id` - Project ID (may be needed for some operations)

1. **Generate unique branch name with timestamp:**

   Create branch name in format: `develop-to-main-{timestamp}`. Date format: yyyyMMdd

   Example: `develop-to-main-20250127`

1. **Create copy branch from develop using MCP tool:**

   **MCP Tool Call:**

   ```text
   use_mcp_tool(
     server_name: "ado",
     tool_name: "repo_create_branch",
     arguments: {
        "repositoryId": "{repository_id_from_step_3}",
        "branchName": "develop-to-main-{timestamp}",
        "sourceBranchName": "develop"
     }
   )
   ```

1. **Generate pull request title**

   **Title format:** "{repository_name} - Merge develop to main - {current_date}": YYYY-MM-DD format for current_date.
   **Description should be empty**

1. **Create the pull request using MCP tool:**

   **MCP Tool Call:**

   ```text
   use_mcp_tool(
     server_name: "ado",
     tool_name: "repo_create_pull_request",
     arguments: {
        "repositoryId": "{repository_id}",
        "sourceRefName": "refs/heads/develop-to-main-{timestamp}",
        "targetRefName": "refs/heads/main",
        "title": "{generated_pr_title}",
        "isDraft": false
     }
   )
   ```

1. **Get Contributors and Add description to PR**

   - Execute the following command to get access token and fetch PR commits:

     ```powershell
     $token = az account get-access-token --query accessToken -o tsv; curl -s -H "Authorization: Bearer $token" "https://dev.azure.com/microsoft/Windows%20Defender/_apis/git/repositories/{repositoryId}/pullRequests/{pullRequestId}/commits?api-version=7.1"
     ```

   - Handle cases where there are no contributors to fetch. For example, when develop and main branch are the same. The description should be empty.
   - The description should have a list of the commits: "- {commit_message} (by {author})"

   ```text
      use_mcp_tool(
         server_name: "ado",
         tool_name: "repo_update_pull_request",
         arguments: {
            "repositoryId": {repository_id},
            "pullRequestId": {pullRequestId},
            "description": {updated_description}
         }
      )
   ```

1. **Write results into json:**

   - write result in file: {repository_name}-pr-creation-{date}.json. Date format: yyyyMMdd

   ```json
   {
      "repository": "{repository_name}",
      "prUrl": "{pr_url}",
      "contributors": ["{contributor1}", "{contributor2}", "{contributor3}"],
      "commitCount": "{count}"
   }
   ```
