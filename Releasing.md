# Releasing muse

How a release of `muse` is made, for any version `X.Y.Z`. When to release, and which version, is the maintainer's call.

## Before the tag

1. **`main` is green, including the `chianti` job.** A tag push skips that job and the full tutorial gallery, so the run on `main` is their last check.
2. **Check the changelog fragments.** Each fragment in `changelog/` is read by someone upgrading from the last release. Check that each is true for them and of the right type: a change that breaks their code or the files they read is `breaking`, and a fix of something new since the last release is no news. `towncrier build --draft --version X.Y.Z` shows the result without writing anything.
3. **Freeze the example data, if it changed.** A release reads the [muse-data](https://github.com/LM-SAL/muse-data) release that `_DATA_RELEASE` in `muse/data/__init__.py` names. Check that it still holds every file of the registry with its hash:
   ```bash
   python tools/check_example_data.py --frozen
   ```
   If it passes, go on to step 4. If it fails, or `_DATA_RELEASE` is `None`, run `./upload_data.sh --release X.Y.Z` in a checkout of muse-data, which copies every file of its `main` release to a new `vX.Y.Z` release, set `_DATA_RELEASE = "vX.Y.Z"`, and run the check again.
4. **Build the changelog.** `towncrier build --version X.Y.Z --yes` moves the fragments into `CHANGELOG.rst`. Commit that, with any change to `_DATA_RELEASE`, as `Release vX.Y.Z` on `main`.

## The tag

5. **Tag and push.** `git tag vX.Y.Z && git push origin vX.Y.Z`. CI builds the sdist and wheel, checks the example data of step 3 again, tests the wheel, and its `publish` job uploads to PyPI by trusted publishing (environment `pypi`). Nothing is uploaded by hand. If a job fails, nothing is published: fix the cause, delete the tag, and push it again.

A release candidate (`vX.Y.ZrcN`) is published the same way and needs step 3 too, as it is not a development version. Make its data release under its own name, and keep it for the final release only if the data do not change in between: a frozen release is never changed.

## After the tag

6. **Read the Docs.** Its `stable` version builds the tag at once and runs the tutorial gallery against the frozen data. Open the build log and check that it finished, well under the 900 s limit, that every example ran, and that the docs show the new version. A failed example only warns there, so the build can pass with broken examples.
7. **Write the release notes.** `gh release create vX.Y.Z --generate-notes`, then put a summary above the generated list. Lead with any change to numerical output for the same input, such as a changed VDEM or example spectrum, so that someone upgrading sees it first, then with anything that stops older versions from working, such as example data they can no longer download.
8. **conda-forge.** The bot of the `musepy-lmsal` feedstock opens an update. Check its run requirements against `pyproject.toml`: dependencies added or dropped since the last release fail its `pip check`.

## Example data rules

- **One `main`, one frozen release per change.** muse-data's `main` release holds the data of muse's `main` branch, which development versions read. Each `vX.Y.Z` release holds the data of the muse release that made it, and later releases with the same data read it too. A frozen release is never changed, and every release holds the same file names.
- **Data before the tag.** A tag whose `_DATA_RELEASE` names no release, or one that lacks a file or holds another, fails its `sdist_verify` job and is not published.
- **Updating data on `main`.** Upload with `./upload_data.sh <files>` in muse-data, then change the hashes in `muse/data/__init__.py` in a pull request. Until it merges, `main` and open pull requests fail to download those files. A prek hook and the `Example data` workflow check the registry against muse-data's `main`.
- **The monthly check.** On the 1st of each month the `chianti` job builds the gallery one example at a time and compares the tutorials' files with the uploads. If it fails, refresh muse-data's `main` from the run's `example-data` artifact and update the hashes.
- **The tag `main` in muse-data** shares its name with the branch: there, use plain `git pull` and `git push`, or the full name of the branch.
