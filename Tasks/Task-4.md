Run a container "task4" based on the UBI image, and restrict its memory to 1GiB. From the host run the `free` command to verify available memory in the container

```sh
podman run -d --name ubi -m 1G registry.access.redhat.com/ubi9/ubi sleep 3600
```

```sh
podman inspect --format '{{.State.Pid}}'
sudo nsenter -n -t 116283 free
```
