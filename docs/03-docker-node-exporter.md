# 03: Docker and node_exporter

**Goal:** run node_exporter in a container and read a machine's metrics over HTTP.

## Why a container

A container starts in seconds and needs far fewer resources than a VM. node_exporter offers the machine's metrics on port 9100, which Prometheus will later pull.

## Setup

Installed Docker on the PC by following the [official guide](https://docs.docker.com/engine/install/ubuntu/), then:

```bash
sudo usermod -aG docker $USER
sudo su - $USER        # new login so the group applies
```

**Caution:** members of the `docker` group effectively have root access.

`Dockerfile` (for the Raspberry Pi, `arm64`):

```dockerfile
FROM ubuntu:latest
RUN apt-get update \
    && apt-get install -y --no-install-recommends wget ca-certificates tar \
    && wget -q https://github.com/prometheus/node_exporter/releases/download/v1.13.1/node_exporter-1.13.1.linux-arm64.tar.gz \
    && tar xvfz node_exporter-1.13.1.linux-arm64.tar.gz \
    && rm -f node_exporter-1.13.1.linux-arm64.tar.gz \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /node_exporter-1.13.1.linux-arm64
CMD ["./node_exporter"]
```

On an `x86_64` PC, replace `arm64` with `amd64`.

Build and run:

```bash
docker build -t node_exporter .
docker run -d -p 9100:9100 node_exporter:latest
```

## Test

From the PC:

```bash
curl http://<pi-ip>:9100/metrics > malina_metrics.txt
grep "node_boot" malina_metrics.txt
grep "node_time_seconds" malina_metrics.txt
```

After stopping the container on the PC, `curl` fails with `Failed to connect`.

## Reading metrics

- `# HELP` describes the metric, `# TYPE` gives its type
- `node_*` metrics come from the node collectors, `process_*` and `go_*` describe the exporter itself
- Uptime in seconds = `node_time_seconds` - `node_boot_time_seconds`

## Open items

- [ ] Check which metrics describe the container instead of the Pi
- [ ] Port 9100 has no authentication here: decide who should be able to reach it
- [ ] Add Prometheus