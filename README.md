# URL Shortener

A distributed, high-throughput URL shortening and redirection service built for **low-latency reads, high write concurrency, and traffic spikes**. The system uses Redis caching and asynchronous analytics processing to keep URL redirection fast even under heavy load.

## Overview

The URL Shortener is designed around a read-heavy architecture, where URL redirection is separated from analytics processing. Frequently accessed URLs are served directly from Redis, while click events are buffered and written to PostgreSQL asynchronously.

## Key Features

* **Base62 Short-Code Generation:** Maps auto-incrementing 64-bit IDs to compact Base62 URL codes for efficient and collision-resistant short links.
* **Multi-Tier Cache-Aside Architecture:** Uses Redis to cache frequently accessed URLs and reduce database lookups, enabling low-latency redirection.
* **Asynchronous Click Analytics:** Buffers click events in memory and batches database writes to prevent PostgreSQL connection saturation during traffic spikes.
* **High-Concurrency Handling:** Tested with Apache Bench and designed to sustain **5,000+ requests/second** under high concurrent traffic.
* **Data Integrity & Expiration:** Uses PostgreSQL indexes for efficient redirect lookups and TTL-based cache invalidation to keep cached data consistent.

## Tech Stack

* **Backend:** Node.js, Express.js, TypeScript
* **Cache:** Redis
* **Database:** PostgreSQL
* **Benchmarking:** Apache Bench
* **Containerization:** Docker
