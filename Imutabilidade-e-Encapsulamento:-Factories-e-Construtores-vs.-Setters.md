## 📋 Cenário
O uso de métodos `set` permite que um objeto exista em um estado "incompleto" durante seu ciclo de vida — o que chamamos de "Objeto Frankenstein". Isso torna o sistema frágil a `NullPointerException` e dificulta a rastreabilidade de onde o estado do objeto foi alterado.

## 🧠 Análise e Estratégia
Substituímos setters por fábricas e construtores para garantir a **Imutabilidade** e a **Garantia Atômica**. Ao utilizar campos `private final`, asseguramos que o objeto nunca nasça "pela metade": ou ele é criado com 100% de integridade (ID, código e datas validadas), ou uma exceção é lançada. Além disso, as fábricas trazem **Semântica** ao código, separando claramente a intenção de criar um novo registro (`create`) da intenção de carregar um registro existente.

## ✅ Resultado
O domínio torna-se "Blindado". As regras de negócio ficam centralizadas no próprio objeto, impedindo que desenvolvedores alterem estados indevidamente por fora da classe. Isso simplifica a manutenção e garante que o sistema seja *thread-safe* por padrão.