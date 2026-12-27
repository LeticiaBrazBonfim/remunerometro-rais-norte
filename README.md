<p align="center">
  <img src="assets/images/banner.svg" alt="Remunerômetro 2.0 · RAIS Norte · Ciência de Dados UFPB" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/UFPB-Ci%C3%AAncia%20de%20Dados-3641d6?style=flat-square" alt="UFPB · Ciência de Dados" />
  <img src="https://img.shields.io/badge/Dados%20oficiais-RAIS%202025-087f8c?style=flat-square" alt="Dados oficiais · RAIS 2025" />
  <img src="https://img.shields.io/badge/Vers%C3%A3o%20de%20teste-Regi%C3%A3o%20Norte-9a5116?style=flat-square" alt="Versão de teste · Região Norte" />
  <img src="https://img.shields.io/badge/Modelagem-Python%20%C2%B7%20scikit--learn-182230?style=flat-square" alt="Modelagem · Python e scikit-learn" />
</p>

<p align="center">
  <a href="#demonstração">Demonstração</a> ·
  <a href="#dados-e-uso">Dados e Uso</a> ·
  <a href="#metodologia">Metodologia</a> ·
  <a href="#arquitetura-e-fluxo">Arquitetura e Fluxo</a> ·
  <a href="#execução-local">Execução Local</a>
</p>

# Remunerômetro v2.0.0 — RAIS Norte

O Remunerômetro ajuda quem busca trabalho formal a comparar oportunidades antes de se candidatar. A partir de dados da RAIS 2025, ele estima uma referência histórica de remuneração mensal para o perfil informado.

**A versão de teste cobre apenas a região Norte.** A expansão para todas as regiões do Brasil está planejada para versões futuras.

## Demonstração

A função `remunerometro()` devolve uma estimativa em reais, uma faixa de valores e um aviso quando o perfil foge do que o modelo viu no treino.

[Notebook V2](notebooks/remunerometro-v2.ipynb) · [Ficha do modelo](results/ficha-modelo-v2.pdf) · [Exportação HTML](results/remunerometro-v2.html) · [Apresentação](results/apresentacao-v2.html)

## Dados e Uso

O modelo usa vínculos formais da região Norte com remuneração média mensal positiva.

| Fonte | Cobertura | Origem / Natureza | Uso no projeto | Arquivo no repositório |
| --- | --- | --- | --- | --- |
| [**MTE/PDET — RAIS**](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/acoes-e-programas/programas-projetos-acoes-obras-e-atividades/estatisticas-trabalho/microdados-rais-e-caged) | 2025 · Norte (5.645.037 vínculos) | Pública oficial | Base de vínculos formais, antes do filtro de remuneração positiva. | [`data/RAIS_VINC_PUB_NORTE.COMT.gz`](data/RAIS_VINC_PUB_NORTE.COMT.gz) |
| [**Remunerômetro — notebook V2**](notebooks/remunerometro-v2.ipynb) | Mesmo recorte da RAIS 2025 | Derivada de dados públicos | Cópia em Parquet para agilizar a leitura. | [`data/RAIS_VINC_PUB_NORTE.COMT.parquet`](data/RAIS_VINC_PUB_NORTE.COMT.parquet) |

[Dicionário de métricas, variáveis e contratos](docs/dados-e-variaveis.md) · [Regras de negócio](docs/regras-negocio.md)

## Metodologia

Quatro modelos foram comparados em cinco dobras com **2.000 vínculos de treino**. O Ridge teve o menor erro médio nessa comparação e foi escolhido antes do teste final.

<p align="center">
  <img src="assets/images/resultados-v2.svg" alt="Comparação de quatro modelos. No teste, o Ridge teve erro médio de R$ 1.374,79, 26,31% menor que a previsão fixa. A faixa cobriu 79,50% dos vínculos." width="100%" />
</p>

### Referências

