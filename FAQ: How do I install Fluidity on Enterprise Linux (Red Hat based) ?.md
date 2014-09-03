The Fluidity project formally supports users of Red Hat 6 based Enterprise Linux distributions via a set of RPM packages. These provide both a binary build of Fluidity and also a development environment for building Fluidity from source code.

Users of Enterprise Linux distributions based on Red Hat 5 are not supported by the Fluidity project at present, and there is no expectation of support being provided in future. The default compiler (gcc 4.1) available on Red Hat 5 is too old to build Fluidity. However, users may follow the instructions at https://answers.launchpad.net/fluidity/+faq/2250 if they wish to build software themselves based on EPEL's gcc 4.4 package. Central support from the Fluidity team is not available for this method.

Testing is carried out using the latest version of CentOS (6.5 as of the last revision of this FAQ) and results from the latest Fluidity trunk tests can be seen at http://buildbot.ese.ic.ac.uk:8080/builders/centos-trunk . The environment here is a clean workstation install of CentOS with the fluidity-dev package installed as per methods below.

To install Fluidity as a binary package, or set up a development environment for Fluidity, follow the methods described below.

* EPEL

The Fluidity build makes extensive use of Fedora's Extra Packages for Enterprise Linux (EPEL) repository. If you do not already have this added to your system, a package is available from the following page:

32-bit systems: http://download.fedoraproject.org/pub/epel/6/i386/repoview/epel-release.html
64-bit systems: http://download.fedoraproject.org/pub/epel/6/x86_64/repoview/epel-release.html

On most systems, clicking on the package link on the relevant page for your system (32 or 64 bit, as appropriate) will automatically prompt you to install the package. However, if you do not have this option available and only have the option to save a package to your local disk, the package can be installed with:

 sudo rpm -ivh <package>

This assumes your local user account has sudo privileges.

* Fluidity repository

Once you have enabled EPEL, the Fluidity repository is enabled with the following commands:

 sudo yum-config-manager --add-repo http://fluidityproject.github.com/yum/fluidity-rhel6.repo

This again assumes your local user account has sudo privileges.

* Installing Fluidity packages

To install a binary package of Fluidity which can be run from the command line, including the relevant supporting software, run:

 sudo yum install fluidity

To install the necessary package set for building Fluidity, run:

 sudo yum install fluidity-dev