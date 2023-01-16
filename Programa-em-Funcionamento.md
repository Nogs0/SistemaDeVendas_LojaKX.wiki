## Aqui você vê o funcionamento do programa:

1. Temos o CRUD em funcionamento:

![image](https://user-images.githubusercontent.com/108362664/212581719-980e7364-59ba-4321-b775-9c29c4fb10b6.png)

Como pode observar, a aplicação possui 3 tabelas:
![image](https://user-images.githubusercontent.com/108362664/212580457-fe72afe2-cf02-47a6-90d6-b875569b2602.png)


A lógica por trás dessas tabelas funciona da seguinte maneira:
### Products
> A empresa deve possuir em seu banco de dados os produtos disponíveis para a venda;
>> Contendo o Nome do produto e seu Preço. (futuramente pode ser adicionado o ISBN como mais uma PK)
### Clients
> O cliente fornece todos os dados no seu cadastro
>> Contendo seu CPF(que é usado como uma PK), Telefone e Email
### Purchases
> No ato da compra o vendedor deverá preencher os dados da venda
>> Contendo o Id do produto, o Id do cliente e o CPF do cliente

A relação entre elas é que, uma compra só pode ser realizada **se o cliente e o produto estiverem cadastrados no DB**. A partir daí a compra é armazenada no DB, com as informações suficientes para futuramente conseguirmos realizar uma busca que nos retornará todas as compras realizadas em um CPF.

### Como a seguir:

![image](https://user-images.githubusercontent.com/108362664/212581583-b585561c-73d2-46ed-9a23-e3881bd7c47f.png)

### Podemos fazer, também, essa relação com uma query:
![image](https://user-images.githubusercontent.com/108362664/212582398-c7ecf06a-249e-48be-9640-8fb03101b4a7.png)
