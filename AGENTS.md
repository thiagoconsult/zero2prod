# AGENTS.md — Diretrizes Rust

## Princípios
- Rust idiomático, simples, explícito e legível.
- Nomes, comentários e documentação em português.
- Prefira tipos concretos. Evite abstrações prematuras,
  generics, macros e dyn Trait sem necessidade real.
- Preserve a arquitetura e as convenções existentes.

## Arquitetura
- Utilize mod.rs para módulos com submódulos.
- model: entidades e invariantes de domínio.
- dto: contratos de entrada e saída.
- handlers: requisições e respostas HTTP.
- usecase: regras de negócio e orquestração.
- infra: persistência, criptografia e integrações.
- server.rs: configuração e composição do servidor.
- main.rs: ponto de entrada.
- Model e usecase não devem depender do framework HTTP.
- Repositórios devem encapsular o armazenamento interno.
- Não misture responsabilidades entre camadas.

## Rust
- Siga as Rust API Guidelines de nomenclatura.
- Getters sem prefixo get_.
- Utilize a menor visibilidade necessária.
- Prefira referências para leitura (&str, &[T]).
- Evite clones e alocações desnecessárias.
- Prefira From/TryFrom para conversões apropriadas.
- Utilize newtypes e enums para representar invariantes.
- Valide dados na construção dos tipos de domínio.
- Utilize HashMap::entry quando evitar buscas duplicadas.

## Segurança e erros
- Nunca exponha segredos em logs, Debug ou Display.
- Utilize secrecy para informações sensíveis.
- Proibido unwrap(), expect() e panic! em produção.
- Propague erros com Result e ?.
- Diferencie falhas técnicas de erros de negócio.
- Não bloqueie workers assíncronos.
- Utilize spawn_blocking para Argon2 e CPU pesada.
- Não mantenha locks síncronos durante await.

## Comportamento do agente
- Altere somente o necessário para a tarefa solicitada.
- Não adicione dependências sem autorização.
- Não antecipe funcionalidades ou refatorações.
- Em revisões, explique o problema antes de propor correções.
- Não suprima warnings para esconder problemas.
- Preserve os testes existentes e o comportamento esperado.
- Quando solicitado a revisar código, não altere arquivos.
  Identifique problemas, explique as causas e sugira
  correções. Implemente somente quando solicitado.

## Validação
- cargo fmt --check
- cargo check --all-targets
- cargo clippy --all-targets -- -D warnings
- cargo test
