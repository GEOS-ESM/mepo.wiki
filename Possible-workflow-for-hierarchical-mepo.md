Let’s consider a change in the GOCART component, as part of the GEOSgcm fixture. The repository hierarchy looks like

> GEOSgcm → GEOSgcm_GridComp → GEOSchem_GridComp → GOCART

with a registry file (`components.yaml`) in each of the 3 ancestor repositories GEOSgcm, GEOgcm_GridComp and GEOSchem_GridComp. The workflow for a change in the GOCART component would look like


Checkout a version GEOSgcm
```shell
> mepo3 clone -b <version> git@github.com:GEOS-ESM/GEOSgcm.git
```

## GOCART steps
Modify some GOCART file(s)

### Local
1. Commit change to a new branch (for example `feature/<user>/gocart/some-change`), push the branch.
2. **GEOSchem_GridComp**: edit the registry entry for GOCART to point to the *new GOCART branch*, commit on a branch (*same name as the GOCART branch*), push the branch.
3. **GEOSgcm_GridComp**: edit the registry entry for GEOSchem_GridComp to point to the *new GEOSchem_GridComp branch*, commit on a branch (*same name as the GOCART branch*), push the branch.
4. **GEOSgcm**: edit the registry entry for GEOSgcm_GridComp to point to the *new GEOSgcm_GridComp branch*, commit on a branch (*same name as the GOCART branch*), push the branch.

> [!NOTE]  
> Steps 1-4 can possibly be automated - say, `mepo3 update-parent`

> [!NOTE]  
> At this point all repositories should be consistent

### Remote
5. Create PR for GOCART to merge `feature/<user>/gocart/some-change` into `develop`. This triggers automated testing
   - Checkout fixture: `mepo3 clone -b feature/<user>/gocart/some-change git@github.com:GEOS-ESM/GEOSgcm.git`
   - Build
   - Run some testcase(s)

6. Merge GOCART branch `feature/<user>/gocart/some-change` into GOCART's `develop` branch.

7. Wait for `develop` to be merged in to `main`

7. Create a new GOCART v-tag (release) that includes the new changes (e.g. v78.14.1)

### GEOSchem_GridComp steps
Modify registry entry for GOCART to point to the new GOCART tag. Repeat [GOCART steps 1-7](#gocart-steps), except that this repo has only 2 ancestors.

### GEOSgcm_GridComp steps
Modify registry entry for GEOSchem_GridComp to point to the new GEOSchem_GridComp tag. Repeat [GOCART steps 1-7](#gocart-steps), except that this repo has only 1 ancestor.

### GEOSgcm steps
Modify registry entry for GEOSgcm_GridComp to point to the new GEOSgcm_GridComp tag. Repeat [GOCART steps 1.7](#gocart-steps), except that this is the fixture repo and does not have any ancestors.