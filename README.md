# Trabalho Prático | DGT2823 - Tecnologias para Desenvolvimento de Soluções de Big Data

Este repositório contém a resolução do Trabalho Prático da disciplina DGT2823, com foco na manipulação, limpeza e análise inicial de dados utilizando a linguagem **Python** e a biblioteca **Pandas**.

## 🎯 Objetivos do Projeto
O trabalho foi dividido em microatividades exploratórias e um desafio final de tratamento de dados:
- Leitura e formatação de arquivos CSV.
- Criação de subconjuntos de dados (DataFrames).
- Configuração de parâmetros de visualização do Pandas (`max_rows`).
- Extração de informações gerais, tipos de dados (dtypes) e volumetria.
- **Limpeza de dados (Data Cleaning):** Tratamento de valores nulos (NaN), conversão e padronização de formatos de data (datetime) e remoção de registros inconsistentes.

## 📂 Estrutura do Repositório

- `trabalho_pratico_pandas.ipynb`: Notebook Jupyter contendo todo o código desenvolvido passo a passo.
- `dados.csv`: Arquivo original contendo o conjunto de dados utilizado na prática.

> **💡 Nota sobre o CSV:** Embora o arquivo `dados.csv` esteja disponibilizado neste repositório, o próprio notebook (`.ipynb`) possui uma célula inicial que gera fisicamente o arquivo CSV com o encoding (`utf-8`) e os separadores (`;`) corretos diretamente no ambiente de execução. Isso foi feito para garantir que a leitura ocorra sem erros de `KeyError` ou problemas de formatação invisível dependendo do sistema operacional.

## 🚀 Como Executar

A maneira mais fácil de testar o código é utilizando o **Google Colab**:
1. Abra o arquivo `.ipynb` deste repositório.
2. Clique no botão **"Open in Colab"** (caso tenha a extensão) ou importe o arquivo diretamente no [Google Colab](https://colab.research.google.com/).
3. Execute as células sequencialmente. Não é necessário fazer o upload do `dados.csv` manualmente, pois o próprio código cuida da criação e leitura do arquivo no ambiente virtual.

## 🛠️ Tecnologias Utilizadas
- **Linguagem:** Python 3
- **Bibliotecas:** Pandas, NumPy
- **Ambiente:** Google Colab / Jupyter Notebook

---

**Desenvolvido por Érica Abrantes**  
💼 [Portfólio](https://ericaignatios.com.br) | 💻 [GitHub](https://github.com/ericaabrantes)

Link do ipynb desenvolvido no colab: [Google Colab](https://colab.research.google.com/drive/194ykLO1EWdPDldVk6vaNtDqebUY35VEH)
