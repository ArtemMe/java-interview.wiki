# Usefull comands:
### Build:
`cd <dir where Dockerfile is>`
`docker build -t <service name> .`    

### Check images:     
`docker images`    

### Push on docker hub.docker.com
`docker tag <service name> netlenskiy/virgin:<service name>`      
`docker push mmtrco/virginco:<service_name>`

`docker login`
### Info
View running containers

`docker container ls`
## Docker compose
Compose is a tool for defining and running multi-container Docker applications
### Running 
`cd <dir where docker-compose.yml is> // Name of stack of deployed services will be this dir name.`

`docker-compose up`

### Restart one of container in docker compose
`docker-compose restart <name of container>`
