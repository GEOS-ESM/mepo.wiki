mepo provides a few helper shell functions to make things easier

# mepo-cd

`mepo-cd` is a helper shell function (alias in csh) that uses `mepo whereis` information to move you around the repositories. So for example:
```console
> mepo whereis
GEOSgcm                | .
env                    | @env
cmake                  | @cmake
ecbuild                | @cmake/@ecbuild
NCEP_Shared            | src/Shared/@NCEP_Shared
GMAO_Shared            | src/Shared/@GMAO_Shared
GEOS_Util              | src/Shared/@GMAO_Shared/@GEOS_Util
GMAO_perllib           | src/Shared/@GMAO_Shared/@GMAO_perllib
MAPL                   | src/Shared/@MAPL
FMS                    | src/Shared/@FMS
GEOSgcm_GridComp       | src/Components/@GEOSgcm_GridComp
GigaTraj               | src/Components/@GEOSgcm_GridComp/GEOSgigatraj_GridComp/@GigaTraj
FVdycoreCubed_GridComp | src/Components/@GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSsuperdyn_GridComp/@FVdycoreCubed_GridComp
fvdycore               | src/Components/@GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSsuperdyn_GridComp/@FVdycoreCubed_GridComp/@fvdycore
GEOSchem_GridComp      | src/Components/@GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/@GEOSchem_GridComp
HEMCO                  | src/Components/@GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/@GEOSchem_GridComp/Shared/HEMCO/@HEMCO
geos-chem              | src/Components/@GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/@GEOSchem_GridComp/GEOSCHEMchem_GridComp/@geos-chem
GOCART                 | src/Components/@GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/@GEOSchem_GridComp/@GOCART
QuickChem              | src/Components/@GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/@GEOSchem_GridComp/@QuickChem
RRG                    | src/Components/@GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/@GEOSchem_GridComp/@RRG
TR                     | src/Components/@GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/@GEOSchem_GridComp/@TR
GMI                    | src/Components/@GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/@GEOSchem_GridComp/@GMI
StratChem              | src/Components/@GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/@GEOSchem_GridComp/@StratChem
MAM                    | src/Components/@GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/@GEOSchem_GridComp/@MAM
MATRIX                 | src/Components/@GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/@GEOSchem_GridComp/@MATRIX
CARMA                  | src/Components/@GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/@GEOSchem_GridComp/@CARMA
GAAS                   | src/Components/@GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/@GEOSchem_GridComp/@GAAS
ACHEM                  | src/Components/@GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/@GEOSchem_GridComp/@ACHEM
GEOS_OceanGridComp     | src/Components/@GEOSgcm_GridComp/GEOSogcm_GridComp/@GEOS_OceanGridComp
mom                    | src/Components/@GEOSgcm_GridComp/GEOSogcm_GridComp/@GEOS_OceanGridComp/MOM_GEOS5PlugMod/@mom
mom6                   | src/Components/@GEOSgcm_GridComp/GEOSogcm_GridComp/@GEOS_OceanGridComp/MOM6_GEOSPlug/@mom6
mit                    | src/Components/@GEOSgcm_GridComp/GEOSogcm_GridComp/@GEOS_OceanGridComp/MIT_GEOS5PlugMod/@mit
cice6                  | src/Components/@GEOSgcm_GridComp/GEOSogcm_GridComp/GEOSseaice_GridComp/CICE_GEOSPlug/@cice6
icepack                | src/Components/@GEOSgcm_GridComp/GEOSogcm_GridComp/GEOSseaice_GridComp/CICE_GEOSPlug/@cice6/icepack
sis2                   | src/Components/@GEOSgcm_GridComp/GEOSogcm_GridComp/GEOSseaice_GridComp/CICE_GEOSPlug/@sis2
GEOSradiation_GridComp | src/Components/@GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/@GEOSradiation_GridComp
RRTMGP                 | src/Components/@GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/@GEOSradiation_GridComp/GEOS_RadiationShared/@RRTMGP
ww3                    | src/Components/@GEOSgcm_GridComp/GEOSwgcm_GridComp/GEOSwavewatch_GridComp/@ww3
umwm                   | src/Components/@GEOSgcm_GridComp/GEOSwgcm_GridComp/GEOSumwm_GridComp/@umwm
GEOSgcm_App            | src/Applications/@GEOSgcm_App
UMD_Etc                | src/Applications/@UMD_Etc
CPLFCST_Etc            | src/Applications/@CPLFCST_Etc
> pwd
/discover/nobackup/mathomp4/SystemTests/builds/AGCM/CURRENT/GEOSgcm
> mepo-cd GOCART
> pwd
/discover/nobackup/mathomp4/SystemTests/builds/AGCM/CURRENT/GEOSgcm/src/Components/@GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/@GEOSchem_GridComp/@GOCART
```

Running `mepo-cd GOCART` is equivalent to `cd $(mepo whereis GOCART)` (and indeed is run as such in the function).

Note also that `mepo-cd` is case-insensitive, so `mepo-cd gocart` works as well.

## Bare mepo-cd

In zsh and bash, running just `mepo-cd` will bring you back to the root of the fixture. It's equivalent to `mepo-cd GEOSgcm` say, for, the GEOSgcm fixture. Note though that due to limitation of csh/tcsh, this does not work there.

## Setting up `mepo-cd` in various shells

### bash

For bash, grab the `mepo-cd.bash` script from the mepo repo:

```
wget https://raw.githubusercontent.com/GEOS-ESM/mepo/refs/heads/main/etc/mepo-cd.bash
```

and then source it:
```
source /path/to/mepo-cd.bash
```
in your `.bashrc`

This adds a `mepo-cd` function to the shell.

### zsh

For zsh, grab the `mepo-cd.bash` script from the mepo repo:

```
wget https://raw.githubusercontent.com/GEOS-ESM/mepo/refs/heads/main/etc/mepo-cd.zsh
```

and then source it:
```
source /path/to/mepo-cd.zsh
```
in your `.zshrc`

This adds a `mepo-cd` function to the shell.


### csh/tcsh

For csh and tcsh, grab the csh script:
```
wget https://raw.githubusercontent.com/GEOS-ESM/mepo/refs/heads/main/etc/mepo-cd.csh
```

and then add to `.cshrc` or `.tcshrc`:
```
source /path/to/mepo-cd.csh
```

Note that since csh and tcsh do not support shell functions, this defines an _alias_. It does not have as much power as the bash/zsh functions (for example, you cannot run `mepo-cd` by itself. It requires an argument.)

## Add an alias

If you like, you can also add an alias to `mepo-cd` so you can type less. For example:

```
alias mcd='mepo-cd'
```

Now you can do `mcd gocart`

# mepo completion (bash and zsh only)

A _very_ limited bash completion script can be found in the `etc/` folder as well. It is not very complete, but we would gladly accept any enhancements from users. 

Obtain it by:

```
wget https://raw.githubusercontent.com/GEOS-ESM/mepo/refs/heads/main/etc/mepo-completion.bash
```

and then:
```
source /path/to/mepo-completion.bash
```

zsh users might have to add:
```
autoload -Uz bashcompinit && bashcompinit
```
before sourcing the bash completion script.
