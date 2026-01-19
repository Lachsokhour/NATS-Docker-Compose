# NATS Server with Docker Compose

This project provides a production-ready NATS server configuration using Docker Compose.

## Features

- **JetStream Enabled**: Persistent messaging and streaming support.
- **Monitoring**: HTTP monitoring enabled on port `8222`.
- **Persistence**: Data is persisted in a Docker volume.
- **NATS Box**: A sidecar container with NATS CLI tools for testing and debugging.

## Getting Started

### 1. Start the server

```bash
docker-compose up -d
```

### 2. Check the logs

```bash
docker-compose logs -f nats
```

### 3. Access Monitoring

Open your browser and navigate to:
[http://localhost:8222/varz](http://localhost:8222/varz)

### 4. Use NATS Box CLI

You can run NATS commands using the `nats-box` container:

```bash
# Publish a message
docker exec -it nats-box nats pub hello "world"

# Subscribe to a message
docker exec -it nats-box nats sub hello
```

## Configuration

The server configuration is located in `nats.conf`. You can adjust:

- Performance limits (payload size, connections)
- JetStream storage limits
- Logging levels
