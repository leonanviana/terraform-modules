# terraform-modules

> 🇧🇷 [Português](#português) | 🇺🇸 [English](#english)

![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/Amazon_AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Azure](https://img.shields.io/badge/microsoft%20azure-0089D6?style=for-the-badge&logo=microsoft-azure&logoColor=white)

---

## Português

Coleção de módulos Terraform reutilizáveis para provisionamento de infraestrutura na AWS e Azure, seguindo boas práticas de arquitetura multi-account e least-privilege.

### Módulos disponíveis

| Módulo | Provider | Descrição |
|--------|----------|-----------|
| `modules/aws/vpc` | AWS | VPC com subnets públicas e privadas, NAT Gateway e route tables |
| `modules/aws/eks` | AWS | Cluster EKS com managed node groups e addons essenciais |
| `modules/aws/ecs-fargate` | AWS | Cluster ECS Fargate com task definitions e service |
| `modules/aws/iam-role` | AWS | IAM Role com trust policy e managed policies |
| `modules/aws/ecr` | AWS | Repositório ECR com lifecycle policy |
| `modules/azure/aks` | Azure | Cluster AKS com node pools e identidade gerenciada |
| `modules/azure/vnet` | Azure | Virtual Network com subnets e NSGs |

### Estrutura

```
terraform-modules/
├── modules/
│   ├── aws/
│   │   ├── vpc/
│   │   ├── eks/
│   │   ├── ecs-fargate/
│   │   ├── iam-role/
│   │   └── ecr/
│   └── azure/
│       ├── aks/
│       └── vnet/
└── examples/
    ├── aws-eks-cluster/
    └── azure-aks-cluster/
```

### Como usar

```hcl
module "vpc" {
  source = "github.com/leonanviana/terraform-modules//modules/aws/vpc"

  name        = "my-vpc"
  cidr        = "10.0.0.0/16"
  environment = "production"
}
```

### Boas práticas aplicadas

- Arquitetura multi-account com remote state no S3
- Módulos versionados e reutilizáveis
- Outputs padronizados para integração entre módulos
- Tags obrigatórias via `locals`
- Princípio de menor privilégio no IAM

---

## English

Collection of reusable Terraform modules for infrastructure provisioning on AWS and Azure, following multi-account architecture and least-privilege best practices.

### Available modules

| Module | Provider | Description |
|--------|----------|-------------|
| `modules/aws/vpc` | AWS | VPC with public/private subnets, NAT Gateway and route tables |
| `modules/aws/eks` | AWS | EKS cluster with managed node groups and essential addons |
| `modules/aws/ecs-fargate` | AWS | ECS Fargate cluster with task definitions and service |
| `modules/aws/iam-role` | AWS | IAM Role with trust policy and managed policies |
| `modules/aws/ecr` | AWS | ECR repository with lifecycle policy |
| `modules/azure/aks` | Azure | AKS cluster with node pools and managed identity |
| `modules/azure/vnet` | Azure | Virtual Network with subnets and NSGs |

### Structure

```
terraform-modules/
├── modules/
│   ├── aws/
│   │   ├── vpc/
│   │   ├── eks/
│   │   ├── ecs-fargate/
│   │   ├── iam-role/
│   │   └── ecr/
│   └── azure/
│       ├── aks/
│       └── vnet/
└── examples/
    ├── aws-eks-cluster/
    └── azure-aks-cluster/
```

### Usage

```hcl
module "vpc" {
  source = "github.com/leonanviana/terraform-modules//modules/aws/vpc"

  name        = "my-vpc"
  cidr        = "10.0.0.0/16"
  environment = "production"
}
```

### Best practices applied

- Multi-account architecture with remote state on S3
- Versioned and reusable modules
- Standardized outputs for cross-module integration
- Mandatory tags via `locals`
- Least-privilege principle in IAM
