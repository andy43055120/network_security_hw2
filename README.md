# network security hw2

## 1. Establish a Docker network
Establis a network, named mtls-net, allowed client to find out server.
```bash
docker network create mtls-net
```

## 2. Establish server, client container
```bash
docker run -dit --name server --network mtls-net ubuntu:22.04 bash
docker run -dit --name client --network mtls-net ubuntu:22.04 bash
```
#### docker run
Establish and activate a new container


#### -d(detached) 
Container runs at the background. 
Without it, if shut down terminal, then the container will also shut down.
#### -i(interactive)
Let container be able to accept my input.
#### -t(terminal) 
allocate a pseudo-terminal
