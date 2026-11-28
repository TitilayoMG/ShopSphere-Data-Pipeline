# ShopSphere | Data Engineering Project

## Overview

ShopSphere is a data engineering project focused on designing, building, and managing reliable, containerised data pipelines.

The repository contains two distinct data engineering implementations, each addressing different pipeline orchestration, data integration, and workflow management challenges.

The projects demonstrate practical experience in building modular Python pipelines, containerisation with Docker, multi-source data ingestion, data transformation, object storage, analytical warehouse loading, workflow tracking, and failure recovery.

Both implementations use a locally containerised environment to simulate real-world data engineering workflows.

---
## Projects

### 1. ShopSphere Multi-Source ETL Data Pipeline

ShopSphere is a batch ETL pipeline designed to consolidate data from three heterogeneous source systems into a centralised PostgreSQL analytical warehouse.

The pipeline integrates data from:
* PostgreSQL: Relational data from an e-commerce transactional database.
* MongoDB: Event-based and document-oriented data.
* SwiftDrop REST API: External logistics and delivery data.

The pipeline follows an Extract → Transform → Load architecture, using MinIO, an S3-compatible object storage solution, as an intermediate staging layer between processing stages.

Extracted source data is first persisted in MinIO before being transformed and prepared for loading into the analytical warehouse.

A control schema tracks pipeline execution and processing states, supporting execution monitoring, incremental processing, and safe recovery after failures.

Key Engineering Concepts:
* Multi-source data ingestion.
* Batch ETL pipeline development.
* Integration of relational, document-oriented, and REST API data sources.
* MinIO object storage and data staging.
* Data transformation and warehouse loading.
* Pipeline execution tracking and control tables.
* Watermark management and failure recovery.

Detailed Documentation: [`ShopSphere ETL Pipeline`](pipeline/postgres_pipeline/README.md)

---
### 2. Multi-Pipeline Docker Execution Framework

This implementation explores how multiple independent data pipelines can be packaged and executed through a single Docker image.

Rather than maintaining separate Docker images for individual pipelines, the framework uses a shared container image to execute different pipelines based on the arguments passed at runtime.

Each pipeline is independently structured and manages its own end-to-end execution lifecycle, including:
* Extraction: Retrieving data from source systems.
* Staging: Persisting extracted data for subsequent processing.
* Transformation: Applying the required data processing and transformation logic.
* Loading: Loading processed data into the target destination.
* Watermark Tracking: Maintaining processing checkpoints to manage incremental execution.
* Control-Table Logging: Recording pipeline execution details and processing states for tracking and monitoring.

The Docker image uses entrypoint.sh as its entry point, allowing pipeline-specific arguments supplied through docker run to determine which pipeline is executed.

Key Engineering Concepts:
* Docker image design and containerisation.
* Modular and reusable pipeline architecture.
* Runtime argument handling.
* Independent pipeline execution.
* Incremental data processing and watermark management.
* Pipeline execution tracking and control-table management.

Detailed Documentation: [`Multi-Pipeline Implementation`](pipeline/README.md)

---
## Architecture and Infrastructure

The project uses Docker Compose to provision and manage the local infrastructure and supporting services.

The environment includes:

Component | Purpose
PostgreSQL | Source transactional database and analytical warehouse
MongoDB | Document-oriented source data
FastAPI | Mock SwiftDrop logistics API
MinIO | S3-compatible object storage and data staging
Python | Pipeline development and data processing
Docker | Application containerisation
Docker Compose | Local infrastructure orchestration

Basic Architecture

```mermaid
flowchart LR
    PG[(PostgreSQL Source)]
    MG[(MongoDB Source)]
    API[SwiftDrop FastAPI]
    PIPE[Python Pipelines]
    LAKE[(MinIO Data Lake)]
    WH[(PostgreSQL Warehouse)]
    PG --> PIPE
    MG --> PIPE
    API --> PIPE
    PIPE --> LAKE
    LAKE --> PIPE
    PIPE --> WH
```

## Prerequisites

- Docker and Docker Compose
- Git

## Setup

Create the local environment file:

```bash
cp .env.example .env
```

Start all services:

```bash
docker compose up -d --build
```

Check service status:

```bash
docker compose ps
```

View logs for the API:

```bash
docker compose logs mock-api
```

## Service Access

Source PostgreSQL is exposed on localhost port `5433`:

```bash
docker compose exec source-postgres psql -U shopsphere_user -d shopsphere
```

Warehouse PostgreSQL is exposed on localhost port `5434`:

```bash
docker compose exec warehouse-postgres psql -U warehouse_user -d shopsphere_warehouse
```

MongoDB is exposed on localhost port `27018`:

```bash
docker compose exec source-mongodb mongosh -u shopsphere_mongo -p shopsphere_mongo_password --authenticationDatabase admin shopsphere_events
```

FastAPI documentation is available at [http://localhost:8000/docs](http://localhost:8000/docs).

MinIO console is available at [http://localhost:9001](http://localhost:9001) with the development credentials in `.env.example`.

## MinIO Buckets

Buckets are not created automatically. Decide how you want to organize object storage for your pipeline design, then create the required buckets through the MinIO console or with a MinIO client.

## Stop and Reset

Stop containers while keeping volumes:

```bash
docker compose down
```

Delete containers and local volumes, then start from a clean state:

```bash
docker compose down -v
docker compose up -d --build
docker compose up --build pipeline
```

## Engineering Focus

These implementations demonstrate practical application of core data engineering principles, including:
* Building modular, maintainable, and reusable data pipelines.
* Containerising pipeline workloads for consistent execution.
* Integrating data from heterogeneous source systems.
* Implementing staged data processing and analytical data loading.
* Managing incremental processing through watermarks.
* Tracking pipeline execution and supporting recovery from failures.
* Separating pipeline logic from infrastructure configuration.



Please refer to the respective README files for detailed information about each assignment.
