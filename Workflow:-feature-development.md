Developer starts development of a new feature on some fixture (e.g.
`GEOSgcm`). Changes are required in components `GEOSgcm_GridComp` and
`GEOSgcm_App`. This is very similar to the [science development workflow](https://github.com/mepo/wiki/Workflow:-science-development), but here we can start on the `develop` track, instead of starting from an approved tag. A typical mepo workflow can be as follows:

### Clone
#### Clone top level fixture
```shell
git clone git@github.com:GEOS-ESM/GEOSgcm.git
cd GEOSgcm
```
The top level fixture contains the `mepo` config file, `components.yaml`.

#### Initialize mepo
```shell
mepo init
```
`mepo` reads a config file (e.g.
[components.yaml](https://github.com/GEOS-ESM/GEOSgcm/blob/master/components.yaml)) containing a list of components, and saves it as an internal state. All subsequent `mepo` commands work off that saved state. If the default config file, `components.yaml`, is not present in the directory from where `mepo` is run, one can run `mepo init /path/to/mepo/config/file`.

#### Clone components
Clone all components that are include in `components.yaml`
```shell
mepo clone
```
> 👉 `mepo list` lists all components  
> 👉 `mepo whereis <component>` prints the relative location of the specified component

### Create and checkout new feature branches
Since, for feature development, we start on the `develop` track, we
first checkout `develop` branches of components `GEOSgcm_GridComp` and
`GEOSgcm_App` and pull in the latest changes in those branches
```shell
mepo develop GEOSgcm_GridComp GEOSgcm_App
```
Create and checkout feature branch `feature/<username>/feature-dev`,
based off `develop` branches, in `GEOSgcm_GridComp` and `GEOSgcm_App`
```shell
mepo checkout -b feature/<username>/feature-dev GEOSgcm_GridComp GEOSgcm_App
```
The above command is equivalent to running the following two commands
```shell
mepo branch create feature/<username>/feature-dev GEOSgcm_GridComp GEOSgcm_App
mepo checkout feature/<username>/feature-dev GEOSgcm_GridComp GEOSgcm_App
```
> 👉 `mepo compare` compares the current state with the original/last saved state\
> 👉 `mepo branch list` prints local branches of all components\
> 👉 `mepo branch list -a` prints local and remote branches of all components\
> 👉 `mepo branch delete <branch-name> GEOSgcm_GridComp GEOSgcm_App` deletes branch `<branch-name>` of the specified components

### Develop and commit changes on feature branches
Edit files and check status (of *all* components)
```shell
mepo status
```
Stage changes
```shell
mepo stage GEOSgcm_GridComp GEOSgcm_App
```
To stage *untracked* files as well in the specified components, run
```shell
mepo stage --untracked GEOSgcm_GridComp GEOSgcm_App
```
A requirement for staging is that the branch in *not* in a 'detached head' state.
> 👉 `mepo unstage` will unstage changes in *all* components\
> 👉 `mepo unstage <component>` unstages changes in in the specified component

Commit changes
```shell
mepo commit -m "commit message" GEOSgcm_GridComp GEOSgcm_App
```
or you can do:
```shell
mepo commit GEOSgcm_GridComp GEOSgcm_App
```
and it will open `$EDITOR` and let you add a commit message for all repos there.

### Merge
Catch up with the latest changes in the `develop` branches of each component.
```shell
mepo develop GEOSgcm_GridComp GEOSgcm_App
```
Checkout feature branches
```shell
mepo checkout feature/<username>/feature-dev GEOSgcm_GridComp GEOSgcm_App
```
Merge changes in the `develop` branches into feature branches. This step needs to be done manually, using `git` commands.\
For our example, `for component in ['GEOSgcm_GridComp', 'GEOSgcm_App']`, do
```shell
git merge <develop-branch>
```
Create remote tracking branches and push
```shell
mepo push GEOSgcm_GridComp GEOSgcm_App
```
Finally, go to the remote location (GitHub or similar) of each component and issue pull/merge requests. This step of issuing pull/merge requests can probably be handled by `mepo` at some point.

### Save state
`mepo` works by reading a list of components (default: components.yaml) and saving it as an internal state. All subsequent mepo commands work off that saved state. At any point during the development stage, the current state can be saved to both a new internal state and a config file by issuing the command
```shell
mepo save
```
`mepo save` requires that each modified component is on a branch that is synced with remote. A `mepo save`, without a file name, creates the config file `components-new.yaml` in the directory where the command was run. A new config file name can be specified via `mepo save <new-config-file.yaml>`. 
