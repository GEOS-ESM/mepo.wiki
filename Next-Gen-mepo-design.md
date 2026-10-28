# Historical design notes

These are early brainstorming notes, not a description of the current implementation.
Today, `mepo` uses a Python console entry point, a component registry (usually
`components.yaml`), internal state under `.mepo/` (`state.json` points to a saved
snapshot), and user preferences in `~/.mepoconfig`. Do not hand-edit internal state;
the registry and user preferences are separate, editable inputs.

## Original notes

* Standard python directory structure
  - subdirs correspond to namespaces
  - run scripts go in bin

* Hierarchical/nested/recursive
  - operations (including clone) check for config file in each subrepository
  - top level uses some sort of marker to signify top

* Config file hidden
  - something like  `./mepo/config.yaml` (components.yaml if we think it really helps transition)

* config file updated after each mepo action
  - never hand edit mepo files
  - need to work through full list of mepo actions and agree on how captured state changes.
