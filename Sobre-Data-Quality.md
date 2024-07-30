Para a geração de um relatório de qualidade de dados foi utilizada a biblioteca great-expectations. Para a análise da qualidade de dados foram utilizadas as seguintes funções:

- expect_column_values_to_be_of_type(): para validar o tipo dos dados de cada coluna
- expect_column_values_to_be_unique(): para validar a existência de valores únicos em alguns casos
- expect_column_values_to_not_be_null: para validar a ausência de valores nulos

** Instalação da biblioteca**
`pip install great_expectations`

#  Importação e leitura da base olist_customers_dataset.csv
`import great_expectations as gx'
import pandas as pd

df = pd.read_csv(
    'C:/Users/###/Documents/OLIST/olist_customers_dataset.csv',
)

df.head()`

**Conversão para Dataframe**
`df_gx = gx.from_pandas(df)

print(type(df_gx))
df_gx.head()`

**Geração de expectativas**

`**//Expectativa 1: a coluna deve ter valores do tipo correto, únicos e não nulos**

df_gx.expect_column_values_to_be_of_type(column='customer_id', type_='str')

df_gx.expect_column_values_to_be_unique(column='customer_id')

df_gx.expect_column_values_to_not_be_null(column='customer_id')

**//Expectativa 2: a coluna deve ter valores do tipo correto, únicos e não nulos**

df_gx.expect_column_values_to_be_of_type(column='customer_unique_id', type_='str')

df_gx.expect_column_values_to_be_unique(column='customer_unique_id')

df_gx.expect_column_values_to_not_be_null(column='customer_unique_id')

**//Expectativa 3: a coluna deve ter valores do tipo correto e não nulos**

df_gx.expect_column_values_to_be_of_type(column='customer_zip_code_prefix', type_='int')

df_gx.expect_column_values_to_not_be_null(column='customer_zip_code_prefix')

**//Expectativa 4: a coluna deve ter valores do tipo correto e não nulos**

df_gx.expect_column_values_to_be_of_type(column='customer_city', type_='str')
df_gx.expect_column_values_to_not_be_null(column='customer_city')`


**Geração do relatório da primeira base:**

`validation_results = []


**Iterar sobre os resultados e extrair informações**

for result in results["results"]:
    expectation_type = result["expectation_config"]["expectation_type"]
    column = result["expectation_config"]["kwargs"].get("column")
    success = result["success"]
    validation_results.append({
        "Expectation": expectation_type,
        "Column": column,
        "Success": success
    })

**Criar um DataFrame com os resultados**

df_results = pd.DataFrame(validation_results)

print(df_results)`

/////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
/////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

## Expectativa da base list_geolocation_dataset.csv

`df = pd.read_csv(
    'C:/Users/###/Documents/OLIST/olist_geolocation_dataset.csv',
)

df.head()

df_gx = gx.from_pandas(df)

print(type(df_gx))
df_gx.head()


**//Expectativa 1**

df_gx.expect_column_values_to_be_of_type(column='geolocation_zip_code_prefix', type_='int')


df_gx.expect_column_values_to_not_be_null(column='geolocation_zip_code_prefix')

**//Expectativa 2**

df_gx.expect_column_values_to_be_of_type(column='geolocation_lat', type_='str')


df_gx.expect_column_values_to_not_be_null(column='geolocation_lat')

**//Expectativa 3**

df_gx.expect_column_values_to_be_of_type(column='geolocation_lng', type_='str')

df_gx.expect_column_values_to_not_be_null(column='geolocation_lng')

**//Expectativa 4**

df_gx.expect_column_values_to_be_of_type(column='geolocation_city', type_='str')
df_gx.expect_column_values_to_not_be_null(column='geolocation_city')

**//Expectativa 5**

df_gx.expect_column_values_to_be_of_type(column='geolocation_state', type_='str')
df_gx.expect_column_values_to_not_be_null(column='geolocation_state')

results = df_gx.validate()
print(results)


validation_results = []


## Iterar sobre os resultados e extrair informações
for result in results["results"]:
    expectation_type = result["expectation_config"]["expectation_type"]
    column = result["expectation_config"]["kwargs"].get("column")
    success = result["success"]
    validation_results.append({
        "Expectation": expectation_type,
        "Column": column,
        "Success": success
    })

**//Criar um DataFrame com os resultados**

df_results = pd.DataFrame(validation_results)

print(df_results)`

/////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
/////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

**//Expectativa da base olist_products_dataset.csv**

