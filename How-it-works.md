drifter is nothing more than a git repo with your app settings and install scripts. The primary benefit is other community members, app owner or enthusiasts can add their favorite apps to the list of available apps.

drifter will copy your settings to its local repo and then copy any user specific scripts to the repos .bin folder.

drifter also includes it's own app in the sync list by default. This enables `drifter init` to pull your configuration from an existing repo. Once the config is pulled down, you will be able to run `drifter sync` and your machine will apply the latest setting from the repo.


## User scripts

These scripts also support platform overrides.

* init.sh - run by `drifter init`
* pre-sync.sh
* post-sync.sh


# The future
### Local app packages

Users can add their own or downloaded app packages to their local drifter. These will also be synced in the drifter repo.

$DRIFTER_HOME=$HOME/.drifter
$DRIFTER_LOCAL_BIN=$DRIFTER_HOME/.bin

Local app packages location $DRIFTER_LOCAL_BIN/apps/

Global app packages location $DRIFTER_GLOBAL_BIN/apps