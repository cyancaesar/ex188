- Run all tasks as a user `regular`
- Run `bitnami/mariadb` container image as a rootless container with the name `booksdb` with the requirements:
	- `mariavol` volumes bind to the container directory `/var/lib/mysql`
	- Expose the port 3206
	- `MARIADB_ROOT_PASSWORD` set to `password`
	- Maximum memory usage of 128MiB
- Auto start with systemd, even when the user `regular` is not logged in

Pull MariaDB image:

```sh
podman pull docker.io/bitnami/mariadb
```

Create a volume:

```sh
podman volume create mariavol
```

Run the container:

```sh
podman run -d \
--name booksdb \
-p 3206:3306 \
-v mariavol:/var/lib/mysql:Z \
-m 128m \
-e MARIADB_ROOT_PASSWORD=password \
docker.io/bitnami/mariadb
```

Generate a systemd user unit file:

```sh
sudo loginctl enable-linger regular
mkdir -p ~/.config/systemd/user; cd ~/.config/systemd/user
podman generate systemd booksdb -n --new --files
systemctl --user enable --now container-booksdb.service
```