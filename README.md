# 🔐 AWS Secure Data Processor
### Arquitetura de Processamento Isolado para Dados Sensíveis

Este projeto apresenta uma **arquitetura segura e isolada na AWS**, projetada para o processamento de dados sensíveis em setores como **financeiro e saúde**, garantindo que **nenhuma instância crítica tenha acesso direto à internet pública**.

A solução segue boas práticas recomendadas pela AWS e está alinhada a requisitos de conformidade como **GDPR** e **HIPAA**, priorizando **isolamento de rede, controle de acesso e redução da superfície de ataque**.

- [Leia aqui sobre GDPR](docs/security/08-GDPR.md)

- [Leia aqui sobre HIPAA](docs/security/09-HIPAA.md)

---

## Cenário e Motivação

Organizações que lidam com dados bancários ou médicos enfrentam um desafio comum:

> **Como processar dados armazenados no Amazon S3 e realizar manutenção técnica em instâncias EC2 sem expô-las à internet?**

### Principais riscos evitados:
- Exposição direta de instâncias críticas
- Uso excessivo de NAT Gateway (custos e superfície de ataque)
- Acessos administrativos não auditáveis

### Solução proposta:
Uma arquitetura baseada em:
- **Sub-redes privadas para processamento**
- **Bastion Host como ponto único de acesso**
- **VPC Endpoint (Gateway) para comunicação privada com o S3**

---

## Arquitetura do Sistema

A arquitetura segue o modelo clássico de **AWS VPC com segregação de rede**, conforme o diagrama do repositório.

### 1. Networking (VPC)

- **Public Subnet**
  - Bastion Host (EC2)
  - Rota direta para o **Internet Gateway**
- **Private Subnet**
  - EC2 de processamento isolada
  - Sem acesso direto à internet
- **VPC Endpoint – Gateway (S3)**
  - Comunicação privada entre EC2 privada e Amazon S3
  - Elimina a necessidade de NAT Gateway para esse tráfego

---

### 2. Segurança e Acesso

- **Bastion Host**
  - Único ponto de entrada administrativo via SSH
- **Security Groups**
  - SSH permitido apenas:
    - Usuário → Bastion
    - Bastion → EC2 privada
- **IAM Roles**
  - Princípio do menor privilégio
  - Acesso restrito apenas aos buckets S3 necessários

---

### 3. Armazenamento e Observabilidade

- **Amazon S3**
  - Armazenamento de dados sensíveis
  - Acesso restrito via VPC Endpoint
- **Amazon CloudWatch**
  - Logs e métricas de instâncias
  - Base para auditoria e monitoramento de segurança

---

## Estimativa de Custos (Mensal)

| Componente | Detalhes | Custo Estimado |
|-----------|---------|----------------|
| EC2 Pública | t3.medium (720h) | $29.95 |
| EC2 Privada | m5.large (720h) | $69.12 |
| Amazon S3 | 500 GB | $11.50 |
| VPC Endpoint (S3) | Gateway Endpoint | $7.20 |
| Data Transfer | 100 GB outbound | $9.00 |
| CloudWatch | Logs e métricas | $5.00 |
| **Total Estimado** |  | **$131.77** |

📌 **Decisão arquitetural importante:**  
O uso do **VPC Endpoint** reduz custos recorrentes de NAT Gateway e aumenta a segurança do tráfego interno.

---

## Requisitos de Implementação

- VPC com:
  - DNS Hostnames habilitados
- Par de chaves SSH configurado no Bastion Host
- Route Table da Private Subnet apontando:
  - Prefix List do S3 → VPC Endpoint
- IAM Role associada à EC2 privada

---

## Entregáveis do Projeto

- VPC com sub-redes pública e privada
- Bastion Host funcional para acesso administrativo
- EC2 privada com acesso restrito ao S3
- Gateway Endpoint configurado e validado
- Buckets S3 protegidos por políticas de acesso via VPC

---

**Implementação passo a passo (AWS Console)**  
O processo completo de criação da infraestrutura está documentado com capturas de tela da AWS UI:

- [01 - Criação da VPC](docs/implementation/01-vpc-creation.md)
- [02 - Subnets e Route Tables](docs/implementation/02-subnets-routing.md)
- [03 - Security Groups](docs/implementation/03-security-groups.md)
- [04 - Bastion Host](docs/implementation/04-bastion-host.md)
- [05 - EC2 Privada](docs/implementation/05-private-ec2.md)
- [06 - VPC Endpoint para S3](docs/implementation/06-vpc-endpoint-s3.md)
- [07 - Testes e Validação](docs/implementation/07-validation-tests.md)

---

## Resumo da Hierarquia:

| Recurso              | Nível | Relação                                  |
|----------------------|-------|------------------------------------------|
| Region               | 1     | Contém a VPC.                            |
| VPC                  | 2     | Contém AZs e Route Tables.               |
| Availability Zone    | 3     | Contém as Subnets.                      |
| Subnet               | 4     | Contém as instâncias e o Security Group. |


- [Diagrama de arquitetura](diagrams/diagrama-arquitetura-aws.png)

---

## Resource Inventory

Todos os recursos AWS utilizados neste projeto estão documentados em:
- [Inventário](docs/architecture/10-compliance-inventory.md)

O inventário inclui:
- VPC, Subnets, Route Tables e Endpoints
- Instâncias EC2 (Bastion e Private)
- Buckets S3 com criptografia
- Usuários IAM e permissões

---

## Possíveis Evoluções (Roadmap)

[ ] Infraestrutura como código (Terraform)

[ ] Multi-AZ para alta disponibilidade

[ ] Session Manager (SSM) substituindo SSH

[ ] Integração com AWS Config e Security Hub

---

## Considerações Finais

Este projeto foi desenvolvido como uma **arquitetura de referência**, com foco em **segurança, isolamento de rede e boas práticas AWS**, simulando um cenário real de produção.

Feedbacks técnicos, sugestões de melhoria e discussões arquiteturais são muito bem-vindos.

---

**Criado por [Diego](https://github.com/diipdata)**  
diegop.freitas@gmail.com | [LinkedIn](https://linkedin.com/in/diegop-freitas) | [X/Twitter](https://x.com/diipdata)

*Feito com ☕ e muitas linhas de código (e alguns erros pelo caminho).*