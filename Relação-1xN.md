
## Link para o video:
para ver o vídeo de descrição sobre o a entrega de relação de 1XN com imagens [clique aqui](https://www.youtube.com/watch?v=71i4T8_ZpWw)

# Sobre a entrega

Essa entrega é a terceira parte da quarta entrega do projeto MapasODS com o destaque para a relação 1XN do banheiros para predio , assim como uma galeria de imagens para complemementar o projeto, visando os pontos:

- Criação de tela que visão seguir o modelo de interação 1X N
- Um CRUD simples para a manipulação de banheiros 
- Upload de imagens
- Salvar multiplas imagens com opção de sobrescrita.
- Cração do nome da imagem via hash
- Maior conformidade a orintação a objetos
- Testes das classes de criação de banheiro e de imagens

Assim como pode se destacar:
- Performance: Paginação com 10 itens por página padrão.
- UX: Endpoints específicos para formulários.
- Validações customizadas.
- Fomatos de imagens especificos

# PRs
Para visualizar a PR desta entrega  [clique aqui](https://github.com/natalia-Lupp/mapas_ODS/pull/35)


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

### Informações sobre tamanho de imagens
O projeto tem uma limitação de tamanho de imagens gerada pelo proprio ngnix e php do projeto. Para contornar essa limitação é necessario fazer as seguintes configurações:

### NGINX
Vá ate o arquivo nginx.config e coloque a linha:
````
client_max_body_size 100M;
````

### PHP
No projeto crie o diretoro php e ali crie o arquivo uploads.ini que tenha  notação dentro dele:
````
upload_max_filesize = 40M
post_max_size = 40M
````

Mapear o arquivo para o container do php no arquivo docker-compose.yml
Linha - ````./php/uploads.ini:/usr/local/etc/php/conf.d/uploads.ini ```` e passar:

````
php:
    build:
      context: .
      dockerfile: Dockerfile
    working_dir: /var/www
    volumes:
      - .:/var/www
      - ./php/uploads.ini:/usr/local/etc/php/conf.d/uploads.ini
    networks:
      - app-network
    depends_on:
      - db
````

Depois disso derrube o container e suba novamente e usi a função:
````
phpinfo()
````

Caso de erro de permição você deve dar o seguinte comando
````
sudo chown www-data:www-data public/assets/uploads
````

