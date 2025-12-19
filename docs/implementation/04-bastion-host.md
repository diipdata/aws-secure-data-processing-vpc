## 04 – Bastion Host

Nesta etapa foi provisionado o **Bastion Host**, responsável por atuar como **ponto único e controlado de acesso administrativo** às instâncias localizadas na sub-rede privada.

O uso de um Bastion Host reduz significativamente a superfície de ataque, garantindo que nenhuma instância crítica precise estar exposta diretamente à internet.

---

### Criação da Instância Bastion

A instância Bastion foi criada na **Public Subnet**, com acesso à internet exclusivamente para fins administrativos.

#### Configurações principais
- Tipo de instância: conforme necessidade do ambiente
- Sub-rede: Public Subnet
- Endereço IP público associado
- Key Pair SSH configurado
- Security Group específico para o Bastion Host

**Criação da EC2 Bastion Host**  
![Bastion EC2](../images/bastion/bastion-ec2-creation.png)

---

### Configuração de Segurança

- **Acesso SSH (porta 22)** permitido apenas a partir de:
  - IP público autorizado do administrador
- **Outbound liberado** para permitir comunicação com a EC2 privada

**Security Group do Bastion Host aplicado à instância**  
![Bastion SG](../images/bastion/bastion-sg.png)

---

### Acesso à Instância Privada (Jump Host)

O Bastion Host é utilizado como **jump server**, permitindo acesso seguro à instância EC2 localizada na Private Subnet.

Fluxo de acesso:
1. Usuário → Bastion Host (SSH)
2. Bastion Host → EC2 Privada (SSH via Security Group)

**Conexão SSH do Bastion para a EC2 privada**  
![SSH Jump](../images/bastion/ssh-jump.png)

---

### Validação do Funcionamento

- A instância privada **não possui IP público**
- Tentativas de acesso direto à EC2 privada falham
- O acesso via Bastion ocorre apenas se:
  - A chave SSH estiver configurada
  - O Security Group permitir a conexão

📌 Essa abordagem garante controle, rastreabilidade e isolamento de acesso administrativo.

---

### Observações Técnicas

- O Bastion Host deve:
  - Ter acesso restrito por IP
  - Ser monitorado via CloudWatch
- Em ambientes produtivos, o Bastion pode ser substituído por:
  - **AWS Systems Manager Session Manager**, eliminando SSH e IP público
