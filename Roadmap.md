# Roadmap

## 0.1.0

* basic support for adding globs to sync
* one available hub, tar location setting
* glob will be removed after 0.1.0. Meant for early testing
* may consider creating glob app instead

## 0.2.0

* support "apps" to bundle sync scripts for given applications
* sync app settings for a list of selected apps
* support `drifter config` to select the available app packages, ?then runs `drifter app configure` for each selected app

## 0.3.0

* support "hubs" to enable different locations to store settings
* add private github repo hub --
* will only support conflict-startegy=overwrite flag. no "true git" support initially
  * eventually support overwrite, keep, merge

## 0.4.0

* allow ./install.sh files for apps and enable them with auto-install=true flag. 
* support uname override files to allow apps to support installing on multiple platforms
  