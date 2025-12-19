## 05 – Instância EC2 Privada (Processamento)

Nesta etapa foi provisionada a **instância EC2 responsável pelo processamento dos dados**, localizada exclusivamente na **Private Subnet**, sem qualquer acesso direto à internet pública.

Essa instância representa o núcleo da arquitetura, onde dados sensíveis são processados de forma segura e isolada.

---

### Criação da Instância EC2 Privada

A instância foi criada com configurações que garantem **isolamento de rede e controle de acesso**.

#### Configurações principais
- Sub-rede: **Private Subnet**
- **Sem endereço IP público**
- Security Group restritivo
- IAM Role associada para acesso controlado ao Amazon S3
- Sistema operacional conforme necessidade do processamento

**Criação da EC2 na Private Subnet**  
![Private EC2 Creation](../images/private-ec2/private-ec2-creation.png)

---

### Associação de IAM Role

A instância EC2 privada utiliza uma **IAM Role** para acessar recursos específicos do Amazon S3, eliminando o uso de credenciais estáticas.

#### Características da IAM Role
- Permissões limitadas aos buckets necessários
- Políticas baseadas no princípio do menor privilégio
- Associação direta à instância EC2

**IAM Role associada à EC2 privada**  
![IAM Role EC2](../images/private-ec2/iam-role-ec2.png)

---

### Acesso Administrativo via Bastion Host

O acesso à instância privada é realizado exclusivamente por meio do **Bastion Host**, utilizando SSH.

Fluxo de acesso:
1. Usuário → Bastion Host
2. Bastion Host → EC2 Privada

**Acesso SSH à EC2 privada via Bastion**  
![SSH Private EC2](../images/private-ec2/ssh-private-ec2.png)

---

### Validação de Isolamento

- A instância:
  - Não possui IP público
  - Não possui rota direta para Internet Gateway
- Tentativas de acesso direto a partir da internet falham
- O acesso ocorre apenas se:
  - O Bastion Host estiver acessível
  - O Security Group permitir a conexão

📌 Esse modelo garante que a instância de processamento permaneça **totalmente isolada da internet**, reduzindo riscos de exposição.

---

### Observações Técnicas

- O uso de IAM Role evita:
  - Hardcoded credentials
  - Vazamento de chaves de acesso
- A EC2 privada pode ser utilizada para:
  - Processamento de dados
  - Jobs batch
  - Workloads sensíveis
