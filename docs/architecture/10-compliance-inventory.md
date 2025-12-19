# AWS Resource Inventory – Secure Data Processor

Descrição de todos os recursos provisionados no ambiente AWS,
com foco em rastreabilidade, segurança e compliance.

---

## 1. Rede e Computação (EC2 & VPC)

| Nome do Recurso | Tipo | Subnet | Security Group | Descrição | Tag Key |
|-----------------|------|--------|----------------|------------|---------|
| corp-vpc | VPC | N/A | N/A | Rede principal do projeto (10.0.0.0/16). | projeto-vpc-security |
| public-subnet-az1 | Subnet (Public) | public-subnet-az1 | N/A | Subrede pública 1 (10.0.1.0/24). | projeto-vpc-security |
| public-subnet-az2 | Subnet (Public) | public-subnet-az2 | N/A | Subrede pública 2 (10.0.2.0/24). | projeto-vpc-security |
| private-subnet-az1 | Subnet (Private) | private-subnet-az1 | N/A | Subrede privada 1 (10.0.3.0/24). | projeto-vpc-security |
| private-subnet-az2 | Subnet (Private) | private-subnet-az2 | N/A | Subrede privada 2 (10.0.4.0/24). | projeto-vpc-security |
| corp-igw | Internet Gateway | N/A | N/A | Internet Gateway da VPC. | projeto-vpc-security |
| public-route-table | Route Table (Public) | N/A | N/A | Tabela de rotas públicas. | projeto-vpc-security |
| private-route-table | Route Table (Private) | N/A | N/A | Tabela de rotas privadas. | projeto-vpc-security |
| public-ec2-instance | EC2 | public-subnet-az1 | acesso-ssh-public | Instância EC2 com acesso público (Bastion Host). | projeto-vpc-security |
| private-ec2-instance | EC2 | private-subnet-az1 | acesso-ssh-private | Instância EC2 privada sem acesso direto à internet. | projeto-vpc-security |
| endpoint-ec2-s3 | VPC Endpoint (Gateway) | N/A | N/A | Endpoint de acesso ao S3 para instância privada. | projeto-vpc-security |

---

## 2. Armazenamento (S3)

| Nome do Bucket | Acesso | Criptografia | Descrição | Tag Key | Tag Value |
|---------------|--------|--------------|------------|---------|-----------|
| security-polices-bucket | Privado (VPC Endpoint) | SSE-S3 | Armazena arquivos críticos do projeto. | projeto-vpc-security | N/A |

---

## 3. Segurança e Identidade (IAM)

| Nome | Tipo | Permissões (Policies) | Atribuído a | Tag Key | Tag Value |
|-----|------|------------------------|-------------|---------|-----------|
| consultor-projeto | IAM User | PowerUserAccess | Usuário humano | projeto-vpc-security | N/A |
| consultor-projeto | Access Key | N/A | Credencial CLI | projeto-vpc-security | N/A |

---

## Observações de Segurança

- O acesso ao S3 é realizado exclusivamente via **VPC Endpoint**, sem exposição à internet.
- A instância privada não possui IP público.
- As credenciais de acesso (Access Keys) **não são versionadas** neste repositório.