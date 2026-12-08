# Reusable workflow

Read this when writing or reviewing the reusable workflow that posts `@dependabot` comments, or when
adding a workflow that calls it.

## Where it lives

- A dedicated repository holding shared workflows, with its default branch protected by a ruleset
  that requires review and blocks force pushes and deletion, with an empty bypass list.
- Its file path is fixed (`.github/workflows/dependabot_comment.yaml` here), because the IAM role
  allows exactly that `job_workflow_ref`.
- If the repository is private or internal, allow access from repositories in the organization in
  its Actions settings, so other repositories can call it.

## Why a reusable workflow, not an action

An action runs inside the caller's job, so any step the caller adds to that job can read the PAT and
use it for anything the PAT allows. A reusable workflow runs its own job, defined only in the
protected repository, and the IAM role is pinned on that job's `job_workflow_ref`. The caller can
choose only the inputs.

The costs:

- Commenting takes one more job.
- It cannot be called as a step. A workflow that posts the comment from a step has to be rewritten to
  call the reusable workflow as a job.

Both are the price of keeping the PAT out of user-defined jobs.

## The workflow

Check first, fetch the PAT only if the check passed, then comment. Each comment records why a line is
the way it is; keep them.

```yaml
---
name: dependabot-comment
on:
  workflow_call:
    inputs:
      pr_number:
        description: The number of the Dependabot pull request in the caller repository
        type: number
        required: true
      command:
        description: The @dependabot command. One of rebase, recreate
        type: string
        required: true
jobs:
  comment:
    runs-on: ubuntu-24.04
    permissions:
      pull-requests: read # To check the pull request
      id-token: write # To get an OIDC token to assume the AWS IAM role
    timeout-minutes: 10
    steps:
      # Inputs are passed through env, never expanded into run with ${{ }},
      # because this job is going to hold the PAT.
      - name: Check the command and the pull request
        shell: bash
        run: |
          set -euo pipefail
          # Allowlist of commands. Commands which close the pull request or change ignore
          # conditions aren't harmless, so they aren't allowed.
          case "$COMMAND" in
            rebase|recreate) ;;
            *)
              echo "::error::command must be one of rebase, recreate" >&2
              exit 1
              ;;
          esac
          # The target is always the caller repository. It isn't an input, so a caller
          # can't make the PAT comment on another repository.
          pr=$(gh api "repos/$GITHUB_REPOSITORY/pulls/$PR_NUMBER" --jq '{state: .state, author: .user.login}')
          state=$(jq -r .state <<< "$pr")
          author=$(jq -r .author <<< "$pr")
          if [ "$state" != open ]; then
            echo "::error::the pull request must be open" >&2
            exit 1
          fi
          if [ "$author" != "dependabot[bot]" ]; then
            echo "::error::the pull request must be created by Dependabot" >&2
            exit 1
          fi
        env:
          GH_TOKEN: ${{github.token}}
          PR_NUMBER: ${{inputs.pr_number}}
          COMMAND: ${{inputs.command}}

      # Only this workflow can get the PAT.
      # The AWS IAM role restricts the access by job_workflow_ref.
      - name: Get PAT from AWS Secrets Manager
        id: token
        uses: suzuki-shunsuke/aws-secrets-manager-get-action@364e6a3b804becfded0751ab2d3ec7d42f84521a # v0.2.0
        with:
          role_to_assume: arn:aws:iam::<account id>:role/github_dependabot_comment
          secrets: |
            - secret_id: arn:aws:secretsmanager:<region>:<account id>:secret:github-dependabot-comment-<suffix>
              values:
                - key: GITHUB_TOKEN
                  output_name: token

      # Dependabot ignores comments posted with a GitHub App token such as github.token,
      # so the comment is posted with the PAT of the machine user.
      - name: Comment
        shell: bash
        run: |
          gh api "repos/$GITHUB_REPOSITORY/issues/$PR_NUMBER/comments" \
            -f body="@dependabot $COMMAND"
        env:
          GH_TOKEN: ${{steps.token.outputs.token}}
          PR_NUMBER: ${{inputs.pr_number}}
          COMMAND: ${{inputs.command}}
```

Replace the account id, region, and secret suffix placeholders.

### Fetching the PAT

[suzuki-shunsuke/aws-secrets-manager-get-action](https://github.com/suzuki-shunsuke/aws-secrets-manager-get-action)
assumes the IAM role with the GitHub OIDC token itself and keeps the AWS credentials inside the
action, so no later step can read them. `aws-actions/configure-aws-credentials` followed by the AWS
CLI also works, but exports the credentials to the rest of the job.

### Notes

- If the check fails, the job fails before the PAT is fetched. Failing rather than skipping makes a
  caller's mistake visible.
- Keep third party actions out of this job. Every action in it can read the PAT.
- When adding a command to the allowlist, revisit the IAM role's wildcard on the caller repository
  (see [AWS resources](aws.md)). It is justified only because the allowed commands are harmless.

## Calling the reusable workflow

The caller decides which pull requests to comment on and when. Trigger it from an event such as
`push` to the default branch, `schedule`, or `workflow_dispatch`. Workflows triggered by Dependabot
itself get a read-only `GITHUB_TOKEN` and no Actions secrets.

Before the first run, opt the calling repository in to the organization's `sub` claim template, as
described in [AWS resources](aws.md).

Example: recreate every open Dependabot pull request that has conflicts, after the default branch is
updated.

```yaml
---
name: recreate-dependabot-prs
on:
  push:
    branches: [main]
jobs:
  list:
    runs-on: ubuntu-24.04
    permissions:
      pull-requests: read
    timeout-minutes: 10
    outputs:
      prs: ${{steps.list.outputs.prs}}
    steps:
      - id: list
        shell: bash
        run: |
          prs=$(gh pr list -R "$GITHUB_REPOSITORY" --author app/dependabot --state open \
            --json number,mergeable --jq '[.[] | select(.mergeable == "CONFLICTING") | .number]')
          echo "prs=$prs" >> "$GITHUB_OUTPUT"
        env:
          GH_TOKEN: ${{github.token}}

  recreate:
    needs: list
    # An empty matrix is an error
    if: needs.list.outputs.prs != '[]'
    strategy:
      fail-fast: false
      matrix:
        pr: ${{fromJSON(needs.list.outputs.prs)}}
    # Called by the ref the IAM role allows. A commit SHA isn't accepted by the role.
    uses: <org>/<workflow repo>/.github/workflows/dependabot_comment.yaml@main
    permissions:
      pull-requests: read
      id-token: write
    with:
      pr_number: ${{matrix.pr}}
      command: recreate
```

- The caller has to grant `pull-requests: read` and `id-token: write`. A reusable workflow cannot
  have more permissions than its caller grants.
- `mergeable` can be `UNKNOWN` right after a push while GitHub computes it. If that matters, retry
  or run the caller on `schedule` as well.
- SHA pinning linters will flag `@main`. Exclude this reusable workflow from them, or allow
  protected tags in the IAM role and pin to a tag.
