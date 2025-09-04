Inicializador que facilita a implementação do [[Spring Framework]].

## Comandos maven
- Iniciar aplicação:
```bash
./mvnw spring-boot:run
```

- Limpar pasta /target"
```bash
./mvnw clean
```

- Baixa as dependências especificadas no `pom.xml`:
```bash
./mvnw dependency:resolve
```

## Estrutura básica
A estrutura básica de uma aplicação em Spring Boot consiste nas camadas Controller, Service e Model:
```scss
src/
 ├── main/
 │   ├── java/
 │   │   └── com.example.demo/
 │   │       ├── DemoApplication.java
 │   │       ├── controller/
 │   │       │   └── ExampleController.java
 │   │       ├── service/
 │   │       │   └── ExampleService.java
 │   │       └── model/
 │   │           └── ExampleModel.java
 │   └── resources/
 │       ├── application.properties
 │       ├── static/
 │       │   └── (for static files like CSS, JS, images)
 │       └── templates/
 │           └── (for Thymeleaf or other template engines)
 └── test/
    └── java/
         └── com.example.demo/
             └── DemoApplicationTests.java
```

- **Camada Controller**
Essa camada é responsável por mapear as requisições HTTP para as ações especificas da aplicação.
```java
@RestController
public class ExampleController {
	@Autowired
	ModelService modelService

    @PostMapping()
    public ResponseEntity<Model> postWithBody(
    @RequestBody Model model) {
        return ResponseEntity
	        .ok()
	        .body(modelService.post(model));
    }
}
```

- **Camada Service**
Essa camada contem logica de negocio e serve como uma ponte entre o Controller e as camadas de Repository.
```java
package com.example.demo.service;

import org.springframework.stereotype.Service;

@Service
public class ExampleService {
    public String getMessage() {
        return "Service Layer Message";
    }
}
```

- **Camada Model**
Essa camada representa a estrutura dos dados, comumente ligado a entidades de um banco de dados.
```java
package com.example.demo.model;

public class ExampleModel {
    private String name;

    // Constructors, getters, and setters
    public ExampleModel(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }
}
```
## Módulos essenciais para um RESTful API

1. **Spring Web**  
    Para criar endpoints RESTful e lidar com requisições HTTP (GET, POST, PUT, DELETE, etc.).
    
2. **[[Spring Data JPA]]**
    Para facilitar o acesso e manipulação do banco de dados usando um ORM (Object Relational Mapping).
    
3. **H2 Database** (ou outro banco de dados como MySQL ou PostgreSQL)  
    Para gerenciar os dados do blog. O H2 é leve e útil para desenvolvimento/testes locais, mas você pode escolher o banco que preferir.
    
4. **Spring Boot DevTools**  
    Para facilitar o desenvolvimento, com recarregamento automático da aplicação a cada mudança.
    
5. **Lombok**  
    Para reduzir o código boilerplate, como getters, setters, equals, hashCode e construtores.
    
6. **Validation**  
    Para validar os dados recebidos nas requisições (por exemplo, validar campos obrigatórios nos endpoints).
## Tags
#java #spring-boot #programming #spring-framework