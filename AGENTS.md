# Agent instructions

## Agent GitHub identity

For agent-authored repository changes that push branches or open PRs, use the homelab GitHub App identity instead of Samuel's personal GitHub identity.

Before GitHub write operations in an agent session:

```bash
eval "$(homelab-agent-token --print-env)"
git config user.name "homelab-agent"
git config user.email "6455056+hezebonica-homelab-agent[bot]@users.noreply.github.com"
```

Push agent branches with the app token over HTTPS:

```bash
git push "https://x-access-token:${GH_TOKEN}@github.com/OWNER/REPO.git" HEAD:agent/<branch-name>
```

Open PRs with `GH_TOKEN` set so GitHub records the author as `app/hezebonica-homelab-agent`. Protected `main` branches require PRs and one approval where GitHub plan support allows branch rules.
