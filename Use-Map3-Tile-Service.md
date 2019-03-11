Map3 now distributes OpenStreetMap data in mapbox tile format pbf (link). Tile data scheme follows the OpenMapTile scheme (link). It supports any map GIS stack with Mapbox pbf support. Examples include Mapbox GL, OpenLayer and Leaflet.

## Mapbox GL
[Mapbox GL JS]( https://docs.mapbox.com/mapbox-gl-js/api/) is a web mapping library based on WebGL. Using Mapbox GL JS for serving OpenMapTiles tileset is the most common use case.
```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset='utf-8' />
        <title>Display a map</title>
        <meta name='viewport' content='initial-scale=1,maximum-scale=1,user-scalable=no' />
        <script src='https://api.tiles.mapbox.com/mapbox-gl-js/v0.53.1/mapbox-gl.js'></script>
        <link href='https://api.tiles.mapbox.com/mapbox-gl-js/v0.53.1/mapbox-gl.css' rel='stylesheet' />
        <style>
            body { margin:0; padding:0; }
            #map { position:absolute; top:0; bottom:0; width:100%; }
        </style>
    </head>
    <body>
        <div id='map'></div>
        <script>
            var map = new mapboxgl.Map({
                container: 'map', // container id
                style: 'https://static.hyn.space/maptiles/hyn-common.json', // stylesheet location
                center: [-74.50, 40], // starting position [lng, lat]
                zoom: 9 // starting zoom
            });
        </script>
    </body>
</html>
```
If you have map style, change url 'https://static.hyn.space/maptiles/hyn-common.json' to yours.

## Open Layer
Vector tiles can be displayed in OpenLayers using the [ol-mapbox-style](https://github.com/openlayers/ol-mapbox-style) plugin together with Map3. The [ol-mapbox-style](https://github.com/openlayers/ol-mapbox-style) converts the original Mapbox GL style specification into OpenLayers style functions. This extension enables you to design maps for vector tiles using the existing tools and then switch to a different renderer.

```html
<!DOCTYPE html>
<html>
    <head>
      <title>Klokantech Basic GL Style using ol-mapbox-style preview</title>
      <link rel="stylesheet" type="text/css" href="https://fonts.googleapis.com/css?family=Open+Sans" />
      <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/openlayers/openlayers.github.io@master/en/v5.3.0/css/ol.css">
      <style>
        html, body {
          height: 100%;
          margin: 0;
        }
        #map {
          width: 100%;
          height: 100%;
          background-color: #f8f4f0;
        }
      </style>
    </head>
    <body>
      <div id="map"></div>
      <script src="https://cdn.polyfill.io/v2/polyfill.min.js?features=fetch,Promise"></script>
      <script src="https://cdn.jsdelivr.net/gh/openlayers/openlayers.github.io@master/en/v5.3.0/build/ol.js"></script>
      <script src="https://unpkg.com/ol-mapbox-style@4.1.0/dist/olms.js"></script>
      <script>
        olms('map', 'https://static.hyn.space/maptiles/hyn-common.json').then(function(map) {
          // do anything with the passed `ol.Map` instance here.
        });
    </script>
    </body>
</html>
```
If you have map style, change url 'https://static.hyn.space/maptiles/hyn-common.json' to yours.

## Leaflet
Leaflet can also load and render the vector tiles directly - with the help of the [mapbox-gl-leaflet](https://github.com/mapbox/mapbox-gl-leaflet) plugin.
```html
<!DOCTYPE html>
<html>
    <head>
        <title>Map3 in Leaflet + Mapbox GL Leaflet</title>
        <meta charset="utf-8" />

        <meta name="viewport" content="width=device-width, initial-scale=1.0">

        <link rel="stylesheet" href="https://unpkg.com/leaflet@1.0.3/dist/leaflet.css" />
        <script src="https://unpkg.com/leaflet@1.0.3/dist/leaflet.js"></script>
        <link href="https://api.tiles.mapbox.com/mapbox-gl-js/v0.35.1/mapbox-gl.css" rel='stylesheet' />
        <script src="https://api.tiles.mapbox.com/mapbox-gl-js/v0.35.1/mapbox-gl.js"></script>
        <script src="https://unpkg.com/mapbox-gl-leaflet@0.0.3/leaflet-mapbox-gl.js"></script>
    </head>
    <body style='margin:0'>
        <div id="map" style="width: 100vw; height: 100vh; background: white"></div>

        <script>
            var map = L.map('map');
            map.options.minZoom = 2;
            var gl = L.mapboxGL({
                style: 'https://static.hyn.space/maptiles/hyn-common.json',
                accessToken: 'no-token'
            }).addTo(map);
            map.fitWorld();
        </script>
    </body>
</html>
```
If you have map style, change url 'https://static.hyn.space/maptiles/hyn-common.json' to yours.

## Switch over from different sources
In the early adoptions days, some users may be concerned about the service quality of map3 tiles - we implement a SDK with auto fail over detection to your original tile source to protect your service quality. For example, you can use tile.map3.network as primary tile source. If the SDK detecting a service not available code e.g. 503 then it switches over to a secondary tile source e.g. Mapbox tiles. 