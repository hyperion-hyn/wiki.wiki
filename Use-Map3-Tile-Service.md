Map3 now distributes OpenStreetMap data in mapbox tile format pbf (link). Tile data scheme follows the OpenMapTile scheme (link). It supports any map GIS stack with Mapbox pbf support. Examples include Mapbox GL, OpenLayer and Leaflet.

## Mapbox GL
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

## Leaflet


## Switch over from different sources
In the early adoptions days, some users may be concerned about the service quality of map3 tiles - we implement a SDK with auto fail over detection to your original tile source to protect your service quality. For example, you can use tile.map3.network as primary tile source. If the SDK detecting a service not available code e.g. 503 then it switches over to a secondary tile source e.g. Mapbox tiles. 