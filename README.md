# SDR++ Server

An AMD64 Docker image for running the SDR++ server with the SDRplay source plugin. The image uses Debian Trixie during the build and copies the required runtime files into a minimal `scratch` image.

## Project files

| File | Purpose |
| --- | --- |
| `Dockerfile` | Assembles the SDR++ executable, SDRplay API service, selected plugin and shared libraries. |
| `sdrpp.yml` | Compose service definition for the server. |
| `files/sdrpp.sh` | Starts the SDRplay API service and then the SDR++ server. |
| `files/conf.d/` | Default SDR++ configuration files copied into the image. |
| `66-sdrplay.rules` | Host-side USB device rule for SDRplay hardware. |
| `save/` | Older build files and a stored SDRplay installer. |

## Build

The Dockerfile targets Linux AMD64. It expects the licensed SDRplay API installer at `SDRplay/SDRplay_RSP_API-Linux-3.15.2.run` relative to the build context. The copy currently stored under `save/SDRplay/` is outside that expected location. Place the installer at the expected path before building, or update the Dockerfile's COPY source to match its location.

The build downloads the SDR++ Debian Trixie AMD64 nightly package from the upstream release URL in the Dockerfile. The nightly may change over time. SDRplay API software is subject to the vendor's license terms.

From the project directory, build the image with

```sh
docker build --platform linux/amd64 -t dgadams/sdrpp-server .
```

The build selects `sdrplay_source.so`. The current plugin loop does not copy `rtl_tcp_source` or the direct RTL-SDR plugin. The presence of other source configuration files does not add their plugins to the runtime image.

## Host prerequisite: udev rules

The SDRplay udev rule is necessary on the Linux host for the container to access the receiver. The project supplies `66-sdrplay.rules`. Ensure the host has the rule installed and applied before starting the container. The rule belongs on the host because the host manages USB devices.

## Run with Compose

Review the host-specific volume path in `sdrpp.yml`. The service maps the host USB bus into the container, publishes port 5259 and mounts the host SDR++ configuration directory at `/sdrpp/conf.d`. The host must provide the intended USB device and the mounted directory must contain suitable SDR++ settings.

```sh
docker compose -f sdrpp.yml up -d
docker compose -f sdrpp.yml logs -f
docker compose -f sdrpp.yml down
```

The Compose file enables an init process and uses `unless-stopped` restart behavior. The image health check tests the local port. It does not verify that a receiver is producing samples.

## Configuration

The image includes defaults from `files/conf.d/`. A bind mount at `/sdrpp/conf.d` replaces the directory visible to the application with the host directory. Settings saved there persist on the host across container restarts.

`config.json` holds general display and source settings. `sdrplay_config.json` stores SDRplay device selections and settings. Other JSON files contain settings for additional source types. Only plugins copied into the final image are available at runtime.

The startup script launches `sdrplay_apiService` in the background and uses `exec` to run SDR++ with `-s -r /sdrpp/conf.d`.

## References

- [SDR++](https://www.sdrpp.org/)
- [SDR++ releases](https://github.com/AlexandreRouma/SDRPlusPlus/releases)
- [SDRplay](https://sdrplay.com/)

SDR++ is created by Alexandre Rouma. The SDRplay API is provided by SDRplay.
