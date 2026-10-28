# Configuration

User preferences live in `~/.mepoconfig` (INI format). They are separate from the
component registry (`components.yaml`) and the fixture's internal `.mepo/` state.
See the [example configuration](https://github.com/GEOS-ESM/mepo/blob/main/etc/mepoconfig-example)
for the development version's full list of settings.

## Released: mepo 2.5.0

Version 2.5.0 introduced retries for clone operations and their post-clone checkout.
Its settings are in `[clone]`:

```ini
[clone]
attempts = 4
verbose = false
```

`attempts` is the total number of attempts, including the first; `1` disables
retries. Failed attempts are quiet by default. `mepo clone --verbose` (or `-v`)
shows errors and retry notices. Version 2.5.0 does not provide these retries for
commands such as `mepo develop`, `pull`, or `fetch` on existing repositories.

## Unreleased: Git-wide transport retries

**This behavior is not in the 2.5.0 release.** The development source moves retry
settings to `[git]` and applies them to clone, checkout, pull, fetch, develop,
and read-only Git operations that may lazily fetch objects in partial clones.

```ini
[git]
attempts = 4
verbose = false
```

Or set them using:

```sh
mepo config set git.attempts 4
mepo config set git.verbose true
```

- Only recognized transient network failures are retried. Missing branches or
  tags, authentication failures, and merge/checkout conflicts fail immediately.
  Detection currently uses English Git/SSH diagnostics.
- Four total attempts is the default (minimum one), with waits of 5, 10, and 15
  seconds. Additional attempts continue with waits increasing by 5 seconds.
- Intermediate errors/notices are quiet unless `[git] verbose = true`, or
  `mepo clone --verbose` is used for clone and post-clone checkout. Final errors
  retain the calling command's normal handling.
- Retried Git commands use an SSH connection timeout of 20 seconds unless
  `GIT_SSH_COMMAND` is already set. This is not a timeout for the whole operation.
- Push, commit, and stash mutations are not retried. Existing repositories and
  post-clone checkout targets are never deleted for a retry; cleanup is only for
  a failed new clone.

When upgrading from 2.5.0 to a release containing these changes, move `attempts`
and `verbose` from `[clone]` to `[git]`. The old locations are ignored by the new
code. Keep `partial` in `[clone]`; its location and behavior are unchanged.
