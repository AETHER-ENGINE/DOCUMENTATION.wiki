## Main branches

- **main**: Code available at that time in production.
- **staging/\<version\>**: Last version available to testers, must be the current version or next to be pushed in production.
- **develop**: Last development work.

## Task branches

Prefixed by:
- **feat/\<name\>**: For feature work.
- **fix/\<name\>**: For bug fixes.
- **chore/\<name\>**: For codebase maintenance work (dependencies update, tooling, CD/CI...).
- **hotfixes/\<name\>**: For hotfixes. These are directly pushed.

All task branch commits must be **squashed** before being merged (fast-forwarded, since we squashed commits) when they're done.  
If a feature branch needs commits on `develop` that were created **after** the feature branch was started, opt for the **git rebase** strategy.

## Release process

When there is a satisfying amount of features in `develop`, push a commit that:
1. Increments the version number (patch, minor, major) and the build numbers if any.
2. Sums up the changes in a `CHANGELOG.md` file.
3. Creates a branch **staging/\<version\>** from `develop`.

That branch will trigger a deployment to beta users.  
During the testing period, fix branches (**fix/\<something\>**) should be directly merged into that branch.  
Every push here should increment the build number, if any.  
`CHANGELOG.md` should be updated if needed.  
Changes must be merged back into `develop`.

Finally:
- Merge the branch **staging/\<version\>** into `main`.
- Delete the **staging/\<version\>** branch to avoid pushing weird stuff to beta users.
- Tag the version **v\<version number\>** on `main`.
