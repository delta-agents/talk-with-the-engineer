ARG PIXI_VERSION=0.86.0
FROM ghcr.io/prefix-dev/pixi:${PIXI_VERSION}-jammy

RUN apt-get update && apt-get install -y --no-install-recommends curl && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# src/ is nodig voor pixi install: het project zelf is een editable pypi-dependency.
COPY LICENSE README.md pixi.toml pixi.lock ./
COPY src/ src/
RUN pixi install --locked

COPY env/ env/
COPY data/ data/
COPY scripts/ scripts/
RUN mkdir -p logs

EXPOSE 8000

HEALTHCHECK CMD curl --fail http://localhost:8000/docs

ENTRYPOINT ["pixi", "run", "start"]
