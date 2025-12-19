## 01 – Criação da VPC

Nesta etapa foi criada a **VPC base da arquitetura**, que servirá como o perímetro de rede isolado para todos os recursos do projeto.

A VPC foi configurada seguindo boas práticas da AWS, garantindo suporte a resolução de nomes internos e futura comunicação entre serviços.

### Configurações aplicadas

- CIDR Block definido para a VPC
- DNS Resolution habilitado
- DNS Hostnames habilitado
- Região selecionada conforme o diagrama arquitetural

Essas configurações são essenciais para:
- Comunicação entre instâncias via DNS interno
- Uso correto de serviços gerenciados da AWS
- Integração com VPC Endpoints e serviços de monitoramento

---

### Criação da VPC
![Criação da VPC](../images/vpc/vpc-creation.png)

---

### Habilitação de DNS Hostnames
![DNS Hostnames](../images/vpc/dns-hostnames.png)

---

### VPC criada e validada
![VPC Overview](../images/vpc/vpc-overview.png)

📌 A VPC criada funciona como **camada fundamental de isolamento**, garantindo que todos os recursos estejam protegidos dentro de um perímetro de rede controlado.
