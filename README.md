# Power BI: portfólio de dashboards

Dashboards que construí em Power BI estudando e praticando: vendas, finanças, logística, clientes, marketing, NPS, RH e alguns temas por diversão (Copa, Fórmula 1, NBA e Netflix). Cada pasta tem o `.pbix` e, quando existe, as bases, os fundos feitos no Figma e o material de apoio.

![Dashboard Comercial](Dashboard%20Comercial/2/Dash.png)

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-medidas-0B5FFF?style=flat-square)
![Figma](https://img.shields.io/badge/Figma-fundos%20e%20layout-F24E1E?style=flat-square&logo=figma&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-base%20Pinski-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)

## Galeria

| Comercial | Financeiro |
|---|---|
| ![Análise de vendas](Dashboard%20Comercial/2/Dash.png) | ![Financeiro](Dashboard%20Financeiro/2/Financeiro.png) |

| Clientes | Email Report |
|---|---|
| ![Clientes](Dashboard%20Clientes/Dashboard.png) | ![Email Report](Dashboard%20Email%20Report/Dashboard.png) |

| Fórmula 1 | Copa dos Dashboards |
|---|---|
| ![Fórmula 1](Dashboard%20-%20Formula%201/F1.png) | ![Copa](Dashboard%20Copa/Dashboard.jpeg) |

## Dashboards

| Pasta | O que tem |
|---|---|
| [Dashboard Comercial](Dashboard%20Comercial) | Duas versões de análise de vendas: total vendido, lucro, margem, notas, cobertura de clientes, por ano, marca, continente e país |
| [Dashboard Financeiro](Dashboard%20Financeiro) | Receita, despesas, imposto, lucro, margem, transações por banco e lucro mensal em cascata (duas versões) |
| [Dashboard Clientes](Dashboard%20Clientes) | Receita e ticket médio por cliente, grupos e matriz de ação (fidelizar, valorizar, desenvolver, encantar) |
| [Dashboard Logistica](Dashboard%20Logistica) | Cinco versões, com bases, temas de cor e vídeos de demonstração |
| [Dashboard Vendas](Dashboard%20Vendas) | Vendas |
| [Dashboard Marketing Analytics](Dashboard%20Marketing%20Analytics) | Facebook Ads e Google Ads, com guias e apostila passo a passo |
| [Dashboard NPS](Dashboard%20NPS) | Pesquisa de NPS com cadastro de clientes e localidade, layouts claro e escuro, e o desafio DP6k (dias 1 a 3 e final) |
| [Dashboard Email Report](Dashboard%20Email%20Report) | Volume de e-mails enviados e recebidos por mês, dia e hora, com visuais feitos no Figma |
| [Dashboard RH](Dashboard%20RH) | Indicadores de pessoas |
| [Dashboard Qualidade](Dashboard%20Qualidade) | Indicadores de qualidade |
| [Dashboard Projetos](Dashboard%20Projetos) | Acompanhamento de projetos (duas versões) |
| [Dashboard Pronto Atendimento](Dashboard%20Pronto%20Atendimento) | Atendimento de clientes |
| [Dashboard Conexa](Dashboard%20Conexa) | Case Conexa |
| [Dashboard - Formula 1](Dashboard%20-%20Formula%201) | Corridas, equipes e pilotos |
| [Dashboard Copa](Dashboard%20Copa) | Resultados das Copas, artilheiros, evolução do ranking e disputa entre seleções |
| [Dashboard NBA](Dashboard%20NBA) | Jogadores e times da NBA |
| [Dashboard Netflix](Dashboard%20Netflix) | Catálogo da Netflix |
| [Bases de Dados](Bases%20de%20Dados) | Backup do banco Pinski (SQL Server), script das views, metas de 2022 e 2023 e calendário |
| [Workshop Storytelling](Workshop%20Storytelling) | Material do workshop de storytelling com dados |
| [Assets](Assets) | Fundos em Figma e PowerPoint |

## Como abrir

Instale o [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows) e abra o `.pbix` da pasta. Alguns dashboards leem planilhas da própria pasta: se o Power BI reclamar do caminho, aponte a fonte de dados para o arquivo do repositório em *Transformar dados > Configurações da fonte de dados*.

O repositório tem perto de 800 MB por causa dos `.pbix` e dos vídeos. Para baixar só uma pasta:

```bash
git clone --filter=blob:none --sparse https://github.com/felipearian/Power-Bi.git
cd Power-Bi
git sparse-checkout set "Dashboard Financeiro"
```
