---
name: github-publish-workflow
description: Default workflow for Mike's repeated GitHub uploads and repository publishing. Use when the user asks to upload, publish, archive, categorize, push, or make a GitHub repository for skills, website workflows, generated sites, demos, tutorials, or reusable project assets.
---

# GitHub Publish Workflow

Use this skill to turn local deliverables into a clean GitHub repository under Mike's account. Favor execution over advice.

## Core Intent

Package work so it is reusable later:

1. classify the artifact,
2. create or update a clean local repo,
3. add concise documentation,
4. commit with a clear message,
5. create/find the GitHub remote,
6. push,
7. update Codex memory only when the workflow becomes reusable.

## Default Local Staging

Use:

`D:\桌面应用软件下载库\OneDrive\Desktop\two\output\github-repos\<repo-name>`

Keep generated GitHub repos separate from live working folders. Do not move the original artifact unless the user explicitly asks.

## Classification

Choose the repo name and category from the artifact's future use:

- `skills/agents`: Codex skills, agent OS, prompts, reusable operating systems.
- `website-workflows`: website production pipelines, QA checklists, design systems, clone/reference workflows.
- `websites/apps`: finished sites or app source code.
- `demos/presentations`: HTML demos, slide-like websites, sales presentations.
- `tutorials`: repeatable guides, screen-based workflows, educational assets.
- `archives`: historical outputs that should be preserved but are not primary workflows.

Use lowercase English repo names unless Mike has already established a Chinese repo name.

## Packaging Rules

- Include only files needed for reuse.
- Add a short `README.md` for GitHub readers.
- If the artifact is a Codex skill, preserve the valid skill folder structure and run quick validation before publishing.
- Avoid storing secrets, cookies, tokens, API keys, private contact details, or temporary screenshots unless they are intentional public assets.
- Keep commit messages direct, for example `Add Website Agent OS skill`.

## Remote Creation Order

Try these in order:

1. `gh repo create` if GitHub CLI exists and is authenticated.
2. Existing browser/GitHub session or GitHub web UI if the user has GitHub open.
3. GitHub API only if a safe credential is already available; never print tokens.
4. If remote creation is blocked by authentication, finish local packaging and tell Mike the exact one-click action needed.

After remote exists:

```powershell
git remote add origin https://github.com/<owner>/<repo>.git
git push -u origin main
```

If `origin` already exists, verify it points to the intended repo before pushing.

## Verification

Before reporting done:

- `git status --short` is clean.
- `git remote -v` points to the intended GitHub URL.
- `git ls-remote origin` or the GitHub page confirms the remote exists.
- For skills, quick validation passes.

## Memory Closeout

Record stable workflows in Mike's Codex memory, not full logs:

- repo URL,
- local staging path,
- repo purpose/category,
- special publishing constraints,
- reusable command sequence or fallback path.

Prefer updating an existing workflow note. Do not save secrets.

## Reporting Style

Mike does not want internal markdown documents popping up every time. Report briefly:

- what was published,
- GitHub URL,
- whether validation passed,
- what default workflow was updated.
