# Como criei uma skill para desenvolver com Java e Spring Boot no meu estilo

Usar IA para desenvolver software fica mais interessante quando ela segue as decisões do nosso trabalho. Por exemplo, a organização de pacotes, a separação de responsabilidades, o tratamento de erros e os testes.

Foi com esse objetivo que criei a skill **java-spring**. Queria transformar minhas convenções de desenvolvimento em instruções reutilizáveis, para não precisar explicar a mesma arquitetura a cada tarefa.

Para colocar a ideia à prova, usei um exemplo com **Java, Spring Boot e Kafka**: uma API que recebe eventos de pedidos e publica mensagens.

Neste artigo, compartilho como organizei a skill e os resultados registrados no experimento. Além disso, mostro como essa abordagem pode acelerar o desenvolvimento e reduzir instruções repetidas. Por fim, explico como ela ajuda a IA a produzir código no meu estilo.

## Por que transformar minhas instruções em uma skill?

Quem desenvolve com IA provavelmente já passou por uma situação parecida. A implementação funciona, mas a organização do código exige ajustes.

O controller concentra regras de negócio. A integração fica misturada com o caso de uso. Os DTOs seguem outra convenção. O tratamento de erros varia entre endpoints.

Como resultado, cada uma dessas diferenças gera uma nova rodada de orientação e revisão.

Por isso, a proposta da minha skill foi reunir essas decisões em um lugar que o agente pudesse consultar. Em vez de reconstruir um prompt enorme para cada funcionalidade, passei a manter um conjunto versionado de instruções sobre como desenvolver.

A skill funciona como um guia de trabalho que acompanha a tarefa. Ela descreve padrões e indica referências. Além disso, define o que precisa ser validado antes de concluir a implementação.

## Como organizei a java-spring

A estrutura é simples:

```text
java-spring.skill/
├── SKILL.md
└── references/
    ├── architecture.md
    ├── dependencies.md
    ├── http.md
    ├── kafka.md
    └── aws-messaging.md
```

O `SKILL.md` concentra o fluxo principal e as convenções comuns. Já os arquivos de referência detalham assuntos específicos.

Essa divisão permite direcionar a consulta conforme a tarefa. Assim, uma implementação Kafka precisa das orientações de Kafka, enquanto uma integração HTTP tem sua própria referência.

As referências citam código real deste repositório. O serviço `pedidos-kafka` em `src/` é a base concreta. Nele, `kafka.md` documenta os beans `kafkaPlainTextProducer` e `kafkaSslSchemaRegistryProducer` de `KafkaConfig`. Também documenta o contrato de `KafkaAdapterOut`, as propriedades de `application.properties` e o schema `src/main/avro/pedido-evento.avsc`. Já `http.md` usa `PedidoEventoEntrypoint` e `RestExceptionHandler` como exemplo de erro estruturado. Quando o `src` muda, as referências precisam ser revistas. A skill instalada, porém, não depende de acesso a este repositório.

Entre as decisões documentadas estão:

- Organização em `entrypoint`, `core`, `adapter` e `config`.
- Regras de negócio fora dos controllers e das integrações.
- Injeção por construtor e campos `final`.
- Preferência por records para DTOs imutáveis.
- Configurações externalizadas.
- Tratamento explícito de falhas de domínio e integração.
- Testes de comportamento e execução pelo Maven Wrapper.

Para projetos novos, a skill estabelece Java 25, Spring Boot 4 e Jackson 3, respeitando restrições explícitas e compatibilidade. Já em projetos existentes, ela orienta preservar a estrutura e as versões já adotadas.

Esse cuidado é parte do que considero “desenvolver no meu estilo”. Ou seja, produzir uma solução coerente com o contexto do projeto.

## O exemplo: uma aplicação de pedidos com Kafka

O cenário escolhido foi um serviço chamado `pedidos-kafka`, com o endpoint:

```http
POST /pedidos/eventos
```

O pedido era implementar uma API REST que publicasse um evento de pedido como texto no Kafka. O adapter também deveria oferecer publicação com SSL, Avro e Schema Registry, seguindo os dois modos documentados pela skill.

A separação esperada era:

```text
API REST → Caso de uso → Adapter Kafka → Producer
```

Também pedi configurações externalizadas, Maven Wrapper, testes sem broker e documentação das decisões.

Os testes deveriam cobrir sucesso na publicação, tópico ou payload inválido, chave opcional, falha do producer e restauração da flag de interrupção.

O escopo tinha limites claros: sem consumidor, banco de dados, AWS ou infraestrutura remota. Assim, ficou mais fácil avaliar se o agente entregava o solicitado sem acrescentar componentes desnecessários.

Um pedido nesse formato pode ser escrito assim:

```text
Use a skill java-spring instalada neste projeto.
Leia as referências aplicáveis, incluindo references/kafka.md.

Crie uma API POST /pedidos/eventos que publique eventos como texto Kafka.
Implemente também publicação SSL com Avro e Schema Registry no adapter.

Externalize as configurações, inclua testes sem broker,
execute a validação e documente as decisões e limitações.
```

