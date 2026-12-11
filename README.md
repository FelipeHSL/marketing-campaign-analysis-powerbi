<div align="center">
  <a href="#english-version"><img src="https://flagcdn.com/16x12/us.png" alt="US"> English Version</a> | <a href="#versao-em-portugues"><img src="https://flagcdn.com/16x12/br.png" alt="BR"> Versão em Português</a>
</div>


---

<a name="english-version"></a>
# 📊 Marketing Campaign Performance & Customer Insights — Power BI

[![Live Dashboard](https://img.shields.io/badge/Power_BI-Live_Dashboard-2ea44f?style=for-the-badge&logo=powerbi)](https://app.powerbi.com/view?r=eyJrIjoiZWZjZTEzMGItZGMxOC00ZDc1LWFkZDktZDc3M2MxZmE3NmRhIiwidCI6ImYyOWU0MDQ5LTM2YjctNDIxMC04NDhmLWE2YTYxMWI5M2FjZCJ9)

## 📋 Project Overview
This end-to-end Business Intelligence project analyzes customer purchasing behavior, product revenue distribution, sales channel performance, and conversion rates across six marketing campaigns. The goal is to identify high-value customer segments and optimize future marketing budget allocation.

### 📊 Dashboard Preview
![Marketing Campaign Dashboard](Images/dashboard_marketing.png)

> 🔗 **[Click here to explore the interactive live dashboard](https://app.powerbi.com/view?r=eyJrIjoiZWZjZTEzMGItZGMxOC00ZDc1LWFkZDktZDc3M2MxZmE3NmRhIiwidCI6ImYyOWU0MDQ5LTM2YjctNDIxMC04NDhmLWE2YTYxMWI5M2FjZCJ9)**

---

## 💡 Key Business Insights
* **Overall Revenue & Conversion:** Across **28K total purchases**, the business generated **$1.36M in total revenue**, with an **Average Spend per Customer of $605.50** and an overall **Campaign Acceptance Rate of 7.45%**.
* **Product Revenue Concentration:** **Wines ($0.68M)** account for exactly **50% of total revenue**, followed by **Meat ($0.37M)** — together driving over **77%** of all company sales.
* **Channel Performance:** **Physical Stores (46.19%)** lead transaction volume with 13K purchases, followed by **Web Purchases (32.58%)** and **Catalog (21.22%)**.
* **Campaign Effectiveness & Audience:** The **Last Campaign** achieved the highest conversion rate (more than double the previous campaigns), while the **18–30 age group** showed the strongest campaign acceptance (**9.05%**).

---

## 🛠️ Tools & Techniques Applied
* **Power Query (ETL):** Data cleaning, deduplication of customer IDs, outlier filtering (`Year_Birth`), marital status standardization, age group segmentation, and unpivoting product/channel/campaign matrices into a clean dimensional model.
* **Data Modeling & DAX:** Star Schema modeling (`dClients` central dimension filtering `fProducts`, `fCanals`, and `fCampaigns`), dynamic `RANKX` conditional formatting for highlighting top performers, and KPI measures.
* **Data Storytelling & UI Design:** Modern SaaS/Growth dark-mode layout designed in **PowerPoint** (1920x1080px) featuring sharp geometric grids, deep purple tones, and electric cyan accent bars.

---

## 📂 Repository Structure
* `Data/`: Raw marketing campaign dataset.
* `Dashboard/`: Native Power BI file (`.pbix`).
* `Images/`: High-resolution dashboard screenshots.

---
---

<a name="versao-em-portugues"></a>
# 📊 Performance de Campanhas de Marketing & Insights de Clientes — Power BI

[![Dashboard Interativo](https://img.shields.io/badge/Power_BI-Live_Dashboard-2ea44f?style=for-the-badge&logo=powerbi)](https://app.powerbi.com/view?r=eyJrIjoiZWZjZTEzMGItZGMxOC00ZDc1LWFkZDktZDc3M2MxZmE3NmRhIiwidCI6ImYyOWU0MDQ5LTM2YjctNDIxMC04NDhmLWE2YTYxMWI5M2FjZCJ9)

## 📋 Visão Geral do Projeto
Este projeto de Business Intelligence de ponta a ponta analisa o comportamento de compra dos clientes, a distribuição de receita por categoria de produto, o desempenho dos canais de venda e as taxas de conversão ao longo de seis campanhas de marketing. O objetivo é identificar os segmentos mais rentáveis e direcionar investimentos futuros.

### 📊 Visualização do Dashboard
![Dashboard Performance de Marketing](Images/dashboard_marketing.png)

> 🔗 **[Clique aqui para explorar o dashboard interativo ao vivo](https://app.powerbi.com/view?r=eyJrIjoiZWZjZTEzMGItZGMxOC00ZDc1LWFkZDktZDc3M2MxZmE3NmRhIiwidCI6ImYyOWU0MDQ5LTM2YjctNDIxMC04NDhmLWE2YTYxMWI5M2FjZCJ9)**

---

## 💡 Principais Insights de Negócio
* **Receita e Conversão Geral:** Com **28 mil compras realizadas**, a operação gerou **$1,36 Milhão em receita total**, alcançando um **Ticket Médio de $605,50 por cliente** e uma **Taxa Média de Aceitação de Campanhas de 7,45%**.
* **Concentração por Produto:** A categoria de **Vinhos ($0,68 Mi)** representa exatamente **50% de todo o faturamento**, seguida por **Carnes ($0,37 Mi)** — juntas, as duas categorias concentram mais de **77%** das vendas.
* **Canais de Venda:** As **Lojas Físicas (46,19%)** lideram o volume de pedidos (13 mil compras), seguidas pelo **Site / Web (32,58%)** e **Catálogo (21,22%)**.
* **Eficiência de Campanha e Público:** A **Última Campanha** obteve a maior taxa de conversão (mais que o dobro das campanhas anteriores), com destaque para o público jovem de **18 a 30 anos**, que liderou a aceitação com **9,05%**.

---

## 🛠️ Ferramentas e Técnicas Aplicadas
* **Power Query (ETL):** Limpeza de dados, remoção de IDs duplicados, filtragem de anomalias de idade, padronização de estado civil, criação de faixas etárias e despivoteamento (*Unpivot*) de produtos, canais e campanhas.
* **Modelagem Dimensional e DAX:** Estruturação em *Star Schema* (`dClients` filtrando `fProducts`, `fCanals` e `fCampaigns`), destaque dinâmico dos líderes via `RANKX` e medidas de receita e conversão.
* **Storytelling de Dados e Design UI:** Layout moderno em *dark mode* desenhado no **PowerPoint** (1920x1080px) com blocos geométricos retos, paleta roxa profunda e filetes de destaque em ciano.

---

## 📂 Estrutura do Repositório
* `Data/`: Base de dados bruta das campanhas de marketing.
* `Dashboard/`: Arquivo original do Power BI (`.pbix`).
* `Images/`: Capturas de tela do painel em alta resolução.
