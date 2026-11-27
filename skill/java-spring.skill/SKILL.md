---
name: java-spring
description: Crie, evolua, revise, organize e migre aplicações Java 25+ com Spring Boot 4+. Aplique as convenções de pacotes, DTOs record, MapStruct, logging, resiliência, virtual threads, testes unitários, carga com JMeter e Docker. Siga as referências de API REST, JPA, Kafka e SNS/SQS, preservando os modos e as convenções do projeto.
allowed-tools:
  - read
  - grep
  - glob
  - edit
  - write
  - exec
---

# Java e Spring Boot

Identifique o pacote base, a ferramenta de build, as versões configuradas e os canais de entrada existentes. Use Java 25 ou superior e Spring Boot 4 ou superior. Se um projeto existente estiver abaixo desse mínimo e a tarefa não incluir migração, sinalize a incompatibilidade e preserve o escopo solicitado.

Crie projetos executáveis e coerentes com o domínio solicitado. Preserve nomes, requisitos, ferramenta de build e infraestrutura escolhidos pelo usuário; não acrescente integrações que ele não pediu.

## Fluxo

1. Identifique o modo da tarefa: criação, evolução, revisão, organização ou migração.
2. Descubra no contexto o nome do projeto, pacote-base, domínio, endpoints, persistência e integrações. Pergunte somente quando uma escolha ausente mudar materialmente o resultado.
3. Antes de gerar ou alterar arquivos, leia [references/architecture.md](references/architecture.md) e [references/dependencies.md](references/dependencies.md).
4. Se houver API REST ou cliente HTTP, leia [references/http.md](references/http.md).
5. Se houver SNS, SQS ou execução local com LocalStack, leia [references/aws-messaging.md](references/aws-messaging.md).
6. Se a tarefa migrar um projeto existente, leia [references/migration.md](references/migration.md) e siga a seção Migração abaixo antes de alterar o projeto.
7. Sempre que a tarefa envolver Kafka, leia [references/kafka.md](references/kafka.md) antes de implementar. Inspecione configurações, producers e consumers do projeto alvo para identificar o modo de consumir ou publicar e siga o mesmo padrão. Não troque biblioteca, serialização, transporte ou semântica de entrega sem requisito explícito.
8. Gere apenas os componentes usados pelo projeto. Não copie nomes de domínio do projeto de referência, como `Pedido`, `PedidoEvento` ou o pacote `br.com.exemplo.pedidos`. Em projetos existentes, preserve a estrutura e as versões compatíveis já adotadas.
9. Centralize configurações externalizáveis e forneça defaults somente quando forem seguros para desenvolvimento local. Nunca grave credenciais.
10. Compile e execute os testes com o wrapper do projeto. Corrija falhas causadas pelas alterações antes de concluir.

## Migração

Quando a tarefa migrar um projeto existente para as versões ou convenções desta skill:

- Estabeleça a linha de base: o projeto deve compilar e os testes existentes devem passar antes de qualquer alteração.
- Confirme o destino e o escopo quando não estiverem explícitos: upgrade de plataforma (Java, Spring Boot, Jackson, Spring Cloud AWS), adoção das convenções desta skill ou ambos.
- Migre em etapas compiláveis e separadas: build e dependências, código, configuração e, por último, convenções e pacotes quando estiverem no escopo.
- Preserve o comportamento observável e a reversibilidade; explique mudanças de contrato exigidas pelo destino.
- Execute o wrapper após cada etapa e informe o que não pôde ser validado.

## Organização de pacotes

Crie os pacotes conforme a necessidade, sob o pacote base da aplicação.

