This page provides information about how to install all the required package dependencies. For more information about the components of this application, please check other wiki pages.

## Copy code base to a separate installation directory ##

Open a shell and use the following commands:

- https://github.com/DeveloperCAP/MLCAT.git -b dev
- mkdir mlcat-install
- cp -r MLCAT/* mlcat-install/
- cd mlcat-install

## Installing software ##

Install the dependencies using the command:

- bash MLCAT/etc/install_deps.sh
