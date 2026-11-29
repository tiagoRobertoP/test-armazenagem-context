# Back — Etapa 1: Fundação

Repositório: `test-armazenagem-back-java` · Branch: `feature/back-etapa-1` · PR para: `develop`

Leia antes: [projeto.md](projeto.md), seções 4 a 8.

## Objetivo

Ter a API no ar com banco, os 5 compartimentos criados e o cadastro de ingredientes completo, subindo com `make up`. Ao fim desta etapa ainda não há movimentação de estoque.

## Entregas

### 1. Projeto

- Projeto Spring Boot gerado no Spring Initializr: Maven, Java 21, empacotamento jar.
- Dependências: Spring Web, Spring Data JPA, Validation, Flyway (com suporte a MySQL), MySQL Driver, H2 (escopo de teste), Spring Boot Test.
- Pacote base `br.com.armazenagem`, organizado por camada:

  ```
  br.com.armazenagem
  ├── config        Clock, zona do armazém
  ├── controller    @RestController
  ├── service       @Service, regras de negócio
  ├── repository    @Repository (Spring Data)
  ├── domain        entidades e enums
  ├── dto           requisições e respostas (records)
  └── exception     exceções de negócio e @RestControllerAdvice
  ```

- Maven Wrapper versionado, `.gitignore` e `.dockerignore`.
- Configuração do banco por variáveis de ambiente (`DB_URL`, `DB_USER`, `DB_PASSWORD`), com valores padrão apontando para `localhost:3306`.
- `spring.jpa.hibernate.ddl-auto=validate`: quem cria o esquema é o Flyway.

### 2. Domínio e banco

