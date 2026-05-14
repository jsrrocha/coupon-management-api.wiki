## 📋 Cenário
Em arquiteturas simplistas, é comum estender `RuntimeException` para qualquer erro ou poluir o `ControllerAdvice` com métodos repetitivos para cada exceção. Isso dificulta a distinção entre um "erro de sistema" (bug/infraestrutura) e uma "violação de regra" (comportamento previsto do negócio).

## 🧠 Implementação
Estabelecemos uma hierarquia clara utilizando a **BusinessException** como superclasse para todas as violações de domínio (ex: `InvalidCouponCodeException`, `ExpiredCouponException`). Em vez de estenderem `RuntimeException` diretamente, as classes de regra de negócio herdam desta base comum.

### Organização e Separação de Camadas
Esta estrutura separa nitidamente erros de infraestrutura (banco de dados fora do ar, falhas de rede) de erros de domínio (violações de regras no `Coupon.java`). Enquanto os erros técnicos seguem o fluxo padrão, os erros de negócio ganham uma identidade própria.

### Segurança no Tratamento (Handler)
No `GlobalExceptionHandler`, estabelecemos um contrato de confiança baseado na origem do erro:
* **Se for uma BusinessException:** O erro foi previsto e mapeado através dos métodos de validação no domínio. É seguro extrair a mensagem e exibi-la ao usuário com um status **4xx**.
* **Se for qualquer outra RuntimeException:** Tratamos como um possível bug ou falha técnica não mapeada. O sistema responde com um **500 (Internal Server Error)** para proteger detalhes internos e evitar vazamento de informações sensíveis.

### Padronização com ProblemDetail
Utilizamos o suporte nativo do Spring Boot 3 para converter essas exceções no padrão **RFC 7807**. Isso entrega uma resposta estruturada, garantindo que o front-end receba erros previsíveis e fáceis de tratar.

## ✅ Resultado
Máxima aplicação do princípio **DRY (Don't Repeat Yourself)** e uma API extremamente resiliente. O tratamento de erros deixa de ser apenas técnico e passa a ser uma extensão da linguagem do negócio, mantendo o código do servidor limpo, centralizado e seguro.