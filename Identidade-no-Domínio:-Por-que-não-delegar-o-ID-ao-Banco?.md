## 📋 Cenário
Em muitas aplicações, delega-se a geração do ID ao banco de dados (ex: `GenerationType.IDENTITY`). No entanto, isso cria uma dependência onde o objeto de negócio nasce "sem identidade" e só passa a ser considerado completo após ser salvo fisicamente no disco.

## 🧠 Análise e Estratégia
Optou-se por gerar o **UUID** diretamente no Domínio, no momento da execução do método `create()`. Esta é uma decisão de design que visa:

* **Identidade em todo o Ciclo de Vida:** O objeto já "nasce" com sua identidade única. Isso significa que, desde o primeiro segundo na memória até a persistência final, ele é o mesmo indivíduo.
* **Desacoplamento da Persistência:** O Domínio não precisa saber qual banco de dados está sendo usado (PostgreSQL, Oracle, NoSQL) para ser considerado completo e válido.

## ✅ Resultado
Um sistema mais resiliente e alinhado com os princípios de **Clean Architecture**, onde o núcleo do negócio é autossuficiente e independente de detalhes de infraestrutura.