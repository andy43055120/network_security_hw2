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

## 3. PKI setup
### Step 1. Enter server container
```bash
docker exec -it server bash
```
### Step 2. install openssl
```bash
apt update
apt install -y openssl
```
### Step 3. Create a directory
```bash
mkdir -p /certs
cd /certs
```
### Step 4. Establish Root CA private key
```bash
openssl genrsa -out ca.key 2048
```
### Step 5. Establish Root CA certificate
```bash
openssl req -x509 -new -nodes -key ca.key -sha256 -day 3650 -out ca.crt
```
```bash
Country Name: TW
State: Taiwan
Organization: NYCU
Common Name: MyRootCA
```
### Step 6. Establish server private key
```bash
openssl genrsa -out server.key 2048
```
### Step 7. Establish server CSR
```bash
openssl req -new -key server.key -out server.csr
```
### Step 8. Sign server certificate with CA
```bash
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out server.crt -days 365 -sha256
```
### Step 9. Establish client private key
```bash
openssl genrsa -out client.key 2048
```
### Step 10. Establish server CSR
```bash
openssl req -new -key client.key -out client.csr
```
### Step 11. Sign client certificate with CA
```bash
openssl x509 -req -in client.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out client.crt -days 365 -sha256
```

## 4. Service setup
### Step 1. Enter server container
```bash
docker exec -it server bash
```
### Step 2. install tools
```bash
apt update
apt install -y python3 stunnel4
```
python3 -> open HTTP server
stunnel4 -> make mTLS proxy
### Step 3. activate plaintext backend (HTTP server)
```bash
python3 -m http.server 8000
```
Open a HTTP server at port 8000.
### Step 4. Open another terminal, and enter server
```bash
docker exec -it server bash
```
### Step 5. Establish the config file of stunnel
- Enter certs directory
```bash
cd /certs
```
- Establish config file
```bash
nano stunnel.conf
```
### Step 6. Write stunnel config
```bash
foreground = yes

[https]
accept = 4433
connect = 127.0.0.1:8000

cert = /certs/server.crt
key = /certs/server.key

CAfile = /certs/ca.crt
verify = 2
```
- accept = 4433: open TLS port for outside
- connect = 127.0.0.1:8000: transfer to HTTP server
- cert/key: server certificate
- CAfile: used to verify client
- verify=2: force client to have legal cert
### Step 7. Activate stunnel
```bash
stunnel4 stunnel.conf
```

## 5. Verification
### Step 1. Set the client's stunnel
```bash
docker exec -it client bash
```
```bash
apt update
apt install -y stunnel4 curl
```
```bash
mkdir -p /certs
cd /certs
```
```bash
docker cp server:/certs/ca.crt ./ca.crt
docker cp server:/certs/client.crt ./client.crt
docker cp server:/certs/client.key ./client.key

docker cp ./ca.crt client:/certs/
docker cp ./client.crt client:/certs/
docker cp ./client.key client:/certs/
```
### Step 2. Establish client stunnel config
Client:
```bash
nano /certs/stunnel.conf
```
```bash
client = yes
foreground = yes

[https]
accept = 127.0.0.1:9999
connect = server:4433

cert = /certs/client.crt
key = /certs/client.key

CAfile = /certs/ca.crt
```
### Step 3. Activate client stunnel
```bash
stunnel4 /certs/stunnel.conf
```
### Step 4. Open another terminal, use curl test
```bash
docker exec -it client bash
```
```bash
curl http://localhost:9999
```
### Step 5. tcpdump
Open a new terminal
```bash
docker exec -it server bash
```
```bash
apt install -y tcpdump
```
```bash
tcpdump -i any port 4433 -w capture.pcap
```
In client
```bash
curl http://localhost:9999
```
Stop tcpdump
```bash
Ctrl + C
```
Pull the file out (PowerShell)
```bash
docker cp server:/certs/capture.pcap .
```

