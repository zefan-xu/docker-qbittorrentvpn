FROM python:3.15-alpine@sha256:730e98cd3e2b865e159a374ae3297bb811cee716e94bb027865e53ea805b4614

WORKDIR /app
COPY server.py /app/server.py

EXPOSE 8080/tcp
ENTRYPOINT ["python", "/app/server.py"]
