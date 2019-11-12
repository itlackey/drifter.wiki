drifter is nothing more than a girl repo with your app settings and install scripts. The primary benefit is other community members, app owner or enthusiasts can add their favorite apps to the list of available apps.

drifter will copy your settings to its local repo and then copy any user specific scripts to the repos .bin folder.

drifter also includes it's own app in the sync list by default. This enables `drifter init` to pull your configuration from an existing repo. Once the config is pulled down, you will be able to run `drifter sync` and your machine will apply the latest setting from the repo.


## User scripts

* init.sh
* pre-sync.sh
* post-sync.sh


# The future
### User built/local apps

Users can add their own or downloaded app packages to their local drifter. These will also be synced in the drifter repo.

Local app packages location $HOME/.drifter/.bin/apps/

Default drifter app packages location /usr/local/drifter/.bin/apps