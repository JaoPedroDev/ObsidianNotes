É um Design Pattern que facilita a criação e gerenciamento de dependências de objetos. Ao invés de uma classe instanciar suas próprias dependências, elas são passadas de fora, geralmente por um framework.
## Exemplo
Sem injeção de dependências a classe Motor é instanciada dentro da classe Carro:
```java
class Motor {
    void ligar() {
        System.out.println("Motor ligado!");
    }
}

class Carro {
    private Motor motor;
	
    public Carro() {
        this.motor = new Motor(); // Criando a dependência dentro da classe
    }
	
    void ligarCarro() {
        motor.ligar();
    }
}
```
Isso faz com que a classe Carro tenha uma Hard Dependence na classe Motor, se for necessário trocar para um outro tipo de Motor seria necessário adicionar outra classe Carro ou modificar a existente.

Já com a injeção de dependências podemos fazer com que classe Carro necessite que alguém **passe** uma instancia de uma classe do tipo Motor, assim podemos passar qualquer tipo de classe que implemente os mesmos métodos que a classe Motor implementa.
```java
class Motor {
    void ligar() {
        System.out.println("Motor ligado!");
    }
}

class Carro {
    private Motor motor;
	
    // Dependência injetada via construtor
    public Carro(Motor motor) {
        this.motor = motor;
    }
	
    void ligarCarro() {
        motor.ligar();
    }
}
```

Ao instanciar Carro nos passamos o Motor por fora
```java
Motor motor = new Motor();
Carro carro = new Carro(motor);
carro.ligarCarro();
```

## Tags
#programming #design-patterns #injecao-de-dependencias