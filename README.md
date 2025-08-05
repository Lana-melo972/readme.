# Explorando Banco de Dados Relacional, Não Relacional e Normalização
### 1. Conceitos Teóricos

- O que é um banco de dados relacional?
Um banco de dados relacional organiza os dados em tabelas com linhas e colunas. Cada tabela possui um identificador único (chave primária), e as tabelas podem se relacionar por meio de chaves estrangeiras. O modelo relacional facilita a integridade dos dados e consultas complexas com SQL.

### Exemplo de uso:
 Sistemas de gestão empresarial (ERP), onde clientes, produtos e pedidos estão interligados por relações bem definidas.

- O que é um banco de dados não relacional?
Bancos de dados não relacionais (NoSQL) armazenam dados em formatos como documentos, pares chave-valor, colunas ou grafos. Eles são mais flexíveis e escaláveis horizontalmente, sendo úteis para aplicações com dados semi-estruturados ou não estruturados.

### Exemplo de uso: 
Aplicações web modernas com alto volume de dados dinâmicos, como perfis de usuários e feeds de redes sociais (ex: MongoDB no backend de redes sociais).

- O que é normalização e qual seu objetivo?
Normalização é o processo de organizar os dados em um banco relacional para reduzir redundâncias e melhorar a integridade dos dados. Seu principal objetivo é eliminar repetições e dependências desnecessárias entre os dados, dividindo-os em tabelas menores e relacionadas.

2. Exemplo de Tabela Não Normalizada
   
Pedido_ID 	Cliente_Nome	Cliente_Endereco	Produto_ID	Produto_Nome	Quantidade	Preço_Total
1	João Silva	Rua A, 123	10	Caneta	2	4,00
1	João Silva	Rua A, 123	11	Lápis	1	2,00
2	Maria Souza	Av. B, 456	10	Caneta	5	10,00

 4. Normalização até a 3ª Forma Normal (3FN)
 1ª Forma Normal (1FN)
Objetivo: Eliminar repetições e garantir que cada campo contenha apenas um valor atômico.

Transformamos os dados em linhas únicas por produto:

| Pedido_ID | Cliente_Nome | Cliente_Endereco | Produto_ID | Produto_Nome | Quantidade | Preço_Total |
|-----------|--------------|------------------|------------|--------------|------------|-------------|
| 1         | João Silva   | Rua A, 123       | 10         | Caneta       | 2          | 4,00        |
| 1         | João Silva   | Rua A, 123       | 11         | Lápis        | 1          | 2,00        |
| 2         | Maria Souza  | Av. B, 456       | 10         | Caneta       | 5          | 10,00       |



### 2ª Forma Normal (2FN)
 
- Objetivo: Eliminar dependências parciais (campos que dependem de parte da chave primária composta).

*Criamos tabelas separadas para Clientes, Produtos, e Pedidos. A Tabela Itens_Pedido mantém o relacionamento entre pedido e produtos.*

### *Clientes*

| Pedido_ID | Cliente_Nome |     Endereco     | 
|-----------|--------------|------------------|
| 1         | João Silva   | Rua A, 123       | 
| 2         | Maria Souza  | Av. B, 456       | 


### *Produtos*

| Produto_ID |     Nome     | 
|------------|--------------|
| 10         | Caneta       | 
|  11        | Lápis        | 


### *Pedidos*


| Produto_ID |  Cliente_ID  | 
|------------|--------------|
|   1        |        1     | 
|   2        |        2     | 

### *Itens_Pedidos*

| Pedido_ID | Produto_ID   |  Quantidade | Preço_Total |
|-----------|--------------|-------------|-------------|
| 1         |   10         |  2          | 4,00        |
| 1         |   11         |  1          | 2,00        |
| 2         |   10         |  5          | 10,00       |


 3ª Forma Normal (3FN)
Objetivo: Eliminar dependências transitivas.

Neste caso, não há atributos não-chave nas tabelas que dependem de outros atributos não-chave. Portanto, a estrutura acima já está na 3FN.

 Relacionamentos
Clientes (1) —— (∞) Pedidos

Pedidos (1) —— (∞) Itens_Pedido

Produtos (1) —— (∞) Itens_Pedido

 4. Modelo Não Relacional (MongoDB - JSON)
    
json

    "pedido_id": 1,
  
    "cliente": 
  
  
    "nome": "João Silva",
    
    "endereco": "Rua A, 123"
    
  
    "itens": 
  
      "produto_id": 10,
      
      "nome": "Caneta",
      
      "quantidade": 2,
      
      "preco_total": 4.00
      
  
    
      "produto_id": 11,
      
      "nome": "Lápis",
      
      "quantidade": 1,
      
      "preco_total": 2.00
      
    


 Vantagens do modelo não relacional
Armazena todos os dados do pedido em um único documento.

Elimina a necessidade de múltiplas tabelas e joins.

Ideal para aplicações onde os dados são lidos com frequência em sua totalidade (ex: exibir todos os detalhes de um pedido).

Mais flexível e escalável em ambientes com alto volume de dados e estrutura variável.

