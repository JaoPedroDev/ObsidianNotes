## Exemplos de Requisições HTTP no Spring Boot
- Post com Body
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
