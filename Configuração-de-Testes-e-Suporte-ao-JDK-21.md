### 📋 Cenário
Durante a execução dos testes unitários em ambiente JDK 21, o console apresentava múltiplos avisos (warnings) de segurança relacionados ao carregamento dinâmico de agentes.

###  🧠 Análise
As versões mais recentes do Java estão mais rigorosas quanto à segurança, exigindo permissões claras para que certas bibliotecas funcionem sem gerar alertas. Como o Mockito precisa de um agente auxiliar para simular o comportamento de Records e classes finais, a falta dessa autorização gerava mensagens desnecessárias nos logs e poderia causar problemas em ambientes de automação (CI/CD).
###  ⚙️ Implementação
Ajustamos o `maven-surefire-plugin` para conceder a permissão oficial de carregamento dinâmico de agentes (`-XX:+EnableDynamicAgentLoading`).
Isso remove as mensagens de aviso do console e garante que os testes funcionem perfeitamente com a imutabilidade dos Records, mantendo o projeto alinhado com as exigências de segurança do Java moderno.

