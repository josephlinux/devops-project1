# DevOps Project 1: AWS Infrastructure with Terraform and Jenkins

This project demonstrates a complete DevOps pipeline for deploying a modularized AWS infrastructure and a web application using Terraform and Jenkins.

## Overview

The repository contains a multi-component AWS setup designed for portability and automated lifecycle management. It includes networking (VPC), compute (EC2 with Apache), database (RDS MySQL), and security (Security Groups) and domain management (Route53, ACM).

## Project Structure

```text
.
├── Jenkinsfile             # CI/CD pipeline definition
├── README.md               # Project documentation
└── infra/                  # Terraform infrastructure-as-code
    ├── main.tf             # Core resource definitions (modularized)
    ├── provider.tf         # AWS provider configuration
    ├── variables.tf        # Input variable definitions
    ├── terraform.tfvars    # Environment-specific variables
    └── [modules]/          # Subdirectories for networking, rds, ec2, etc.
```

## Prerequisites

- [Terraform](https://www.terraform.io/downloads.html) (>= v1.0.0)
- [AWS CLI](https://aws.amazon.com/cli/) configured with appropriate IAM permissions
- [Jenkins](https://www.jenkins.io/) with AWS Credentials and Terraform plugins (if using the provided pipeline)

## Getting Started (Local)

1.  **Initialize Terraform**:
    Navigate to the `infra` directory and initialize the environment.
    ```bash
    cd infra
    terraform init
    ```

2.  **Review the Plan**:
    Generate an execution plan to see the resources that will be created.
    ```bash
    terraform plan
    ```

3.  **Apply Changes**:
    Deploy the infrastructure to AWS.
    ```bash
    terraform apply -auto-approve
    ```

## CI/CD Pipeline

The `Jenkinsfile` provides a declarative pipeline with the following stages:
- **Clone Repository**: Pulls the latest code from GitHub.
- **Terraform Init/Plan/Apply/Destroy**: Controlled by boolean parameters to facilitate safe and modular deployments.

### Portability Notes

Recent updates have removed hardcoded AWS credential paths, allowing the project to use standard environment variables or the default AWS credential chain. The Jenkinsfile is also configured to use the correct repository URL for seamless execution.

## License

This project is open-source and available under the MIT License.