- Enums `TipoIngrediente` (`SECO`, `LIQUIDO`, `REFRIGERADO`), cada valor com sua capacidade máxima e sua `Unidade` (`KG`, `L`), e `TipoOperacao` (`ENTRADA`, `SAIDA`).
- Entidades `Ingrediente`, `Compartimento`, `Estoque` e `Movimentacao`, conforme o modelo em [projeto.md](projeto.md#6-modelo-de-dados).
- Migrações Flyway:
  - `V1__criar_esquema.sql`: as quatro tabelas, chaves estrangeiras e restrições de unicidade.
  - `V2__inserir_compartimentos.sql`: C1, C2, C3, C4 e C5, sem tipo.
- O SQL das migrações deve ser portável, porque os testes de integração rodam em H2 no modo MySQL.

As quatro tabelas são criadas já nesta etapa para que a Etapa 2 não precise alterar o esquema.

### 3. Endpoints

| Método | Caminho | Regra |
|---|---|---|
| `POST` | `/api/v1/ingredientes` | `nome` obrigatório, até 100 caracteres, único sem diferenciar maiúsculas; `tipo` obrigatório |
| `GET` | `/api/v1/ingredientes` | filtros opcionais `nome` (contém) e `tipo` |
| `GET` | `/api/v1/ingredientes/{id}` | 404 se não existir |
| `PUT` | `/api/v1/ingredientes/{id}` | o tipo só muda se não houver movimentações |
| `DELETE` | `/api/v1/ingredientes/{id}` | só exclui se não houver movimentações |
| `GET` | `/api/v1/compartimentos` | lista os 5; nesta etapa todos vazios |
| `GET` | `/api/v1/compartimentos/{codigo}` | 404 se o código não existir |

A resposta dos compartimentos já segue o formato final descrito em [projeto.md](projeto.md#compartimentos).

### 4. Tratamento de erros

- Um `@RestControllerAdvice` converte exceções em `ProblemDetail` com o campo `codigo`.
- Exceções de negócio com uma classe base (`RegraDeNegocioException`), que carrega o status e o código.
- Casos cobertos nesta etapa: `DADOS_INVALIDOS`, `NAO_ENCONTRADO`, `INGREDIENTE_DUPLICADO`, `INGREDIENTE_EM_USO`.
- JSON malformado e valor de enum inválido também retornam 400 com mensagem legível, não o erro padrão do Jackson.

### 5. Container

- `Dockerfile` em dois estágios: build com Maven e JDK 21, execução com JRE 21.
- A aplicação roda com usuário sem privilégios e expõe a porta 8080.

### 6. Infra (direto em `develop` no repositório `test-armazenagem-infra`)

- `docker-compose.yml` com os serviços `mysql` e `back`. O `back` só inicia depois que o healthcheck do MySQL passa.
- Volume nomeado para os dados do MySQL.
- `.env.example` com portas e credenciais; `.gitignore` com `.env`.
- `Makefile` com os alvos listados em [projeto.md](projeto.md#8-infra-local), exceto `test-front`.
- `README.md` com os pré-requisitos e o passo a passo para subir.

## Testes

- **Unitários do serviço de ingredientes** (JUnit 5 + Mockito): cadastro válido, nome duplicado, alteração de tipo bloqueada com movimentações, exclusão bloqueada, não encontrado.
- **Unitário do enum `TipoIngrediente`**: capacidade e unidade de cada tipo.
- **Controllers com `@WebMvcTest`**: status e corpo de sucesso, validação de campos, formato do erro.
- **Um teste de integração** que sobe o contexto com H2, roda as migrações e confirma que existem exatamente C1 a C5.

## Critérios de aceite

Conferidos em 29/11/2026, com os containers no ar:

- [x] `make up` na pasta de infra sobe MySQL e back sem passos manuais. O `.env` ficou opcional.
- [x] `GET /api/v1/compartimentos` retorna C1 a C5, todos vazios.
- [x] O ciclo cadastrar, listar, alterar e excluir ingrediente funciona.
- [x] Nome duplicado retorna 409; campo inválido retorna 400 com a lista de campos; id inexistente retorna 404.
- [x] `mvn test` passa: 56 testes.
- [x] Derrubar e subir de novo com `make down` e `make up` mantém os dados; `make clean` apaga.

## O que saiu diferente do planejado

- **Spring Boot 4.2.0.** Os starters e os pacotes de teste mudaram em relação ao Boot 3: `spring-boot-starter-webmvc`, `spring-boot-starter-flyway`, e `@WebMvcTest` em `org.springframework.boot.webmvc.test.autoconfigure`. O JSON é do Jackson 3 (pacote `tools.jackson`).
- **`make test-back` roda em container.** Usa a imagem do Maven com a pasta do back montada, então não depende do JDK nem do Maven da máquina.
- **Compartimento vazio e já liberado aparece como livre**, sem tipo, mesmo que o banco ainda guarde o último tipo. Ver [projeto.md](projeto.md#compartimentos).
- **Mais dois códigos de erro**: `REQUISICAO_INVALIDA` e `ERRO_INTERNO`, para os casos que não são de negócio.
- **A resposta do ingrediente inclui `unidade`**, para o front não precisar derivá-la do tipo.
- **Enums mapeados como `VARCHAR`** de forma explícita (`@JdbcTypeCode`), e `Instant` como `DATETIME` em UTC, para o mesmo esquema validar no MySQL e no H2.

## Para a Etapa 2

- `Movimentacao` ainda não tem construtor público nem `Compartimento` e `Estoque` têm métodos de alteração: entram com o serviço de movimentação.
- `CodigoErro` recebe os quatro códigos das regras de armazenamento.
- A regra do dia já está implementada para leitura em `CompartimentoService.diaDaLiberacao`. O serviço de movimentação deve usar o mesmo critério; vale extrair para um ponto único.

## Fora desta etapa

Entrada e saída de estoque, consulta de histórico, documentação OpenAPI e collection do Postman.

## PR

- `test-armazenagem-back-java`: `feature/back-etapa-1` → `develop`
- `test-armazenagem-infra`: sem PR; as alterações vão direto em `develop`.

Na descrição, inclua como testar (`make up` e duas ou três chamadas de exemplo) e o resultado de `mvn test`.
