This document contains instructions on how to release a new version of libopusenc on the [BigBlueButton Support Packages PPA](https://launchpad.net/~bigbluebutton/+archive/ubuntu/support).

# Requirements

You must [create a Launchpad account](https://help.launchpad.net/YourAccount/NewAccount), [import a GPG key](https://help.launchpad.net/YourAccount/NewAccount), [provide an SSH public key](https://help.launchpad.net/YourAccount/CreatingAnSSHKeyPair), and [sign the Code of Conduct](https://help.launchpad.net/Signing%20the%20Ubuntu%20Code%20of%20Conduct). Your launchpad has to be added as a member of the [BigBlueButton Team](https://launchpad.net/~bigbluebutton/).

Your development system should be running Ubuntu. The Ubuntu version should be at least as new as the newest Ubuntu version that you want to build the package for.

# Setting up the build environment

On your Ubuntu development system, you'll need to install a suite of debian package development utilities:

```sh
sudo apt install git-buildpackage cowbuilder pristine-tar
```

You will need to set up cowbuilder's initial environment for each distribution you'd like to build packages for:

```sh
sudo cowbuilder create --basepath /var/cache/pbuilder/base-xenial.cow --distribution xenial
```

And then you can clone this git repository. Use the `gbp` wrapper to do this, so all the branches are set up correctly.

```sh
gbp clone git@github.com:bigbluebutton/libopusenc.git
```


