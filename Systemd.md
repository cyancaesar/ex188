Because Podman uses fork/model to run containers as a Linux command. Linux default service manager systemd can manages it.

Containers can be automatically started by Podman using `--restart=always` policy. To have containers with this restart policy, a systemd services needed to be enabled:

```sh
systemctl enable --now podman-restart
systemctl --user enable --now podman-restart
```

Any user command can be started as a user unit file. User unit files are dropped in `~/.config/systemd/user`.

Starting the user unit file: `systemctl enable --user`, a linger is required for that user to start the user unit files even if the user is not logged in.

Generating Podman systemd unit files:

```sh
podman generate systemd --name <container_name> -n --new --files
```

Auto-updating a managed container:

- Set a label to `io.containers.autoupdate=registry`
- Enable auto-update timer: `systemctl enable --now podman-auto-update.timer`
- `podman auto-update` can be used to manually trigger auto-update
- `podman auto-update --rollback` roll back