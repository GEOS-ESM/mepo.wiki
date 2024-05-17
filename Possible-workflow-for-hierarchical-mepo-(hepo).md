Let’s consider a change in the GOCART component, as part of the GEOSgcm fixture. The repository hierarchy looks like

> GEOSgcm → GEOSgcm_GridComp → GEOSchem_GridComp → GOCART

with a registry file (`.hepo/hepo-config.yaml`) in each of the 3 ancestor repositories GEOSgcm, GEOgcm_GridComp and GEOSchem_GridComp. The workflow for a change in the GOCART component would look like


Checkout a version GEOSgcm
```shell
hepo clone -b <version> git@github.com:GEOS-ESM/GEOSgcm.gitb # top-down recursion
```

`hepo clone` clones the GEOSgcm fixture and recursively clones all the sub-repos

## GOCART steps

### Local

In GOCART

#### (Local) Step 1: Create branch in GOCART and its ancestors
```shell
hepo checkout -b feature/<user>/gocart/some-change # bottom-up recursion
```
`hepo` being hierarchical, it creates a branch with the same name in GOCART and its ancestor repositories.

> [!NOTE]  
> If we are working on multiple repositories that are not part of the same hierarchical chain, e.g. GOCART and MAPL, we will need to explicitly specify both the repositories
> ```shell
> hepo checkout -b feature/<user>/gocart-mapl/some-change GOCART MAPL # bottom-up recursion
> ```
> This will create the branch `feature/<user>/gocart-mapl/some-change` in GOCART, MAPL and all their ancestors

#### (Local) Step 2: Modify GOCART files and commit
```shell
hepo commit -m "message" # bottom-up recursion
```
`hepo commit` does the following
   1. Commit all GOCART changes to `feature/<user>/gocart/some-change`
   2. Modify registry entry for GEOSchem_Gridcomp to point to the new GOCART branch
      ```diff
      GOCART:
        local: ./@GOCART
        remote: ../GOCART.git
      - tag: some-old-tag
      + branch: feature/<user>/gocart/some-change
        develop: develop
      ```
      and commit to `feature/<user>/gocart/some-change`. 
   3. Modify registry entry for GEOSgcm_GridComp to point to the new GEOSchem_GridComp branch and commit to `feature/<user>/gocart/some-change`.
   4. Modify registry entry for GEOSgcm to point to the new GEOSgcm_GridComp branch and commit to `feature/<user>/gocart/some-change`

#### (Local) Step 3: Push all changes
```shell
hepo push # bottom-up recursion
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

### Local

In GOCART
```shell
hepo fetch --all
git checkout v78.14.1
```
In GEOSchem_GridComp
```shell
hepo registry update GEOSchem_GridComp --entry GOCART v78.14.1
hepo commit -m "message" # bottom-up recursion
hepo push # bottom-up recursion
```
> [!CAUTION]  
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

### Local

In GEOSchem_GridComp
```shell
hepo fetch --all
git checkout v35.4.0
```
In GEOSgcm_GridComp
```shell
hepo registry update GEOSgcm_GridComp --entry GEOSchem_GridComp v35.4.0
hepo commit -m "message"
hepo push
```

> [!NOTE]  
> Maybe we can roll the `git checkout v35.4.0` in GEOSchem_GridComp in `registry update`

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

### Local

In GEOSgcm_GridComp
```shell
hepo fetch --all
git checkout v17.7.0
```

In GEOSgcm
```shell
hepo registry update GEOSgcm --entry GEOSgcm_GridComp v17.7.0
hepo commit -m "message"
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