# circle-applications

Entry ticket for [Roxabi Circle](https://github.com/Roxabi/roxabi-circle).

## How to apply

Open a **PR with no file changes** (empty commit) and merge it.

```bash
git clone https://github.com/Roxabi/circle-applications.git
cd circle-applications
git checkout -b apply
git commit --allow-empty -m "apply"
git push -u origin apply
# open PR against main — title: apply
```

Or ask your agent to read `llm.txt` and do it.

### Rules

| | |
|---|---|
| Title | `apply` (nothing else) |
| Diff | **0 files** (empty commit only) |
| Body | empty = simple apply · **or** exactly **one** line (see monorepo for the optional bonus) |
| Identity | **do not** put your login, email, Discord, or any personal data in the title/body |
| Merge | yes — every valid PR is merged |

Who you are = the GitHub account that opened the PR. Nothing else is required in the message.

Scoring lives in the monorepo; this repo stays a thin ticket rail.
