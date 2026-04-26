# 📊 Xbox Game Pass — Sales Dashboard

Projeto desenvolvido como parte do desafio **"Criando um Dashboard de Vendas no Excel"** da trilha [TOTVS — Fundamentos de Engenharia de Dados e Machine Learning](https://web.dio.me/track/totvs-fundamentos-de-engenharia-de-dados-e-machine-learning) na DIO.

---

## 🎯 Objetivo

Transformar dados brutos de assinantes do Xbox Game Pass em um dashboard visual e analítico no Excel, respondendo perguntas de negócio sobre faturamento, tipos de plano e season passes.

---

## 📁 Estrutura do Arquivo

O arquivo `dashboard_xbox.xlsx` contém 4 abas:

| Aba | Descrição |
|-----|-----------|
| **Assets** | Paleta de cores e elementos visuais do tema Xbox |
| **Bases** | Base de dados bruta com 295 assinantes |
| **Cálculos** | Tabelas de apoio respondendo as 4 perguntas de negócio |
| **Dashboard** | Painel visual com cards de KPI e gráfico de barras |

---

## 🎨 Visual do Dashboard

O dashboard segue a identidade visual do Xbox:

- Barra lateral e cards com fundo **verde Xbox (#22C55E)**
- Valores em destaque com fonte grande em verde
- Gráfico de barras horizontal comparando auto renovação (Yes vs No)
- Fundo cinza claro neutro para contraste

---

## ❓ Perguntas de Negócio Respondidas

1. **Faturamento total de planos anuais** — por tipo de plano (Core, Standard, Ultimate)
2. **Faturamento anual por auto renovação** — separado entre clientes com e sem renovação automática
3. **Vendas do EA Play Season Pass** — quantidade de assinantes e faturamento por plano
4. **Vendas do Minecraft Season Pass** — quantidade de assinantes e faturamento por plano

---

## 📈 KPIs do Dashboard

| Indicador | Valor |
|-----------|-------|
| EA Play Season Pass | R$ 2.940 |
| Minecraft Season Pass | R$ 3.880 |
| Xbox Game Pass Total | R$ 7.633 |
| Anual c/ Auto Renovação (Yes) | R$ 1.537 |
| Anual s/ Auto Renovação (No) | R$ 217 |

---

## 🗂️ Dados Utilizados

- **Fonte:** [base.xlsx](https://hermes.dio.me/files/assets/805d54f9-6d53-4246-bed7-4aa2da615923.xlsx) — DIO / Santander Dev Week
- **Referência:** [dashboard_xbox_finalizado.xlsx](https://hermes.dio.me/files/assets/0120950e-64c8-4092-a257-ba22ed198c69.xlsx)

---

## 🛠️ Como Reproduzir

1. Baixe o arquivo `dashboard_xbox.xlsx`
2. Abra no Microsoft Excel (recomendado) ou LibreOffice Calc
3. Os cálculos são dinâmicos — qualquer alteração na aba **Bases** atualiza automaticamente o dashboard
