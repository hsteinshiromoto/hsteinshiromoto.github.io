# CLAUDE.md

Project instructions for this repository. The site is a Jekyll blog on the Minimal Mistakes remote theme, published to GitHub Pages.

## Git branching model

This repository uses trunk-based development. `master` is the trunk and it is always releasable.

- Branch off `master` for every change. Keep the branch short-lived: hours or a day, not weeks.
- Name the branch after its type: `feature/<topic>`, `post/<topic>` or `release/<version>`. CI runs on pushes to `feature/**` and `release/**`.
- Merge back into `master` through a pull request as soon as the change works. Small and frequent merges are the point of the model.
- Do not commit directly to `master`. `master` is the protected default branch of this repository, so branch first.
- Do not create a long-running parallel branch such as `develop`.
- Hide unfinished work behind a draft post or a configuration flag, not behind a long-lived branch.

## Deployment

GitHub Actions deploys to GitHub Pages when changes reach `master`. Docker and `docker-compose` are for local development only.
