<h1 align="center">Multi-Node Cassandra Cluster (Docker)</h1>

This project provides a containerized environment for deploying a high-availability Apache Cassandra 4.1 cluster using Docker Compose. It is designed to demonstrate distributed database orchestration, seed-node synchronization, and persistent storage management.

## Architecture

The cluster consists of three nodes sharing a bridge network:

- cassandra-seed: The primary seed node used for cluster initialization and node discovery.

- cassandra1: A secondary node synchronized with the seed.

- cassandra2: A tertiary node synchronized with the seed.

## Key Features

- Seed-Node Configuration: Implements the CASSANDRA_SEEDS environment variable to ensure proper cluster gossip and synchronization.

- Persistent Storage: Utilizes Docker Volumes (cassandra_data_seed, cassandra_data_1, cassandra_data_2) to ensure data persists across container restarts.

- Network Isolation: All nodes communicate via a dedicated app-tier bridge network.

## How to Run

1 - Ensure you have Docker and Docker Compose installed.

2 - Clone this repo.

3 - Run the following command in your terminal:

```Bash
docker-compose up -d
```
Verify the cluster status:

```Bash
docker exec -it cassandra-seed nodetool status
```

## Technologies Used
- Apache Cassandra 4.1
- Docker & Docker Compose
- Nodetool (for cluster management)



