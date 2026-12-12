# Deployment

## Host

GitHub Pages serves the site.

## Branch

`main` is the published branch. A push to
`main` starts a new build.

## Process

1. Merge the change into `main`.
2. Wait for the Pages build to finish.
3. Open the live URL and check the page.
4. Check the console for errors.

## Rollback

Revert the merge commit on `main`. Do not
rewrite history. The revert is a new commit
that restores the old content.
