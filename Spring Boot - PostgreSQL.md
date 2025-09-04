Application.yml básica para a configuração de uma conexão ao PostgreSQL:
```yml
  server:
    port: 8080
    error:
      include-stacktrace: never

  spring:
    datasource:
      url: jdbc:postgresql://localhost:5432/<name-DB>
      username: user
      password: password
    jpa:
      hibernate:
        ddl-auto: update
      properties:
        hibernate:
          dialect: org.hibernate.dialect.PostgreSQLDialect
      show-sql: true
```

- include-stacktrace: Define se incluirá o stack trace de erros nas respostas enviadas ao cliente.
- hibernate.ddl-auto: Configura como o Hibernate lida com a geração de schema e updates.

## Tags
#postgresql #spring-boot 