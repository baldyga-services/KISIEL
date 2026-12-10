FROM ubuntu:latest

RUN apt-get update \
    && apt-get install -y --no-install-recommends wget ca-certificates tar \
    && wget -q https://github.com/prometheus/node_exporter/releases/download/v1.13.1/node_exporter-1.13.1.linux-amd64.tar.gz \
    && tar xvfz node_exporter-1.13.1.linux-amd64.tar.gz \
    && rm -f node_exporter-1.13.1.linux-amd64.tar.gz \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /node_exporter-1.13.1.linux-amd64
CMD ["./node_exporter"]
