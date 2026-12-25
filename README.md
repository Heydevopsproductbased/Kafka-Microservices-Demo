# Kafka Microservices Demo

A Spring Boot producer and consumer that pass messages through Kafka. The consumer saves each message to MariaDB.

```mermaid
flowchart LR
    U[HTTP request] --> P[Producer] -->|demo-topic| K[Kafka] --> C[Consumer] --> D[(MariaDB)]
```

## What is here

- `app/Producer/`: `GET /publish?message=...` on port 8081
- `app/Consumer/`: listens on `demo-topic` and stores messages
- `docker-compose.yml`: Kafka with ZooKeeper, Kafdrop, MariaDB and both services
- `infra/`, `kind-config.yaml`: early Kubernetes manifests for a Strimzi Kafka cluster and topics. The services are not deployed to Kubernetes yet.
- `Screenshots/`: a message being sent and received

## Run it with Docker Compose

Needs Java 17, Maven and Docker.

```bash
(cd app/Producer && mvn -DskipTests package && docker build -t flight-producer:latest .)
(cd app/Consumer && mvn -DskipTests package && docker build -t flight-consumer:latest .)
docker compose up -d
```

```bash
curl "http://localhost:8081/publish?message=hello"
docker compose exec mysql-db mysql -uroot -proot flights -e "select * from messages"
```

The database password is for local use only.

## Roadmap

- [ ] Kubernetes manifests for both services
- [ ] Autoscaling on consumer lag with KEDA
- [ ] Prometheus and Grafana
- [ ] GitOps with Argo CD
- [ ] Tracing with Jaeger
