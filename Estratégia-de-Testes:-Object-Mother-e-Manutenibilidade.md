## 📋 Cenário
A criação repetitiva de objetos em múltiplos métodos de teste gera código redundante e "frágil". Quando um contrato muda, dezenas de testes quebram simultaneamente, exigindo correções manuais exaustivas.

## ⚙️ Implementação
Implementamos a classe `CouponTestUtil` baseada no padrão **Object Mother**. Esta abordagem aplica o princípio **DRY (Don't Repeat Yourself)** ao centralizar a criação da "massa de dados" em um único local. Isso elimina a duplicação de montagem via construtores extensos — um processo extremamente maçante e propenso a erros — facilitando significativamente as manutenções futuras no contrato da API.

## 🧠 Decisões de Arquitetura
* **Expressividade com `toBuilder`:** Para elevar a qualidade técnica, optamos por fazer a Util retornar o objeto DTO completo e válido, em vez de apenas um Builder. Ao utilizar o recurso `.toBuilder()` do Lombok diretamente no teste, deixamos claro que o objeto base já é 100% correto, permitindo sobrescrever apenas o campo necessário para o cenário. Isso garante que o foco permaneça na regra de negócio e não na construção da massa de dados.
* **Domínio Limpo e Encapsulamento:** Optamos por não poluir a classe de domínio (`Coupon`) com infraestrutura de teste. Mantivemos o método `create` como o "Portão de Entrada" oficial do negócio, evitando que Builders complexos no domínio gerassem fluxos de criação alternativos ou confusos.
* **Princípio KISS (Keep It Simple, Stupid):** Aplicamos o Builder apenas onde ele gera valor real de reutilização (DTOs). Para classes de resposta ou entidades simples, mantivemos o uso de métodos diretos na Util, evitando complexidade desnecessária.

## ✅ Resultado
Testes mais curtos, legíveis e resilientes a mudanças, permitindo que a suíte de validação evolua junto com o projeto sem se tornar um fardo técnico.