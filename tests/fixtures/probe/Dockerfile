FROM python:3.15-alpine@sha256:79defbca72fb1a8063ec7d9e3da7d071d90ffffcb6b4672d3f86f49c3bafd161

WORKDIR /app
COPY probe.py /app/probe.py

EXPOSE 53/udp 8080/tcp
ENTRYPOINT ["python", "/app/probe.py"]
