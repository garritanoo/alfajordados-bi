# Projeto: Gestão de Estoque, Finanças & Inteligência Comercial — Operação de Alfajores

![Google Sheets](https://img.shields.io/badge/Google_Sheets-181717?style=for-the-badge&logo=googlesheets&logoColor=34A853)
![Modelagem Relacional](https://img.shields.io/badge/Modelagem_Relacional_&_ETL-181717?style=for-the-badge&logo=databricks&logoColor=FF3621)
![Power BI](https://img.shields.io/badge/Roadmap:_Power_BI-181717?style=for-the-badge&logo=powerbi&logoColor=F2C811)
![Prophet ML](https://img.shields.io/badge/Roadmap:_Prophet_Forecast-181717?style=for-the-badge&logo=python&logoColor=3776AB)

![Dashboard AlfajorDados](imagens/dashboard-alfajordados.png)
_A imagem não está tão nítida, pois eu tive que tirar um print com o zoom em 50%, só assim era possível dispor toda a visualização, caso, você queira ver o dashboard antes de ler todo o repositório, clique [aqui](https://docs.google.com/spreadsheets/d/1iSCIKgS33ecdGT-E4qrMYFQ5MALuSnkdeQTlT7KowmE/). 

---

## 1. Problema de Negócio (Caso Real)

Este projeto nasceu de uma **operação comercial real** de compra e revenda de alfajores artesanais abastecendo um minimercado de condomínio. Como o modelo de operação envolve reposições periódicas por sabor, auditorias presenciais de prateleira (*conferências*) e repasses financeiros conforme o giro, surgiram desafios práticos de gestão:

- **Controle de rupturas:** Evitar que sabores de alto giro ficassem esgotados no ponto de venda enquanto outros ficavam parados.
- **Visibilidade financeira real:** Separar o fluxo de **abastecimento (compras/envios)** do fluxo de **giro efetivo (vendas ao consumidor final)** para acompanhar margem bruta, payback e ROI.
- **Base histórica estruturada:** Criar uma arquitetura de dados limpa desde o dia 1 para suportar análises futuras de sazonalidade e previsão de demanda.

---

## 2. Arquitetura de Dados & Pipeline no Google Sheets

Em vez de uma planilha única desestruturada, o sistema foi modelado em **12 abas interligadas** divididas em três camadas lógicas (simulando um fluxo de Data Warehouse):

### 🧱 Camada 1: Cadastro e Movimentação (Tabelas Fato e Dimensão)
- `tab_produtos`: Dimensão de SKUs (6 sabores ativos: *Creme de Avelã, Cookies e Cream, Paçoca, Pistache, Branco e Preto*), custos unitários (`R$ 2,00` e `R$ 4,00`), preços de venda (`R$ 5,00` e `R$ 6,00`) e flag de status (`Ativo`).
- `tab_abastecimento`: Registro cronológico de todas as remessas enviadas ao minimercado (`ID Abast`, data, quantidade, custo total e valor potencial de revenda).
- `tab_conferencia`: Auditorias periódicas na prateleira (`ID Conf`, quantidade restante na loja), calculando automaticamente a movimentação do período e classificando cada item (`Venda`, `Não vendeu`, `Reposição` ou `Esgotado`).
- `tab_historico_pagamentos`: Controle de liquidação financeira por remessa e intervalo em dias entre repasses.

### ⚙️ Camada 2: Enriquecimento Analítico (Feature Engineering)
- `tab_analitica_comercial` & `tab_analitica_operacional`: Tabelas analíticas consolidadas que cruzam datas com atributos temporais (`Dia da Semana`, `Mês`, `Período do Mês: Início, Meio e Final`), calculando `Receita`, `Custo` e `Lucro` por linha de movimentação.
- `tab_resumo_vendas` & `tab_historico_financeiro`: Séries temporais diárias e mensais estruturadas para análise de tendência e evolução de margem.

### 📊 Camada 3: Camada Executiva (Dashboard & Alertas)
- `tab_estoque` & `tab_vendas_mercadinho`: Painéis operacionais de saldo em tempo real (estoque próprio vs. estoque em loja) e alertas automáticos de ruptura (`Estoque Vazio`).
- `dashboard`: Painel gerencial consolidando indicadores comerciais e operacionais ao longo de **205 dias de operação** (`19/05/2026` a `10/12/2026`).

### 📝 Camada 4: Governança, Insights & Diário de Bordo
- `tab_insights`: Registro cronológico de marcos operacionais, anomalias e eventos externos de mercado (como entrada de concorrentes diretos no ponto de venda e efeito de canibalização entre linhas de produtos), classificados por origem (`Dashboard`, `Conferência`, `Histórico Vendas`) e categoria (`Venda`, `Financeiro`, `Operacional`).
- `diario_de_bordo`: Log técnico da evolução iterativa do modelo de dados (refatoração de abas redundantes, ajustes de regras matemáticas na conferência e decisões de negócio tomadas ao longo da operação, contando com apoio de IA generativa como copiloto de modelagem).

---

## 3. Estratégia da Solução e Principais KPIs

O painel gerencial foi dividido em duas frentes complementares de análise:

### 💼 1. Visão Comercial (Base: Abastecimento)
- **Receita Total:** `R$ 1.280,00` | **Lucro Bruto:** `R$ 608,00`
- **ROI Acumulado:** `542,86%` sobre o capital inicial investido (`R$ 112,00`)
- **Payback Operacional:** Recuperação rápida do aporte inicial logo nos primeiros dias de giro
- **Eficiência de Escoamento:** `227` unidades vendidas de `236` enviadas (**96% de taxa de conversão**)
- **Acompanhamento de Margem:** Monitoramento mensal (variação de `39%` para `33%`, `-06 p.p.`, após a introdução de sabores premium com custo unitário maior)

### 📦 2. Visão Operacional (Base: Conferência)
- **Sazonalidade Semanal e Mensal:** Volume de vendas por dia da semana e por período do mês (*Início, Meio e Final*)
- **Performance por SKU:** Ranking de volume vendido, velocidade média de venda por sabor, frequência de reposição e dias sem venda
- **Gestão de Ruptura:** Monitoramento de estoque próprio (`0 und`) vs. saldo disponível no minimercado (`9 und`)

---

## 4. Principais Insights de Negócio

1. **Padrão de Consumo por Dia da Semana:** **Segunda-feira** (`53` unidades) e **Quinta-feira** (`50` unidades) concentram os maiores picos de saída no minimercado, orientando os melhores dias para realizar reposições.
2. **Aceleração no Final do Mês:** O período **Final do Mês** concentra o maior volume de vendas (`88` unidades, contra `72` no Início e `67` no Meio), indicando maior demanda por consumo de conveniência na virada do mês.
3. **Impacto do Mix de Produtos na Receita e Margem:** A entrada dos sabores **Branco** e **Preto** elevou o faturamento (cada um representando **23,44%** da receita total), mas exigiu acompanhamento próximo da margem percentual por possuírem custo unitário superior (`R$ 4,00` vs. `R$ 2,00` dos sabores tradicionais).
4. **Alta Taxa de Giro (96%):** O modelo de abastecimento fracionado evitou perdas por validade, convertendo **227 de 236 unidades** enviadas em vendas efetivas.
5. **Efeito de Canibalização e Concorrência no Ponto de Venda:** O cruzamento qualitativo (`tab_insights`) revelou dois fatores externos críticos: a entrada de um produto concorrente direto no minimercado (setembro/2026) e a canibalização interna provocada pelo lançamento dos sabores *Branco* e *Preto*, que absorveram parte da demanda antes concentrada nos sabores crocantes (*Paçoca, Creme de Avelã, Cookies e Cream e Pistache*).

---

## Produto Final
Conjunto de planilhas publicado no **Google Sheets**:

[![Acessar o Projeto](https://img.shields.io/badge/PROJETO_ALFAJORDADOS-0EBC60?style=for-the-badge&logo=googlesheets&logoColor=FFFFFF)](https://docs.google.com/spreadsheets/d/1iSCIKgS33ecdGT-E4qrMYFQ5MALuSnkdeQTlT7KowmE/)

---

## 6. Roadmap de Evolução (Próximas Fases)

- **Fase 1 — Engenharia de Planilhas & Regras de Negócio (Concluída):** Estruturação das 12 abas relacionais, automação de status de estoque e dashboard analítico no Google Sheets.
- **Fase 2 — Dashboard Interativo no Power BI (Em planejamento):** Conexão direta com a base do Google Sheets para criação de painel executivo com **menu lateral interativo** (separando as visões *Comercial*, *Operacional*, *Financeira* e *Estoque*) e medidas em DAX.
- **Fase 3 — Previsão de Demanda com Machine Learning (Futuro):** Aplicação do algoritmo **Prophet** (Python) sobre a série histórica (`tab_resumo_vendas`) para prever a demanda semanal por sabor e otimizar o ponto de pedido.
