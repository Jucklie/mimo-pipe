# MiMo Pipe - AI Data Pipeline Builder

Describe data flows in plain English. MiMo generates production-ready ETL pipelines with error handling, retries, and monitoring.

## Features

- **Natural Language** - Describe pipelines in English, get production code
- **AI Data Cleaning** - MiMo detects and fixes data quality issues
- **AI Classification** - Inline enrichment with MiMo reasoning
- **Incremental Processing** - Smart change detection
- **Error Handling** - Auto retry, dead letter queues, alerting
- **Observability** - Metrics, logging, data lineage

## Quick Start

```bash
pip install mimo-pipe

# Generate pipeline from description
mimo-pipe create "Extract orders from MySQL, enrich with customer data, load to Snowflake"

# Or use Python SDK
from mimo_pipe import Pipeline, Source, Sink
pipe = Pipeline("orders")
pipe.source(Source.mysql(table="orders"))
pipe.sink(Sink.snowflake(table="enriched_orders"))
pipe.run()
```

## Tech Stack

- Python 3.11
- Apache Arrow (Data processing)
- MiMo-Reasoning-V2.5 (Pipeline generation + data enrichment)
- Prefect (Orchestration)
- DuckDB (Local transforms)

## License

MIT

## Author

[Jucklie](https://github.com/Jucklie)
