# IPL Matches Analytics – Enterprise Data Platform

## Project Overview

The IPL Matches Analytics Platform is a scalable, enterprise-grade data analytics solution built on Databricks using the Medallion Architecture pattern (Bronze → Silver → Gold). The platform enables historical and real-time analytics for IPL matches, players, teams, venues, and seasons while ensuring governance, security, and data quality through Delta Lake and Unity Catalog.

---

## Business Objectives

### Primary Goals

* Create a single source of truth for IPL data.
* Enable historical and real-time analytics.
* Track player and team history using SCD Type-2.
* Support BI reporting, advanced analytics, and machine learning.
* Ensure enterprise-grade governance and security.

### Key Business KPIs

* Run Rate
* Strike Rate
* Economy Rate
* Player Consistency
* Team Performance Trends
* Toss vs Win Correlation
* Venue Impact Analysis

---

## Technology Stack

| Component     | Technology             |
| ------------- | ---------------------- |
| Data Platform | Databricks             |
| Processing    | PySpark, SQL           |
| Storage       | Delta Lake             |
| Governance    | Unity Catalog          |
| Streaming     | Kafka                  |
| Architecture  | Medallion Architecture |
| BI Tools      | Power BI / Tableau     |
| Optimization  | Photon Engine          |

---

## Architecture

### Medallion Architecture

```text
                     +----------------+
                     | Source Systems |
                     +--------+-------+
                              |
                              v
                     +----------------+
                     | Bronze Layer   |
                     | Raw Data       |
                     +--------+-------+
                              |
                              v
                     +----------------+
                     | Silver Layer   |
                     | Clean Data     |
                     +--------+-------+
                              |
                              v
                     +----------------+
                     | Gold Layer     |
                     | Business Data  |
                     +--------+-------+
                              |
                              v
                  +----------------------+
                  | BI / Analytics / ML  |
                  +----------------------+

                 Unity Catalog Governance
```

---

## Source Systems

| Source            | Type        | Ingestion Mode    |
| ----------------- | ----------- | ----------------- |
| Match Results     | CSV / API   | Batch             |
| Ball-by-Ball Data | CSV / Kafka | Batch / Streaming |
| Player Master     | CSV         | Batch             |
| Team Master       | CSV         | Batch             |
| Live Match Feed   | Kafka       | Streaming         |

---

## Bronze Layer

### Purpose

* Store raw IPL datasets.
* Preserve source data for replay and auditing.
* Enable schema evolution.

### Characteristics

* Append-only
* Immutable
* No transformations
* Supports replayability

### Metadata Columns

```text
ingestion_ts
source_system
source_file
```

### Example Tables

```text
bronze.match_results_raw
bronze.ball_by_ball_raw
bronze.player_master_raw
bronze.team_master_raw
```

---

## Silver Layer

### Purpose

* Clean and standardize data.
* Apply validation rules.
* Create conformed dimensions and facts.

### Data Quality Rules

```sql
over BETWEEN 1 AND 20
runs_off_bat >= 0
player_name IS NOT NULL
```

### Silver Tables

```text
silver.matches
silver.deliveries
silver.players
silver.teams
silver.venues
```

### Processing Activities

* Deduplication
* Standardization
* Data Validation
* Referential Integrity Checks
* Null Handling

---

## SCD Type-2 Implementation

### Business Requirement

Track historical changes for:

* Team
* Role
* Nationality

### Dimension

```text
dim_player
```

### SCD Columns

| Column               | Description         |
| -------------------- | ------------------- |
| player_sk            | Surrogate Key       |
| player_id            | Business Key        |
| role                 | Player Role         |
| team                 | Team                |
| effective_start_date | Record Start Date   |
| effective_end_date   | Record End Date     |
| is_current           | Current Active Flag |

### Example

```text
P001 | Virat Kohli | RCB
```

If Virat moves to another team:

```text
Old Record -> is_current = N
New Record -> is_current = Y
```

Historical records remain preserved.

---

## Gold Layer

### Purpose

Provide analytics-ready datasets for reporting and advanced analytics.

### Gold Tables

#### fact_match_summary

Contains:

* Total Runs
* Wickets
* Match Result
* Winning Margin

#### fact_player_performance

Contains:

* Runs Scored
* Balls Faced
* Strike Rate
* Wickets Taken
* Economy

#### Dimensions

```text
gold.dim_player
gold.dim_team
gold.dim_venue
```

---

## Real-Time Streaming Requirements

### Streaming Sources

* Kafka Live Match Feed
* Ball-by-Ball Events

### Use Cases

* Live Score Updates
* Over-by-Over Metrics
* Real-Time Dashboards
* Match Momentum Tracking

### SLA

| Metric          | Requirement  |
| --------------- | ------------ |
| Latency         | < 2 Minutes  |
| Processing      | Exactly Once |
| Recovery        | Automatic    |
| Fault Tolerance | Required     |

---

## Unity Catalog Governance

### Catalog Structure

```text
ipl_analytics
│
├── bronze
├── silver
└── gold
```

### Governance Controls

* Centralized Metadata Management
* Data Lineage
* Auditing
* Role-Based Access Control
* Table-Level Security
* Column-Level Security

### Sensitive Data

Future protection for:

* Player Personal Information
* Player Contracts
* Commercial Data

---

## Performance Optimization

### Delta Lake Optimization

```sql
OPTIMIZE table_name
ZORDER BY (match_id, player_id)
```

### Best Practices

* Partition by Season
* Enable Photon Engine
* Broadcast Small Dimensions
* Auto Optimize
* Delta Time Travel

---

## Non-Functional Requirements

| Category        | Requirement         |
| --------------- | ------------------- |
| Scalability     | Multi-Season Growth |
| Availability    | 99.9%               |
| Maintainability | Modular Pipelines   |
| Auditability    | Delta Time Travel   |
| Security        | Unity Catalog       |
| Reliability     | Fault Tolerant      |

---

## Project Deliverables

### Data Assets

* Bronze Delta Tables
* Silver Delta Tables
* Gold Delta Tables

### Code Assets

* PySpark Notebooks
* SQL Scripts
* Streaming Pipelines

### Documentation

* Architecture Diagram
* Governance Matrix
* Data Dictionary
* SCD Type-2 Design

### Reporting

* BI-ready Gold Datasets
* KPI Dashboards

---

## Acceptance Criteria

### Bronze Layer

* Raw IPL data successfully ingested.
* Metadata columns populated.

### Silver Layer

* Data quality checks passed.
* Clean and conformed datasets available.

### Gold Layer

* Business-ready aggregated datasets created.
* KPIs available for reporting.

### SCD Type-2

* Historical player/team changes tracked correctly.

### Governance

* Unity Catalog implemented.
* Security and lineage enabled.

### Performance

* Delta optimization configured.
* Streaming latency under SLA.

---

## Expected Outcomes

* Single source of truth for IPL analytics.
* Enterprise-grade governance and security.
* Real-time and historical reporting.
* Scalable platform for future ML and AI initiatives.
* Analytics-ready data for business users and data scientists.
