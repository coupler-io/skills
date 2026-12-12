# Releasing skills

Merged changes go to `main`. To ship them to production, create a release on GitHub. The release moves the `production` branch to your new version.

Nobody pushes to `production` by hand. The [Release to production](.github/workflows/release-production.yml) workflow moves it when a release is published.

## Create a release

1. **Merge your pull request** into `main`.
2. **Wait for the skills index to update.** Open the [Actions tab](https://github.com/coupler-io/skills/actions) and wait until the latest **Generate skill index** run is green (about a minute).
3. **Open [Draft a new release](https://github.com/coupler-io/skills/releases/new).**
4. **Choose a tag:** click **Choose a tag**, type the new version and pick **Create new tag … on publish**.
   - Look up the current version on the [Releases page](https://github.com/coupler-io/skills/releases) (marked **Latest**) and raise it:
     - new skills or bigger changes: raise the middle number, `v1.6.0` → `v1.7.0`
     - fixes to existing skills: raise the last number, `v1.6.0` → `v1.6.1`
   - Use exactly this format: `v`, then three numbers separated by dots. Anything else won't be released.
5. **Target:** leave it on `main`.
6. **Release title:** use the version, e.g. `v1.7.0`. Click **Generate release notes** to list the merged pull requests.
7. **Publish release.** Leave **Set as a pre-release** unticked.
8. **Check it went out.** On the [Actions tab](https://github.com/coupler-io/skills/actions), open the run called **Release v1.7.0 to production** (with your version). It should be green, and its summary should say **production → v1.7.0** (your version).

## If the release fails

Open the red **Release to production** run and read the error:

- **"skills-index.json is out of date"**: the release was created before step 2 finished. Delete the release, delete its tag on the [Tags page](https://github.com/coupler-io/skills/tags), wait for **Generate skill index** to go green, then create the release again with the same version.
- **"is not on main"**: the release targeted a branch other than `main`. Delete the release and its tag, then create it again with **Target** set to `main`.
- **No run, or a green run whose summary shows a different version**: the version isn't in the `vX.Y.Z` format, so production didn't change. Delete the release and its tag, then create it again with a correct version.

Anything else: ask in the team channel.

## What the workflow checks

- **Highest version wins.** Production always gets the highest `vX.Y.Z` version, so creating a release with an older version never moves production backwards.
- **Version must be on `main`.**
- **Skills index must be current** at that version (see "If the release fails").

## Roll back

On the Actions tab, open **Release to production**, click **Run workflow** and enter the version to go back to, e.g. `v1.6.0`. The next release moves production to the highest version again, so fix the problem and release a new version before then.
