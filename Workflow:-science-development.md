Scientist starts from an approved tag on some top level fixture (e.g. `GEOSgcm`), and wishes all science aspects to remain frozen as they develop some new feature. Changes are required in components `fvdycore` and `MAPL`. A typical mepo workflow can be as follows:

### Clone
#### Clone top level fixture
```shell
git clone -b v10.3.5 git@github.com:GEOS-ESM/GEOSgcm.git v10.3.5
```
#### Clone components
```shell
cd v10.3.5
mepo init
mepo clone # checkout *all* included components
```
> 👉 run `mepo list` for a list of components  
> 👉 run `mepo whereis <component>` for the relative location of a component

### Create and checkout new feature branches
We create and checkout (from detached head) feature branch `feature/<username>/feature-dev` in `fvdycore` and `MAPL`
```shell
mepo checkout -b feature/<username>/feature-dev fvdycore MAPL
```
The above command is equivalent to running the following two commands
```shell
mepo branch create feature/<username>/feature-dev fvdycore MAPL
mepo checkout feature/<username>/feature-dev fvdycore MAPL
```
> 👉 run `mepo compare` to compare the current state with the original/last saved state

### Develop and commit changes on feature branches
Edit files and stage changes
```shell
mepo status # check status of *all* components
mepo stage fvdycore MAPL
```
> 👉 run `mepo unstage <component>` to unstage changes in in the specified component. A `mepo unstage` will unstage changes in *all* components.

Commit changes
```shell
mepo commit "commit message" fvdycore MAPL
```

### Merge
**Step 1**: The first step in the merge process is to catch up with the latest changes in the `develop` branches of each component. Checkout the specified develop branches and *pull the latest changes in those branches*
```shell
mepo develop fvdycore MAPL
```
**Step 2**: Checkout feature branches
```shell
mepo checkout feature/<username>/feature-dev fvdycore MAPL
```
**Step 3**: Merge changes in the `develop` branches into feature branches. This step needs to be done manually, using `git` commands.\
For our example, `for component in ['fvdycore', 'MAPL']`, do
```shell
git merge <develop-branch>
```
**Step 4**: Create remote tracking branches and push
```shell
mepo push fvdycore MAPL
```
**Step 5**: Finally, go to the remote location (GitHub or similar) of each component and issue pull/merge requests. This step of issuing PRs can probably be handled by `mepo` at some point.

### Save state
`mepo` works by reading a list of components (default: components.yaml) and saving it as an internal state. All subsequent mepo commands work off that saved state. At any point during the development stage, the current state can be saved by running
```shell
mepo save
```