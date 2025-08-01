Use `podman-compose` to create a podman services with the requirements:
- A network with the name _micronet_ is created and all services attached to this network
- A volume named _microvol_
- A service named frontend that starts `docker.io/bitnami/nginx` with the default port 8080 available on port 8000
- A service named backend that starts `docker.io/bitnami/mariadb` with environment variable `MARIADB_ROOT_PASSWORD` set to "password"

```yaml
services:
  frontend:
    image: docker.io/bitnami/nginx
    container_name: frontend
    ports:
      - '8181:8080'
    network: micronet

  backend:
    image: docker.io/bitnami/mariadb
    container_name: backend
    ports:
      - '3306:3306'
    environment:
      MARIADB_ROOT_PASSWORD: password
    network: micronet

networks:
  micronet: {}

volumes:
  microvol: {}
```

