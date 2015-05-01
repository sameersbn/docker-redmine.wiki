<pre>

#!/bin/bash
#
# Author: Sameer Naik <sameer@damagehead.com>
# Gist: https://gist.github.com/sameersbn/aaa1b7bb064703c1e23c
# Short Url (raw): http://goo.gl/deKDpp
#
# Installs a bunch of themes for the docker-redmine image
#
# Usage:
#   $ mkdir -p /opt/redmine/data/themes
#   $ cd /opt/redmine/data/themes
#   $ wget http://goo.gl/deKDpp -O - | sh
#
 
set -e
 
# HOMEPAGE: http://redminecrm.com/pages/a1-theme
rm -rf a1
mkdir -p a1
wget https://github.com/RCRM/a1/archive/1.1.2.tar.gz -O - | tar -zvxf - --strip=1 -C a1
 
# HOMEPAGE: http://www.redminecrm.com/pages/coffee-theme
rm -rf coffee
mkdir -p coffee
wget https://github.com/RCRM/coffee/archive/0.0.4.tar.gz -O - | tar -zvxf - --strip=1 -C coffee
 
# HOMEPAGE: http://www.redminecrm.com/pages/redminecrm-theme
rm -rf redminecrm
mkdir -p redminecrm
wget https://github.com/RCRM/redminecrm/archive/0.0.2.tar.gz -O - | tar -zvxf - --strip=1 -C redminecrm
 
# HOMEPAGE: http://redminecrm.com/pages/highrise-theme
rm -rf highrise
mkdir -p highrise
wget https://github.com/RCRM/highrise/archive/1.1.2.tar.gz -O - | tar -zvxf - --strip=1 -C highrise
 
# HOMEPAGE: http://www.redminecrm.com/pages/circle-theme
rm -rf circle
mkdir -p circle
wget https://github.com/RCRM/circle/archive/1.0.2.tar.gz -O - | tar -zvxf - --strip=1 -C circle
 
# HOMEPAGE: https://github.com/makotokw/redmine-theme-gitmike
rm -rf gitmike
mkdir -p gitmike
wget -nv https://github.com/makotokw/redmine-theme-gitmike/archive/r7.tar.gz -O - | tar -zvxf - --strip=1 -C gitmike

</pre>