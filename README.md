# 📊 Desafio de Analytics: Dashboard de Varejo (SQL & Power BI)

Este projeto simula um desafio técnico real de Business Intelligence para uma grande rede de vestuário com mais de 25 lojas. O objetivo foi transformar dados brutos de transações em relatórios estratégicos para a Diretoria e Táticos para os Gerentes de Loja.

## 🎯 O Desafio de Negócio

Como parte da equipe de Analytics, a missão era automatizar um relatório semanal contendo 3 KPIs principais:
1.  **Faturamento Total**
2.  **Quantidade de Produtos Vendidos**
3.  **Ticket Médio Real** (Por transação, não por produto)

**Requisitos de Entrega:**
* **Visão Diretoria:** Ranking geral das 25 lojas.
* **Visão Gerente:** Relatório individual onde cada gerente recebe apenas os dados da sua unidade.
* **Período:** Dados consolidados do ano atual.

---

## 🛠️ Tecnologias Utilizadas
* **Oracle Database (SQL):** Extração, tratamento e criação de Views.
* **Power BI:** Modelagem de dados, medidas DAX e Visualização de Dados.
* **Excel/CSV:** Conexão intermediária para carga de dados.

---

## 🧠 Solução Técnica 1: SQL e Banco de Dados

O principal desafio na etapa de SQL foi a **granularidade dos dados**. A tabela de vendas registrava uma linha por produto. Para calcular o **Ticket Médio** corretamente, foi necessário contar os cupons fiscais únicos (`CÓDIGO_VENDA`) e não a contagem de linhas.

### Query Principal (Lógica Aplicada)
Utilizei a função `COUNT(DISTINCT ...)` para resolver o problema de duplicidade de vendas na composição do ticket médio.

```sql
SELECT
    ID_LOJA AS LOJA,
    SUM(VALOR_FINAL) AS FATURAMENTO,
    SUM(QUANTIDADE) AS QTD_PRODUTOS_VENDIDOS,
    -- Cálculo do Ticket Médio Real (Faturamento / Vendas Únicas)
    ROUND(SUM(VALOR_FINAL) / COUNT(DISTINCT "CÓDIGO_VENDA"), 2) AS TICKET_MEDIO
FROM
    VENDAS2
WHERE
    EXTRACT(YEAR FROM "DATA") = 2019
GROUP BY
    ID_LOJA
ORDER BY
    FATURAMENTO DESC;

Automação com Views
Para evitar reescrever queries semanalmente, a lógica foi encapsulada em Views no Oracle:

VIEW_RELATORIO_DIRETORIA: Já traz os dados ordenados por ranking.

VIEW_RELATORIO_GERENTES: Traz os dados prontos para serem filtrados por ID da loja.
