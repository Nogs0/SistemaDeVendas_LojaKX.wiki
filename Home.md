**Aqui te mostrarei de uma melhor maneira como podemos colocar tudo isso para funcionar!**

O primeiro passo para conseguir fazer o Sistema de Vendas funcionar em sua máquina, é:

* Clonar o repositório:

![image](https://user-images.githubusercontent.com/108362664/212563266-36a093f2-45d5-44b7-a03a-b728a655ad02.png)

Escolha a maneira que preferir.

O segundo passo, imaginando que o projeto já está aberto em sua máquina, é:
* Ir até o arquivo 'appsettings.json' e fazer as adaptações necessárias na 'ConnectonString' para que o programa posssa se conectar ao SqlServer em sua máquina.
![image](https://user-images.githubusercontent.com/108362664/212563546-7a938eb4-6080-4ea7-86d5-49121d0131ae.png)


O terceiro e último passo antes de estar tudo funcionando, é:
* Ir até o console do gerenciador de pacotes do seu ambiente de desenvolvimento 
![image](https://user-images.githubusercontent.com/108362664/212563390-2974e7e1-23fb-4f62-ac7a-3b8fea861b8a.png)

E digitar a seguinte linha:
`Update-Database -Context PurchaseSystemDBcontext`

Onde, tendo seguido os últimos passos de acordo, será criado o banco de dados da aplicação em sua máquina, permitindo que as operações básicas sejam realizadas.

Pronto! Agora você possui tudo que a solução precisa para ser '_Solucionada_' em seu computador!