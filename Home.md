Welcome to the asdf-ruby wiki!

## Installation Prerequisites

### Linux Mint

Mint does not come with all of the required build tools out of the box. `build-essential` is a meta-package that installs all of the required build packages. The rest of the packages are Ruby dependencies.

Before `asdf install ruby x.x.x`, run the following:

```bash
$ sudo apt install build-essential
$ sudo apt install zlib1g-dev libssl-dev libreadline-dev libgdbm-dev
```

If you installed ruby before installing the prerequisites, make sure you uninstall and reinstall.

```bash
$ asdf uninstall ruby x.x.x
$ asdf install ruby x.x.x
```

### Ubuntu 18.04.1 LTS

Note: I'd installed Ubuntu 18.04.1 LTS on my Windows 10 Pro machine (build 1803) using [VMWare Workstation 15 Pro](https://store.vmware.com/store/vmware/en_US/DisplayProductDetailsPage/ThemeID.2485600/productID.5222154500). These were the steps I followed to successfully use asdf to install Ruby 2.5.3.

1. [Install asdf](https://github.com/asdf-vm/asdf/blob/master/README.md)
2. [Install the asdf ruby plugin](https://github.com/asdf-vm/asdf-ruby/blob/master/README.md)
3. Install GCC-6. ([Older GCC version required to install Ruby because GCC-7 causes problems.](https://github.com/rbenv/ruby-build/issues/1092#issuecomment-307013454))
4. Run `sudo apt-get install build-essential`. (Note that this does install GCC-7 which we don't want though. Oh well.)
5. Run `sudo apt-get install -y libssl-dev libreadline-dev zlib1g-dev` to install additional libraries that are required.
6. Run `CC=/usr/bin/gcc-6 asdf install ruby 2.5.3` to use asdf to install Ruby with GCC-6.