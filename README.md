# ETL Weather Project

## Overview

This project is an ETL (Extract, Transform, Load) pipeline built using Apache Airflow, designed to automate the collection and processing of weather data. The project leverages Docker for containerized local development and includes a Postgres database for storing metadata and results.

## Project Structure

- **dags/**: Contains Airflow DAGs (Directed Acyclic Graphs) that define ETL workflows. Includes example and custom pipelines for weather data.
- **Dockerfile**: Defines the custom Airflow image used for local development.
- **docker-compose.yml**: Orchestrates the Airflow and Postgres services for local development.
- **include/**: Placeholder for additional files required by your project.
- **packages.txt**: List of OS-level packages to be installed in the Airflow container.
- **requirements.txt**: Python dependencies for your Airflow project.
- **plugins/**: Custom or third-party Airflow plugins.
- **airflow_settings.yaml**: Local-only file to pre-configure Airflow Connections, Variables, and Pools.

## How It Works

1. **Extract**: Airflow DAGs fetch weather data from external APIs or data sources.
2. **Transform**: Data is cleaned and transformed using Python tasks within the DAGs.
3. **Load**: Processed data is loaded into the Postgres database for further analysis or reporting.

## Getting Started

### Prerequisites

- [Docker](https://www.docker.com/products/docker-desktop)
- [Astronomer CLI](https://docs.astronomer.io/astro/cli/install-cli)
- [DBeaver](https://dbeaver.io/)

### Local Development

1. **Initialize the project** (if not already done):
   ```sh
   astro dev init
   ```

2. **Start Airflow and Postgres locally:**
   ```sh
   astro dev start
   ```

   This will spin up the following containers:
   - Airflow Scheduler
   - Airflow Webserver/API
   - Airflow DAG Processor
   - Airflow Triggerer
   - Postgres Database

3. **Access the Airflow UI:**
   - Open [http://localhost:8080/](http://localhost:8080/) in your browser.
   - Default credentials: `admin` / `admin` (unless otherwise configured).

4. **Access the Postgres Database:**
   - Configure the credentials to connect to your Poostgres database (host,port,username,password)

   > **Note:** If port 5432 is in use, update the port mapping in `docker-compose.yml` and your connection settings.

## Customization

- Add new DAGs to the `dags/` folder.
- Add Python dependencies to `requirements.txt`.
- Add OS packages to `packages.txt`.
- Use `airflow_settings.yaml` to pre-configure connections and variables.

## Troubleshooting

- **Port conflicts:** If you see errors about ports not being available, stop any services using those ports or change the port mappings in `docker-compose.yml`.
- **Docker image issues:** Make sure you are logged in to Docker Hub if you encounter image pull errors.

## Deployment

To deploy your project to Astronomer Cloud or another Airflow environment, follow the official [Astronomer deployment documentation](https://www.astronomer.io/docs/astro/deploy-code/).

## Contact

For questions or support, refer to the Astronomer documentation or reach out