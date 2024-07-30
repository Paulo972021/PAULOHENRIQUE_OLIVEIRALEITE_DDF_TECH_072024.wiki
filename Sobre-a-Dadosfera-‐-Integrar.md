## **Tentativa inicial com Google Big Query**

Para o carregamento dos dados foi utilizada a plataforma Google Big Query afim de melhorar o desempenho do pipeline.
![image](https://github.com/user-attachments/assets/c5be32f6-b45b-47f6-b2f4-1b72c0b560b3)

Foi verificado posteriormente que a plataforma de treinamento da Dadosfera não disponibilizava de forma "nativa" a conexão direta com GCP. Alternativamente houve uma tentativa sem sucesso de conexão via API.
![image](https://github.com/user-attachments/assets/1ee6a309-a600-4941-8598-8fcfde22d41c)


## **Carregamento pelo Google Drive**

Em seguida foi realizada a importação dos dados para a plataforma Google Drive.
![image](https://github.com/user-attachments/assets/80c6e2e6-190c-4073-95f3-6b682ddb9fc9)

O conjunto de dados foi nomeado como "Olist-Ecommerce-Database", tendo as bases de Pagamentos, Geolocalização, Clientes, Reviews, Produtos e Vendedores para a execução do projeto. 
![image](https://github.com/user-attachments/assets/923ae255-3ca8-467a-a0da-d2a57a3df143)

Após o carregamento das fontes de dados foi realizado o agendamento do pipeline, que por sua vez foi bem sucedido.
![image](https://github.com/user-attachments/assets/cd3307f0-b8ed-4b42-98fc-a95b535c873c)

![image](https://github.com/user-attachments/assets/034575ed-80e4-444f-9501-93db3ae3cdd5)
