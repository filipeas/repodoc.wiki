# Detalhamento dos módulos

O RepoDoc utiliza como modelo arquitetural o REST. O objetivo em utilizar esse modelo baseia-se na proposta de possibilitar que a aplicação consiga se integrar a sistemas heterogêneos, com caracteristicas do tipo online, ou seja, integração a sistemas que utilizam a web para o seu funcionamento. Observe na ilustração que a API REST se encontra em uma camada intermediária, responsável por conectar a base de dados com o cliente.

![6a00d83453984169e20240a505d53e200b](https://user-images.githubusercontent.com/23065588/159137824-04fbd2ea-3577-470b-8583-918787134efc.png)

Com essa estrutura básica, podemos disponibilizar serviços que o RepoDoc possuirá a outras ferramentas do mercado de desenvolvimento de sistema. Podemos ter o efeito inverso, onde a aplicação se integrará a outras ferramentas para disponibilizar no RepoDoc mais funcionalidades.