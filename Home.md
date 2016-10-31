Welcome to the unofficial etcher debian package wiki!

To use the unofficial etcher debian repository, save the following as `/etc/apt/sources.list.d/unofficial-etcher.list`.

    # unofficial etcher repository 
    deb https://dl.bintray.com/dlech/etcher-deb precise main

__Note:__ Do not be tempted to change `precise`. This was chosen because that is the distro that the packages are built on.
It should work for any debian derivative release since 2012.

You also need to trust bintray.com's gpg key...

    sudo apt-key adv --keyserver pgp.mit.edu --recv-keys 379CE192D401AB61

Then update and install...

    sudo apt-get update
    sudo apt-get install etcher-electron

Launch Etcher from the desktop menu or run `etcher-electron`.
