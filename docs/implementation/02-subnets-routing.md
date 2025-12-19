## 02 – Subnets e Route Tables

Nesta etapa foram criadas duas sub-redes:

- Public Subnet (acesso ao Internet Gateway)
- Private Subnet (isolada da internet)

### Criação da Public Subnet
![Public Subnet](../images/subnets/public-subnet.png)

### Route Table da Public Subnet
![Public Route Table](../images/route-tables/public-rt.png)

### Route Table da Private Subnet
![Private Route Table](../images/route-tables/private-rt.png)

📌 A private subnet **não possui rota direta para o IGW**, garantindo isolamento.
