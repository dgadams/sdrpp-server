# SDR++ Server

Run the AMD64 SDR++ server using the prebuilt Docker Hub image `dgadams/sdr-server`. The project also contains the Dockerfile used to assemble an image with SDRplay, RTL-SDR and RTL-TCP source plugins.

## Host prerequisite: udev rules

The SDRplay udev rule is necessary on the Linux host for the container to access the receiver. The project supplies `66-sdrplay.rules`. Ensure the rule is installed and applied on the host before starting the container.

## Run the prebuilt image

Pull the image from Docker Hub

```sh
docker pull dgadams/sdr-server
```

In `sdrpp.yml`, set the service's `image` field to `dgadams/sdr-server`. The checked-in file currently references `dgadams/sdrpp-server`. Also review the host path for the SDR++ configuration directory. The service maps the USB bus and publishes port 5259.

Start, inspect and stop the service with

```sh
docker compose -f sdrpp.yml up -d
docker compose -f sdrpp.yml logs -f
docker compose -f sdrpp.yml down
```

The Compose service enables an init process and uses `unless-stopped` restart behavior. The image health check tests the local port. It does not verify that a receiver is producing samples.

## Configuration

The image includes defaults from `files/conf.d/`. The bind mount at `/sdrpp/conf.d` replaces the directory visible to the application with the host directory. Settings saved there persist on the host across restarts. Use settings appropriate to the connected receiver.

The SDRplay, RTL-SDR and RTL-TCP source plugins are included. RTL-TCP receives samples from a separate RTL-TCP server.

## Optional local build

A local build is only needed when changing the image. The Dockerfile targets Linux AMD64 and expects the licensed SDRplay API installer at the path specified by its COPY instruction. It downloads the upstream SDR++ nightly package, which may change over time.

```sh
docker build --platform linux/amd64 -t dgadams/sdr-server .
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

- [Docker Hub image](https://hub.docker.com/r/dgadams/sdr-server)
- [SDR++](https://www.sdrpp.org/)
- [SDR++ releases](https://github.com/AlexandreRouma/SDRPlusPlus/releases)
- [SDRplay](https://sdrplay.com/)

SDR++ is created by Alexandre Rouma. The SDRplay API is provided by SDRplay.
