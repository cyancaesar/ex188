- Create a custom image with the name "task2" with the requirements:
	- `bitnami/mariadb` as a base image
	- Defines the argument `DB_PASSWORD`
	- The value of the argument is "task2db" and passed at the build time
	- The argument is used in the environment variable `MARIADB_ROOT_PASSWORD`
- Run the container "task2" and expose the port 3306 on port 3307


Containerfile:

```dockerfile
FROM docker.io/bitnami/mariadb
ARG DB_PASSWORD
ENV MARIADB_ROOT_PASSWORD=${DB_PASSWORD}
EXPOSE 3306
```

Run the container

```sh
podman run -d --name task2 -p 3307:3306 task2
```

