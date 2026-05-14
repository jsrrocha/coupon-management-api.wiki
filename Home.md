# 📖 Wiki de Decisões Técnicas
## 🏆 Arquitetura Orientada ao Domínio (Rich Domain Model)

### 📋 Cenário
Em sistemas convencionais, é comum encontrar "Modelos de Domínio Anêmicos", onde as classes são apenas sacos de dados e a lógica de negócio fica espalhada em Services gigantes. Para este projeto, optamos por um **Modelo de Domínio Rico**, conforme exigido pelos requisitos de encapsulamento de regras de negócio.

### 🧠 Análise e Estratégia
Adotamos os princípios do **DDD (Domain-Driven Design)** para garantir que o objeto de negócio seja o único responsável por sua integridade. 

**A Coreografia Técnica (Ações Atômicas):**
Em vez de espalhar `ifs` pelo sistema, centralizei as transições de estado no Domínio. Isso garante que a validação e a mudança de dados ocorram juntas:
* **No fluxo de Deletar (`delete()`):** O Domínio valida se o cupom já não foi removido e dita o novo status. O Service apenas sincroniza essa decisão com o banco.
* **No fluxo de Resgatar (`markAsRedeemed()`):** O Domínio checa validade, status e se já houve resgate anterior. O Service apenas reflete o novo estado booleano na entidade.

### 🚀 Prova de Escalabilidade (O Diferencial)
A eficiência desta arquitetura foi comprovada com a implementação do endpoint de **Redemption (Resgate)**. Mesmo não sendo um requisito inicial, a nova funcionalidade foi adicionada em minutos, pois:
* As regras de negócio (data expirada, status inativo) foram isoladas no Domínio.
* O Service não precisou de novos `ifs` ou validações complexas; apenas orquestrou o fluxo.
* Os testes unitários foram focados no comportamento, eliminando a complexidade e a redundância de instanciar novos objetos manualmente para cada cenário de validação.

### 🛡️ Integridade Atômica
Optei por encapsular a validação dentro do método de transição de estado (`delete` / `markAsRedeemed`) em vez de métodos de validação separados. Isso garante que o objeto nunca entre em um estado inválido por um erro de orquestração no Service, mantendo o sistema consistente por design.

---

## 🛠️ Decisões Estratégicas e Evolução do Projeto
A implementação do Domínio Rico foi sustentada por uma série de escolhas técnicas feitas ao longo do desenvolvimento. Abaixo, detalhamos como cada decisão fundamentou a solidez da arquitetura:

### 🧱 Pilar 1: Modernização e Qualidade
* [[Flexibilização e Resiliência do Campo status]]
* [[Configuração de Testes e Suporte ao JDK 21]]
* [[Controle de Qualidade e Quality Gate (JaCoCo)]]
* [[Estratégia de Testes: Object Mother e Manutenibilidade]]

### 💎 Pilar 2: Estrutura e Escalabilidade
* [[Organização por Camadas e Escalabilidade]]
* [[Identidade no Domínio: Por que não delegar o ID ao Banco?]]

### 🔌 Pilar 3: Design e Encapsulamento
* [[Semântica de Criação e Static Factory Methods]]
* [[Imutabilidade e Encapsulamento: Factories e Construtores vs. Setters]]
* [[Camadas de Validação: DTO vs. Domínio]]
* [[Estratégia de Exceções: Hierarquia de Negócio e Padronização]]


## 🎯 Conclusão
> 💡 **🚀 Construído para evoluir, não apenas para funcionar. Cada decisão técnica reflete o compromisso com a clareza, a testabilidade e a longevidade do software.**
---