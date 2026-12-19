# Spring Boot Kafka Producer (`employee-re-topic`)

A production-configured Spring Boot Kafka Producer that creates `employee-re-topic` automatically and publishes `Employee` JSON messages asynchronously with idempotency, compression, batching, timeouts, and callback handling.

## Prerequisites
- Java 17+
- Maven 3.8+
- Running Apache Kafka broker on `localhost:9092`

## Run the Application
```bash
mvn spring-boot:run
```

## Key Producer Configurations (`application.yml`)
- **Idempotency:** `enable.idempotence=true`, `acks=all`, `max.in.flight.requests.per.connection=5`
- **Retries & Timeouts:** `retries=2147483647`, `delivery.timeout.ms=120000`, `request.timeout.ms=30000`, `retry.backoff.ms=1000`, `max.block.ms=60000`
- **Throughput & Compression:** `compression-type=snappy`, `batch-size=16384`, `linger.ms=20`, `buffer-memory=33554432`
- **Topic Auto-Creation:** `employee-re-topic` with 3 partitions, 1 replica, and 7-day retention
