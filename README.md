brickstrap
==========

Brickstrap is a tool for turning [Docker] images into bootable image files for
embedded systems.


About
-----

The name "brickstrap" comes from the fact that it was developed to bootstrap
the [LEGO MINDSTORMS EV3 Intelligent Brick][mindstorms] as part of the [ev3dev]
project. Nevertheless, it works well for other embedded systems too. We have
Raspberry Pi and BeagleBone configurations as well.


Installation
------------

Since `brickstrap` is essentially just a bash script, you can run directly from
the source code.

    git clone https://github.com/ev3dev/brickstrap
    brickstrap/src/brickstrap.sh create-tar my-docker-image my.tar
    
There is also a Debian package for Ubuntu 24.04 and 26.04 in the ev3dev package
repository.

    sudo curl -fsSLo /etc/apt/keyrings/ev3dev.asc https://raw.githubusercontent.com/ev3dev/ev3dev-archive-keyring/HEAD/ppa.lechnology.com.key
    echo "deb [signed-by=/etc/apt/keyrings/ev3dev.asc] http://archive.ev3dev.org/ubuntu $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/ev3dev.list
    sudo apt update
    sudo apt install brickstrap

You can also download the `.deb` file from the [latest release].

If you just want to run from git, make sure you have these packages installed.
They will be installed automatically if you use the `brickstrap` package, so you
can skip this if that is the case. You only need `qemu-user-static` if the
Docker image is for a foreign architecture. On Ubuntu 26.04 and later, use
`qemu-user-binfmt` instead.

    sudo apt-get install docker.io libguestfs-tools qemu-user-static

If you have never used `libguestfs` before, you need do some manual steps:

    # add yourself to the kvm group
    sudo usermod -a -G kvm $USER
    newgrp kvm # or log out and log back in
    # fix permissions on /boot/vmlinuz* (repeat this after each kernel update)
    sudo chmod +r /boot/vmlinuz*


Usage
-----

See the [man page] or if you installed the Debian package, run `man brickstrap`.


Releasing
---------

Update `debian/changelog`, then push a tag that matches the version, such as
`0.6.9`. GitHub Actions builds and tests the package, adds it to a new GitHub
release and uploads it to the ev3dev package repository.

[Docker]: https://www.docker.com
[ev3dev]: http://www.ev3dev.org
[libguestfs]: http://libguestfs.org
[mindstorms]: http://mindstorms.lego.com
[man page]: https://github.com/ev3dev/brickstrap/blob/master/docs/brickstrap.md
[latest release]: https://github.com/ev3dev/brickstrap/releases/latest