As convenções de arquitetura ficam na skill. Desse modo, o prompt concentra o objetivo daquela implementação.

O resultado desse cenário está em `src/` na raiz do repositório. O fluxo vai de `PedidoEventoEntrypoint` a `PedidoEventoUsecase` e `KafkaAdapterOut`. Além disso, há os dois producers configurados em `KafkaConfig`, o schema Avro em `src/main/avro` e testes sem broker. São esses arquivos que `references/kafka.md` e `references/http.md` citam como exemplos concretos.

## Os resultados registrados

Os exemplos desenvolvidos com Codex e Devin estão disponíveis em `resultado-skill/codex/` e `resultado-skill/devin/`. Ambos partiram do mesmo cenário de aplicação de pedidos com Kafka, orientado pela skill java-spring.

Os registros de validação mostram os seguintes resultados:

| Ferramenta | Resultado registrado | Referência da validação |
| --- | --- | --- |
| Codex | Validação aprovada, com 15 testes e nenhuma falha, erro ou teste ignorado. | Resumo automatizado de 12/09/2026. |
| Devin | Build aprovado, com 16 testes e nenhuma falha, erro ou teste ignorado. | `DECISOES.md` do projeto, com validação em 14/09/2026. |

O exemplo do Devin inclui API REST, caso de uso e adapter com os dois modos de publicação Kafka. Além disso, traz schema Avro, configurações externalizadas e Maven Wrapper. Os 16 testes documentados cobrem o adapter, a configuração Kafka, o caso de uso e o controller REST.

Os resultados foram registrados em momentos diferentes. A tabela reúne as validações aprovadas documentadas para cada exemplo. As quantidades de testes, por si só, não indicam superioridade de uma implementação.

Na execução do Codex, a etapa de geração levou aproximadamente **6 minutos**, e a validação externa levou mais **4 minutos e 34 segundos**.

Isso fornece uma referência concreta de tempo para aquela execução. Entretanto, não fiz uma execução equivalente sem a skill, então esses números não demonstram, sozinhos, quanto tempo ela economizou.

Para avaliar as entregas, considerei o código gerado e os registros de validação. Além do build aprovado, é necessário revisar se a implementação segue os padrões definidos pela skill.

Essas execuções não constituem um ranking de modelos. Afinal, as configurações pessoais dos CLIs continuavam ativas, e não houve um ambiente isolado de benchmark.

## O que os testes demonstraram

Os resultados aprovados mostram que foi possível gerar projetos que compilaram. Além disso, eles passaram pelos testes previstos para o cenário.

A validação incluiu comportamentos relevantes da aplicação, como a publicação e a validação de entrada. Também cobriu o tratamento de falhas.

Ainda assim, testes sem broker não comprovam a integração Kafka de ponta a ponta. Eles não validam handshake TLS, acesso real ao Schema Registry ou entrega de mensagens em um ambiente implantado.

Para mim, isso faz parte de uma boa entrega com IA: apresentar o resultado junto com o alcance da validação. A própria skill, por exemplo, exige que o agente informe decisões, comandos executados e limitações.

## Como uma skill pode acelerar o desenvolvimento

O ganho esperado começa, sobretudo, pela redução de decisões repetidas.

Quando arquitetura, convenções e critérios de teste já estão documentados, o pedido pode se concentrar na funcionalidade. Assim, é menos necessário explicar de novo onde colocar cada classe. O mesmo vale para o tratamento de cada categoria de erro.

A skill também orienta o agente a inspecionar o projeto antes de modificar integrações Kafka. Biblioteca, serialização, transporte e semântica de entrega devem seguir o padrão existente, salvo uma solicitação explícita de mudança.

Como resultado, isso pode reduzir retrabalho durante a revisão. Afinal, a IA recebe antecipadamente critérios que apareceriam depois da primeira implementação.

No meu experimento, os exemplos de Codex e Devin têm registros de validação aprovada. A medição do ganho de produtividade em relação a um processo sem skill ainda fica como próximo passo.

## E a economia de tokens?

A economia potencial está em evitar instruções repetidas e rodadas de correção.

Sem uma referência reutilizável, cada tarefa pode carregar novamente uma descrição extensa da arquitetura. Também carrega os padrões de código e as regras de integração. Com a skill disponível, por outro lado, o prompt pode apontar para essas orientações e detalhar apenas o trabalho atual.

Existe, no entanto, uma distinção importante: a skill também consome tokens quando seus arquivos são lidos.

Ou seja, um prompt menor não significa automaticamente menor consumo total. O benefício depende do conteúdo consultado, do comportamento da ferramenta e de quantas correções são evitadas.

Neste experimento, não registrei uma comparação de tokens com e sem a skill. Portanto, trato a economia como um benefício potencial, ainda sem percentual comprovado.

Para medir isso, pretendo comparar tarefas equivalentes. Depois, observar consumo total, duração, intervenções e aderência ao padrão esperado.

## Fazer a IA desenvolver no meu estilo

Essa é a parte que mais me interessa.

