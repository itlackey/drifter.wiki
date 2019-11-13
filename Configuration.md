drifter uses a git config file to with custom settings to store it's configuration. Again leveraging git allows us to reuse our knowledge to make drifter easy to work with.


## Variables

```
$DRIFTER_HOME=$HOME/.drifter
$DRIFTER_CONFIG_HOME=$DRIFTER_HOME/.config
$DRIFTER_REPO_HOME=$HOME/.cache/drifter

$DRIFTER_LOCAL_BIN=$DRIFTER_HOME/.bin
$DRIFER_LOCAL_MOD_BIN=$DRIFTER_LOCAL_BIN/mods/

$DRIFTER_GLOBAL_BIN=/usr/bin #TODO: update this info
$DRIFER_GLOBAL_MOD_BIN=$DRIFTER_GLOBAL_BIN/mods/
```

# Drifter Config
$DRIFTER_CONFIG_HOME/config

```
[drifter]
auto-install: false
apps: [kde,ssh,bash]
hubs: [tar]
platform.fallbacks: [ubuntu-18.04,debian-9]
```

platform.fallbacks is used to locate override files. drifter will first look at `uname` then fallback to the signatures in this array. If no scripts are found, it executes the default platform agnostic script.

# Variables and functions available to apps
Here are available variables in drifter scripts and their default values.

* DRIFTER_CONFIG = ~/.config/drifter

* DRIFTER_HUB_STAGING = ~/.drifter-staging/
* DRIFTER_HUB_LOCAL = ~/

* DRIFTER_BIN = ~/.bin/drifter
* DRIFTER_HUB_BIN = ~/.bin/drifter/hubs
* DRIFTER_APPS_BIN = ~/.bin/drifter/apps

