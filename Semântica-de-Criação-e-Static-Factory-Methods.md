## 📋 Cenário
Construtores convencionais são limitados semanticamente e não distinguem o contexto da criação. Usar o mesmo caminho para criar um objeto novo e para carregar um objeto antigo do banco de dados pode causar erros graves, como impedir a leitura de registros históricos devido a validações de "data futura" que só fazem sentido no ato da criação.

## 🧠 Estratégia
Adotamos o padrão **Static Factory Method** para separar a Intenção de Criação da Intenção de Recuperação. Inicialmente, a intenção era isolar o carregamento do banco em um método como `fromDatabase`, porém, para viabilizar a integração com a infraestrutura de mapeamento (Mappers), optamos por utilizar o construtor completo para essa finalidade específica. 

Embora o sistema utilize um "Fast Track" (Entity → DTO) em consultas simples de leitura para otimizar a performance, fluxos que exigem lógica de negócio (como o Delete) exigem a conversão da Entity para o objeto de Domínio.

## ⚙️ Implementação
* **`Coupon.create(...)`**: É o portão de entrada oficial da regra de negócio. Ele encapsula a lógica de "primeiro nascimento", como a geração automática de UUID e a garantia de que a data de expiração seja futura.
* **Construtor Completo (Caminho da Persistência)**: Exposto para atender aos requisitos técnicos do Mapper e da infraestrutura. Ele atua como o caminho de recuperação do objeto, permitindo que cupons já existentes (mesmo os expirados ou históricos) sejam carregados do banco de dados sem disparar as validações de criação, garantindo que o sistema nunca trave ao consultar dados legados.

## ✅ Resultado
O domínio ganha **Expressividade**, deixando claro para o desenvolvedor qual é a forma oficial de criar um cupom. Ao mesmo tempo, garantimos a resiliência da camada de persistência, que permanece livre de validações de negócio que só devem ocorrer no momento da criação do cupom.