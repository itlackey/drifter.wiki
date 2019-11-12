Welcome to the drifter wiki!

You have heard of infrastructure as code, right? drifter is workstation environment as a git repo!

drifter wraps a configuration manager around the power of git. This combination allows you to easily sync settings and even application installs across machines and even operating systems!

Using a simple config file drifter will copy your local applications 
and settings to a remote git repo of your choice. Once your workstation's configuration is pushed to the remote repo, you can pull it onto any supported machine.

Given drifter's simple CLI this process can be fully automated once drifter is initialized with the remote git repo connection. This is as easy running `drifter init` and answering a few questions.

But wait, there's more! The drifter package manager means drifter isn't just an application, it's an ecosystem. `dpm` working similarly to the NodeJS package manager (npm). 

`dpm install` let's you add application packages to your drifter by passing the location of a tar ball. This means you can add your favorite applications sync logic to drifter to ensure your application is setup correctly on all of your workstations.