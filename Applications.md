# Apps

Apps can include the following files:

## Files
* $DRIFTER_APP_BIN/[name]/.config - main configuration for app. See notes.

### .config

Contains the main configuration for the app. If the app is simple and only needs to copy globs to staging then `.confg` could look like this.

**Example apps/ssh/.config**
```
globs:
    settings: .ssh/**/*.*
```

This tells drifter to copy all files to and from `$DRIFTER_HUB_LOCAL/.ssh` to `$DRIFTER_HUB_STAGING/.ssh`.


## Optional Files
* $DRIFTER_APP_BIN/[name]/sync.sh - Overrides the default drifter sync script.
* $DRIFTER_APP_BIN/[name]/configure.sh - Prompts to help update `.config`.
* $DRIFTER_APP_BIN/[name]/install.sh - 0.4.0 - supports installing the application. 


### configure.sh

Runs the user through prompts and updates the .config file for the app.

### sync.sh
Provides a script that allows custom syncing logic for the app. This is helpful when the app requires more than simple glob copying. If this file does not exist the default `$DRIFTER_APP_BIN/sync.sh` script is ran using the apps `.config` file.

### install.sh

Main entry script to install the application on the local machine. Also supports override scripts such as: `install-manjaro.sh`, `install-ubuntu.sh`, `install-snap.sh` . These files provide a way to customize the setup based on distro etc. 
