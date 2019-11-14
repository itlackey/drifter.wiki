# Drifter Package Manager (dpm)

Current dpm is allows the community to contribute to the list of applications drifter supports. It is a package manager that allows app packages to be published and installed outside of the main drifter installation.


## Roadmap
### Install mods

dpm makes it easy to add mods to your drifter. It supports installing from folder, tar or git repos.
```
dpm install ~/Downloads/vscode.drifter/
dpm install vscode.drifter.tgz
dpm install https://github/xyz
```

### Build mods

Users can create and package their own app packages.

```
dpm pack
dpm pack "$DRIFTER_LOCAL_MODS/kdenlive"
```

### Editing mods

An existing global mod can be copied to the local mods directory so that it can be modified and override the global mod. Use the `hack` command to copy a mod to your local mod folder.

`dpm hack vscode`


### Local mods

Users can add their own or downloaded app packages to their local drifter. These will also be synced in the drifter repo.

`dpm install ~/Downloads/kdenlive.drifter.tgz`

### mod registry

Users can add app packages by downloading them from a URL or even a central repository of packages.
`dpm install kdenlive`

