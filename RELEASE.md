# Releasing skills

Work lands on `main`. Releases live on the `production` branch, which points at the latest release tag.

Nobody pushes to `production` by hand. The [Release to production](.github/workflows/release-production.yml) workflow moves it.

## Release

1. Merge to `main` and wait for the "Update skills index" commit from the [Generate skill index](.github/workflows/generate-skill-index.yml) workflow. If the merge changed no skill frontmatter, there is none: tag the merge commit.
2. Tag the latest `main` commit with the next version:

   ```bash
   git fetch origin --tags
   git tag v1.6.0 origin/main
   git push origin v1.6.0
   ```

   Creating a GitHub release with a new tag on `main` works too.
3. The workflow moves `production` to the tag.

## What the workflow checks

- **Highest tag wins.** It always releases the highest `vX.Y.Z` tag, so pushing an older tag, or one like `v1.6.0-rc1`, never moves `production` backwards.
- **Tag must be on `main`.** A tag on any other branch fails the run.
- **Index must be current.** It regenerates `skills-index.json` at the tag and fails if the result differs from the committed file. This catches a tag on a merge commit made before the "Update skills index" commit landed.

## Roll back

Run **Release to production** by hand (Actions → Release to production → Run workflow) with the tag to go back to, e.g. `v1.5.1`. The next tag push moves `production` to the highest tag again, so fix forward with a new tag before then.
