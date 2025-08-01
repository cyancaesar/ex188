Run an nginx container, and create a file to `/tmp/data` with any text. Create a new image call it newnginx, that is based on the container image with the changes.

```sh
podman run -d --name mynginx -p 8000:8080 docker.io/library/nginx
podman exec -it mynginx bash
echo hi > /tmp/data
exit

podman commit mynginx newnginx
```
