## A pagina ainda esta em construção podendo sofrer alteraçõea ao decorre do tempo

## Link para o video:
para ver o vídeo de descrição sobre a area de autenticação e area Área Restrita [Clique Aqui](https://youtu.be/zJ3Y63so77U?si=76ar_okILbsVv5lE)

# Sobre a entrega

Essa entrega é a primeira da parte da quarta entrega  do projeto MapasODS com o destaque para a autenticação e a área restrita do projeto, visando:
- Criação de página de login e uma pagina simples para especificar cada tipo de usuario (Adm e e Usuario padrão).
- Autentificação do usuario por meio de login.
- Á reas restritas da aplicação.
- Feedbacks para o usuario por meio de mensagens.
- Testes das funcionalidades desenvolvidas.

para visualizar as PRs envolvidas nesta entrega, [Clique aqui](https://github.com/natalia-Lupp/mapas_ODS/pulls?q=is%3Apr+is%3Aclosed+milestone%3Ae4-auth)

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

### Informações adicionais
Para mais informações consulte o arquivo run do repositório, nele consta todos os comando simplificados do projeto.