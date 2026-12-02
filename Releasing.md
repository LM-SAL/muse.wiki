# Releasing muse

How a release of `muse` is made. When to release, and which version, is the maintainer's call.

## Steps

1. **`main` is green, including the `chianti` job.** A tag push skips that job and the full tutorial gallery, so the run on `main` is their last check.
2. **Freeze the example data, if it changed.** A release reads the [muse-data](https://github.com/LM-SAL/muse-data) release that `_DATA_RELEASE` in `muse/data/__init__.py` names. Check whether that release still holds every file of the registry with its hash:
   ```bash
   python tools/check_example_data.py --frozen
   ```
   If it passes, skip to step 3. If it fails, or `_DATA_RELEASE` is `None` (before the first such release), run `./upload_data.sh --release X.Y.Z` in a checkout of muse-data, which copies every file of its `main` release to a new `vX.Y.Z` release, and set `_DATA_RELEASE = "vX.Y.Z"`. The check then passes.
3. **Build the changelog.** `towncrier build --version X.Y.Z --yes` moves the fragments in `changelog/` into `CHANGELOG.rst`. Commit that, with any change to `_DATA_RELEASE`, as `Release vX.Y.Z` on `main`, as for 0.3.0.
4. **Tag and push.** `git tag vX.Y.Z && git push origin vX.Y.Z`. CI builds the sdist and wheel, checks the example data of step 2 again, tests the wheel, and its `publish` job uploads to PyPI by trusted publishing (environment `pypi`). Nothing is uploaded by hand. Read the Docs' `stable` follows the new tag.
5. **Write the release notes.** `gh release create vX.Y.Z --generate-notes`, then put a summary above the generated list. Lead with any change to numerical output for the same input, such as a changed VDEM or example spectrum, so that someone upgrading sees it first.

A release candidate (`vX.Y.ZrcN`) is published the same way and needs step 2 too, as it is not a development version.

## Example data rules

- **One `main`, one frozen release per change.** muse-data's `main` release holds the data of muse's `main` branch, which development versions read. Each `vX.Y.Z` release holds the data of the muse release that made it, and later releases with the same data read it too. A frozen release is never changed, and every release holds the same file names.
- **Data before the tag.** A tag whose `_DATA_RELEASE` names no release, or one that lacks a file or holds another, fails its `sdist_verify` job and is not published. Read the Docs builds the tag at once, and its gallery reads the frozen release.
- **Updating data on `main`.** Upload with `./upload_data.sh <files>` in muse-data, then change the hashes in `muse/data/__init__.py` in a pull request. Until it merges, `main` and open pull requests fail to download those files. A prek hook and the `Example data` workflow check the registry against muse-data's `main`.
- **The monthly check.** On the 1st of each month the `chianti` job builds the gallery one example at a time and compares the tutorials' files with the uploads. If it fails, refresh muse-data's `main` from the run's `example-data` artifact and update the hashes.
- **The tag `main` in muse-data** shares its name with the branch: there, use plain `git pull` and `git push`, or the full name of the branch.
