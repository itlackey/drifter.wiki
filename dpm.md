# Drifter Package Manager (dpm)

Current dpm is just an idea to allow the community to contribute to the list of applications drifter supports. It will eventually be a package manager that will allow app packages to be published and installed outside of the main drifter install. Hopefully this feature set helps increase adoption and participation in the project.

## Roadmap

### Build app packages

Users can create and package their own app packages.

`dpm pack`
`dpm pack ~/code/drifters/kdenlive`


### Local app packages

Users can add their own or downloaded app packages to their local drifter. These will also be synced in the drifter repo.
`dpm install ~/Downloads/kdenlive.drifter.tgz`

### Remote app packages

Users can add app packages by downloading them from a URL or even a central repository of packages.
`dpm install kdenlive`

