# Regras de negócio — Remunerômetro V2

## Escopo e fontes

O projeto estima uma referência histórica de remuneração média mensal nominal para perfis de vínculos formais na região Norte. A [V2](../notebooks/remunerometro-v2.ipynb) é a referência de cálculo. O [dicionário](dados-e-variaveis.md) registra população, atributos, métricas e saídas.

## Catálogo de regras

### RN-01 — Elegibilidade dos vínculos

| Campo | Definição |
| --- | --- |
| Condição e resultado | Considere vínculos da RAIS 2025 da região Norte com `vl_rem_media_nom` positiva. A unidade de análise é o vínculo formal. |
| Limites e exceções | Valor zero, ausente ou não positivo fica fora da população de modelagem. A referência é nominal, em reais do recorte. |
| Vigência e evidência | Implementado no notebook V2. A população elegível documentada é de 4.893.994 dos 5.645.037 vínculos de origem. |
| Impactos | População do treino, teste, métricas e interpretação da consulta. |

**Cenário de validação.** Remuneração média igual a zero é inelegível. Um vínculo do recorte com remuneração média positiva pode integrar a população.

### RN-02 — Escolha do modelo e teste final

| Campo | Definição |
| --- | --- |
| Condição e resultado | Separe 20% dos elegíveis para teste. Sorteie 2.000 vínculos da parcela de treino e compare os modelos por MAE em reais em cinco dobras. |
| Precedência | Ajuste o preparo dentro de cada treino de dobra. Selecione o modelo antes da avaliação no teste. |
| Limites e exceções | Sexo entra somente no diagnóstico por grupo. Preserve o conjunto dos oito atributos da V2 e a semente registrada no notebook. |
| Vigência e evidência | O Ridge foi escolhido no protocolo vigente. [Ficha da V2](../results/ficha-modelo-v2.pdf). |
| Impactos | Estimativa, erro, cobertura da faixa e comparabilidade com a previsão fixa. |

**Cenário de validação.** A seleção usa as dobras de treino. O MAE do teste descreve o resultado após a escolha.

### RN-03 — Interpretação da consulta

| Campo | Definição |
| --- | --- |
| Condição e resultado | A função retorna valor previsto em reais, faixa empírica e aviso para características fora do domínio observado no treino. |
| Limites e exceções | A faixa representa dispersão histórica dos resíduos. A estimativa se aplica ao recorte estudado e serve para comparar perfis. |
| Vigência e evidência | Implementação em `remunerometro()` no notebook. A cobertura histórica registrada foi de 79,50% no teste. |
| Impactos | Notebook, apresentação e comunicação do resultado para quem busca trabalho. |

**Cenário de validação.** Um perfil com categoria inédita no treino deve receber aviso de domínio. Se um atributo obrigatório estiver ausente, a função indica o erro de entrada.

## Revisão das regras

Antes de ampliar o recorte ou mudar o alvo, reavalie a população, a partição, os indicadores e a interpretação.
