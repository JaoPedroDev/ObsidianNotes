É um módulo para o Spring Boot que facilita a utilização do [[JPA (Java Persistence API)]] para a criação de CRUDs.

Principais recursos:
1. Repositórios prontos
Exemplo:
```java
public interface ProdutoRepository extends JpaRepository<Produto, Long> {
}
```

Com isso, você já tem acesso a métodos como:
- `save(Produto produto)`: Salva ou atualiza um objeto.
- `findAll()`: Retorna todos os registros.
- `findById(Long id)`: Busca por ID.
- `deleteById(Long id)`: Exclui por ID.

2. Criação de consultas automáticas (Query Methods)
Exemplo:
```java
public interface ProdutoRepository extends JpaRepository<Produto, Long> {
    List<Produto> findByNome(String nome); // Busca produtos pelo nome
    List<Produto> findByPrecoGreaterThan(Double preco); // Busca produtos com preço maior que o especificado
    }
```
## Tags
#java #jpa #spring-boot #programming