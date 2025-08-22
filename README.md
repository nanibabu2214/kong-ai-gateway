# Kong API Gateway Docker Setup

This repository contains a Docker Compose configuration for setting up Kong API Gateway with integrated AI model services, AI  plugins, and monitoring tools.

## Components

- **Kong Gateway**: Latest version of Kong API Gateway
- **PostgreSQL**: Database backend for Kong
- **Prometheus**: Metrics collection and storage
- **Grafana**: Metrics visualization and monitoring dashboard
- **AI Model Services**: Integration with multiple AI providers (Hugging Face, Gemini, Mistral, Cohere)

## Plugin Architecture

The setup includes several custom plugins for AI request handling:

1. **AI Proxy Plugin** (`ai-proxy.yaml`)
   - Handles routing and proxying to AI services
   - Manages authentication and request forwarding

2. **Prompt Decorator** (`prompt-decorator.yaml`)
   - Enhances AI prompts with additional context
   - Adds system-level instructions

3. **Prompt Guard** (`prompt-guard.yaml`)
   - Implements content filtering
   - Validates prompt safety and compliance

4. **Request Transformer** (`request-transformer.yaml`)
   - Modifies incoming requests to match AI provider requirements
   - Handles header and body transformations

5. **Response Transformer** (`response-transformer.yaml`)
   - Standardizes AI service responses
   - Implements response formatting and cleanup

6. **Prompt Template** (`prompt-template.yaml`)
   - Manages predefined prompt templates
   - Supports template variables and substitution

## Prerequisites

- Docker and Docker Compose installed on your system
- Git for cloning the repository
- API keys from the AI service providers you plan to use

## Security and Environment Setup

### Environment Variables

Create a `.env` file in the root directory. Below is a template with descriptions for each variable:

```env
# Database Credentials
KONG_PASSWORD=your_kong_password          # Password for Kong's admin user
POSTGRES_PASSWORD=your_postgres_password   # PostgreSQL database password
KONG_PG_PASSWORD=your_kong_db_password    # Kong's PostgreSQL user password

# AI Service API Keys
GEMINI_API_KEY=your_gemini_api_key       # Google's Gemini API key
HUGGINGFACE_API_KEY=Bearer your_hf_key   # Hugging Face API key (include 'Bearer ' prefix)
MISTRAL_API_KEY=Bearer your_mistral_key  # Mistral AI API key (include 'Bearer ' prefix)
COHERE_API_KEY=Bearer your_cohere_key    # Cohere API key (include 'Bearer ' prefix)

# Kong Configuration
KONNECT_PAT=your_konnect_pat             # Kong Konnect Personal Access Token
GW_HOST=localhost                         # Gateway host (change if deploying to a different host)

# Plugin Authentication
OWNERS=your_owner_key                     # API key for owners consumer group
COHERE=your_cohere_key                   # API key for Cohere consumer
GEMINI=your_gemini_key                   # API key for Gemini consumer
```

### Security Best Practices

1. **API Key Management**:
   - Never commit the `.env` file to version control
   - Use secrets management in production
   - Rotate API keys periodically
   - Use different API keys for development and production

2. **Authentication**:
   - All Bearer tokens must include the 'Bearer ' prefix
   - Use strong, unique keys for each consumer group
   - Implement rate limiting and usage quotas

3. **Configuration Security**:
   - Avoid hardcoding credentials in YAML files
   - Use environment variables for sensitive data
   - Regular security audits of configuration files

4. **Production Deployment**:
   - Use secure communication (HTTPS)
   - Enable Kong's security plugins
   - Implement proper network segmentation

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

## Gateway Services

### AI Model Services

1. **Hugging Face API**
   - **Base Endpoint**: `/huggingface`
   - **Description**: Access to Hugging Face's model inference API
   - **Authentication**: Requires HUGGINGFACE_API_KEY
   - **Plugins**: AI Proxy, Prompt Guard, Request Transformer

2. **Gemini API**
   - **Base Endpoint**: `/gemini`
   - **Description**: Access to Google's Gemini AI models
   - **Authentication**: Requires GEMINI_API_KEY
   - **Consumer Group**: gemini
   - **Plugins**: AI Proxy, Prompt Template, Response Transformer

3. **Mistral API**
   - **Base Endpoint**: `/mistral`
   - **Description**: Access to Mistral AI's language models
   - **Authentication**: Requires MISTRAL_API_KEY
   - **Plugins**: AI Proxy, Prompt Decorator

4. **Cohere API**
   - **Base Endpoint**: `/cohere`
   - **Description**: Access to Cohere's AI models
   - **Authentication**: Requires COHERE_API_KEY
   - **Consumer Group**: cohere
   - **Plugins**: AI Proxy, Request Transformer

### Plugin Services

1. **Prompt Management**
   - **Endpoint**: `/prompts`
   - **Features**: Template management, prompt validation
   - **Associated Plugins**: Prompt Template, Prompt Guard

2. **Request Processing**
   - **Endpoint**: `/transform`
   - **Features**: Request/Response transformation
   - **Associated Plugins**: Request Transformer, Response Transformer

3. **AI Proxy Service**
   - **Endpoint**: `/ai-proxy`
   - **Features**: Load balancing, routing, authentication
   - **Associated Plugin**: AI Proxy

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
