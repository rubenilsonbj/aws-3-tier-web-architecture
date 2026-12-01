# ☁️ AWS 3-Tier Web Architecture (Alta Disponibilidade)

Implementação prática de uma **Arquitetura Web de 3 Camadas (Web, Aplicação e Banco de Dados)** altamente disponível, resiliente e escalável na AWS, distribuída em múltiplas Zonas de Disponibilidade (Multi-AZ).

![Capa Arquitetura 3-Tier AWS](Gemini_Generated_Image_glhrquglhrquglhr.jpg)

## 🎯 Objetivo do Projeto
Construir uma infraestrutura cloud seguindo boas práticas de isolamento de rede, segurança e elasticidade, garantindo que a aplicação permaneça disponível mesmo em caso de falha em uma Zona de Disponibilidade.

![Arquitetura em Funcionamento](o%20lab%20fucionando.png)

## 🛠️ Serviços e Recursos Implementados

* **Rede, DNS e Isolamento (VPC & Route 53):**
  * Criação de VPC customizada (`MY-VPC`) com sub-redes públicas e privadas em duas AZs (`Subnet.png`).
  * `Internet Gateway` (`My-Public-IGW`) para tráfego externo e `NAT Gateways` redundantes (`NAT-GW-1` e `NAT-GW-2`) para acesso seguro das instâncias privadas à internet.
  * `Route Tables` segmentadas por camada e gestão de DNS com **Amazon Route 53**.
* **Balanceamento de Carga e Elasticidade:**
  * `Application Load Balancer` externo (`Internet-facing`) para distribuir o tráfego dos usuários na camada Web.
  * `Application Load Balancer` interno (`Internal`) para isolar a comunicação com a camada de Aplicação.
  * `Auto Scaling Group` (`APP-SERVER.ASG`) vinculado a um `Launch Template` para escalabilidade automática e recuperação de instâncias.
* **Banco de Dados e Armazenamento:**
  * Cluster **Amazon Aurora (MySQL)** configurado em Multi-AZ com instância primária (`Writer`), réplica de leitura (`Reader`) e `DB Subnet Groups` dedicados.
  * Buckets **Amazon S3** para ativos da aplicação e retenção de `VPC Flow Logs`.
* **Segurança e Governança:**
  * `Security Groups` restritivos por camada (Web, App e DB) controlando o fluxo de tráfego.
  * `IAM Roles` aplicando o princípio do menor privilégio para comunicação entre EC2, S3 e gerenciamento sem chaves via **AWS Systems Manager (SSM)**.

## 📸 Evidências da Infraestrutura no Console AWS

### Balanceadores de Carga (Externo e Interno)
![Load Balancer Externo](EXTERNO-LOAUD-BALANCER.png)
![Load Balancer Interno](Interno-Loaud-Balancer.png)

### Auto Scaling Group (Instâncias Saudáveis)
![Auto Scaling Group](Grupo%20de%20Auto%20Scaling.png)

### Banco de Dados Amazon Aurora Multi-AZ & Subnet Groups
![RDS Aurora Multi-AZ](RDS%20Mult.Azs.png)
![DB Subnet Groups](Subnet%20Groups%20RDS.png)

### Rede e DNS (Subnets, Route Tables, Gateways e Route 53)
![Subnets](Subnet.png)
![Route Tables](Route%20tables.png)
![Internet Gateway](Internet%20Gateways.png)
![NAT Gateways](Nat%20Gateways.png)
![Route 53](ROUTE53.png)

### Segurança (Security Groups e IAM Role) e Armazenamento (S3)
![Security Groups](Security%20Groups.png)
![IAM Role](Role.png)
![Buckets S3](Backet%20S3.png)
