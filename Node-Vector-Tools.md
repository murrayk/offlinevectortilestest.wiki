Install git 

```
sudo apt-get install git
```

Use node version manager to install node

Install nvm
```
//curl https://raw.githubusercontent.com/creationix/nvm/v0.11.1/install.sh | bash

curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.11/install.sh | bash
source ~/.profile
nvm install 0.10.33
```


Use this repo from kartotherian to make the database compatible with Mapbox studio as a source for osm2pgsql imported database

```
git clone https://github.com/kartotherian/osm-bright.tm2source.git
cd osm-bright.tm2source/
Version using murray@murray-VirtualBox:~/osm-bright.tm2source$ git log -1 --format="%H"
7f24a683bb3d7884a8653d4b901ea50e7997ce51
```

Use node package manager to install node dependancies 
```
cd osm-bright.tm2source/
npm install
```

Run this sql to make the source compatible with mapbox studio.

```
cd osm-bright.tm2source/
psql -U postgres -d gis -f sql/water-indexes.sql
psql -U postgres -d gis  -f sql/admin.sql
psql -U postgres -d gis  -f sql/functions.sql
psql -U postgres -d gis -f node_modules/postgis-vt-util/lib.sql 
psql -U postgres -d gis -c 'select populate_admin();'
```

Get the style for the vector source
```
git clone https://github.com/kartotherian/osm-bright.tm2
murray@murray-VirtualBox:~/osm-bright.tm2$ git log -1 --format="%H" 6c0b7ed909784d6af0f97505a9b0651d7feeedbe
cd osm-bright2.tm2
npm install
```


Install tilelive use this fork

```
git clone https://github.com/mojodna/tl.git
murray@murray-VirtualBox:~/tl$ git log -1 --format="%H"
923db0d28de99265e4b3ba22e5fbfd0925e8578c
nvm install 0.10.33
nvm use 0.10.33
cd tl
npm install
```
or if the above doesn't work anymore
```
nvm use 8.10.0
mkdir tl
cd tl
 npm install tl
npm install mbtiles tilelive-file
npm install tilelive-tmsource
cd tl/node_modules/tl/bin
```
Install mapbox studio classic 3.8 and authorise the install(requires a mapbox user account)

https://github.com/mapbox/mapbox-studio-classic/releases
https://www.mapbox.com/mapbox-studio-classic/#linux

Download and extract do an npm start
```
murray@murray-VirtualBox:~/mapbox-studio-linux-x64-v0.3.8/resources/app$ npm start
```
Go to in browser and authorize using you mapbox account.
```
http://localhost:3000/
```
If role doesn’t exist just add yourself as a superuser for ease(sandboxed vm anyway)
```
murray@murray-VirtualBox:~$ sudo -u postgres createuser --interactive 
Enter name of role to add: murray
Shall the new role be a superuser? (y/n) y
```