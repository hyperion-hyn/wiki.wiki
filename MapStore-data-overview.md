Map3 provides a unified URI pattern for accessing map resources:

https://tile.map3.network/api/{version}/{map provider}/{map name}/{z}/{x}/{y}.{ext}

## Open Access Data

### Map3 base vector layer
Hyperion provides a lean vector tile layer with global coverage. The data is updated weekly. 

URL: https://tile.map3.network/api/v1/hyn/map3/1/1/1.pbf

### Mapillary Image Tile
Mapillary is a leading open mapping provider with global coverage of street-view imagery.

URL: https://tile.map3.network/api/v0.1/mapillary/sequence_layer/1/1/1.mvt

The Mapillary image layer is best used with MapillaryJS library to provide navigation features of image sequences.
For more details please also refer to https://www.mapillary.com/developer/tiles-documentation

## Authenticated access layer
These layers require a JWT token issued by the map provider to access the content

Just append the Jwt token to the URL as 

https://tile.map3.network/api/{version}/{map provider}/{map name}/{z}/{x}/{y}.{ext}?token={jwt}

You may contact map3@hyn.space to obtain the required JWT token.

### wireless base station coverage