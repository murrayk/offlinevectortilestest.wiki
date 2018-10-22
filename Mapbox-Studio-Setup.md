To install  on 18.04
```
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.11/install.sh | bash
npm install v0.10.33
apt-get install python
git clone https://github.com/mapbox/mapbox-studio-classic.git
cd mapbox-studio-classic
npm install
npm start
```

Start mapbox studio

```
murray@murray-VirtualBox:~/mapbox-studio-linux-x64-v0.3.8/resources/app$ npm start
```
Go to in browser 
```
http://localhost:3000/
```
Under styles and sources and browse to '~/osm-bright.tm2source' directory open and then re-save.
Note this ~/osm-bright.tm2source source defaults to our 'gis database with the previously loaded openstreetmap data for the Edinburgh region.

Make sure to see if the Edinburgh wire frame exists.
Should see something like this..

[[https://github.com/murrayk/offlinevectortilestest/blob/master/wiki-images/edinburgh-wire-frame.png|alt=Edinburgh wire frame]]


Open the up osm-bright.tm2 style in Mapbox Studio and set the source to our osm-bright.tm2source 

[[https://github.com/murrayk/offlinevectortilestest/blob/master/wiki-images/change-style-from-default.png]]


Check the styles look ok for edinburgh.


[[https://github.com/murrayk/offlinevectortilestest/blob/master/wiki-images/edinburgh-studio-style.png]]