Meu estilo de desenvolvimento aparece em decisões recorrentes. Por exemplo, responsabilidades bem separadas, configurações fora do código e falhas explícitas. Também incluo testes de comportamento e respeito às convenções do projeto.

Ao escrever essas decisões na skill, torno meus critérios acessíveis ao agente e também à equipe.

Isso transforma preferências que antes dependiam de explicações durante a revisão. Agora, elas viram orientações consultáveis desde o início da tarefa.

A revisão continua necessária. A diferença é que passa a existir uma referência compartilhada. Com ela, dá para avaliar a implementação e ajustar a skill quando uma instrução estiver ambígua ou incompleta.

## Como instalar a skill no Devin e no Codex

Primeiro, clone ou baixe o repositório da skill em [github.com/tiagoiwamoto/java-spring-skill](https://github.com/tiagoiwamoto/java-spring-skill). Depois, copie o diretório completo `skill/java-spring.skill/` para `.agents/skills/java-spring/` no projeto em que deseja desenvolver. Preserve a pasta `references/`, pois o `SKILL.md` aponta para esses arquivos.

Os comandos abaixo são para Bash, em Linux, macOS ou WSL. Execute-os na raiz do projeto destino e ajuste o caminho de origem para o local onde você baixou o repositório:

```bash
SKILL_ORIGEM='/caminho/para/java-spring-skill/skill/java-spring.skill'
mkdir -p .agents/skills/java-spring
cp -R "$SKILL_ORIGEM"/. .agents/skills/java-spring/
```

Se estiver instalando no próprio repositório deste artigo, use `SKILL_ORIGEM="$PWD/skill/java-spring.skill"`. A mesma cópia em `.agents/skills/java-spring/` pode ser usada pelas duas ferramentas.

### No Devin

Inclua `.agents/skills/java-spring/` no controle de versão e disponibilize esses arquivos na branch do repositório conectado ao Devin. Para uma sessão remota, a skill precisa estar acessível no repositório utilizado pela sessão. Esse é o caminho recomendado pela [documentação oficial do Devin sobre skills](https://docs.devin.ai/product-guides/skills).

Na tarefa, indique explicitamente a skill e a funcionalidade desejada:

```text
Use a skill java-spring em .agents/skills/java-spring/SKILL.md.
Leia references/kafka.md antes de implementar.

Crie uma API POST /pedidos/eventos que publique eventos de pedidos
como texto Kafka. Siga a arquitetura e as convenções da skill,
externalize as configurações e inclua testes sem broker.
Execute os testes e documente as decisões e limitações da validação.
```

### No Codex

Abra o Codex CLI ou a extensão de IDE no projeto que contém a pasta `.agents/skills/java-spring/`. O Codex reconhece skills nesse diretório e permite invocá-las explicitamente no prompt, conforme a [documentação oficial da OpenAI sobre skills](https://learn.chatgpt.com/docs/build-skills).

Para solicitar a implementação, use:

```text
$java-spring crie uma API POST /pedidos/eventos que publique eventos
de pedidos como texto Kafka. Leia references/kafka.md, externalize
as configurações, inclua testes sem broker e execute a validação.
Documente as decisões e limitações.
```

Para disponibilizar a skill em outros projetos locais do seu usuário, você também pode instalá-la em `~/.agents/skills/java-spring/`:

```bash
mkdir -p ~/.agents/skills/java-spring
cp -R "$SKILL_ORIGEM"/. ~/.agents/skills/java-spring/
```

O Codex também consulta esse diretório pessoal. Se a skill não aparecer após a instalação, reinicie o Codex. Esses caminhos e a orientação de reinício estão na [documentação oficial da OpenAI](https://learn.chatgpt.com/docs/build-skills).

### Como conferir se a skill está sendo usada

Antes da primeira implementação, peça ao agente para ler a skill e resumir os padrões que vai aplicar:

```text
Use a skill java-spring. Sem editar arquivos, leia o SKILL.md e
references/kafka.md e explique a arquitetura, os modos de publicação
Kafka e os critérios de teste que você seguirá neste projeto.
```

Confira se a resposta corresponde às referências. A instalação disponibiliza a skill. Indicar seu uso na tarefa, porém, ajuda a deixar claro quais orientações devem guiar a implementação.

## Repositório

Disponibilizei o repositório com a skill, suas referências e os exemplos gerados. Assim, outras pessoas podem experimentar e adaptar os padrões ao próprio contexto.

**Repositório: [github.com/tiagoiwamoto/java-spring-skill](https://github.com/tiagoiwamoto/java-spring-skill)**

Como ponto de partida, leia o `SKILL.md` e confira as referências. Depois, observe como as instruções aparecem no código e nos testes.

Minha experiência mostrou que uma skill pode transformar convenções de desenvolvimento em um recurso reutilizável para trabalhar com IA. Como próximo passo, pretendo medir melhor o impacto em tempo e tokens, mantendo a atenção à qualidade e à validação.

Quais decisões você sempre precisa repetir quando pede à IA para desenvolver uma funcionalidade? Elas podem ser o começo da sua própria skill.
