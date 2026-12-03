# Remunerômetro 2.0 — RAIS Norte

Projeto individual de aprendizado de máquina supervisionado de Letícia Braz Bonfim. O enunciado e os materiais fornecidos pelo professor estão em `documentacao/`.

## Objetivo

Oferecer a quem busca trabalho uma referência histórica para comparar cenários de oportunidades na região Norte. O modelo estima a remuneração média mensal nominal de um vínculo formal na RAIS 2025. A previsão não é o salário oferecido por uma vaga.

## Método e resultado

Foram usados vínculos com remuneração média mensal positiva. A semente individual, os 2.000 vínculos de treino e os 978.799 vínculos de teste preservam a continuidade com a V1. Baseline, Ridge, árvore de decisão e random forest foram comparados em cinco dobras, com preparo dos atributos dentro de `Pipeline`.

O Ridge foi escolhido antes de abrir o teste: MAE médio de R$ 1.369,17 na validação, contra R$ 1.392,82 da random forest. No teste, o MAE foi R$ 1.374,79; a faixa nominal de 80% cobriu 79,50% dos vínculos. A função `remunerometro()` devolve previsão, faixa e aviso para perfis fora do domínio observado. Erros por escolaridade e sexo e limitações estão no notebook e na ficha do modelo.

## Arquivos

| Caminho | Conteúdo |
|---|---|
| `entrega/REM2_Leticia.ipynb` | Notebook V2 com código e saídas |
| `entrega/REM2_Leticia.html` | Exportação estática do notebook V2 |
| `entrega/REM2_Leticia_ficha.pdf` | Ficha do modelo, uma página |
| `entrega/apresentacao_remunerometro-v2.html` | Apoio visual para a apresentação |
| `entrega/REM_Leticia.ipynb` e `.html` | Versão 1, mantida como referência histórica |

Os arquivos acadêmicos locais usam os nomes exigidos pelo professor e não são publicados neste repositório. Os microdados RAIS e o pipeline `.joblib` também ficam somente no ambiente local.

## Reproduzir

1. Crie um ambiente Python e instale `requirements.txt`.
2. Coloque `RAIS_VINC_PUB_NORTE.COMT.gz` em `dados/`.
3. Abra `entrega/REM2_Leticia.ipynb` e execute as células em ordem. O notebook cria o cache Parquet e salva o pipeline em `dados/`.

O repositório contém os resultados de uma execução salva. A base RAIS não é distribuída aqui.

## Prévia da apresentação

[![Prévia visual do Remunerômetro 2.0](entrega/apresentacao_remunerometro-v2.png)](entrega/apresentacao_remunerometro-v2.html)

Clique na imagem para abrir o pitch em HTML.
