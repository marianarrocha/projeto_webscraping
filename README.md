# 🧩 Pipeline ETL – Mercado Financeiro e Startups

## 📘 Descrição do Projeto

Este projeto tem como objetivo desenvolver um pipeline ETL (Extração, Transformação e Carga) em Python, integrando dados do mercado financeiro e notícias sobre startups para criar uma base analítica consolidada.

O trabalho une **web scraping** e coleta via **API pública (Yahoo Finance)** para capturar tanto notícias do ecossistema de inovação quanto séries históricas de ações de empresas de tecnologia e startups listadas na bolsa.

---

## ⚙️ Tecnologias Utilizadas

- **Linguagem:** Python 3.9+
- **Coleta:** `requests`, `BeautifulSoup`, `Selenium`, `yfinance`
- **Armazenamento:** arquivos `.parquet` (formato analítico)
- **Ambiente de execução:** Jupyter Notebook

---

## 🧠 Etapas do Pipeline

### 🕸️ 1. Coleta de Dados (Web Scraping)

Foi implementada uma rotina de web scraping para capturar notícias de um portal especializado em startups. A extração foi feita em duas camadas:

- **Camada 1 (site principal):** captura de links, autores, títulos e datas de publicação.
- **Camada 2 (notícia interna):** acesso individual a cada link coletado para obter o resumo e texto completo da notícia.

A coleta utilizou uma combinação das bibliotecas **BeautifulSoup** e **Selenium**, permitindo lidar tanto com páginas estáticas quanto dinâmicas.

### 💹 2. Coleta de Dados Financeiros

Foram extraídas séries históricas de preços de ações relacionadas a empresas de tecnologia e startups, como:

`CASH3.SA`, `ENJU3.SA`, `NU`, `PAGS`, `BMOB3.SA`

A coleta foi feita utilizando a API pública do **Yahoo Finance (yfinance)**, abrangendo o período dos últimos 6 meses e incluindo:

- preços de abertura e fechamento  
- volume  
- variações diárias  

### 🧩 3. Transformação e Armazenamento

Após a coleta, os dados passaram por **tratamento e padronização**, sendo organizados em tabelas intermediárias e posteriormente salvos em arquivos `.parquet`.

As tabelas criadas foram:

- `indices` — contém informações consolidadas sobre índices e datas  
- `site_ext` — contém dados extraídos da página principal de notícias  
- `site_int` — contém dados das páginas internas (conteúdo completo das notícias)  
- `df_stocks` — contém as séries históricas de ações coletadas via Yahoo Finance  

Após o tratamento, o pipeline gerou os seguintes arquivos finais:

- `indices.parquet`  
- `df_stocks.parquet`  
- `noticia_df.parquet`  

---

## 📂 Saída Final

A base resultante consolida dados financeiros e informativos sobre startups, possibilitando **análises integradas** entre noticiário e comportamento de mercado.