| Pacote | Responsabilidade |
| --- | --- |
| `adapter` | Integrações de saída. Coloque os DTOs em `adapter.dto`. Se houver muitas classes, agrupe por contexto e coloque os DTOs em `adapter.<contexto>.dto`. |
| `config` | Configuração da aplicação e declaração de beans. |
| `core.mapper` | Mapeamentos entre DTOs, entidades e outros modelos. |
| `core.validator` | Validações que não cabem em `@Valid` e nas anotações de Bean Validation. |
| `core.converter` | Conversões de tipos, formatos ou valores. |
| `core.usecase` | Regras de negócio. |
| `core.repository` | Repositórios e mapeamentos de persistência SQL ou NoSQL. |
| `core.entity` | Entidades com ou sem anotações. |
| `entrypoint` | Pontos de entrada da aplicação. |

Quando o volume de classes justificar, agrupe `mapper`, `validator`, `usecase`, `repository` e `entity` por contexto dentro de cada pacote.

- Com um único canal, mantenha os pontos de entrada diretamente em `entrypoint` e os DTOs em `entrypoint.dto`.
- Com mais de um canal, use apenas os subpacotes correspondentes aos canais presentes entre `rest`, `grpc`, `websocket`, `sqsconsumer`, `kafkaconsumer` e `mqconsumer`. Cada canal tem seu próprio pacote `dto`, por exemplo `entrypoint.rest.dto` e `entrypoint.sqsconsumer.dto`. Ao adicionar um segundo canal, reorganize também o primeiro e ajuste os imports.

## Implementação

- Declare todos os DTOs como `record`, incluindo os de entrada, saída e erro.
- Use Lombok com `@Slf4j` nas classes que registram logs e `@RequiredArgsConstructor` para injetar dependências em campos `final`.
- Em APIs REST, centralize o tratamento de exceções com `@RestControllerAdvice`. Use Bean Validation com `@Valid` para as validações declarativas.
- Use MapStruct para mapeamentos repetidos entre DTOs e entidades. Quando MapStruct e Lombok forem usados juntos, configure `mapstruct-processor`, `lombok` e `lombok-mapstruct-binding` no caminho dos processadores de anotações do Maven ou Gradle. Confirme que o build gera e compila as implementações dos mappers.
- Limite cada classe Java escrita à mão a 150 linhas físicas. Valide a contagem nas classes novas ou modificadas. Divida classes por responsabilidade quando atingirem o limite.
- Prefira `Objects.isNull` e `Objects.nonNull` em verificações explícitas de nulidade.
- Use Strategy quando variantes de uma regra puderem ser implementadas separadamente. Use Observer quando uma mudança ou evento tiver consumidores independentes. Aplique os padrões quando reduzirem a complexidade do fluxo.

## Logging e rastreamento

- Use `DEBUG` para diagnóstico rotineiro. Configure os logs da aplicação para exibir somente `ERROR` por padrão em produção. Habilite `DEBUG` seletivamente para investigar problemas.
- Propague o contexto de rastreamento nas entradas, integrações e tarefas concorrentes. Registre o erro terminal com `traceId` ou ID de correlação, contexto da operação, exceção e stack trace. Registre-o no ponto responsável pelo tratamento final para evitar duplicação.
- `log.trace` depende de `TRACE` habilitado e, sozinho, não recupera eventos anteriores quando ocorre um erro. Use spans correlacionados e preserve o rastreamento das falhas quando houver amostragem. Se o caminho precisar aparecer na própria linha de `ERROR`, inclua um resumo sanitizado das etapas e tentativas, coletado de forma limitada por operação.

## Concorrência e resiliência

- Habilite virtual threads no Spring Boot e use executores de virtual threads para tarefas bloqueantes gerenciadas pela aplicação. Confirme quais componentes adotam essa configuração e configure explicitamente os executores próprios quando necessário.
- Execute chamadas HTTP independentes em paralelo, com contexto de rastreamento propagado para cada tarefa. Use clientes thread-safe, evite estado mutável compartilhado e limite a concorrência conforme a capacidade do destino. Defina timeouts e trate cancelamento e falhas parciais antes de combinar os resultados.
- Configure retry com backoff e jitter para falhas transitórias, com limite de tentativas e prazo total. Repita apenas operações idempotentes ou protegidas contra duplicação. Centralize a política para evitar retries sobrepostos.
- Aplique circuit breaker a integrações em que falhas prolongadas ou sobrecarga possam se propagar. Defina um fallback coerente com o contrato da operação. Quando não houver resposta degradada válida, retorne um erro tratado. Verifique a interação entre o circuit breaker e o retry, incluindo o comportamento com o circuito aberto.

