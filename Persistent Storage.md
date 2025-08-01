By default we know that containers are ephemeral, meaning every data that is written inside, will vanish once the container is stopped.

These modifications are written to a small read/writeable layer that is added on top of the container filesystem layers, which is inefficient.

Podman offers a direct access to persistent host storage using volumes and bind mounts.
- Volumes are Podman objects that can be used by container
- Bind mounts are data mounts managed by users

Accessing the host storage requires the container UID to have a sufficient permissions.

To create a bind-mount, `-v` option, or `--mount` option are used to mount persistent data.

Volumes, are independent objects, managed by Podman. Use `podman volume create` to create a volume, where persistent storage space is automatically allocated. It can refers to a local host-based storage, or NFS shared storage.

Importing and exporting volume data:
- `podman volume import`: can be used to import data from a tar archive into a volume
- `podman volume export --output`: exports volume data into a tar archive

## Permissions

New namespace is created when a container is started. The container UID must have the sufficient permissions on that newly created namespace.

`podman unshare` provide a solution to access the container namespace, that you can make stuff on it, like monitor the permissions, granting permissions.

## SELinux

Containers are started with the `container_t` context type, for directories mounted by containers, it needs to be `container_file_t` context type.

`:Z` argument can be used with  `-v` option when running container, to let Podman take care of SELinux. It sets the context label and also separate category label to separate containers.