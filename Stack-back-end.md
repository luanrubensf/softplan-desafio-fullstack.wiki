Está pagina descreve as tecnologias utilizadas no back-end.

## Spring boot 2

Este projeto foi criado com Spring boot 2. Toda stack utilizada é baseada no em Spring. 

### Spring security

Foi utilizado o `spring-security` para criar a parte de autenticação e autorização. Em conjunto com o `spring-security`, também foi utilizado o `spring-security-oauth2` para criar o servidor OAuth2. O servidor de autenticação é executado em conjunto com a aplicação.

### H2 Database

Para facilitar a execução do projeto, o mesmo utiliza uma base de dados em memória do H2. Logo, sempre que o projeto for executado, uma nova base será criada. Para utilizar outra base de dados, é necessário adicionar a dependência da base para spring e alterar as configurações do `datasource` no arquivo `application.yaml`. 

Também é possível alterar o H2 para utilizar uma base de dados salva em arquivos, ao invés de somente salvar na memória, bastando alterar a URL de conexão da base de dados (propriedade `spring.datasource.url`).

Ao iniciar o H2 são criados dois schemas diferentes: 

* CHL_OWNER: esquema que contém as tabelas da aplicação.
* AUTH_OWNER: esquema que contém as tabelas do serviço OAuth2.

Ao iniciar a aplicação, dois scripts sql são executados:

1. `schema.sql`: responsável por criar toda a estrutura de base de dados, ou seja, todas as tabelas, sequences, etc.
2. `data.sql`: responsável por inserir alguns dados padrões na base de dados, como por exemplo, o usuário admin padrão, as roles dos usuários e o client OAuth2.

Caso o banco seja alterado, é necessário remover o script `data.sql` e executá-lo somente uma vez.

### Spring Data Repositories

O projeto faz uso do Spring data para efetuar consultas e manipulação de entidades na base de dados. Uma outra opção seria utilizar `QueryDSL`, para facilitar consultas complexas, porém, por questão de escopo simples e tempo, não foi necessário.