---
name: gh-project
description: Read, create, edit, and comment on GitHub issues, add them to a GitHub Project, and update their board status using GitHub CLI.
---

# GitHub Project

## Resolve the repository and project

Use an authenticated `gh` session. Project writes require `project` scope or equivalent permissions.

Read `AGENTS.md` and the GitHub configuration it references. Explicit user targets take precedence. Example configuration:

```markdown
## GitHub Project

- Repository: `owner/repo`
- Project: `https://github.com/orgs/owner/projects/123`
```

Let `gh` use `GH_REPO` or the checkout's default remote. For a different repository, add `--repo owner/repo` when creating an issue or using an issue number.

For board operations only, use the configured Projects v2 node ID as `PROJECT_ID`. If given a project URL, use its owner and number:

```bash
PROJECT_ID=$(gh project view "<number>" --owner "<owner>" --format json --jq '.id')
```

Ask if the target is unclear. Stop on errors or missing IDs. If issue creation succeeded, report its URL and resume from that issue.

## Read, comment, or edit

Use an issue number or URL for `<issue>`. Read before modifying. Add `--comments` when relevant.

```bash
gh issue view "<issue>"
```

Prefer a comment for new information. Confirm before replacing user-provided content.

```bash
gh issue comment "<issue>" --body-file "<comment.md>"
```

```bash
gh issue edit "<issue>" --body-file "<updated-body.md>"
```

## Look up project statuses

Before creating a board issue or changing a status, verify the project and inspect its `Status` options. Do not modify project configuration.

```bash
gh api graphql -f id="$PROJECT_ID" -f query='
  query($id: ID!) {
    node(id: $id) {
      ... on ProjectV2 {
        title
        url
        field(name: "Status") {
          ... on ProjectV2SingleSelectField { id options { id name } }
        }
      }
    }
  }' --jq '.data.node'
```

Use `field.id` as `STATUS_FIELD_ID` and the exact matching option's `id` as `STATUS_OPTION_ID`. For new issues, use the requested or configured initial status, otherwise `Backlog` if available. If the target is unclear or unavailable, ask before making changes.

## Create or add an issue

Skip creation for existing issues. Add them to the project only when requested.

```bash
gh issue create --title "<title>" --body-file "<body.md>"
```

Use the returned URL for `<issue>`. Both adding and finding an item require the issue's node ID:

```bash
ISSUE_ID=$(gh issue view "<issue>" --json id --jq '.id')
```

Add the issue and use the returned `ITEM_ID` to set the initial status:

```bash
ITEM_ID=$(gh api graphql -f project="$PROJECT_ID" -f issue="$ISSUE_ID" -f query='
  mutation($project: ID!, $issue: ID!) {
    addProjectV2ItemById(input: {projectId: $project, contentId: $issue}) {
      item { id }
    }
  }' --jq '.data.addProjectV2ItemById.item.id')
```

## Find an existing project item

For a status change, use `ISSUE_ID` from the lookup above to check project memberships and current statuses:

```bash
gh api graphql --paginate -f issue="$ISSUE_ID" -f query='
  query($issue: ID!, $endCursor: String) {
    node(id: $issue) {
      ... on Issue {
        projectItems(first: 100, after: $endCursor) {
          nodes {
            id
            project { id title }
            fieldValueByName(name: "Status") {
              ... on ProjectV2ItemFieldSingleSelectValue { name }
            }
          }
          pageInfo { hasNextPage endCursor }
        }
      }
    }
  }' --jq '.data.node.projectItems.nodes[]'
```

Use the item's `id` as `ITEM_ID` only where `project.id` matches `PROJECT_ID`. If no item matches, confirm before adding the issue. Skip the update if the current status already matches.

## Set the status

Check the transition against the project's workflow, then update only the selected item:

```bash
gh project item-edit \
  --id "$ITEM_ID" \
  --project-id "$PROJECT_ID" \
  --field-id "$STATUS_FIELD_ID" \
  --single-select-option-id "$STATUS_OPTION_ID"
```

Report the issue URL and resulting status.

## Example requests

- Create an issue for the broken search filter and add it to the project backlog.
- Move issue #42 to In Review.
- Read issue #17 and comment with the reproduction steps.
