## Connect to Running Containers

`podman exec` is used to connect to running containers by running commands included in the container image.

But, if command is not available in the container, use `sudo nsenter` to allow running commands from the host within the container namespace.

To enter the container namespace, find the container process ID first: `podman inspect <container> --format '{{.State.Pid}}'`

`sudo nsenter -n -t <container_pid> <command>` to run a host command inside the container.