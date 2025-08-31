# Relatório de Implementação de Serviços AWS  

**Data de início do projeto:** Janeiro/2025  

## Introdução  
Este relatório apresenta o processo de implementação de ferramentas na empresa **Tech SabsAll Brasil**, realizado por **Ana Silva – Líder de Cloud Engineering**.  

O objetivo do projeto foi **elevar a maturidade do uso de cloud computing através da implementação de 3 serviços AWS**, com a finalidade de:  
- Reduzir custos imediatos  
- Otimizar a performance  
- Aumentar a segurança dos ambientes  

---

## Descrição do Projeto  
O projeto foi dividido em **3 etapas**, cada uma com objetivos específicos:  

### Etapa 1 – *AWS Cost Explorer & Budgets*  
- **Foco:** Proporcionar visibilidade completa dos gastos e criação de alertas de orçamento para evitar surpresas na fatura e identificar oportunidades de economia. 
- **Descrição do caso de uso:**  
  - Antes da implementação, a empresa não possuía uma visão clara e granular sobre os custos em nuvem. Com o Cost Explorer, foi possível analisar os gastos históricos e detalhar por serviço, identificando que cerca de 40% dos custos com EC2 eram provenientes de instâncias subutilizadas.</br>
Simultaneamente, foram criados budgets no valor de R$ 15.000,00, com alertas automáticos configurados para 80% e 100% do limite. Essa medida possibilitou ações corretivas antes do fechamento da fatura, prevenindo gastos excessivos.

---

### Etapa 2 – *AWS Savings Plans*  
- **Foco de ferramenta:** Redução de custos com compromisso de uso consistente (EC2, Fargate, Lambda) por um periodo de 1 ou 3 anos.  
- ** Descrição de caso de uso:**  
A partir da análise do Cost Explorer, foram identificados workloads estáveis e previsíveis, como servidores de banco de dados e ambientes críticos de produção.
Para essas cargas de trabalho, foi adquirido um Savings Plan de 3 anos, permitindo uma economia imediata de até 72% em comparação ao modelo On-Demand, sem necessidade de mudanças na infraestrutura ou impacto na performance. 

---

### Etapa 3 – *AWS S3 Intelligent-Tiering*  
- **Foco da ferramenta :** Redução automática de custos de armazenamento, movendo objetos entre camadas de acesso conforme a frequência de uso, sem impacto na performance ou nas taxas de recuperação.  
- **Descrição do caso de uso:**  
A empresa armazenava mais de 300 TB em buckets S3 Standard. Uma análise revelou que aproximadamente 60% desses dados não eram acessados há mais de 90 dias, incluindo logs antigos e backups de mídia.</br>
A migração manual para a camada S3 Standard-IA se mostrou inviável e suscetível a erros. Com a ativação do Intelligent-Tiering, os objetos passaram a ser movidos automaticamente entre as camadas de custo, resultando em uma economia aproximada de 40% nos gastos com armazenamento, sem exigir gerenciamento manual.
---

## Impacto  
A implementação combinada das três soluções resultou em:  
- Redução de **35% nos custos mensais** no primeiro mês  
- Previsão de economia ainda maior nos meses seguintes (após consolidação do Savings Plan)  
- Ganho de visibilidade, governança e automação dos recursos em nuvem  

---

## Próximos Passos

- Avaliar o uso de Reserved Instances para RDS, visando otimização dos custos com bancos de dados.
-Implementar o AWS Trusted Advisor para recomendações contínuas de segurança e economia.
- Expandir o uso do AWS CloudWatch para monitoramento avançado e otimização proativa de workloads críticos.

---

## Responsável pelo Projeto  
**Ana Silva**  
Líder de Cloud Engineering  
Tech SabsAll Brasil  
