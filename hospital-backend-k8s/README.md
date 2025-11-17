# Hospital Backend Project

This project is a backend application for a hospital management system, built using Java and Maven. It is containerized using Docker and can be deployed on Kubernetes. Below are the details regarding the project structure, setup, and deployment.

## Project Structure

```
hospital-backend-k8s
├── src
│   ├── main
│   │   ├── java                # Main Java source files
│   │   └── resources           # Resource files (configurations, static assets)
│   └── test                    # Test source files
├── Dockerfile                   # Docker image build instructions
├── pom.xml                     # Maven configuration file
├── k8s                         # Kubernetes configuration files
│   ├── deployment.yaml         # Deployment configuration
│   ├── service.yaml            # Service configuration
│   ├── hpa.yaml                # Horizontal Pod Autoscaler configuration
│   ├── ingress.yaml            # Ingress configuration
│   └── secret.yaml             # Secret configuration
├── helm                        # Helm chart for deployment
│   └── hospital-chart
│       ├── Chart.yaml          # Helm chart metadata
│       ├── values.yaml         # Default configuration values
│       └── templates           # Templates for Kubernetes resources
│           ├── deployment.yaml  # Deployment template
│           ├── service.yaml     # Service template
│           ├── hpa.yaml         # HPA template
│           └── ingress.yaml     # Ingress template
├── .github                     # GitHub workflows
│   └── workflows
│       └── ci-cd.yml          # CI/CD workflow for deployment automation
├── Makefile                    # Build automation directives
└── README.md                   # Project documentation
```

## Setup Instructions

1. **Clone the Repository**
   ```bash
   git clone <repository-url>
   cd hospital-backend-k8s
   ```

2. **Build the Docker Image**
   ```bash
   docker build -t hospital-backend .
   ```

3. **Deploy to Kubernetes**
   - Apply Kubernetes configurations:
     ```bash
     kubectl apply -f k8s/
     ```

4. **Access the Application**
   - If using Ingress, configure your DNS to point to the Ingress controller's IP.

## CI/CD

This project includes a CI/CD pipeline defined in `.github/workflows/ci-cd.yml` to automate the build and deployment process. Ensure that your GitHub repository is configured to use GitHub Actions.

## Helm Chart

The Helm chart located in `helm/hospital-chart` allows for easy deployment and management of the application on Kubernetes. You can customize the deployment by modifying the `values.yaml` file.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.