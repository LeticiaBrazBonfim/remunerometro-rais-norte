# Dados e variáveis

---

A base contém **5.645.037 vínculos formais** da região Norte em 2025. Os **4.893.994 vínculos** com remuneração média mensal nominal positiva formam a população elegível. Essa remuneração, em reais, é a variável que o modelo estima (`vl_rem_media_nom`). [Microdados RAIS e CAGED — MTE/PDET](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/acoes-e-programas/programas-projetos-acoes-obras-e-atividades/estatisticas-trabalho/microdados-rais-e-caged)

## Atributos do perfil

---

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
