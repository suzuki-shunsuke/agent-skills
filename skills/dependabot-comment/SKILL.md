---
name: dependabot-comment
description: Sets up and audits automated `@dependabot <command>` comments (such as `@dependabot rebase` or `@dependabot recreate`) on Dependabot pull requests from GitHub Actions across a GitHub organization. Covers why a PAT is required instead of a GitHub App token, the dedicated machine user, the fine-grained PAT held in AWS Secrets Manager and readable only by one shared reusable workflow through OIDC pinned on the job_workflow_ref sub claim, and the checks that keep the PAT from being used for anything but that comment. Use when automating Dependabot comment commands, when a `@dependabot` comment posted by GitHub Actions is ignored, or when reviewing how a workflow obtains a token for such comments.
---

# Automated `@dependabot` comments from GitHub Actions

## Scope

- Posting `@dependabot <command>` comments on Dependabot pull requests from GitHub Actions across
  many repositories in an organization. For example, recreating Dependabot pull requests that went
  into conflict after the default branch was updated, so they do not pile up.
- AWS Secrets Manager holds the PAT. Google Cloud or another secret store works the same way as long
  as access can be restricted by the GitHub OIDC token.
- Deciding *when* to comment (which pull requests, which events) is up to the caller. This skill is
  about making sure the token behind the comment cannot be used for anything else.

## Why a PAT is needed

Dependabot does not act on a `@dependabot` comment posted with a GitHub App installation access
token, and `GITHUB_TOKEN` is a GitHub App token too. The comment has to be posted by a user, which in
GitHub Actions means a PAT.

A PAT is a long-lived credential tied to a user, so what has to be protected is narrow:

> The PAT is used only to post an allowed `@dependabot` command on a Dependabot pull request.

## The security model

- A dedicated machine user exists solely to post these comments. Do not reuse an existing machine
  user whose PAT is shared widely or carries other permissions: every other use is another way for
  the PAT to leak, and every extra permission is extra damage when it does.
- Its fine-grained PAT has `pull-requests:write` only.
- The PAT lives in AWS Secrets Manager. Only one IAM role can read it, and that role can be assumed
  only from one reusable workflow, pinned by `job_workflow_ref` in the OIDC `sub` claim.
- That reusable workflow lives in a dedicated repository on a protected branch, and does nothing but
  post an allowed `@dependabot` command on a Dependabot pull request of the calling repository.
- Every workflow that wants to comment calls that reusable workflow. None of them ever touch the PAT.

Because the reusable workflow can do nothing harmful, the IAM role does not need to restrict *which
repository* calls it. Any repository in the organization can call it; the worst a caller can do is
rebase or recreate its own Dependabot pull requests. This is what lets one PAT serve the whole
organization without registering a secret in each repository.

## Procedure

Once per organization:

1. [Create the machine user and its fine-grained PAT](references/machine_user_and_pat.md)
2. [Create the IAM role, the Secrets Manager secret, and its resource policy, and store the PAT in
   it](references/aws.md)
3. [Build the reusable workflow in a dedicated repository](references/reusable_workflow.md)

Per repository:

4. Opt in to the organization's OIDC `sub` claim template that includes `job_workflow_ref`. This
   changes `sub` for every workflow in the repository; inventory the repository's existing OIDC
   users first. See
   [OIDC `sub` claim](https://github.com/suzuki-shunsuke/agent-skills/blob/main/skills/github-auto-approve/references/oidc_sub_claim.md).
5. [Call the reusable workflow](references/reusable_workflow.md#calling-the-reusable-workflow)

## Rules

These are the load bearing parts. Breaking any of them turns the PAT back into a general purpose
credential.

- Fetch the PAT only inside the reusable workflow. Never provide it as an action, a GitHub Secret, or
  an output: an action runs in the caller's job, so every other step in that job could read the PAT.
  A reusable workflow has its own job, which is the boundary.
- Pin the IAM role's `sub` condition on `job_workflow_ref` with a ref only trusted people can move: a
  protected branch, or tags protected so that only a trusted process can create them (see the
  github-trusted-tag skill). Never allow a commit SHA wildcard; any commit pushed to any branch of
  the repository has a SHA.
- The reusable workflow posts only commands from a fixed allowlist. Start with `rebase` and
  `recreate`. Commands that close the pull request or change ignore conditions are not harmless, so
  add them only deliberately.
- The reusable workflow verifies that the pull request is open and authored by `dependabot[bot]`,
  and fails otherwise.
- The reusable workflow comments only on the calling repository (`github.repository`). Never take the
  target repository as an input.
- The job holding the PAT never expands `${{ inputs.* }}` or other untrusted values into a `run`
  step. Pass them through `env`.
- The secret's resource policy denies `secretsmanager:GetSecretValue` to every principal except the
  dedicated IAM role.

## Gotchas

- A `@dependabot` comment posted with `GITHUB_TOKEN` or a GitHub App token is silently ignored.
  Nothing fails; Dependabot just does not react.
- The only OIDC condition keys AWS exposes in an assume role policy are `sub`, `aud`, and `amr`, so
  `job_workflow_ref` has to be folded into `sub` by customizing the `sub` claim template. Each
  calling repository has to opt in, and opting in is a breaking change for that repository's other
  OIDC users unless the template keeps `context` so the default `sub` stays a prefix.
- A repository that has not opted in gets
  `AccessDenied: Not authorized to perform sts:AssumeRoleWithWebIdentity` even when the role is
  correct.
- `job_workflow_ref` contains the ref the caller wrote in `uses:`. Calling the reusable workflow by
  commit SHA, as SHA pinning linters suggest, produces a `sub` the role does not accept. Decide the
  allowed refs up front and exclude this reusable workflow from SHA pinning policies, or allow
  protected tags.
- Workflows triggered by Dependabot itself run with a read-only `GITHUB_TOKEN` and without Actions
  secrets. Trigger the caller from an event such as `push` to the default branch, `schedule`, or
  `workflow_dispatch`, and target the Dependabot pull requests from there.
- The reusable workflow must be accessible to the calling repositories. For a private or internal
  repository, allow access from repositories in the organization in its Actions settings.

## Monitoring

Prevention can fail, so make failures visible.

- Alert when the machine user does anything other than post a `@dependabot` comment: pushing,
  approving, opening pull requests, changing settings. The organization audit log records these.
- Record role assumptions and secret reads in AWS CloudTrail, and alert on reads from anything but
  the dedicated role.
- Fine-grained PATs expire. Notify before expiry so that comments silently stopping is not the first
  sign.

## Why not other approaches

- GitHub Organization Secrets: any workflow in a repository the secret is shared with can read it.
  There is no way to say "only this workflow".
- GitHub Repository or Environment Secrets: the PAT has to be registered in every repository that
  wants it, and rotated in every one of them. An environment's deployment branch policy can restrict
  the branch, but any workflow on that branch can still read the secret and use it for anything.
- An existing widely shared machine user: its PAT has broader permissions than needed and is already
  held by many people and workflows, so neither a leak nor misuse can be bounded or traced.

## References

- [Machine user and PAT](references/machine_user_and_pat.md) — read when creating or reviewing the
  machine user or the PAT, or rotating the PAT.
- [AWS resources](references/aws.md) — read when creating or reviewing the IAM role, the
  Secrets Manager secret and its resource policy, or when `AssumeRoleWithWebIdentity` fails.
- [Reusable workflow](references/reusable_workflow.md) — read when writing or reviewing the
  reusable workflow, or when adding a caller.
