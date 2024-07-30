Para a geração de um relatório de qualidade de dados foi utilizada a biblioteca great-expectations. Para a análise da qualidade de dados foram utilizadas as seguintes funções:

- expect_column_values_to_be_of_type(): para validar o tipo dos dados de cada coluna
- expect_column_values_to_be_unique(): para validar a existência de valores únicos em alguns casos
- expect_column_values_to_not_be_null: para validar a ausência de valores nulos

O script do projeto se encontra como "Script-Data-Quality" e os relatórios em questão se encontram no formato csv com o sufixo "_DQ".