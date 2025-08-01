- Create a custom container image with the named **touchfile**, based on UBI image.
- The image runs as the user **fileman** with the UID 1111.
- The container image should create an empty file on `/data/newfile`
- Run a container with the name **filecreate** that bind-mount ~/data to /data directory in the container.

Containerfile:

```docker
FROM registry.access.redhat.com/ubi9/ubi

RUN useradd -u 1111 fileman && mkdir /data && chown fileman:fileman /data
USER fileman

CMD ["/usr/bin/touch", "/data/newfile"]
```

Build image:

```sh
podman build -t touchfile .
```

Create data directory and set the permissions:

```sh
mkdir ~/data
podman unshare chown 1111 ~/data
```

Run the container and verify

```sh
podman run -d --name filecreate -v ~/data:/data:Z touchfile:latest
ls ~/data # should show `newfile` file
```