## Testes unitários

Use JUnit 5 e Mockito para isolar dependências. Escreva testes curtos e diretos, sem inicializar o contexto com `@SpringBootTest`. Use Instancio ou Faker quando simplificarem a massa de teste e fixe explicitamente os valores que determinam o resultado do cenário. Execute os testes relevantes com o wrapper Maven ou Gradle do projeto, quando disponível.

## Testes de carga

Gere planos Apache JMeter `.jmx` para os fluxos representativos da aplicação. Parametrize o endereço do ambiente, a carga, o ramp-up e a duração. Inclua validação das respostas e meça vazão, latência e taxa de erro.

Execute o plano em modo não gráfico em um ambiente de teste com configuração comparável à produção. Correlacione os resultados do JMeter com CPU e memória coletadas na aplicação ou na plataforma de execução durante o mesmo intervalo. Registre a carga aplicada, os recursos alocados e o consumo observado para estimar a capacidade por réplica. Identifique as premissas da projeção e indique quando a medição ainda estiver pendente.

## Docker e JVM

Ao criar ou alterar o Dockerfile, considere build em múltiplos estágios, camadas separadas para dependências e aplicação e uma imagem final com JRE compatível com o Java usado na compilação.

Instale os certificados de autoridade do sistema no estágio de build (pacote `ca-certificates`, seguido de `update-ca-certificates`) e atualize o keystore do Java (`$JAVA_HOME/lib/security/cacerts`) incluindo as raízes da Let's Encrypt (ISRG Root X1 e X2). Como o `keytool` existe apenas no JDK, execute a instalação das CAs e a importação dos certificados em um estágio com JDK da mesma distribuição e versão do JRE final. Copie o `cacerts` resultante para o caminho do keystore na imagem final, que deve conter somente o JRE. Confirme na imagem final que os certificados estão presentes e valide uma conexão TLS com um endpoint protegido por Let's Encrypt.

Configure limites de CPU e memória no ambiente de execução para que o orçamento total dos contêineres da aplicação, considerando as réplicas, fique em até 80% dos recursos disponíveis no ambiente. Use a capacidade informada pelo ambiente ou verificada na configuração. Se a capacidade for desconhecida, deixe os limites parametrizados e indique quais valores precisam ser definidos. Ajuste o heap com margem para memória nativa e outras alocações fora do heap.

Considere Compact Object Headers (`-XX:+UseCompactObjectHeaders`) quando a JVM de destino oferecer suporte e a opção ainda não estiver ativa. Avalie separadamente otimizações de inicialização. Valide as opções na imagem final e confirme com medições que o ganho não compromete o orçamento de CPU e memória.

## Invariantes

- Use Java 25, Spring Boot 4 e Jackson 3 (`tools.jackson`) para um projeto novo, salvo restrição explícita do usuário ou incompatibilidade confirmada.
- Use injeção por construtor e campos `final`; prefira records para DTOs imutáveis.
- Mantenha regras de negócio fora de controllers, listeners, repositórios e clientes externos.
- Use BOMs para famílias de dependências e não fixe versões individuais já gerenciadas.
- Modele falhas de domínio e integração de forma explícita; não converta indiscriminadamente exceções de negócio em falhas técnicas.
- Não registre múltiplos beans equivalentes de `ObjectMapper`; reutilize o Jackson 3 configurado pelo Spring Boot.
- Teste comportamento observável e os limites das integrações, não apenas a inicialização do contexto.

Ao concluir, informe a estrutura criada ou alterada, decisões importantes, propriedades necessárias e comandos de validação executados.
