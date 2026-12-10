# 🚗 Análise Cruzada: Mercado Automotivo vs. Segurança Veicular no Brasil (2026)

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Pandas](https://img.shields.io/badge/Data%20Analysis-Pandas-150458.svg)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen.svg)

## 📌 Contexto e Objetivo do Projeto
Este projeto investiga a correlação entre o volume de emplacamentos de veículos novos no Brasil em 2026 e os índices de furtos e roubos registrados no mesmo período. O objetivo é identificar os modelos em **Zona de Duplo Risco** — veículos que sustentam alto volume de vendas zero-quilômetro enquanto alimentam o mercado paralelo de autopeças — e avaliar o impacto da eletrificação e da renovação da frota na precificação de seguros e proteção patrimonial.

## 📊 Fontes de Dados
* **Emplacamentos (Vendas 2026):** Dados consolidados do mercado automotivo nacional (acumulado 2026).
* **Estatísticas de Furtos e Roubos:** Levantamento consolidado de sinistros veiculares no Brasil (1º semestre de 2026 e balanço anual de ocorrências).

## 🔍 Principais Descobertas (Insights)

1. **O Descompasso Geracional:**
   * O topo do ranking de furtos ainda é liderado por modelos que já saíram de linha ou mudaram de geração, como **Ford Ka** (1º lugar) e **Volkswagen Gol** (3º lugar).
   * Quadrilhas operam pela lógica de liquidez de desmanche: frotas envelhecidas (4 a 10 anos de uso) geram alta demanda por peças de reposição de baixo rastreamento.

2. **A Zona de Duplo Risco (Interseção Crítica):**
   * **Chevrolet Onix** e **Hyundai HB20** são os únicos modelos do país que ocupam simultaneamente o **Top 10 de vendas zero-quilômetro** e o **Top 5 nacional de furtos e roubos**, pressionando o Custo Total de Propriedade (TCO) via prêmio de seguro.
   * **Fiat Argo**, **Fiat Mobi** e **Jeep Compass** apresentam risco elevado com forte concentração regional nos grandes centros do Sudeste (SP e RJ).

3. **O Efeito Escudo dos Eletrificados e Novos SUVs:**
   * Modelos que impulsionam o crescimento de vendas em 2026 — como **BYD Dolphin Mini**, **GWM Haval H6** e **VW Tera** — mantêm baixa atratividade criminal devido à frota ainda recente (sem demanda de oficina paralela), arquitetura eletrônica fechada e rastreamento nativo embarcado.

4. **Assimetria Regional:**
   * **São Paulo** lidera em volume absoluto (mais de 112 mil registros anuais, com 83,9% de furtos sem abordagem na capital).
   * **Rio de Janeiro** lidera em densidade proporcional à frota (516,8 ocorrências por 100 mil veículos).

## 🛠️ Metodologia e Script
O script em `scripts/cruzamento_risco_frota.py` realiza o merge entre as bases de vendas e sinistros, classifica os veículos em quatro quadrantes estratégicos (*Zona Crítica*, *Frota Legada*, *Escudo Tecnológico* e *Baixa Exposição*) e gera o gráfico de dispersão para análise de risco.

## 🚀 Como Executar
```bash
git clone [https://github.com/SEU-USUARIO/analise-cruzada-vendas-roubos-auto-2026.git](https://github.com/SEU-USUARIO/analise-cruzada-vendas-roubos-auto-2026.git)
cd analise-cruzada-vendas-roubos-auto-2026
pip install pandas matplotlib seaborn
python scripts/cruzamento_risco_frota.py
