---
agent: agent
---
# AI tool workflow: Create Bug Work Item

## Overview

Creates bug work items in Azure DevOps by automatically analyzing error logs/stack traces and gathering relevant codebase context.

**IMPORTANT**: This workflow is for documentation purposes only. It does NOT make any code changes. The sole action is to create an ADO work item documenting the bug.

## Steps

### 0. Determine Work Item Assignment

Ask the user to specify the assignee for the bug work item:

```xml
<ask_followup_question>
<question>To whom should this bug be assigned?</question>
<options>["Luis Angel", "GitHub Copilot"]</options>
</ask_followup_question>
```

Based on the user's selection, set the `assigned_to` variable as follows:

- If **GitHub Copilot** is selected: `assigned_to = "66dda6c5-07d0-4484-9979-116241219397@72f988bf-86f1-41af-91ab-2d7cd011db47"`
- If **Luis Angel** is selected: `assigned_to = "luangel@microsoft.com"`

### 1. Gather Input

User provides:

- Error logs or stack traces (primary input)
- Issue description (optional)
- Reproduction steps (optional)
- Environment details (optional)

### 2. Parse Logs & Extract Information

Automatically extract from logs/stack traces:

- **Exception**: Type, message, inner exceptions
- **Stack trace**: Namespaces, classes, methods, line numbers
- **Context**: HTTP status codes, correlation IDs, timestamps, service names
- **Patterns**: Error type indicators (null ref, timeout, validation, auth, etc.)

### 3. Search Codebase for Context

Use extracted information to find relevant files:

**Direct searches**:

- `search_files` for class names from stack trace
- `search_files` for method names
- Navigate to namespaces using directory structure

**Related components**:

- Controllers (if API error)
- Services/Providers (business logic)
- Models (DTOs, requests/responses)
- Validators (if validation error)
- Configuration files (`appsettings*.json`)
- Tests (for expected behavior)

**Error-specific searches**:

- **Null Reference**: Search for property/variable name
- **Timeout**: Find timeout configs and retry policies
- **Validation**: Locate validator classes
- **Authorization**: Find policies and role requirements
- **Database**: Locate repository classes and connection configs
- **External Service**: Find HTTP clients and endpoints

### 4. Read & Analyze Files

- Use `read_file` on 3-5 most critical files
- Use `list_code_definition_names` for additional context
- Extract relevant code snippets around error location
- Note TODOs or comments near failure point

**NOTE**: This analysis is only for understanding context to create a comprehensive bug report. NO CODE MODIFICATIONS ARE MADE.

### 5. Generate Bug Description

Create comprehensive description with:

```html
<h2>Error Summary</h2>
<p>{Exception type and message}</p>

<h2>Stack Trace</h2>
<pre>{Formatted stack trace}</pre>

<h2>Affected Components</h2>
<ul>
  <li>Namespace: {Namespace}</li>
  <li>File: {FilePath}</li>
  <li>Method: {MethodName}</li>
</ul>

<h2>Reproduction Steps</h2>
<ol>
  <li>{Step 1}</li>
  <li>{Step 2}</li>
  <li>Observe error</li>
</ol>

<h2>Expected vs Actual Behavior</h2>
<p><strong>Expected:</strong> {What should happen}</p>
<p><strong>Actual:</strong> {Error message and behavior}</p>

<h2>Environment</h2>
<ul>
  <li>Environment: {Dev/Canary/Prod}</li>
  <li>Timestamp: {When}</li>
  <li>Correlation ID: {ID if available}</li>
</ul>

<h2>Root Cause (Preliminary)</h2>
<p>{Analysis from code review}</p>

<h2>Relevant Code</h2>
<h3>{FileName} (Line {N})</h3>
<pre>{Code snippet}</pre>
```

### 6. Create Work Item

Use `wit_create_work_item` with:

- **Project**: `OS`
- **Type**: `Bug`
- **Title**: `[{Component}] {Error summary}`
- **AreaPath**: `OS\Microsoft Security\Microsoft Threat Protection (MTP)\Defender Experts (DEX)\Engineering\Analysts Experience for XDR`
- **IterationPath**: `OS\{Current YYMM}`
- **AssignedTo**: `{assigned_to}`
- **Priority**: `3` unless explicitly specified otherwise by the user
- **Severity**: `3` unless explicitly specified otherwise by the user
- **ReproSteps**: Generated from previous step (HTML format) - **IMPORTANT: Use Microsoft.VSTS.TCM.ReproSteps field, NOT System.Description**
- **Tags**: `AI generated`

### 7. Add develop branch link

- Execute `git remote get-url origin` and store result as `remote_url`
- From `remote_url`, extract:
  - Pattern: `https://microsoft.visualstudio.com/DefaultCollection/{PROJECT}/_git/{REPOSITORY}`
  - URL decode `{PROJECT}` (e.g., "Windows%20Defender" → "Windows Defender")
  - Store as `project_name` and `repository_name`
- Call MCP tool `repo_get_repo_by_name_or_id`:

   ```text
   use_mcp_tool(
     server_name: "ado",
     tool_name: "repo_get_repo_by_name_or_id",
     arguments: {
       "project": project_name,
       "repositoryNameOrId": repository_name
     }
   )
   ```

- Extract `id` field from response and store as `repository_id`
- Call MCP tool `wit_add_artifact_link`

  ```text
   use_mcp_tool(
     server_name: "ado",
     tool_name: "wit_add_artifact_link",
     arguments: {
       "workItemId": work_item_id,
       "projectId": "22c8b9b6-7c86-4516-8af1-f55966ddb094",
       "repositoryId": repository_id,
       "branchName": "develop",
       "linkType": "Branch"
     }
   )
   ```

### 8. Provide summary

Provide summary:

```text
Bug work item created: {ID}
URL: {Link}
```
