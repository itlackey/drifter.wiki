# How it works

drifter is nothing more than a git repo with your app settings and install scripts. The primary benefit is other community members, app owner or enthusiasts can add their favorite apps to the list of available apps.

drifter will copy your settings to its local repo and then copy any user specific scripts to the repos .bin folder.

drifter also includes it's own app in the sync list by default. This enables `drifter init` to pull your configuration from an existing repo. Once the config is pulled down, you will be able to run `drifter sync` and your machine will apply the latest setting from the repo.

## Process Overview

Let's take a look at the steps drifter performs to do it's drifting magic.

### Installation

Platform dependent... install from X.

### Setup

Once installed drifter will run through a quick setup process.

`drifter init`

- prompts you to configure an existing remote repository or use a new one
- the repo configuration is saved locally to drifters configuration
- pulls the remote repo to the local cache directory
- if the repo contains an existing drifter configuration
  - pulls into the local installation
  - prompts to Sync Remote Settings to local machine with overwrite flag set
  - if yes, overwrite local app settings with data from the remote repo
- if the repo DOES NOT contain an existing drifter configuration
  - prompt to set local config settings
  - prompt to select apps to sync
  - prompt to Sync Local Settings

### Sync Local Settings

The process to push your local settings to drifter's remote repo.

`drifter push`

### Sync Remote Settings

The process to pull app settings from drifter's remote repo into you local machine.

`drifter pull`

- pull remote repo to local machine
- run pre-sync scripts
- run sync process
- run post-sync scripts

## User scripts

Scripts that are allow a user to write custom logic to perform additional steps at designated places in the process. These scripts also support platform overrides.

- init.sh - run by `drifter init`
- pre-sync.sh
- post-sync.sh

**NOTE: low priority feature**
