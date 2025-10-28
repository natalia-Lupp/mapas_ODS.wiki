Ainda em desenvolvimento

## Link para o video:
para ver o vídeo de descrição sobre a area de autenticação e area Área Restrita [video]

# Sobre a entrega

Essa entrega é a segunda da parte da quarta entrega do projeto MapasODS com o destaque para o desenvolvimento de um CRUD do projeto, visando:
- Desenvolvimeto de um CRUD de uma das funções do projeto de se espera:
- Criação do predio da instituição contendo inicialmente andar.
- Formulários dedicados para cada ação.
- Listar predios da instituição.
- Visualização de tabela contendo os dados do predio.
- Atualização dos dados do Predio da instituição.
- Visualização de dados de um unico predio.
- Exclusão de predios com soft delete.
- Teste de funcionalidades desenvolvidas.

Assim como pode se destacar:
- Performance: Paginação com 10 itens por página padrão.
- UX: Endpoints específicos para formulários.
- Validações customizadas.

# PRs
Para visualizar a PR desta entrega  [Clique aqui](https://github.com/natalia-Lupp/mapas_ODS/pull/30)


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


