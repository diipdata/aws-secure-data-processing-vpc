## 07 – Testes e Validação Final

Nesta etapa foram realizados **testes práticos de conectividade, segurança e isolamento**, com o objetivo de validar que a arquitetura funciona conforme o esperado e atende aos requisitos de segurança definidos.

Os testes descritos abaixo simulam cenários reais de uso e tentativas de acesso indevido.

---

### Teste 1 – Acesso direto à EC2 Privada

**Objetivo:**  
Validar que a instância EC2 localizada na Private Subnet não pode ser acessada diretamente pela internet.

**Procedimento:**
- Tentativa de conexão SSH direta utilizando IP público inexistente
- Tentativa de conexão a partir de uma máquina externa

**Resultado esperado:**  
❌ Conexão falha

**Tentativa de acesso direto à EC2 privada**  
![Access Denied](../images/validation/private-ec2-no-access.png)

📌 Confirma que a instância privada não está exposta à internet.

---

### Teste 2 – Acesso via Bastion Host

**Objetivo:**  
Validar o acesso administrativo controlado à instância privada.

**Procedimento:**
1. Conexão SSH do usuário ao Bastion Host
2. Salto (jump) do Bastion Host para a EC2 privada

**Resultado esperado:**  
✔️ Conexão bem-sucedida

**Acesso SSH à EC2 privada via Bastion Host**  
![SSH Bastion](../images/validation/ssh-bastion-private.png)

📌 Garante que o Bastion Host funciona como ponto único de entrada.

---

### Teste 3 – Acesso ao Amazon S3 via VPC Endpoint

**Objetivo:**  
Validar que a EC2 privada consegue acessar o S3 sem utilizar a internet pública.

**Procedimento:**
- Execução de comandos de leitura/gravação no S3 a partir da EC2 privada
- Monitoramento das rotas utilizadas

**Resultado esperado:**  
✔️ Operações realizadas com sucesso

**Acesso ao S3 a partir da EC2 privada**  
![S3 Access](../images/validation/s3-access.png)

📌 Confirma o uso correto do VPC Endpoint.

---

### Teste 4 – Bloqueio de Acesso Externo ao S3

**Objetivo:**  
Validar que o bucket S3 não pode ser acessado fora da VPC ou do VPC Endpoint.

**Procedimento:**
- Tentativa de acesso ao bucket fora da VPC
- Uso de credenciais válidas em ambiente externo

**Resultado esperado:**  
❌ Acesso negado

📸 **Acesso externo bloqueado ao S3**  
![S3 Blocked](../images/validation/s3-blocked.png)

📌 Garante que as políticas de bucket estão corretamente aplicadas.

---

### Resultado Final da Validação

| Teste | Status |
|-----|-------|
| Acesso direto à EC2 privada | ❌ Bloqueado |
| Ace
