# Migração de projetos Java Spring

Use esta referência quando a tarefa migrar um projeto existente para as versões ou convenções desta skill — por exemplo, subir para Java 25 e Spring Boot 4, adotar Jackson 3 ou reorganizar pacotes.

## Preparação

1. Estabeleça a linha de base: `./mvnw -B -ntp clean test` ou o wrapper Gradle equivalente deve compilar e passar antes de qualquer alteração. Sem baseline verde, informe o risco e proponha estabilizar primeiro.
2. Inventarie o estado atual:
   - versões de Java, Spring Boot ou BOM, Spring Cloud AWS, Jackson, Kafka, MapStruct, Lombok e plugins de build;
   - canais de entrada, estrutura de pacotes e integrações;
   - cobertura de testes nos pontos que serão alterados.
3. Defina o destino e o escopo: somente plataforma, somente convenções ou ambos. Um upgrade de runtime combinado com reorganização de pacotes amplia o diff; proponha etapas separadas quando o escopo permitir.
4. Onde a cobertura for insuficiente, adicione testes de comportamento nas fronteiras que serão tocadas antes de modificá-las.

## Execução em etapas compiláveis

Migre em passos que deixam o projeto compilando e testável após cada um:

1. **Build e dependências**: versões de Java, Spring Boot e BOMs, plugins e annotation processors. Considere OpenRewrite para upgrades repetitivos; revise o resultado em vez de aceitá-lo cegamente.
2. **Código**: imports e APIs removidas ou renomeadas pela nova versão — por exemplo, Jackson 2 para Jackson 3 (`tools.jackson`) e `javax.*` para `jakarta.*` ao partir de Spring Boot 2. Consulte os guias de migração oficiais das versões de origem e de destino; não deduza renames.
3. **Configuração**: propriedades renomeadas, defaults alterados e novos requisitos do destino.
4. **Convenções**: DTOs record, organização de pacotes e demais padrões desta skill, somente se estiverem no escopo. Ao adicionar um canal de entrada, reorganize os existentes conforme as regras de `entrypoint`.
5. **Limpeza**: remova dependências, configurações e código obsoletos da versão anterior.

## Preservação e reversibilidade

- Preserve o comportamento observável: contratos de API, formato e ordenação de mensagens, semântica de entrega e tratamento de erros visível ao consumidor.
- Não misture, na mesma etapa, mudança de plataforma com mudança de comportamento. Quando o destino exigir mudança de contrato, isole-a e explique.
- Mantenha etapas pequenas e versionadas para permitir reversão; não remova código ou configuração da versão anterior antes de a etapa equivalente estar validada.
- Preserve a biblioteca e o modo das integrações existentes — por exemplo, clientes Kafka nativos versus Spring Kafka — salvo requisito explícito de substituição; veja [kafka.md](kafka.md).

## Validação

- Execute o wrapper a cada etapa; não acumule etapas sem validação.
- Ao concluir, execute a suíte completa e informe: o que migrou, o que permaneceu na versão anterior e por quê, e o que não pôde ser validado — por exemplo, integração que exige broker ou credenciais.
