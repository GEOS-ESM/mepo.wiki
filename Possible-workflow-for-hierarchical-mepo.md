Let’s consider a change in the GOCART component, as part of the GEOSgcm fixture. The repository hierarchy looks like

> GEOSgcm → GEOSgcm_GridComp → GEOSchem_GridComp → GOCART

with a registry file (components.yaml) in each of the repositories GEOSgcm, GEOgcm_GridComp and GEOSchem_GridComp. The workflow for a change in the GOCART component would look like
1. Checkout a version GEOSgcm: `mepo3 clone -b <version> git@github.com:GEOS-ESM/GEOSgcm.git`.
1. GOCART
    1. Modify a GOCART file, commit the GOCART change to a new branch (for example `feature/<user>/gocart/some-change`), push the branch.
    1. Move to GOCART’s parent, GEOSchem_GridComp, edit the registry entry for GOCART to point to the new GOCART branch (tag?), commit on a branch (same name as the GOCART branch), push the branch.
    1. Repeat step 3 for components GEOSgcm_GridComp and GEOSgcm.
    1. Create PR for GOCART to merge `feature/<user>/gocart/some-change` into `develop`. This triggers automated testing
       - Checkout fixture: `mepo3 clone -b feature/<user>/gocart/some-change git@github.com:GEOS-ESM/GEOSgcm.git`
       - Build
       - Run some testcase
    1. Merge GOCART branch `feature/<user>/gocart/some-change` into GOCART's `develop` branch.
    1. Create a new GOCART tag that includes the new changes - `new-gocart-tag`. Push tag.

1. GEOSchem_GridComp
    - `components.yaml` now needs to point to the new GOCART tag. Repeat GOCART steps.

1. GEOSgcm_GridComp

1. GEOSgcm