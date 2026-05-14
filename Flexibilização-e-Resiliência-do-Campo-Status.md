
## 📋 Cenário
A documentação de referência original (Apidog) define o campo `status` como obrigatório durante a criação de um novo cupom via método **POST**. 

## 🧠 Análise e Decisão
Durante a fase de testes e homologação, observou-se que o comportamento real esperado para a API deveria permitir o processamento de requisições mesmo sem a presença explícita deste campo, visando diminuir a fricção na integração com o front-end. 

Para refletir esse comportamento e aumentar a resiliência do sistema, decidi ajustar a camada de entrada (DTO) para que o campo seja opcional, tratando a consistência do dado antes que ele atinja o Domínio.

## ⚙️ Implementação
A lógica de resiliência foi aplicada no processo de criação:
* **Default Value:** Caso o `status` seja omitido no payload da requisição, o sistema atribui automaticamente o valor padrão **'ACTIVE'**.
* **Integridade:** Essa atribuição garante que o objeto de Domínio seja sempre instanciado em um estado consistente, respeitando o ciclo de vida do recurso sem depender exclusivamente da obrigatoriedade de envio pelo cliente da API.

---