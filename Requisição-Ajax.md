
## Link para o video:
para ver o vídeo de descrição sobre o a entrega de relação de 1XN com imagens [clique aqui](https://www.youtube.com/watch?v=9VmqWTb5goY&feature=youtu.be)

# Sobre a entrega

Essa entrega é a quinta parte da quarta entrega do projeto MapasODS com o destaque para o uso de AJAX ode pode se identificar:

- Melhor estruturação com relação como consumo passado pelo usuario e como é lidado
- Função para facilitar o carregamento das rotas quando rodado os testes
- Metodo estadico para limpar cache proveniente de itens que interferiam no testes unitario.
- Ajax aplicado em telha de visualização de banheiro para buscar dados de consumo mensal.


# PRs
Para visualizar a PR desta entrega  [clique aqui](https://github.com/natalia-Lupp/mapas_ODS/pull/44)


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


