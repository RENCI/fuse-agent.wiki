## Installation and setup
* [docker engine](https://docs.docker.com/engine/install/)
* [docker desktop](https://docs.docker.com/engine/install/) (optional)
* [docker-compose](https://docs.docker.com/compose/install/)
* [docker volumes](https://docs.docker.com/storage/volumes/) - setup


## Troubleshooting

* [List](https://docs.docker.com/engine/reference/commandline/logs/) docker containers: `docker container ls`
* [List](https://docs.docker.com/engine/reference/commandline/volume_ls/) docker volumes: `docker volume ls [OPTIONS]`
* [Diagnose](https://docs.docker.com/engine/reference/commandline/logs/) container errors: `docker logs [OPTIONS] CONTAINER_ID`
* [Data](https://docs.docker.com/engine/reference/commandline/stats/) stream of running containers: ` docker stats [OPTIONS] [CONTAINER_ID]`
* `docker volume` errors:
   * `docker volume create` does not throw an error even if `/path/to/volume` for `device` parameter is incorrectly specified, but can fail with `No such file or directory`. To fix:
      * [Stop](https://docs.docker.com/engine/reference/commandline/container_stop/) running containers associated with the volume.
      * [Delete](https://docs.docker.com/engine/reference/commandline/container_prune/) unused containers: `docker container prune`.
      * [Recreate](https://docs.docker.com/engine/reference/commandline/volume_create/) the docker volumes by specifying the correct path.
   * Check if docker volume has mounted correctly: 
     ```
     docker run --rm -i -v={host-volume-path}:{container-volume-path} busybox find {container-volume-path} -type f - maxdepth 4
     ```
     This runs the linux command [find](https://man7.org/linux/man-pages/man1/find.1.html) on `{container-volume-path}` dir tree using [busybox](https://hub.docker.com/_/busybox), and lists files up to 4 levels of depth.