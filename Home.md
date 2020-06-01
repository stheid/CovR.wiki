# deploying

Domain is at sheid.de

inside tmux:

```
$ docker run -d -p 80:80 -v /var/run/docker.sock:/tmp/docker.sock:ro jwilder/nginx-proxy
$ docker run -e VIRTUAL_HOST=covr.sheid.de stefanheid/covr:latest
```

or with docker compose

https://github.com/nginx-proxy/nginx-proxy#docker-compose