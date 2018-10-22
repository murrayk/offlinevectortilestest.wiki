Install a Vector Tile Server

klokantech seem to be experts with vector tiles and have a docker image of their tileserver

https://github.com/klokantech/tileserver-php

Using docker to install the tileserver

Install docker
```
curl -fsSL https://get.docker.com/ | sh
```
Start docker engine
```
sudo service docker start
```
Copy your vector mbtiles to the server and start the server as follows
```
murray@murray-VirtualBox:~/tl$ cd ~
murray@murray-VirtualBox:~$ mkdir mbtiles
murray@murray-VirtualBox:~$ cp ~/tl/bin/out.mbtiles ~/mbtiles/
or
cp ~/git-repo/tl/node_modules/tl/bin/out.mbtiles ~/mbtiles/
murray@murray-VirtualBox:~$ cd mbtiles/
murray@murray-VirtualBox:~/mbtiles$ ls
out.mbtiles
```
Start the docker tileserver in the mbtiles directory.
```
murray@murray-VirtualBox:~/mbtiles$ sudo docker run -v $(pwd):/var/www -p 80:80 klokantech/tileserver-php

Starting tileserver-php container
---------------------------------
/var/www/tileserver.php found in the volume.

Apache logs:
```

View your tileserver instance by browsing to 

http://localhost/tileserver.php#yourMapName/mapboxgl.code

So in this case
http://localhost/tileserver.php#out/mapboxgl.code

[[https://github.com/murrayk/offlinevectortilestest/blob/master/wiki-images/vector-meta-data-json%20.png]]

From the generated code copy the tileJSON var into a file (see image above)

Basically the var tileJSON contents is created by the tileservers introspection of the mbtiles format.
From the var tileJSON, create the out-tiles-meta.json in the mbtiles from it.

Creating the mapbox gl web page infrastructure to serve the mbtiles

Clone this project
```
murray@murray-VirtualBox:~$ git clone https://github.com/osm2vectortiles/mapbox-gl-js-example.git
```
**rollback to previously tested version **
```
murray@murray-VirtualBox:~/mapbox-gl-js-example$  git checkout e52ee49c3b40ace0bfbf738f6cf46b3171629ee9
Note: checking out 'e52ee49c3b40ace0bfbf738f6cf46b3171629ee9'.
```

This project contains all freely available compatible Mapbox GL styles that work with osm2vectortiles.
It is meant as quickstart on serving your own vector tiles with [OSM2VectorTiles](http://osm2vectortiles.org/)
and [tileserver-vector](https://github.com/osm2vectortiles/tileserver-vector).

murray@murray-VirtualBox:~/mapbox-gl-js-example$ ls
Copy the open vector style across 
```
murray@murray-VirtualBox:~/mapbox-gl-js-example$ ls
assets  bright-v8.json  index.html  npm-debug.log  README.md
murray@murray-VirtualBox:~/mapbox-gl-js-example$ cp bright-v8.json ~/mbtiles/
murray@murray-VirtualBox:~/mapbox-gl-js-example$ cp -r assets/ ~/mbtiles/
```



Create a simple mapbox.gl map  in mbtiles called index.html with the following contents

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset='utf-8' />
    <title>MapBox GL JS with osm2vectortiles Example</title>
    <meta name='viewport' content='initial-scale=1,maximum-scale=1,user-scalable=no' />
    <script src='//api.tiles.mapbox.com/mapbox-gl-js/v0.14.2/mapbox-gl.js'></script>
    <link href='//api.tiles.mapbox.com/mapbox-gl-js/v0.14.2/mapbox-gl.css' rel='stylesheet' />
    <style>
        body { margin:0; padding:0; }
        #map { position:absolute; top:0; bottom:0; width:100%; }
    </style>
</head>
<body>

<div id='map'></div>
<script>
mapboxgl.accessToken = 'NOT-REQUIRED-WITH-YOUR-VECTOR-TILES-DATA';

var map = new mapboxgl.Map({
    container: 'map',
    style: '/bright-v8.json',
    center: [8.3221, 46.5928],
    zoom: 1,
    hash: true
});

map.addControl(new mapboxgl.Navigation());
</script>
</body>
</html>
```


Check the result in a browser should get something like this ...

[[https://github.com/murrayk/offlinevectortilestest/blob/master/wiki-images/mapbox-gl-klokantech-source.png]]

To use you own tile source edit bright-v8.json
```
{
    "version": 8,
    "name": "Bright",
    "sources": {
        "mapbox": {
            "url": "http://klokantech.tileserver.com/v1/index.json?key=WQ5sRntXphOrWgesmtmU",
            "type": "vector"
        }
    },
...
...
```

Change the url to your own vector tiles metadata json
Eg
```
{{
    "version": 8,
    "name": "Bright",
    "sources": {
        "mapbox": {
            "url": "http:///localhost/out-tiles-meta.json",
            "type": "vector"
        }
    },
...
```
Test that your tiles are displayed correctly.

Should get something like this...

[[https://github.com/murrayk/offlinevectortilestest/blob/master/wiki-images/mapbox-gl-local-source.png]]