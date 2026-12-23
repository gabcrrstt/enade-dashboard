<p align="center"><img src="assets/cover.png" alt="ENADE 2023 dashboard" width="100%"/></p>

<h1 align="center">📊 Dashboard ENADE 2023</h1>

<p align="center">Painel interativo com os indicadores de qualidade da educação superior do ENADE 2023 (INEP), feito com Dash e Plotly.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Plotly%20Dash-3F4F75?style=flat-square&logo=plotly&logoColor=white" alt="Plotly Dash"/>
  <img src="https://img.shields.io/badge/UNIR%20%C2%B7%20T%C3%B3picos%20Avan%C3%A7ados%202-2e8b57?style=flat-square" alt="UNIR · Tópicos Avançados 2"/>
</p>

<details>
<summary>🇺🇸 English summary</summary>

An interactive dashboard of the ENADE 2023 higher-education quality indicators published by INEP (Brazil), built with Dash and Plotly. It has a state (UF) filter, a bar chart with the mean continuous ENADE concept by evaluation area, and a scatter plot of the standardized General Education vs. Specific Knowledge scores. It was a project for the course Tópicos Avançados 2 (Computer Science, UNIR).

</details>

## 📌 Sobre

O ENADE avalia o desempenho de estudantes de cursos de graduação no Brasil. Este painel carrega a planilha pública de resultados do ENADE 2023 do INEP e permite explorar os conceitos por área de avaliação e por estado. Foi feito para a disciplina *Tópicos Avançados 2* (Ciência da Computação, UNIR).

## ✨ O que tem aqui

- **Filtro por UF:** todos os gráficos respondem ao estado escolhido.
- **Média do Conceito Enade por área:** barras horizontais com a média do Conceito Enade (Contínuo) de cada área de avaliação.
- **Formação geral × conhecimento específico:** dispersão das notas padronizadas (FG × CE), colorida pela faixa do Conceito Enade, com nome da IES e área ao passar o mouse.

**Dados:** `conceito_enade_2023.xlsx`, aba `PLANILHA_ENADE`, com os resultados públicos do ENADE 2023 (INEP).

## 🛠 Tecnologias

Python · Pandas · Dash · Plotly · openpyxl

## ▶ Como rodar

```bash
pip install -r requirements.txt
python app.py
```

Abra http://localhost:8050. Defina a variável de ambiente `PORT` para usar outra porta.

## 📂 Estrutura

```text
.
├── app.py                    # aplicação Dash
├── conceito_enade_2023.xlsx  # dados do INEP
├── requirements.txt
└── assets/cover.png
```

## 👩‍💻 Autora

Feito por **Gabrielly Cristine** · [portfólio](https://gabcrrstt.github.io/) · [GitHub](https://github.com/gabcrrstt)
