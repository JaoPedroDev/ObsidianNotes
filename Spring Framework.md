Spring Framework é um container de [[Injeção de dependências]]. Te ajuda a construir aplicações em java de maneira rápida e conveniente.
## Injeção de dependências no Spring Framework
Através de anotações o Spring consegue auto configurar e gerenciar a injeção de dependências.

Anotações Importantes:
- **@Component:** Marca a classe para ser gerenciada pelo Spring
- **@Autowired**: Faz o Spring injetar automaticamente a dependência
### Exemplo
```Java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;

@Component  // Marca a classe para ser gerenciada pelo Spring
class Motor {
    void ligar() {
        System.out.println("Motor ligado!");
    }
}

@Component
class Carro {
    private Motor motor;
	
    @Autowired  // O Spring injeta automaticamente a dependência
    public Carro(Motor motor) {
        this.motor = motor;
    }
	
    void ligarCarro() {
        System.out.println("Ligando o carro...");
        motor.ligar();
    }
}
```


## Tags
#spring-framework #java #programming #backend 