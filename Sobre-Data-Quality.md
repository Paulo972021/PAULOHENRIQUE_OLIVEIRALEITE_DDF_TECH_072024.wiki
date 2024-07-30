Para a geração de um relatório de qualidade de dados foi utilizada a biblioteca great-expectations. Para a análise da qualidade de dados foram utilizadas as seguintes funções:

- expect_column_values_to_be_of_type(): para validar o tipo dos dados de cada coluna
- expect_column_values_to_be_unique(): para validar a existência de valores únicos em alguns casos
- expect_column_values_to_not_be_null: para validar a ausência de valores nulos

As etapas de execução do script são elencadas da seguinte forma:
1. Instalação da biblioteca great_expectations
2. Importação de great_expectations e pandas
3. Leitura do arquivo
4. Leitura do Dataframa
5. Execução do expect de cada coluna, adequando a cada tipo de dado
6. Extração dos resultados
7. Transformação em Dataframe
8. Salvamento em csv.

O script do projeto se encontra como "data-quality.ipynb" e os relatórios em questão se encontram no formato csv com o sufixo "_DQ".