Exemplo simples de um docker-compose para o PostgreSQL:
```yml
services:
  postgres:
    image: postgres
    environment:
      POSTGRES_USER: postgre
      POSTGRES_PASSWORD: postgre123
      POSTGRES_DB: postgredb
    ports:
      - "5432:5432"
    volumes:
      - ./data:/var/lib/postgresql/data
```

## Tags
#docker #postgresql