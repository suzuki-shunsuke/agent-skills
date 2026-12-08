# Machine user and PAT

Read this when creating or reviewing the machine user or the PAT, or when rotating the PAT.

## The machine user

Dependabot ignores `@dependabot` comments from GitHub App tokens, so the comment needs a real user
account.

Create a machine user for these comments and nothing else.

- Do not make it an organization owner, and do not add it to CODEOWNERS. It never needs to approve
  or administer anything.
- Give it access to the repositories whose Dependabot pull requests it comments on, and no more than
  the role Dependabot needs to accept its commands. GitHub's documentation does not state that role.
  Confirm the minimum in a test repository (try read first, then write) before rolling out, and
  record the result.
- Manage its login credentials and 2FA the way the organization manages other machine users.

One machine user for the whole organization is enough. The reusable workflow limits what it can do,
so splitting it per repository adds administration without reducing risk.

## The fine-grained PAT

- Resource owner: the organization.
- Permissions: `Pull requests: Read and write` only. Creating a comment on a pull request needs
  write access to pull requests or issues; nothing else is required.
- Repository access: the repositories that use the reusable workflow. `All repositories` is
  acceptable when that is most of the organization, because the PAT cannot do more than comment.
  Prefer the narrower set when it is practical.
- Expiration: set one, such as one year, and plan the rotation:
  - Notify before expiry.
  - Make renewal nothing more than replacing the Secrets Manager secret value. No workflow or
    repository setting should need to change.
- Never write the PAT into documents, chat, tickets, or Terraform. Put it directly into Secrets
  Manager.

If the organization requires approval of fine-grained PATs, an organization owner has to approve it
before it works.
