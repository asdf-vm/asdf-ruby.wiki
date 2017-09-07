Welcome to the asdf-ruby wiki!

## Installation Prerequisites

### Linux Mint

Mint does not come with all of the required build tools out of the box. `build-essential` is a meta-package that installs all of the required build packages.

Before `asdf install ruby x.x.x`, run the following:

```bash
$ sudo apt install build-essential
$ sudo apt-get install zlib1g-dev
```