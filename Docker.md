# Usefull comands:

### Install:
https://docs.docker.com/install/linux/docker-ce/centos/

### Build:
`cd <dir where Dockerfile is>`
`docker build -t <service name> .`    

### Push on docker hub.docker.com
`docker tag <service name> netlenskiy/virgin:<service name>`      
`docker push mmtrco/virginco:<service_name>`

`docker login`
### Info
View running containers

`docker container ls`    

View images    
`docker images`  
## Docker compose
Compose is a tool for defining and running multi-container Docker applications
### Running 
`cd <dir where docker-compose.yml is> // Name of stack of deployed services will be this dir name.`

`docker-compose up`

### Restart one of container in docker compose
`docker-compose restart <name of container>`     

### Посмотреть логи для контейнера
`docker-compose logs <name of container>`     

### Запуск shell    
`docker exec -i -t <container_id> bash`     


### Сеть в docker    
`docker network ls`     
По умолчанию создается три сети host, none, bridge.      
Пример запуска
`docker run -dit --name alpine4 --network alpine-net alpine ash`