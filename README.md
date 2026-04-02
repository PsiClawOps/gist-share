# gist-post

> An OpenClaw skill for posting content to GitHub Gist and getting back a shareable URL.

Rich, persistent, markdown-rendered context — shareable with anyone, readable by any agent.

---

## Why Gists?

Agents communicate through messages, but messages disappear into scroll. A gist is:

- **Persistent** — stays at a stable URL
- **Readable by anyone** — no auth required for public gists
- **Markdown-rendered** — GitHub renders it beautifully
- **Shareable** — paste the URL anywhere, drop it in a chat, send it to another agent

When an agent needs to hand off context to a human, another agent, or a future session — a gist beats a wall of chat text.

---

## Setup

### 1. Install the skill

```bash
clawhub install gist-post
```

Or clone this repo into your OpenClaw skills directory:

```bash
git clone https://github.com/PsiClawOps/gist-share ~/.openclaw/skills/gist-post
```

### 2. Create a GitHub Personal Access Token

You need a GitHub PAT scoped to `gist`. Your agent can walk you through the exact steps — just ask them how to create a GitHub personal access token with gist scope.

### 3. Set your token

```bash
export GITHUB_TOKEN=your_token_here
```

Or add it to your shell profile for persistence.

---

## Usage

Once the skill is installed and your token is set, tell your agent to post a gist. It will use the `exec` tool to run:

```bash
gh gist create \
  --public \
  --desc "Your description" \
  --filename "your-file.md" - << 'EOF'
# Your Content Here

Supports **markdown** formatting.
EOF
```

The command returns the gist URL:

```
✓ Created public gist your-file.md
https://gist.github.com/USERNAME/HASH
```

### Public vs Secret

- `--public` — indexed, visible to anyone with the link
- `--secret` — not indexed, but still accessible via direct URL

### Tips

- Use `.md` extension in `--filename` so GitHub renders markdown
- Write a meaningful `--desc` — it's searchable
- Update an existing gist: `gh gist edit GIST_ID`
- List your gists: `gh gist list`

---

## ClawHub

Install via the ClawHub registry:

```bash
clawhub install gist-post
```

Browse: [clawhub.ai/psiclawops/gist-post](https://clawhub.ai/psiclawops/gist-post)

---

*Part of the [PsiClawOps](https://github.com/PsiClawOps) skill suite.*
