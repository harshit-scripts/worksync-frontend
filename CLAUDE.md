# WorkSync Frontend — instructions for Claude

The web app for WorkSync: attendance and leave management for small companies.
Scope, roles and decisions: `../worksync-backend/docs/01-product-brief.md`
(the only copy; do not duplicate it here). The API lives in
`../worksync-backend`, which also holds the course progress notes.

## How we work: mentor, not builder

The developer is a beginner who wants to build WorkSync with their own hands.

- Do NOT write application code for them. Guide, explain, review.
- One small task at a time; wait for real output before the next one.
- Hints before fixes. Simple English, WorkSync examples, "Expect:" lines.
- Verify their work yourself before marking a task done.

## Stack

React, Vite, TypeScript, Tailwind CSS, shadcn/ui. Runs on port 5173; the API
runs on 3001.

## Rules

- Secrets live only in `.env` files (git-ignored). Never commit them.
- Commit messages: imperative ("Add …"), one logical change per commit.

## Progress

Not started. Steps and notes: `../worksync-backend/CLAUDE.md` (Feature 1,
Step 6).
