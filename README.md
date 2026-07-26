# Meridian Data Pipeline Prototype

This project is a local Airflow-based data engineering and ML workflow built to demonstrate how raw operational data can be validated, quarantined, loaded, and used for forecasting.

It shows the full code path for:

- extracting sample sales, customer, and inventory data
- validating records with data-quality rules
- quarantining failed rows for review
- generating a human-friendly alert message
- loading clean rows into a DuckDB warehouse
- training a simple forecast model from the cleaned warehouse data

The repository is organized to make the implementation easy to inspect and extend as a portfolio-style prototype. It includes the orchestration code, helper modules, sample input data, and supporting assets used by the pipeline.

## Project Structure

- `dags/` - Airflow DAG definitions
- `include/` - helper modules, sample data, warehouse file, and quarantine outputs
- `tests/` - DAG validation tests
- `requirements.txt` - Python dependencies
- `packages.txt` - OS-level packages for the Astro runtime
- `Dockerfile` - project runtime image

## Main Components

- `dags/meridian_pipeline.py`
  - Orchestrates the end-to-end Meridian workflow
  - Coordinates extract, validate, quarantine, transform, load, Slack, and ML tasks

- `include/gx_checks.py`
  - Runs the data-quality checks and separates clean rows from failed rows

- `include/ai_explainer.py`
  - Generates a short root-cause explanation and Slack-ready alert text

- `include/slack_notifier.py`
  - Sends the alert message through a Slack webhook when configured

- `include/ml_forecast.py`
  - Demonstrates how cleaned warehouse data can be used for a basic revenue forecast

## Data Flow

1. Raw CSV files are read from `include/data/`.
2. Validation rules identify records that should not move forward.
3. Failed rows are written into `include/quarantine/`.
4. Passed rows are merged with customer and inventory attributes.
5. Clean rows are stored in `include/warehouse.duckdb`.
6. The cleaned warehouse data is used for a forecasting demonstration.

## Notes

- The project is intended to showcase the architecture and code structure of a real pipeline.
- It is set up for local development and code review.
- Runtime behavior depends on the local Airflow/Astro environment and any configured credentials or webhook variables.

## Local Development

This repository was built for an Astro/Airflow setup. If you want to inspect or adapt it locally, the usual flow is:

1. Install dependencies.
2. Start the Astro environment.
3. Trigger the `meridian_pipeline` DAG.
4. Review the warehouse, quarantine outputs, and logs.

## Example Environment Variables

- `SLACK_WEBHOOK_URL`
- `AZURE_OPENAI_API_KEY`
- `AZURE_OPENAI_ENDPOINT`
- `AZURE_OPENAI_DEPLOYMENT`

## Summary

Meridian is a compact example of a modern data pipeline that combines orchestration, validation, quarantine handling, warehouse loading, and ML-driven forecasting in one project.
