
## Link para o video:
para ver o vídeo de descrição sobre o a entrega de relação de 1XN com imagens [clique aqui](https://www.youtube.com/watch?v=XXPl36gNaT4)

# Sobre a entrega

Essa entrega é a quarta parte da quarta entrega do projeto MapasODS com o destaque para a relação N X N visando a passagem de itens para os banheiros, o projeto tem como destaque:

- Criação de tela que visão seguir o modelo de interação N x N
- Adaptação do banco de dados para atender a nova forma de fazer a realçao NXN
- Telas simples para a manipulação de itens vinculados ao banheiro 
- Maior conformidade a orintação a objetos
- Testes das classes de itens envolvendo o banheiro

Assim como pode se destacar:
- Performance: Paginação com 10 itens por página padrão.
- UX: Endpoints específicos para formulários.
- Validações customizadas.

# PRs
Para visualizar a PR desta entrega  [clique aqui](https://github.com/natalia-Lupp/mapas_ODS/pull/41)


## Dados dos Usuarios
Foram criados 2 usuarios via populate: administrador(admin) e cliente(client).
Para popular o banco de dados é necessario que se executes os comandos:
```
$ ./run db:reset
```
```
$ ./run db:populate
```

## Dados de login
Nesse campo iremos descrever como os campos de usuario e de testes devem ser acessados.

### Dados de login do administrador
- E-mail: 
```` 
user1@email.com
```` 
- Senha: 
```` 
SenhaSenha1
```` 

### Dados de login do usuário padrão
- E-mail:  
```` 
user3@email.com
````
- Senha: 
````
SenhaSenha3
```` 

### Testes
Para executar os teste é necessario dar os seguintes passos:

PHPUnit
````
./run test
````
Testes de Integração:
````
 ./run test:browser
````

## Informações adicionais
Para mais informações consulte o arquivo run do repositório, nele consta todos os comando simplificados do projeto.


