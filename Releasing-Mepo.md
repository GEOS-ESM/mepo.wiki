This page describes the release checklist for `mepo`.

## Prepare the release

1. Update the version in `pyproject.toml` and refresh `uv.lock` with `uv lock`.
2. Move the relevant `CHANGELOG.md` entries from Unreleased into the new release.
3. Run the tests (the full suite needs GitHub access) and review configuration migration notes.
4. Regenerate the wiki command reference using `uv run python docs/make_md_docs.py`
   in the main repository, then copy `Mepo-Commands.md` into the wiki checkout.
   Review the wiki's Configuration and workflow pages too, and update any
   unreleased labels when the changes ship. Wiki updates are committed separately.
5. Commit the release changes and create/push the matching `v<version>` tag using
   the project's normal release process.

## PyPI

Build the release artifacts, then publish **only the new version's files** to PyPI.
Replace `<version>` below with the release version (do not type the angle brackets).

```
uv build
uv publish dist/mepo-<version>.tar.gz dist/mepo-<version>-py3-none-any.whl
```

## Spack

For spack, the release process is the usual:

1. `spack checksum mepo`
2. `spack edit mepo`
3. `spack checksum -l --verify mepo`
4. Make a PR

## Brew

This one is a bit more complicated. Because `mepo` isn't popular enough to make it into mainline brew, we maintain a tap at:

https://github.com/GMAO-SI-Team/homebrew-packages

To make a new "release", clone the tap repo, and edit [`mepo.rb`](https://github.com/GMAO-SI-Team/homebrew-packages/blob/main/Formula/m/mepo.rb) and change the `url` and `sha256`:

```
  url "https://github.com/GEOS-ESM/mepo/archive/refs/tags/v<VERSION>.tar.gz"
  sha256 "<SHA256_OF_THAT_ARCHIVE>"
```

Replace both placeholders. Download the archive for the new tag and run
`sha256sum` (or `shasum -a 256` on macOS) on that exact file, then submit the tap update.
