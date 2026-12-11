FROM python:3.15-alpine@sha256:b46dfd4fb463bacd6f036b9d3aa7022cd407eefcee67e238ae25d8ce5817b4e3

WORKDIR /app
COPY probe.py /app/probe.py

EXPOSE 53/udp 8080/tcp
ENTRYPOINT ["python", "/app/probe.py"]
