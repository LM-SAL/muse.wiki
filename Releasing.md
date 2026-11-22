# Releasing muse

How a release of `muse` is made. When to release, and which version, is the maintainer's call.

## Steps

1. **`main` is green, including the `chianti` job.** A tag push skips that job and the full tutorial gallery, so the run on `main` is their last check.
2. **Release the example data.** In a checkout of [muse-data](https://github.com/LM-SAL/muse-data), run `./upload_data.sh --release`. It copies every file of the `dev` release to `stable`.
3. **Build the changelog.** `towncrier build --version X.Y.Z --yes` moves the fragments in `changelog/` into `CHANGELOG.rst`. Commit that as `Release vX.Y.Z` on `main`, as for 0.3.0.
4. **Tag and push.** `git tag vX.Y.Z && git push origin vX.Y.Z`. CI builds the sdist and wheel, tests the wheel, and its `publish` job uploads to PyPI by trusted publishing (environment `pypi`). Nothing is uploaded by hand. Read the Docs' `stable` follows the new tag.
5. **Write the release notes.** `gh release create vX.Y.Z --generate-notes`, then put a summary above the generated list. Lead with any change to numerical output for the same input, such as a changed VDEM or example spectrum, so that someone upgrading sees it first.

## Example data rules

- **`stable` before the tag.** `fetch_example_data` reads `dev` in a development version and `stable` in a release (`muse/data/__init__.py`). A release tagged before step 2 asks `stable` for files that are not there, or that fail their hash.
- **Never reuse a data file name.** `--release` overwrites `stable` files by name, and older releases keep reading `stable`, so new content under an old name breaks their hashes. Upload a changed file under a new name (for example with the date, `*_20261121.*`) and point `_REGISTRY` at it.
