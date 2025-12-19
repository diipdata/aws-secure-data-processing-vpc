## 06 – VPC Endpoint para Amazon S3

Nesta etapa foi configurado um **VPC Endpoint do tipo Gateway** para o Amazon S3, permitindo que a instância EC2 localizada na **Private Subnet** acesse buckets S3 **sem que o tráfego passe pela internet pública**.

Essa abordagem aumenta a segurança da arquitetura e elimina a necessidade de uso de **NAT Gateway** para comunicação com o S3.

---

### Criação do VPC Endpoint (Gateway)

O VPC Endpoint foi criado com as seguintes características:

- Tipo: **Gateway Endpoint**
- Serviço: **Amazon S3**
- Associado à VPC do projeto
- Vinculado à **Route Table da Private Subnet**

**Criação do VPC Endpoint para S3**  
![VPC Endpoint S3](../images/vpc-endpoint/vpc-endpoint-creation.png)

---

### Associação à Route Table da Sub-rede Privada

Para que o tráfego destinado ao S3 utilize o VPC Endpoint, a **Route Table da Private Subnet** foi atualizada.

#### Configuração aplicada:
- Destino: **Prefix List do S3**
- Target: **VPC Endpoint**

**Route Table com VPC Endpoint associado**  
![Route Table S3 Endpoint](../images/vpc-endpoint/route-table-s3.png)

📌 Essa configuração garante que todo o tráfego entre a EC2 privada e o S3 ocorra **internamente na rede da AWS**.

---

### Controle de Acesso aos Buckets S3

Além do VPC Endpoint, o acesso ao S3 pode ser reforçado com **Bucket Policies**, restringindo operações apenas à VPC ou ao Endpoint específico.

Exemplo de controle:
- Permitir acesso apenas se a requisição vier do VPC Endpoint
- Negar acessos externos, mesmo com credenciais válidas

**Bucket Policy restrita ao VPC Endpoint**  
![S3 Bucket Policy](../images/vpc-endpoint/s3-bucket-policy.png)

---

### Validação do Funcionamento

- A EC2 privada consegue:
  - Ler e gravar objetos no S3
- O tráfego:
  - Não utiliza Internet Gateway
  - Não passa por NAT Gateway
- Tentativas de acesso externo ao bucket são bloqueadas

📌 Essa solução reduz custos operacionais e melhora significativamente a postura de segurança.

---

### Observações Técnicas

- Gateway Endpoints:
  - Não geram custos por hora
  - Escalam automaticamente
- Essa abordagem é recomendada para:
  - Ambientes regulados
  - Workloads sensíveis
  - Arquiteturas orientadas à segurança