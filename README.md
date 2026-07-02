# GitHub Publish Workflow

Default Codex skill for Mike's repeated GitHub publishing work.

It packages local deliverables into clean repositories, classifies them by future use, adds a concise README, commits, creates or binds the GitHub remote, pushes, verifies, and updates long-term Codex memory when the workflow becomes reusable.

## Use Cases

- Publish Codex skills and agent workflows.
- Upload website production systems, demo HTML projects, tutorials, and reusable project assets.
- Keep Mike's GitHub organized by category instead of dumping everything into one place.

## Default Staging

```text
D:\桌面应用软件下载库\OneDrive\Desktop\two\output\github-repos\<repo-name>
```

## Install Locally

```powershell
Copy-Item -Recurse . "$env:USERPROFILE\.codex\skills\github-publish-workflow"
```

Restart Codex or start a new session after installation so the skill list refreshes.
