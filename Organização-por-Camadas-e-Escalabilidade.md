## 📋 Contexto
Em projetos com muitas classes, diretórios únicos tornam a navegação confusa e a localização de arquivos difícil. Para solucionar essa desorganização e garantir desacoplamento e escalabilidade, adotamos uma estrutura focada na clara separação de responsabilidades. Essa separação de responsabilidades é uma boa prática fundamental para que o sistema evolua de forma organizada e com propósitos bem definidos.

## ⚙️ Implementação
Organizamos o projeto nos seguintes pacotes:

* **controller & dto:** Camada de exposição da API e definição dos contratos de entrada e saída.
* **service & domain:** Orquestração de fluxos e modelos ricos contendo as regras de negócio.
* **entity & repository:** Representação fiel do banco de dados e abstração da camada de persistência.
* **mapper:** Lógica isolada para conversão de objetos, mantendo as camadas independentes.
* **exception & config:** Centralização do tratamento de erros e configurações globais da aplicação.

## 🧪 Destaque na Estrutura de Testes
Replicamos essa hierarquia na pasta `unit` para facilitar a identificação das validações. Seguindo as boas práticas, utilizamos o pacote `util` com o padrão **Object Mother**, centralizando a criação de massas de dados para manter os testes limpos e reutilizáveis.

## ✅ Resultado
Esta estrutura resulta em um projeto limpo e intuitivo. A hierarquia de pastas reflete as responsabilidades de cada classe, o que agiliza a manutenção e permite que novos desenvolvedores compreendam a arquitetura do sistema rapidamente.