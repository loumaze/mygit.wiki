Ubuntu Server preparation
----------------------------------------------------------------------

##I - Install docker 

```sh
sudo apt-get update
```
```sh
sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
```

```sh
sudo apt-add-repository 'deb https://apt.dockerproject.org/repo ubuntu-xenial main'
```
```sh
sudo apt-get update
```
```sh
apt-cache policy docker-engine
```

```sh
sudo apt-get install -y docker-engine
```

```sh
sudo usermod -aG docker $(whoami)
```

## II - Install docker-compose

``sh
sudo curl -L "https://github.com/docker/compose/releases/download/1.9.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
``

``sh
sudo chmod +x /usr/local/bin/docker-compose
``


## III - Installing rancher

`docker-compose.yml`:

``sh
nginx-proxy:
  image: jwilder/nginx-proxy:latest
  ports:
   - "80:80"
   - "443:443"
  volumes:
    - '/home/docker/nginx-proxy/ssl:/etc/nginx/certs:ro'
    - '/etc/nginx/vhost.d'
    - '/usr/share/nginx/html'
    - '/var/run/docker.sock:/tmp/docker.sock:ro'
letsencrypt-nginx-proxy-companion:
  image: jrcs/letsencrypt-nginx-proxy-companion:latest
  volumes_from:
    - nginx-proxy
  volumes:
    - '/home/docker/nginx-proxy/ssl:/etc/nginx/certs:rw'
    - '/var/run/docker.sock:/var/run/docker.sock:ro'
rancher-server:
  image: rancher/server:latest
  environment:
    VIRTUAL_PORT: 8080
    VIRTUAL_HOST: rancher.guittonalexandre.me
    LETSENCRYPT_HOST: rancher.guittonalexandre.me
    LETSENCRYPT_EMAIL: guittonalexandre@outlook.fr
  volumes:
    - '/home/docker/rancher-server/mysql:/var/lib/mysql:rw'
``
Attention : bien spécifier le bon `VIRTUAL_HOST` et `LETSENCRYPT_HOST`

``sh
$ docker-compose up -d
``

Sinon pour lancer rancher la version normale : 

```sh
cd /var/lib
```

```sh
mkdir data
```

```sh
mkdir rancher
```

```sh
docker run -d --name rancher-server -p 8080:8080 --restart=always -v /var/lib/data/rancher:/var/lib/mysql rancher/server
```