`df = pd.read_csv(
    'C:/Users/###/Documents/OLIST/olist_products_dataset.csv',
)

df.head()

df_gx = gx.from_pandas(df)

print(type(df_gx))
df_gx.head()


**//Expectativa 1**

df_gx.expect_column_values_to_be_of_type(column='product_id', type_='str')
df_gx.expect_column_values_to_not_be_null(column='product_id')

**//Expectativa 2**

df_gx.expect_column_values_to_be_of_type(column='product_category_name', type_='str')
df_gx.expect_column_values_to_not_be_null(column='product_category_name')

**//Expectativa 3**

df_gx.expect_column_values_to_be_of_type(column='product_name_lenght', type_='int')
df_gx.expect_column_values_to_not_be_null(column='product_name_lenght')

**//Expectativa 4**

df_gx.expect_column_values_to_be_of_type(column='product_description_lenght', type_='int')
df_gx.expect_column_values_to_not_be_null(column='product_description_lenght')

**//Expectativa 5**

df_gx.expect_column_values_to_be_of_type(column='product_photos_qty', type_='int')
df_gx.expect_column_values_to_not_be_null(column='product_photos_qty')

**//Expectativa 6**

df_gx.expect_column_values_to_be_of_type(column='product_weight_g', type_='int')
df_gx.expect_column_values_to_not_be_null(column='product_weight_g')

**//Expectativa 7**

df_gx.expect_column_values_to_be_of_type(column='product_length_cm', type_='int')
df_gx.expect_column_values_to_not_be_null(column='product_length_cm')

**//Expectativa 8**

df_gx.expect_column_values_to_be_of_type(column='product_height_cm', type_='int')
df_gx.expect_column_values_to_not_be_null(column='product_height_cm')

**//Expectativa 9**

df_gx.expect_column_values_to_be_of_type(column='product_width_cm', type_='int')
df_gx.expect_column_values_to_not_be_null(column='product_width_cm')

results = df_gx.validate()
print(results)


validation_results = []


**//Iterar sobre os resultados e extrair informações**

for result in results["results"]:
    expectation_type = result["expectation_config"]["expectation_type"]
    column = result["expectation_config"]["kwargs"].get("column")
    success = result["success"]
    validation_results.append({
        "Expectation": expectation_type,
        "Column": column,
        "Success": success
    })

**//Criar um DataFrame com os resultados**

df_results = pd.DataFrame(validation_results)

print(df_results)`

/////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
/////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////


//Expectativa da base olist_sellers_dataset.csv**

`df = pd.read_csv(
    'C:/Users/###/Documents/OLIST/olist_sellers_dataset.csv',
)

df.head()

df_gx = gx.from_pandas(df)

print(type(df_gx))
df_gx.head()


**//Expectativa 1**

df_gx.expect_column_values_to_be_of_type(column='seller_id', type_='str')
df_gx.expect_column_values_to_be_unique(column='seller_id')
df_gx.expect_column_values_to_not_be_null(column='seller_id')

**//Expectativa 2**

df_gx.expect_column_values_to_be_of_type(column='seller_zip_code_prefix', type_='int')
df_gx.expect_column_values_to_not_be_null(column='seller_zip_code_prefix')

**//Expectativa 3**

df_gx.expect_column_values_to_be_of_type(column='seller_city', type_='str')
df_gx.expect_column_values_to_not_be_null(column='seller_city')

**//Expectativa 4**

df_gx.expect_column_values_to_be_of_type(column='seller_state', type_='str')
df_gx.expect_column_values_to_not_be_null(column='seller_state')



results = df_gx.validate()
print(results)


validation_results = []


**//Iterar sobre os resultados e extrair informações**

for result in results["results"]:
    expectation_type = result["expectation_config"]["expectation_type"]
    column = result["expectation_config"]["kwargs"].get("column")
    success = result["success"]
    validation_results.append({
        "Expectation": expectation_type,
        "Column": column,
        "Success": success
    })

**//Criar um DataFrame com os resultados**

df_results = pd.DataFrame(validation_results)

print(df_results)`

/////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
/////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

**//Expectativa da base olist_order_reviews_dataset.csv**

df = pd.read_csv(
    'C:/Users/###/Documents/OLIST/olist_order_reviews_dataset.csv',
)

df.head()

df_gx = gx.from_pandas(df)

print(type(df_gx))
df_gx.head()


**//Expectativa 1**

df_gx.expect_column_values_to_be_of_type(column='review_id', type_='str')
df_gx.expect_column_values_to_be_unique(column='review_id')
df_gx.expect_column_values_to_not_be_null(column='review_id')

**//Expectativa 2**

df_gx.expect_column_values_to_be_of_type(column='order_id', type_='str')
df_gx.expect_column_values_to_be_unique(column='order_id')
df_gx.expect_column_values_to_not_be_null(column='order_id')

**//Expectativa 3**

df_gx.expect_column_values_to_be_of_type(column='review_score', type_='int')
df_gx.expect_column_values_to_not_be_null(column='review_score')

**//Expectativa 4**

df_gx.expect_column_values_to_be_of_type(column='review_comment_title', type_='str')
df_gx.expect_column_values_to_not_be_null(column='review_comment_title')

**//Expectativa 5**

df_gx.expect_column_values_to_be_of_type(column='review_creation_date', type_='str')
df_gx.expect_column_values_to_not_be_null(column='review_creation_date')

**//Expectativa 6**

df_gx.expect_column_values_to_be_of_type(column='review_answer_timestamp', type_='str')
df_gx.expect_column_values_to_not_be_null(column='review_answer_timestamp')


results = df_gx.validate()
print(results)


validation_results = []


**//Iterar sobre os resultados e extrair informações**

for result in results["results"]:
    expectation_type = result["expectation_config"]["expectation_type"]
    column = result["expectation_config"]["kwargs"].get("column")
    success = result["success"]
    validation_results.append({
        "Expectation": expectation_type,
        "Column": column,
        "Success": success
    })

**//Criar um DataFrame com os resultados**

df_results = pd.DataFrame(validation_results)

print(df_results)