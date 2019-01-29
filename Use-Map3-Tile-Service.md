Map3 now distributes OpenStreetMap data in mapbox tile format pbf (link). Tile data scheme follows the OpenMapTile scheme (link). It supports any map GIS stack with Mapbox pbf support. Examples include Mapbox GL, OpenLayer and Leaflet.

## Mapbox GL
over description and link to an example code repository,....

## Open Layer

## Leaflet


## Switch over from different sources
In the early adoptions days, some users may be concerned about the service quality of map3 tiles - we implement a SDK with auto fail over detection to your original tile source to protect your service quality. For example, you can use tile.map3.network as primary tile source. If the SDK detecting a service not available code e.g. 503 then it switches over to a secondary tile source e.g. Mapbox tiles. 