## 📋 Cenário
Onde devem morar as validações? Se colocarmos tudo no Domínio, o código fica verboso. Se deixarmos tudo no DTO, o Domínio fica frágil.

## 🧠 Estratégia: Validação Sintática no DTO
Adotamos o **Bean Validation** nos DTOs para validações "burras" ou estruturais (campos nulos ou vazios).

### Por que no DTO?
* **Simplicidade Declarativa:** Uso de anotações como `@NotBlank` e `@NotNull`, que são muito mais legíveis e padronizadas do que múltiplos blocos de `if` manuais.
* **Fail-Fast (Porta de Entrada):** Atuam como um "filtro" no Controller. O Spring barra a requisição inválida imediatamente (400 Bad Request), evitando que dados "sujos" percorram o sistema e consumam memória ou conexões.
* **Documentação Automática:** Ferramentas como Swagger/OpenAPI leem essas anotações e informam automaticamente ao front-end quais campos são obrigatórios.

### E as regras de negócio?
As validações complexas (ex: data futura) permanecem no **Domínio**, garantindo que o objeto se proteja conforme os princípios de Modelo Rico.

## ✅ Resultado
Separação clara de responsabilidades. O DTO garante a estrutura do contrato da API, enquanto o Domínio garante a integridade da regra de negócio.