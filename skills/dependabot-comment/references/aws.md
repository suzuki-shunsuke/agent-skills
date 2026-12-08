# AWS resources

Read this when creating or reviewing the IAM role, the Secrets Manager secret, or its resource
policy, or when a workflow fails to assume the role with
`AccessDenied: Not authorized to perform sts:AssumeRoleWithWebIdentity`.

## What to create

- A Secrets Manager secret holding the PAT as JSON, e.g. `{"GITHUB_TOKEN": "github_pat_..."}`.
- An IAM role whose assume role policy allows GitHub's OIDC provider only for the reusable workflow,
  pinned by `job_workflow_ref`.
- An IAM role policy allowing `secretsmanager:GetSecretValue` on that secret.
- A resource policy on the secret allowing the role, and denying every other principal. SREs often
  hold broad identity-based permissions; the deny is what actually stops them.

Do not manage the secret value in Terraform. `aws_secretsmanager_secret_version` stores it in the
state file in plaintext. Set it out of band with the AWS CLI or the console.

Manage this Terraform under a branch ruleset that requires review, and get notified when the assume
role policy or the resource policy changes. Editing either is a way to obtain the PAT.

## The `sub` condition

With the organization's `sub` template set to `repo`, `context`, `job_workflow_ref`, a run of the
reusable workflow has a `sub` like:

```
repo:<org>/<caller repo>:<context>:job_workflow_ref:<org>/<workflow repo>/.github/workflows/dependabot_comment.yaml@refs/heads/main
```

The caller repository and `context` (the triggering event or branch) are wildcards; the
`job_workflow_ref` is exact.

- The caller repository can be a wildcard because the reusable workflow only comments on the
  caller's own Dependabot pull requests with an allowed command. If the workflow ever gains a more
  powerful capability, revisit this.
- Keep the organization fixed. `repo:<org>/*` cannot match a repository in another organization.
- Repositories with immutable subject claims put IDs into the repository part
  (`repo:<org>@<org id>/<repo>@<repo id>`). Allow both forms if repositories with and without them
  coexist.
- Only allow refs only trusted people can move. A protected branch, or tags protected so that only a
  trusted process creates them. Never `@*`: that would let any branch of the workflow repository,
  including an unreviewed one, read the PAT.

How `include_claim_keys` works, why `context` should be kept, and how to switch a repository without
breaking its other OIDC users:
https://github.com/suzuki-shunsuke/agent-skills/blob/main/skills/github-auto-approve/references/oidc_sub_claim.md

## Terraform example

```hcl
locals {
  github_org = "<org>"
  # The organization ID, for repositories with immutable subject claims.
  github_org_id = "<org id>"

  # The reusable workflow which is allowed to read the PAT.
  # Only a ref which can't be moved without review is allowed.
  dependabot_comment_workflow_ref = "${local.github_org}/<workflow repo>/.github/workflows/dependabot_comment.yaml@refs/heads/main"
}

data "aws_iam_openid_connect_provider" "github_actions" {
  url = "https://token.actions.githubusercontent.com"
}

data "aws_iam_policy_document" "dependabot_comment_assume_role" {
  statement {
    effect  = "Allow"
    actions = ["sts:AssumeRoleWithWebIdentity"]

    principals {
      type        = "Federated"
      identifiers = [data.aws_iam_openid_connect_provider.github_actions.arn]
    }

    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:aud"
      values   = ["sts.amazonaws.com"]
    }

    condition {
      # Any repository of the organization can call the reusable workflow, from any event.
      # That's fine because the workflow only posts an allowed @dependabot command on a
      # Dependabot pull request of the caller repository.
      # job_workflow_ref is exact, so no other workflow can assume this role.
      test     = "StringLike"
      variable = "token.actions.githubusercontent.com:sub"
      values = [
        "repo:${local.github_org}/*:*:job_workflow_ref:${local.dependabot_comment_workflow_ref}",
        # Repositories with immutable subject claims
        "repo:${local.github_org}@${local.github_org_id}/*:*:job_workflow_ref:${local.dependabot_comment_workflow_ref}",
      ]
    }
  }
}

resource "aws_iam_role" "dependabot_comment" {
  name               = "github_dependabot_comment"
  description        = "Read the PAT to post @dependabot comments from AWS Secrets Manager"
  assume_role_policy = data.aws_iam_policy_document.dependabot_comment_assume_role.json
}

data "aws_iam_policy_document" "dependabot_comment" {
  statement {
    effect    = "Allow"
    actions   = ["secretsmanager:GetSecretValue"]
    resources = [aws_secretsmanager_secret.dependabot_comment.arn]
  }
}

resource "aws_iam_role_policy" "dependabot_comment" {
  name   = "github_dependabot_comment"
  role   = aws_iam_role.dependabot_comment.id
  policy = data.aws_iam_policy_document.dependabot_comment.json
}

# The secret value isn't managed by Terraform, because
# aws_secretsmanager_secret_version would store it in the state in plaintext.
resource "aws_secretsmanager_secret" "dependabot_comment" {
  name        = "github-dependabot-comment"
  description = "PAT to post @dependabot comments. Only the github_dependabot_comment role can read it"
}

data "aws_iam_policy_document" "dependabot_comment_secret" {
  statement {
    sid       = "AllowDependabotCommentRole"
    effect    = "Allow"
    actions   = ["secretsmanager:GetSecretValue"]
    resources = ["*"]

    principals {
      type        = "AWS"
      identifiers = [aws_iam_role.dependabot_comment.arn]
    }
  }

  statement {
    sid       = "DenyEveryoneExceptDependabotCommentRole"
    effect    = "Deny"
    actions   = ["secretsmanager:GetSecretValue"]
    resources = ["*"]

    principals {
      type        = "*"
      identifiers = ["*"]
    }

    # Deny every principal but the role, so that an identity-based policy alone
    # can't grant access to the secret value.
    condition {
      test     = "ArnNotEquals"
      variable = "aws:PrincipalArn"
      values   = [aws_iam_role.dependabot_comment.arn]
    }
  }
}

resource "aws_secretsmanager_secret_policy" "dependabot_comment" {
  secret_arn = aws_secretsmanager_secret.dependabot_comment.arn
  policy     = data.aws_iam_policy_document.dependabot_comment_secret.json
}
```

Store the value after `apply`, through the console or the AWS CLI. Read the PAT from a prompt rather
than typing it into the command, so it does not end up in shell history:

```sh
read -rs PAT
aws secretsmanager put-secret-value \
  --secret-id github-dependabot-comment \
  --secret-string "$(jq -n --arg t "$PAT" '{GITHUB_TOKEN: $t}')"
unset PAT
```

Rotation is the same command with the new PAT.

## Troubleshooting `AssumeRoleWithWebIdentity`

1. Check that the calling repository opted in to the organization's `sub` template:
   `gh api "/repos/$ORG/$REPO/actions/oidc/customization/sub"` should show `use_default: false`.
2. Check that the caller references the reusable workflow by the exact ref the role allows (e.g.
   `@main`, not a commit SHA).
3. Check whether the repository uses immutable subject claims, and that the matching form is in the
   condition.
