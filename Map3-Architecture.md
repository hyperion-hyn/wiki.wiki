From the network structure perspective, Map3 is peer-to-peer, open-participation and censorship-resistant. 

From the feature perspective, Map3 allows map providers to submit arbitrary content in plain/encrypted form with a custom access policy, e.g. open access or pay-by-use

From the performance perspective, Map3 is fast (close to the edge), cheap (provisioned with spare resources) and robust (distributed infrastructure).

## network components
### Map3-Edge
As the service entry points of Map3 network. Traffic is redirected by routers (Map3 default router at https://tile.map3.network or custom built ones). The Map3-Edge node can cache map data and perform light geospatial computation (e.g. routing) on demand. Map3-Edge is hosted by global communities to provide pervasive service coverage. 

### Map3-Source
As the source server for Map3-Edge to fetch and cache map content. You can use the default Map3 implementation or built your own. Let us know if you would like to host yours. 

### Other components
Including Map3-key, Map3-router and log servers, etc. 