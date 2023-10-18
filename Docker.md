# Docker Deployment

`TODO - this is a skeleton page`

Conjure can be deployed in a [containerized system](https://github.com/refraction-networking/conjure/tree/master/docker). 

![Docker Layout](https://github.com/refraction-networking/conjure/blob/jmwample/gns3-env/paper/figures/docker.png)



## Updating station (e.g. on windyheron)

in `/home/jmwample/refract/conjure` I call from the repo root:
1. Rebuild the container
`make container pfring_ver=7.8.0`

2. Down the running station container processes
`docker-compose -f docker/docker-compose.yaml down`

3. Launch the rebuilt container processes
`docker-compose -f docker/docker-compose.yaml up -d`

4. (optional) watch logs (for conjure-app, if no service name is specified it follows all services) 
`docker-compose -f docker/docker-compose.yaml logs -f conjure-app`

https://github.com/refraction-networking/conjure/tree/master/docker#build-and-run