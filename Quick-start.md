Here are the basic steps needed to get started with drifter.

```
git clone https://github.com/itlackey/drifter.git
./drifter/install.sh --init
```
Or leave off the `--init` switch and when you're ready to setup drifter run `drifter init`.

If this is your first time using drifter or you initialized a new repo, your local system configuration is not stored in a remote git repo of your choice. These setting can now drift to any machine you configure to use this drifter repo.

If you had an existing drifter repo, your latest settings pushed to that repo are now applied to you machine. You may need to log out or even reboot to see your configuration applied depending on which mods you have enabled.

That is all there is to enabling cross machine configuration syncing. No your favorite wallpaper can follow you across devices.