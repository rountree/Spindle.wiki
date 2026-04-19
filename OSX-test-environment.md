Start from the root of the spindle repo.

To build the image and bring up the container:
```
cd containers/spindle-serial-ubuntu
docker compose --progress=plain build
docker compose up -d --wait
```

Log in:
```
docker exec -it spindlenode bash
```

Teardown:
```
docker compose down
```

On OSX + Apple Silicon, that container runs underneath another Linux container.  The supervisor container can be accessed via:
```
docker run -it --privileged --pid=host alpine nsenter -t 1 -m -u -i -n -p -- sh
```

Changes in (say) the `/proc` filesystem in the supervisor will show up in the Spindle container, allowing the Spindle container to (say) get the benefit of a modified `/proc/sys/kernel/core_pattern` without having to run in privileged mode.

