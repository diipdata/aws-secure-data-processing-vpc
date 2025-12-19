## 03 – Security Groups

Nesta etapa foram configurados os **Security Groups (SGs)** responsáveis por controlar o tráfego de rede das instâncias EC2, seguindo o princípio de **menor privilégio**.

O objetivo é garantir que:
- Apenas acessos estritamente necessários sejam permitidos
- A instância de processamento permaneça inacessível diretamente pela internet
- Todo acesso administrativo passe pelo Bastion Host

---

### Security Group – Bastion Host

Este Security Group está associado à instância EC2 localizada na **Public Subnet** e atua como **ponto único de entrada administrativa**.

#### Regras de entrada (Inbound)
- **SSH (porta 22)**
  - Origem: IP público autorizado do administrador (`x.x.x.x/32`)

#### Regras de saída (Outbound)
- **All traffic**
  - Destino: `0.0.0.0/0`

**Security Group do Bastion Host**  
![SG Bastion](../images/security-groups/sg-bastion.png)

---

### Security Group – Instância Privada

Este Security Group está associado à EC2 localizada na **Private Subnet**, responsável pelo processamento dos dados.

#### Regras de entrada (Inbound)
- **SSH (porta 22)**
  - Origem: **Security Group do Bastion Host**

#### Regras de saída (Outbound)
- **All traffic**
  - Destino: `0.0.0.0/0`

**Security Group da Instância Privada**  
![SG Private EC2](../images/security-groups/sg-private-ec2.png)

---

### Validação de Segurança

- A instância privada **não aceita conexões diretas da internet**
- Qualquer acesso administrativo precisa:
  1. Conectar-se ao Bastion Host
  2. Realizar o salto (jump) para a EC2 privada
- O controle via Security Group evita dependência de IPs dinâmicos

📌 Essa abordagem reduz significativamente a superfície de ataque e segue práticas recomendadas pela AWS para ambientes com dados sensíveis.

---

### Observações Técnicas

- Security Groups funcionam como **firewalls stateful**
- Regras de retorno são automaticamente permitidas
- A referência direta entre Security Groups é preferível ao uso de IPs fixos
