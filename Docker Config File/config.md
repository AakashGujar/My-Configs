## Docker Debs:

```bash
apt-get download docker-ce docker-ce-cli containerd.io docker-compose-plugin docker-buildx-plugin docker-ce-rootless-extras
```

```bash
docker pull nginx:1.27.4-alpine && docker save -o nginx-1.27.4-alpine.tar nginx:1.27.4-alpine
```

```bash
sudo dpkg -i *.deb && sudo apt-get install -f
```

```bash
docker load -i nginx:1.27.4-alpine.tar
```
## Dockerizing

```bash
docker build -t mynginx .
```

```bash
docker run -d -p 888:80 -v /opt/ui/build:/usr/share/nginx/html -v /opt/ui/nginx.conf:/etc/nginx/conf.d/default.conf -v /etc/certs:/etc/certs:ro --name myuiv1 mynginx
```
