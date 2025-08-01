Start a container registry with the name registry and expose port 5000. Ensure it is automatically started, and upload some images.

```sh
podman run -d --name registry -p 5000:5000 docker.io/library/registry
```

```sh
mkdir -p ~/.config/systemd/user
podman generate systemd registry -n --new --files

# Don't forget to linger the user
systemctl --user enable --now container-registry.service
podman tag task2:latest localhost:5000/task2
podman push localhost:5000/task2:latest
```

`/etc/container/registries.conf.d/registry.conf`:

```ini
[[registry]]
location = "localhost:5000"
insecure = true
```