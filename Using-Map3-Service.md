## Tile service API
The easiest way to use the Map3 service is to replace two URLs (yes! simple as that) 

Firstly replace the style schema URL = https://static.hyn.space/maptiles/see-it-all.json
```javascript
<script src='https://api.tiles.mapbox.com/mapbox-gl-js/v1.0.0/mapbox-gl.js'></script>
<script src='dist/bundle.js'></script>

...

var map = new mapboxgl.Map({
      container: 'map',
      style:'https://static.hyn.space/maptiles/see-it-all.json'	//this is map3 style.
    });
```

Then replace the tile server address = https://tile.map3.network/hyn/vec/v1/{z}/{x}/{y}.{ext}
```javascript
<script>
    var map = new ol.Map({
        layers: [
            new ol.layer.VectorTile({
                source: new ol.source.VectorTile({
                    format: new ol.format.MVT(),
                    url:'https://tile.map3.network/hyn/vec/v1/{z}/{x}/{y}.pbf'
                }),
            })
        ],
        target: 'map',
        view: new ol.View({
            center: ol.proj.fromLonLat([114.149139, 22.286394]), //coordinates the map will center on initially
            zoom: 10
        })
    });
</script>
```

## Web SDK
Optionally, you may consider using our SDK. We patch the mapbox-gl SDK with a fail-over feature.
You can find the repository [here]{https://github.com/hyperion-hyn/mapbox_gl_failover}

If you would like to use other SDKs e.g. OpenLayer, let us know at chenbin@hyn.space for technical support. And of course, you are welcome to write a patch for other SDKs and let us know the repository.

## Mobile SDK
We have a beta Mobile SDK with fail-over and quality test. Let us know if you would like to try it. 