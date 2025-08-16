# Kong API Gateway Docker Setup

This repository contains a Docker Compose configuration for setting up Kong API Gateway along with monitoring tools like Prometheus and Grafana.

## Components

- **Kong Gateway**: Latest version of Kong API Gateway
- **PostgreSQL**: Database backend for Kong
- **Prometheus**: Metrics collection and storage
- **Grafana**: Metrics visualization and monitoring dashboard

## Prerequisites

- Docker and Docker Compose installed on your system
- Git for cloning the repository

## Environment Variables

Create a `.env` file in the root directory with the following variables:

```env
KONG_PASSWORD=your_kong_password
POSTGRES_PASSWORD=your_postgres_password
KONG_PG_PASSWORD=your_kong_db_password
GEMINI_API_KEY=your_gemini_api_key
HUGGINGFACE_API_KEY=your_huggingface_api_key
MISTRAL_API_KEY=your_mistral_api_key
COHERE_API_KEY=your_cohere_api_key
GW_HOST=localhost  # Change if deploying to a different host
```

## Quick Start

1. Clone the repository:
   ```bash
   git clone https://github.com/nanibabu2214/kong-docker-setup.git
   cd kong-docker-setup
   ```

2. Create and configure the `.env` file as shown above

3. Start the services:
   ```bash
   docker-compose up -d
   ```

## Access Points

After successful startup, you can access the following services:

- **Kong Admin API**: http://localhost:8001
- **Kong Admin GUI**: http://localhost:8002
- **Kong Proxy**: http://localhost:8000
- **Grafana**: http://localhost:3000 (default credentials: admin/admin)
- **Prometheus**: http://localhost:9090

## Configuration Files

- `docker-compose.yaml`: Main Docker Compose configuration
- `prometheus.yaml`: Prometheus configuration for metrics collection
- `kong-config.yaml`: Kong Gateway configuration

## Ports Used

- 8000: Kong Proxy HTTP
- 8443: Kong Proxy HTTPS
- 8001: Kong Admin API HTTP
- 8444: Kong Admin API HTTPS
- 8002: Kong Manager HTTP
- 8445: Kong Manager HTTPS
- 3000: Grafana UI
- 9090: Prometheus UI
- 5432: PostgreSQL (exposed for debugging)

## Health Checks

The setup includes health checks for:
- PostgreSQL database
- Prometheus
- Grafana

## Troubleshooting

1. If services fail to start, check logs:
   ```bash
   docker-compose logs -f
   ```

2. To restart all services:
   ```bash
   docker-compose down
   docker-compose up -d
   ```

3. To clean up and start fresh:
   ```bash
   docker-compose down -v
   docker-compose up -d
   ```

## Network

All services are connected through a custom bridge network named `kong-oss-net` for isolated communication.

## Data Persistence

- PostgreSQL data is persisted using Docker volumes (`kong_db_data`)
- Prometheus configuration is mounted from the local filesystem

## Security Notes

- Change default passwords in production
- Secure exposed ports using firewalls in production
- Use SSL certificates for HTTPS endpoints
- Review and adjust environment variables for production use

## Contributing

Feel free to open issues or submit pull requests for improvements.

## License

[Add your license information here]
