The Fluidity project formally supports users of Fedora 22 via a set of RPM packages. These provide both a binary build of Fluidity and also a development environment for building Fluidity from source code. It is intended that packages be made available for all centrally supported Fedora releases (support ends one month after the next-but-one version is released) but only the latest version will be fully tested in CI. Fedora 23 is at present undergoing development work and a tested packageset is expected to be available soon.

The Fluidity repository containing packages for installing Fluidity and its development environment can be enabled as follows, assuming your account has sudo privileges:

    sudo dnf config-manager --add-repo http://fluidityproject.github.com/yum/fluidity-fedora23.repo

To install a binary package of Fluidity which can be run from the command line, including the relevant supporting software, run:

    sudo dnf install fluidity

To install the necessary package set for building Fluidity, run:

    sudo dnf install fluidity-dev