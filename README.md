# SDR++ Server

Run the AMD64 SDR++ server using the prebuilt Docker Hub image `dgadams/sdrpp-server`. The project also contains the Dockerfile used to assemble an image with SDRplay and RTL-SDR source plugins.

## Host prerequisite: udev rules

The SDRplay udev rule is necessary on the Linux host for the container to access the receiver. The project supplies `66-sdrplay.rules`. Ensure the rule is installed and applied on the host before starting the container.

Contents of `66-sdrplay.rules`

```udev
SUBSYSTEMS=="usb", ATTRS{idVendor}=="1df7", MODE="0666"
```

## Run the prebuilt image

Compose pulls the image from Docker Hub if it is missing locally.

The supplied `sdrpp.yml` maps the USB bus and publishes port 5259. Review the host configuration directory in the volume mount before starting the service.

Start, inspect and stop the service with

```sh
docker compose -f sdrpp.yml up -d
docker compose -f sdrpp.yml logs -f
docker compose -f sdrpp.yml down
```

The Compose service enables an init process and uses `unless-stopped` restart behavior. The image health check tests the local port. It does not verify that a receiver is producing samples.

## Configuration

The volume entry `/home/doug/.sdr++:/sdrpp/conf.d` maps a directory on the Docker host to the configuration directory inside the container. The left side is the host path and the right side is the container path. Change the left side to the absolute path of your own SDR++ settings directory.

The mounted directory replaces the image's defaults at that location. Prepare it with a suitable `config.json` and source settings for your receiver before starting the service. The project includes defaults under `files/conf.d/` that can be used as a starting point. The container needs to be able to read and write the mounted directory so SDR++ can save changes.

Settings saved in the mounted directory remain on the host when the container stops or is recreated. Keep a backup if you want to preserve a known working configuration.

The SDRplay and RTL-SDR source plugins are included.

## Optional local build

A local build is only needed when changing the image. The Dockerfile targets Linux AMD64 and expects the licensed SDRplay API installer at the path specified by its COPY instruction. It downloads the upstream SDR++ nightly package, which may change over time.

```sh
docker build --platform linux/amd64 -t dgadams/sdrpp-server .
```

The build includes `librtlsdr0` and collects the runtime dependencies of the selected binaries and plugins. SDRplay API software is subject to the vendor's license terms.

## Project files

| File | Purpose |
| --- | --- |
| `Dockerfile` | Optional image assembly. |
| `sdrpp.yml` | Compose service definition. |
| `files/sdrpp.sh` | Starts the SDRplay API service and SDR++. |
| `files/conf.d/` | Default SDR++ settings. |
| `66-sdrplay.rules` | Required host-side SDRplay USB rule. |

## References

- [Docker Hub image](https://hub.docker.com/r/dgadams/sdrpp-server)
- [SDR++](https://www.sdrpp.org/)
- [SDR++ releases](https://github.com/AlexandreRouma/SDRPlusPlus/releases)
- [SDRplay](https://sdrplay.com/)

SDR++ is created by Alexandre Rouma. The SDRplay API is provided by SDRplay.
