Let’s consider a change in the GOCART component, as part of the GEOSgcm fixture. The repository hierarchy looks like

> GEOSgcm → GEOSgcm_GridComp → GEOSchem_GridComp → GOCART

with a registry file (`.hepo/hepo-config.yaml`) in each of the 3 ancestor repositories GEOSgcm, GEOgcm_GridComp and GEOSchem_GridComp. The workflow for a change in the GOCART component would look like


Checkout a version GEOSgcm
```shell
hepo clone -b <version> git@github.com:GEOS-ESM/GEOSgcm.git
```

`hepo clone` clones the GEOSgcm fixture and recursively clones all the sub-repos.

## GOCART steps

### Local

In GOCART

#### (Local) Step 1: Create branch in GOCART and its ancestors
```shell
hepo checkout -b feature/<user>/gocart/some-change
```
`hepo` being hierarchical, it creates a branch with the same name in GOCART and its ancestor repositories.

> [!NOTE]  
> If we are working on multiple repositories that are not part of the same hierarchical chain, e.g. GOCART and MAPL, we will need to explicitly specify both the repositories
> ```shell
> hepo checkout -b feature/<user>/gocart-mapl/some-change GOCART MAPL
> ```
> This will create the branch `feature/<user>/gocart-mapl/some-change` in GOCART, MAPL and all their ancestors

#### (Local) Step 2: Modify GOCART files and commit
```shell
hepo commit -m "message"
```
At this point, `hepo` does the following
   1. Commit all GOCART changes to `feature/<user>/gocart/some-change`
   2. Modify registry entry for GOCART to point to the new GOCART tag
      ```diff
      GOCART:
        local: ./@GOCART
        remote: ../GOCART.git
      - tag: some-old-tag
      + branch: feature/<user>/gocart/some-change
        develop: develop
      ```
      and commit to `feature/<user>/gocart/some-change`. And similarly for GEOSgcm_GridComp and GEOSgcm repositories.

#### (Local) Step 3: Push all changes
```shell
hepo push
```
`hepo` being hierarchical, it pushes the branch `feature/<user>/gocart/some-change` from GOCART and its ancestors to remote.

> [!NOTE]  
> At this point all repositories should be consistent, both locally and on remote.

### Remote

#### (Remote) Step 1: Pull request
Create PR for GOCART to merge `feature/<user>/gocart/some-change` into `develop`. This triggers automated testing
- Checkout fixture: `hepo clone -b feature/<user>/gocart/some-change git@github.com:GEOS-ESM/GEOSgcm.git`
- Build
- Run some testcase(s)

#### (Remote) Step 2: Merge and issue v-tag
1. Merge `feature/<user>/gocart/some-change` into `develop`.
3. Wait for `develop` to be merged in to `main`
4. Create a new GOCART v-tag (release) that includes the new changes (e.g. `v78.14.1`)

## GEOSchem_GridComp steps

In GEOSchem_GridComp

### Local

#### (Local) Step 1: Update registry
Since we can't modify registry by hand, we need to use `hepo` to update the GEOSchem_GridComp's registry to point to the GOCART tag that was just created
```shell
hepo fetch
hepo checkout feature/<user>/gocart/some-change
hepo registry update GEOSchem_GridComp --entry GOCART v78.14.1
hepo commit -m message
hepo push
```
> [!WARNING]  
> Unlike other `hepo` commands, `registry update` modifies the registry entry of the specified repository only. 

### Remote

#### (Remote) Step 1: Pull request
Create PR for GEOSchem_GridComp to merge `feature/<user>/gocart/some-change` into `develop`. This triggers automated testing
- Checkout fixture: `hepo clone -b feature/<user>/gocart/some-change git@github.com:GEOS-ESM/GEOSgcm.git`
- Build
- Run some testcase(s)

#### (Remote) Step 2: Merge and issue v-tag
1. Merge `feature/<user>/gocart/some-change` into `develop`.
3. Wait for `develop` to be merged in to `main`
4. Create a new GEOSchem_GridComp v-tag (release) that includes the new changes (e.g. `v35.4.0`)

## GEOSgcm_GridComp steps

In GEOSgcm_GridComp

### Local

#### (Local) Step 1: Update registry
Since we can't modify registry by hand, we need to use `hepo` to update the GEOSgcm_GridComp's registry to point to the GEOSchem_GridComp tag that was just created
```shell
hepo fetch
hepo checkout feature/<user>/gocart/some-change
hepo registry update GEOSgcm_GridComp --entry GEOSchem_GridComp v35.4.0
hepo commit -m message
hepo push
```

### Remote

#### (Remote) Step 1: Pull request
Create PR for GEOSgcm_GridComp to merge `feature/<user>/gocart/some-change` into `develop`. This triggers automated testing
- Checkout fixture: `hepo clone -b feature/<user>/gocart/some-change git@github.com:GEOS-ESM/GEOSgcm.git`
- Build
- Run some testcase(s)

#### (Remote) Step 2: Merge and issue v-tag
1. Merge `feature/<user>/gocart/some-change` into `develop`.
3. Wait for `develop` to be merged in to `main`
4. Create a new GEOSgcm_GridComp v-tag (release) that includes the new changes (e.g. `v17.7.0`)

## GEOSgcm steps

In GEOSgcm

### Local

#### (Local) Step 1: Update registry
Since we can't modify registry by hand, we need to use `hepo` to update the GEOSgcm's registry to point to the GEOSgcm_GridComp tag that was just created
```shell
hepo fetch
hepo checkout feature/<user>/gocart/some-change
hepo registry update GEOSgcm --entry GEOSgcm_GridComp v17.7.0
hepo commit -m message
hepo push
```

### Remote

#### (Remote) Step 1: Pull request
Create PR for GEOSgcm to merge `feature/<user>/gocart/some-change` into `develop`. This triggers automated testing
- Checkout fixture: `hepo clone -b feature/<user>/gocart/some-change git@github.com:GEOS-ESM/GEOSgcm.git`
- Build
- Run some testcase(s)

#### (Remote) Step 2: Merge and issue v-tag
1. Merge `feature/<user>/gocart/some-change` into `develop`.
3. Wait for `develop` to be merged in to `main`
4. Create a new GEOSgcm v-tag (release) that includes the new changes (e.g. `v13.4.0`)