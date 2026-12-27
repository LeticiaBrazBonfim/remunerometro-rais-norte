# Dicionário de métricas e contratos de dados — Remunerômetro V2

## Escopo e fontes oficiais

A base contém **5.645.037 vínculos formais** da região Norte em 2025. Os **4.893.994 vínculos** com remuneração média mensal nominal positiva formam a população elegível. Essa remuneração, em reais, é a variável que o modelo estima (`vl_rem_media_nom`). [Microdados RAIS e CAGED — MTE/PDET](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/acoes-e-programas/programas-projetos-acoes-obras-e-atividades/estatisticas-trabalho/microdados-rais-e-caged)

## Atributos do perfil

| Variável | O que representa |
| --- | --- |
| `idade` | Idade em anos |
| `qtd_hora_contr` | Jornada semanal contratada |
| `escolaridade_apos_2005_codigo` | Escolaridade |
| `cbo_4_digitos` | Ocupação, agrupada pelos quatro primeiros dígitos da CBO |
| `municipio_codigo` | Município do estabelecimento |
| `tipo_vinculo_codigo` | Tipo de vínculo |
| `categoria_trabalhador_codigo` | Categoria do trabalhador |
| `ibge_subsetor_codigo` | Subsetor de atividade |

O Ridge padroniza idade e jornada e representa cada categoria por indicadores. As árvores usam códigos para as categorias e os valores originais das variáveis numéricas. O preparo é ajustado no treino de cada dobra. Sexo fica fora dos atributos usados para prever e entra apenas na avaliação de erro por grupo, junto com escolaridade.

Os leiautes históricos da RAIS ajudam a interpretar os campos. Alguns códigos do arquivo de 2025 permanecem sem definição confirmada. [Notebook da V2](../notebooks/remunerometro-v2.ipynb)

## Métricas

| Métrica | Definição e unidade | População, agregação e exceções | Evidência da V2 |
| --- | --- | --- | --- |
| **Estimativa de remuneração** | Exponencial da previsão do Ridge na escala logarítmica, retornada em reais por vínculo. | Perfil com os oito atributos da tabela de variáveis, no recorte Norte/2025. A consulta informa sinais fora do domínio de treino. | [Notebook V2](../notebooks/remunerometro-v2.ipynb) |
| **Erro absoluto médio (MAE)** | Média da diferença absoluta entre valor previsto e observado, em reais. | As cinco dobras orientam a seleção. O MAE do teste final descreve desempenho nos vínculos reservados. | R$ 1.374,79 no teste, 26,31% abaixo da previsão fixa. [Ficha](../results/ficha-modelo-v2.pdf) |
| **Cobertura da faixa** | Percentual de vínculos do teste com remuneração observada dentro da faixa. A faixa combina a previsão em log com os quantis de 10% e 90% dos resíduos fora de dobra e volta à escala em reais. | Use o mesmo teste final para interpretar o resultado reportado. A cobertura é uma proporção empírica no recorte. | 79,50% no teste da V2. [Ficha](../results/ficha-modelo-v2.pdf) |

## Contratos de dados

| Conjunto | Grão e cobertura | Uso, qualidade e acesso |
| --- | --- | --- |
| **RAIS Norte** | Uma linha por vínculo formal no arquivo de 2025 da região Norte. A unidade é o vínculo, inclusive quando uma pessoa possui mais de um. | `.gz` público distribuído via Git LFS. Confira contagem, esquema e alvo antes de reproduzir. |
| **Cache Parquet** | Mesmo recorte do arquivo de origem. O notebook gera a cópia quando ela está ausente. | Entrada para leitura seletiva dos atributos e do alvo. Os campos do perfil estão na tabela de variáveis. |
| **Consulta do modelo** | Uma saída por perfil informado. O retorno inclui valor previsto, faixa e aviso de domínio. | O notebook mantém o uso descritivo. Consulte [regras de negócio](regras-negocio.md) antes de reutilizar o resultado. |

## Alterações e evidências

Ao mudar variáveis, população ou protocolo, confira o efeito no preparo, no teste reservado e no significado da faixa. Registre a evidência no plano da autora e na ficha aplicável à versão.
