## 📋 Cenário
A ausência de métricas de teste automatizadas facilita a introdução de bugs e a degradação da qualidade do código ao longo do tempo.

## 🧠 Análise e Implementação
Configuramos o plugin JaCoCo no pom.xml para atuar como um Quality Gate, atendendo ao requisito de 80% de cobertura mínima solicitado no desafio.

## ✅ Resultado
Caso a métrica de 80% não seja atingida, o comando `mvn verify` interrompe o processo automaticamente. Isso assegura a manutenção do padrão de excelência exigido e evita a integração de códigos sem a validação necessária.