Hubs have become remotes and only one "remote type" is supported (namely git) but the concept of hubs could be brought back as "remote types." This could allow rclone to be used along side or instead of git for example. 

# Hubs

Hubs should support two folders. One folder is relative to $HOME and one is relative to /.
Each hub knows how to pull/push files from/to it's local temporary folder.

## Scripts

* $DRIFTER_HUB_BIN/[name]/configure.sh - runs script to configure hub
* $DRIFTER_HUB_BIN/[name]/download.sh - downloads drifter settings from hub
* $DRIFTER_HUB_BIN/[name]/pull.sh - pull latest changes from hub into local staging
* $DRIFTER_HUB_BIN/[name]/push.sh - pushes local staging to remote hub

## Optional Files

* hubs/[name]/copy-local.sh - custom logic to copy local settings to staging
* hubs/[name]/copy-remote.sh - custom logic to copy staged settings to local dir
* .config - default settings for the hub. Overridden by `$DRIFTER_CONFIG/remotes/[name]/.config`

If these do not exist, drifter falls back to the default scripts.

## Configuration

Each hub can provide it's own config file. It will be located in `$DRIFTER_CONFIG/hubs/[name]/.config` and will be used to hub specific settings.

$DRIFTER_CONFIG/hubs - contains local hub settings that are not synced to hubs for security


### Examples

~/.drifter/hubs/tar/.config 
* target=~/Documents/drifter.tar.gz

~/.drifter/hubs/github/.config
* overwrite-local=true
* private-key=xyz
