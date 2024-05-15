Let’s consider a change in the GOCART component, as part of the GEOSgcm fixture. The repository hierarchy looks like

> GEOSgcm → GEOSgcm_GridComp → GEOSchem_GridComp → GOCART

with a registry file (`components.yaml`) in each of the 3 ancestor repositories GEOSgcm, GEOgcm_GridComp and GEOSchem_GridComp. The workflow for a change in the GOCART component would look like


Checkout a version GEOSgcm
```shell
> mepo3 clone -b <version> git@github.com:GEOS-ESM/GEOSgcm.git
```

> `mepo3 clone` clones the *fixture* repo (and checks out the <version> tag/branch) and recursively clones all the sub-repos.

### GOCART steps

#### Local
Modify some GOCART file(s)

1. Commit change to a new branch (for example `feature/<user>/gocart/some-change`), push the branch.
2. **GEOSchem_GridComp**: edit the registry entry for GOCART to point to the *new GOCART branch*, commit on a branch (*same name as the GOCART branch*), push the branch.
3. **GEOSgcm_GridComp**: edit the registry entry for GEOSchem_GridComp to point to the *new GEOSchem_GridComp branch*, commit on a branch (*same name as the GOCART branch*), push the branch.
4. **GEOSgcm**: edit the registry entry for GEOSgcm_GridComp to point to the *new GEOSgcm_GridComp branch*, commit on a branch (*same name as the GOCART branch*), push the branch.

> [!NOTE]  
> Steps 1-4 can possibly be automated via `mepo3 reconcile feature/<user>/gocart/some-change`

> [!NOTE]  
> At this point all repositories should be consistent

#### Remote
1. Create PR for GOCART to merge `feature/<user>/gocart/some-change` into `develop`. This triggers automated testing
   - Checkout fixture: `mepo3 clone -b feature/<user>/gocart/some-change git@github.com:GEOS-ESM/GEOSgcm.git`
   - Build
   - Run some testcase(s)

2. Merge `feature/<user>/gocart/some-change` into `develop`.

3. Wait for `develop` to be merged in to `main`

4. Create a new GOCART v-tag (release) that includes the new changes (e.g. `v78.14.1`)


### GEOSchem_GridComp steps

#### Local
Modify registry entry for GOCART to point to the new GOCART tag:
```diff
GOCART:
  local: ./@GOCART
  remote: ../GOCART.git
- branch: feature/<user>/gocart/some-change
+ tag: v78.14.1
  develop: develop
```
Commit change to branch `feature/<user>/gocart/some-change`, push the branch.

#### Remote
1. Create PR for GEOSchem_GridComp to merge `feature/<user>/gocart/some-change` into `develop`. This triggers automated testing
   - Checkout fixture: `mepo3 clone -b feature/<user>/gocart/some-change git@github.com:GEOS-ESM/GEOSgcm.git`
   - Build
   - Run some testcase(s)

2. Merge `feature/<user>/gocart/some-change` into `develop`.

3. Wait for `develop` to be merged in to `main`

4. Create a new GEOSchem_GridComp v-tag (release) that includes the new changes (e.g. `v35.4.0`)

### GEOSgcm_GridComp steps

#### Local
Modify registry entry for GEOSchem_GridComp to point to the new GEOSchem_GridComp tag:
```diff
GEOSchem_GridComp:
  local: ./@GEOSchem_GridComp
  remote: ../GEOSchem_GridComp.git
- branch: feature/<user>/gocart/some-change
+ tag: v35.4.0
  develop: develop
```
Commit change to branch `feature/<user>/gocart/some-change`, push the branch.

#### Remote
1. Create PR for GEOSgcm_GridComp to merge `feature/<user>/gocart/some-change` into `develop`. This triggers automated testing
   - Checkout fixture: `mepo3 clone -b feature/<user>/gocart/some-change git@github.com:GEOS-ESM/GEOSgcm.git`
   - Build
   - Run some testcase(s)

2. Merge `feature/<user>/gocart/some-change` into `develop`.

3. Wait for `develop` to be merged in to `main`

4. Create a new GEOSgcm_GridComp v-tag (release) that includes the new changes (e.g. `v17.4.0`)


### GEOSgcm steps

#### Local
Modify registry entry for GEOSgcm_GridComp to point to the new GEOSgcm_GridComp tag:
```diff
GEOSgcm_GridComp:
  local: ./src/Components/@GEOSgcm_GridComp
  remote: ../GEOSgcm_GridComp.git
- branch: feature/<user>/gocart/some-change
+ tag: v17.4.0
  sparse: ./config/GEOSgcm_GridComp.sparse
  develop: develop
```

Commit change to branch `feature/<user>/gocart/some-change`, push the branch.

#### Remote

1. Create PR for GEOSgcm to merge `feature/<user>/gocart/some-change` into `main`. This triggers automated testing
   - Checkout fixture: `mepo3 clone -b feature/<user>/gocart/some-change git@github.com:GEOS-ESM/GEOSgcm.git`
   - Build
   - Run some testcase(s)

2. Merge `feature/<user>/gocart/some-change` into `main`.

4. Create a new GEOSgcm v-tag (release) that includes the new changes (e.g. `v12.5.0`)