- **Morettin e Singer**. Fundamentos (capítulo 1, seções 1.5 e 1.6). [Estatística e Ciência de Dados](https://www.ime.usp.br/bib/estatistica-e-ciencia-de-dados-publicacao-de-docentes-do-ime-usp/)
- **James et al.** Aprendizado supervisionado, validação, regularização e árvores (capítulos 2, 4, 5, 6 e 8). [An Introduction to Statistical Learning with Applications in Python](https://www.statlearning.com/)
- **Inria e scikit-learn**. Modelagem e cuidados para evitar vazamento entre treino e teste. [Machine Learning in Python with scikit-learn](https://inria.github.io/scikit-learn-mooc/) · [Common pitfalls and recommended practices](https://scikit-learn.org/stable/common_pitfalls.html)
- **Christoph Molnar**. Leitura sobre interpretação de modelos. [Interpretable Machine Learning](https://christophm.github.io/interpretable-ml-book/)
- **Matheus Facure e Chernozhukov et al.** Leituras complementares sobre inferência causal. [Causal Inference for the Brave and True](https://matheusfacure.github.io/python-causality-handbook/landing-page.html) · [Applied Causal Inference Powered by ML and AI](https://causalml-book.org/)

## Arquitetura e Fluxo

<p align="center">
  <img src="assets/images/arquitetura-fluxo.svg" alt="Fluxo da RAIS ao notebook. Os dados são preparados e separados em treino e teste. O treino seleciona o Ridge. O teste mede o erro e a cobertura da faixa. A função devolve valor, faixa e aviso." width="100%" />
</p>

## Tecnologias

| Etapa | Tecnologias e Função |
| --- | --- |
| Preparação | ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-173a5e?logo=numpy&logoColor=white) ![PyArrow](https://img.shields.io/badge/PyArrow-245781?logo=apachearrow&logoColor=white) ![Apache Parquet](https://img.shields.io/badge/Apache%20Parquet-245781?logo=apacheparquet&logoColor=white)<br>Leitura, preparo e armazenamento dos dados. |
| Modelagem | ![scikit-learn](https://img.shields.io/badge/scikit--learn-9a5116?logo=scikitlearn&logoColor=white) ![joblib](https://img.shields.io/badge/joblib-314d68)<br>Treino, avaliação e gravação do modelo. |
| Análise | ![Matplotlib](https://img.shields.io/badge/Matplotlib-17627a)<br>Gráficos de exploração e diagnóstico. |
| Execução local | ![Python 3.14.8](https://img.shields.io/badge/Python-3.14.8-3776ab?logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-99521b?logo=jupyter&logoColor=white)<br>Ambiente em que o notebook é executado. |

## Estrutura do Projeto

```text
.
├── archive/                       # Notebook e HTML da V1
├── assets/images/                 # Banner e figuras do README
├── data/                          # Base e cache Parquet
├── docs/                          # Dicionário e regras de negócio
├── notebooks/                     # Notebook da V2
├── results/                       # HTML, ficha e apresentação da V2
└── requirements.txt
```

A **V1** formulou o problema e comparou modelos lineares. A **V2** incluiu modelos de árvore e a função de consulta. [Notebook V1](archive/remunerometro-v1.ipynb) · [Exportação HTML da V1](archive/remunerometro-v1.html)

## Execução Local

Se ainda não tiver o projeto, use o Git com Git LFS configurado para clonar o repositório com os dados.

```powershell
git clone https://github.com/LeticiaBrazBonfim/remunerometro-rais-norte.git
```

Com o projeto em mãos, use os arquivos já disponíveis em `data/`. No Windows, use **Python 3.14.8** e um editor de notebooks, como o VS Code com a extensão Jupyter. Abra o PowerShell na raiz do projeto e execute os comandos abaixo.

```powershell
python --version
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip check
```

1. O notebook usa `data/RAIS_VINC_PUB_NORTE.COMT.parquet`. Se esse arquivo estiver ausente, ele o gera a partir de `data/RAIS_VINC_PUB_NORTE.COMT.gz`.
2. Abra a pasta do projeto no editor e, dentro dela, abra o [notebook da V2](notebooks/remunerometro-v2.ipynb). Depois, selecione o kernel `.venv\Scripts\python.exe` e use **Executar tudo**. O notebook salva o modelo em `data/remunerometro_v2.joblib`.

O kernel pode iniciar na raiz ou em subpastas do projeto. O notebook localiza a raiz por `.gitattributes` e `requirements.txt` e reúne os caminhos da base, do cache e do modelo em `data/`.

<p align="center">
  <sub>Projeto individual de Letícia Braz Bonfim · Aprendizagem de Máquina Supervisionada · UFPB</sub>
</p>
