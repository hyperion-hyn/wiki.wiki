We keep Docker images with recent snapshot builds from the `master` branch on DockerHub. `map3/edge` is a light weight version that operates only the minimal functionalities of a map3 edge node. `map3/edge-with-dashboard` starts additional grafana and influxdb locally to provide node operators visibility on their nodes. 

To pull docker image, run the following command:
```bash
docker pull map3/edge
```
Start the node by running:
```bash
docker run -it -p 80:80 -p 443:443 -p 3000:3000 map3/edge
```