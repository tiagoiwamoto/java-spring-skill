# Arquitetura e organização

Adote esta separação como ponto de partida e ajuste-a à complexidade real:

```text
<base-package>/
├── config/                 configuração da aplicação e declaração de beans
├── entrypoint/             pontos de entrada da aplicação
│   ├── rest/               controllers, advice e DTOs de transporte
│   ├── sqsconsumer/        listeners SQS e adaptação da mensagem recebida
│   └── kafkaconsumer/      consumers Kafka e adaptação da mensagem recebida
├── core/
│   ├── entity/             entidades com ou sem anotações
│   ├── error/              exceções específicas
│   ├── mapper/             mapeamentos entre DTOs, entidades e outros modelos
│   ├── validator/          validações que não cabem em Bean Validation
│   ├── converter/          conversões de tipos, formatos ou valores
│   ├── repository/         repositórios e mapeamentos de persistência
│   └── usecase/            orquestração e regras de aplicação
└── adapter/                integrações de saída: persistência, APIs externas, mensageria
    └── dto/                DTOs de saída (ou adapter.<contexto>.dto por contexto)
```

- Com um único canal, mantenha os pontos de entrada diretamente em `entrypoint` e os DTOs em `entrypoint.dto`.
- Com mais de um canal, use apenas os subpacotes correspondentes aos canais presentes entre `rest`, `grpc`, `websocket`, `sqsconsumer`, `kafkaconsumer` e `mqconsumer`, cada um com seu próprio pacote `dto`. Ao adicionar um segundo canal, reorganize também o primeiro e ajuste os imports.

Não crie diretórios vazios nem camadas cerimoniais sem uso. Em domínios maiores, prefira organizar primeiro por feature e manter essas fronteiras dentro da feature; sem organização por feature, agrupe `mapper`, `validator`, `usecase`, `repository` e `entity` por contexto dentro de cada pacote quando o volume de classes justificar.

O `src` de referência implementa `config`, `adapter`, `core/error`, `core/usecase` e `entrypoint/rest` com `dto`; inclua as demais camadas somente quando o escopo as exigir.

## Responsabilidades

- Entrypoint valida e traduz entrada/saída; não contém regra de negócio.
- Use case coordena regras e dependências.
- Adapter encapsula tecnologia externa e traduz suas falhas.
- Repository expõe a persistência necessária ao caso de uso.
- Mapper converte entre entidade e DTO sem lógica de negócio.
- Config cria clientes e políticas técnicas reutilizáveis.

Use `@RequiredArgsConstructor` para componentes Spring com dependências finais. Use `@Slf4j` somente onde existam eventos relevantes para registrar. Não registre payloads sensíveis.

## DTOs, respostas e erros

- Prefira records para request/response e eventos.
- Aplique Bean Validation na fronteira de entrada.
- Quando o projeto usar envelope de resposta ou erro estruturado, mantenha um único tipo consistente — o `src` de referência usa o record `ApiError` (instante, status, mensagem, caminho e violações).
- Use `@RestControllerAdvice` para produzir um erro estruturado contendo instante, status, mensagem, caminho e violações.
- Preserve exceções conhecidas antes de capturar falhas técnicas. Uma exceção `NotFound`, por exemplo, não deve ser engolida por um `catch (Exception)` e convertida em erro de banco.

## Persistência e mapeamento

- Use Spring Data JPA somente quando houver persistência relacional.
- Use MapStruct para conversões repetidas entre DTOs e entidades.
- Configure `mapstruct-processor`, Lombok e `lombok-mapstruct-binding` como annotation processors quando ambos forem usados.
- Testes unitários cobrem casos de uso e adapters; testes de slice ou integração cobrem JPA e endpoints quando agregarem confiança real.
