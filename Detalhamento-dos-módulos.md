# Detalhamento dos módulos

## Camada do Cliente
Essa camada é a responsável por realizar requisições a camada REST API. O cliente requisita uma funcionalidade e espera a camada REST API responder com os dados requisitados. Essa camada pode ser qualquer aplicação que precise utilizar o RepoDoc. A única coisa que o cliente precisa é das rotas de acesso a camada REST API.

## Camada REST API
Essa camada possui toda a regra de negócio do sistema. É ela quem definirá toda a lógica usada pela aplicação, definindo as rotas de retorno para o cliente e definindo a manipulação de dados com a camada de dados. Observe o diagrama de implementação na imagem a seguir.

![diagrama de regra de negócio](https://user-images.githubusercontent.com/23065588/159138393-61f8d0aa-a56f-4e21-af3c-03b2c3d65d5f.png)

## Camada de Dados
Essa camada é responsável por persistir os dados manipulados na API do sistema. Sua estrutura assemelha-se as classes desenvolvidas dentro da aplicação. Observe o diagrama de implementação na imagem a baixo.


![v1](https://user-images.githubusercontent.com/23065588/161453251-aa2063fe-f43b-4ff9-b332-73c44d64a060.png)

