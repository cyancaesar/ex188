# Containerfile

A Containerfile just like a Dockerfile, contains instructions to build the image.

Red hat provides the Universal Base Image (UBI) with different versions:

- `standard`: standard image, contains most Linux utilities
- `init`: running multiple applications on one container through systemd
- `minimal`: uses microdnf package manager
- `micro`:  smallest UBI, no package manager included

Building an image: `podman build -t image:name .`

Containerfile instructions that are commonly used:

- `FROM`:  base image to use
- `WORKDIR`: sets a working directory for all next instructions
- `COPY`: copies files from the host to the image
- `ADD`: copies files from host or URL, or unpacks files from tar achieves
- `RUN`: runs a command while building the image
- `ENTRYPOINT`: defines default command to use when running the image in a container
- `CMD`: specifies a command to run while running the image
- `USER`: defines the user account that runs the container command
- `LABEL`: defines a key-value pair
- `EXPOSE`: shows which port is exposed by the container
- `ARG`: defines arguments when building the image
- `ENV`: sets environment variables for use in the container
- `VOLUME`: specifies bind-mount volume

## Multi-stage Builds

Multi-stage build is used to separate build layers into stages for optimization purposes.

```dockerfile
FROM busybox AS builder
WORKDIR /appfiles
RUN     sh -c "echo 'echo hello world' > hellofile" && \
        chmod +x hellofile

FROM alpine
RUN apk add nmap
WORKDIR /root
COPY --from=builder /appfiles/hellofile ./
CMD ["sh", "-c", "./hellofile"]
```

## Volume

`VOLUME` keyword on Containerfile only tells that the mount point only meant for persistence, the actually mounting of a volume a volume happens when running a container and specify the volume mount point.

## CMD and ENTRYPOINT

Containers are used to start a command and this command can be either specified with `ENTRYPOINT` and `CMD`.

`CMD` can be overwritten to run something else like `podman run -it nginx sh`, this will shell instead of nginx daemon.

If `ENTRYPOINT` is specified, then it will not be overwritten, in fact, it will be appended as an argument.

## ARG and ENV

`ARG` is an environment variable that is used during the build process. Instead of declaring the `ARG` inside a Containerfile, one can use `--build-args KEY=VAL` option.

```dockerfile
FROM ubi9/ubi
ARG arguser
ENV user=${arguser}
RUN touch /tmp/${user}
CMD ls -l /tmp
```

`podman build --build-args arguser=deployer -t argtest .`

## Container User ID

Because Podman containers can be started as a rootless container, the containerized process doesn't use the host Linux root user and even the root user inside the container is **mapped** to a non-root user outside the container. This is a default behavior of Podman to run a rootless container if it is started by non-root users.

All of this because of **namespaces**. A container root user has their own restricted namespace and can never get out of it.

Many pre-built images are run as root by default.

So, a user mapping happens when a non-root users start a container and mapped to a user on the host OS.

Container user id 0 maps to the UID of the user that started the container. While other users in the container are mapped to ID+99999 on the host:
- MySQL user with UID of 27 in the container gets a UID 100026 on the host.


> [!note] Note
> Because root container process maps to the UID of the user who ran the container, no permissions modification are need to directories that provides a bind-mount to the container.
> While, non-root maps to a dynamically generated UID, you need to modify the ownership of such a directory to that dynamically generated UID to suffice the permissions for container access.


`/etc/subuid` and `/etc/subgid` contains the name of the current user, the starting of dynamic UID on the host (100000), and the number of UIDs available (65536).

`podman top <container_id> huser user` to verify mappings.

Playing around this concept, I have this 2 Containerfile images:

```dockerfile
# root image
FROM ubi9/ubi
CMD ["sleep", "3600"] # run for 3600 seconds
```

```dockerfile
# non-root image, runs as user `sleeper`
FROM ubi9/ubi
RUN useradd sleeper
USER sleeper
CMD ["sleep", "3600"] # run for 3600 seconds
```

Building the first image: `podman build -t sleeper:root .` and the second image: `podman build -t sleeper:non-root .`

Run the first image: `podman run -d --name sleeper-root sleeper:root`. Verify that user is root `podman inspect sleeper-root | grep User`.

Get inside the container and view the user id: `podman exec -it sleeper-root sh`, `id` will show the running user is root with uid of 0, now view `/etc/subuid`:

```
cyan:100000:65536
```

This means the dynamically generated user id starts from 100000, and 65536 uid can be generated.

Use `podman top sleeper-root huser user` to verify mapping:

```
HUSER       USER
1000        root
```

This means that the container user `root` has the uid of 0, maps to the `cyan` user which is `1000`.

Now with a non-root container:

`podman run -d --name sleeper-nonroot sleeper:non-root`, and viewing the uid inside the container will show `sleeper` user has the uid of 1000.

`podman top sleeper-nonroot huser user` shows:

```
HUSER       USER
100999      sleeper
```

The host user id because of `id + 99999 = 1000 + 99999 = 100999`.

## Private Registries

A private registry can be created for more secure locations of images that are used internally.

To run a registry server, run a `registry` image. And to publish the image to the private registry, tag the image with the registry location: `podman tag busybox:latest localhost:5000/busybox:latest`.

Public registries should use TLS certificate for security, while private is not mandatory. Configuring registry for insecure access on `/etc/containers/registries.conf.d/registry.conf` append this content:

```ini
[[registry]]
location = "localhost:5000"
insecure = true
```

Or with this option `--tls-verify=[false|true]`