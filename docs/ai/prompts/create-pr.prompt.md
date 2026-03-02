---
agent: agent
---
# AI Workflow: Compare Changes and Create Pull Request

**AI Tool Instructions:**

> Execute this workflow to compare the current HEAD with `origin/develop` and create a pull request.
>
> **Your tasks:**
>
> 1. List all files that have changed (added, modified, deleted, or renamed).
> 2. For each changed file, provide a brief description of what was changed in that file (e.g., new features, bug fixes, refactoring, deletions, etc.). **Keep descriptions short - no more than a couple of phrases.**
> 3. Suggest a concise pull request title that summarizes the overall changes.
> 4. Create a pull request using the ADO MCP tool, merging the current branch into `origin/develop`.
>
> **Follow the workflow steps below in exact order.**

**Workflow Steps:**

## CRITICAL: Execute in this exact order

**Step 1: Information Gathering**

1. Execute `git fetch` to ensure you have the latest version of develop branch
2. Execute `git branch --show-current` and store result as `current_branch`
3. Execute `git rev-list --count origin/develop..HEAD` to check if local branch has commits ahead of origin/develop:
   - If output is "0", inform user "No commits found ahead of origin/develop. Please make and commit changes first." and stop workflow
4. Execute `git --no-pager diff origin/develop...HEAD` and store result as `diff_output`
5. Execute `git remote get-url origin` and store result as `remote_url`

**Step 2: Parse Repository Information**

1. From `remote_url`, extract:
   - Pattern: `https://microsoft.visualstudio.com/DefaultCollection/{PROJECT}/_git/{REPOSITORY}`
   - URL decode `{PROJECT}` (e.g., "Windows%20Defender" → "Windows Defender")
   - Store as `project_name` and `repository_name`

**Step 3: Get Repository ID (MANDATORY)**

1. Call MCP tool `repo_get_repo_by_name_or_id`:

   ```text
   use_mcp_tool(
     server_name: "microsoft/azure-devops-mcp",
     tool_name: "repo_get_repo_by_name_or_id",
     arguments: {
       "project": project_name,
       "repositoryNameOrId": repository_name
     }
   )
   ```

2. Extract `id` field from response and store as `repository_id`

**Step 4: Analyze Changes and Generate Content**

1. Parse `diff_output` to identify changed files
2. Generate concise descriptions for each file change
3. Create PR title summarizing overall changes
4. Check if `Docs\pull_request_template.md` exists:
   - If exists: Use as base for PR description. Include file changes.
   - If not exists: Create description file changes.

**Step 5: Create Pull Request**

1. Call MCP tool `repo_create_pull_request`:

   ```text
   use_mcp_tool(
     server_name: "microsoft/azure-devops-mcp",
     tool_name: "repo_create_pull_request",
     arguments: {
       "repositoryId": repository_id,
       "sourceRefName": "refs/heads/" + current_branch,
       "targetRefName": "refs/heads/develop",
       "title": generated_title,
       "description": pr_description,
       "isDraft": false
     }
   )
   ```

**Step 6: Extract and Format Pull Request URL**

1. From the `repo_create_pull_request` response, extract:

- `webUrl` field (base repository URL)
- `pullRequestId` field (PR number)

1. Construct the final pull request URL using this format:

```text
{webUrl}/pullrequest/{pullRequestId}
```

1. Display the complete pull request URL to the user for easy access

## Error Handling

- If any git command fails, report the error and stop.
- If MCP tool calls fail, show the error message and suggest troubleshooting
- If no commits found ahead of origin/develop, inform user to make and commit changes first and stop workflow
- If no changes found in diff, inform user and exit
- If repository parsing fails, show example and request manual input

## Notes for AI tool

- The target branch is `develop` (origin/develop) unless specified otherwise.
- This workflow requires the local branch to have at least one commit ahead of origin/develop before proceeding
- This workflow analyzes only committed changes between branches and ignores any uncommitted modifications (staged or unstaged files)
- No automatic commits or pushes will be performed - only existing committed changes are processed
