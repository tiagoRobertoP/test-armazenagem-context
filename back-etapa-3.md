# Back — Etapa 3: Histórico e fechamento

Repositório: `test-armazenagem-back-java` · Branch: `feature/back-etapa-3` · PR para: `develop`

Depende de: [Back 2](back-etapa-2.md).

## Objetivo

Permitir a consulta do histórico e deixar a API pronta para avaliação: documentada, com collection do Postman e com a cobertura de testes medida.

## Entregas

### 1. Consulta do histórico

`GET /api/v1/movimentacoes`

| Parâmetro | Tipo | Efeito |
|---|---|---|
| `compartimento` | `C1` a `C5` | movimentações daquele compartimento |
| `ingredienteId` | número | movimentações daquele ingrediente |
| `tipoIngrediente` | enum | `SECO`, `LIQUIDO` ou `REFRIGERADO` |
| `tipoOperacao` | enum | `ENTRADA` ou `SAIDA` |
| `responsavel` | texto | contém, sem diferenciar maiúsculas |
| `de`, `ate` | `AAAA-MM-DD` | intervalo de dias, inclusivo, no horário de São Paulo |
| `page`, `size`, `sort` | paginação | padrão: página 0, 20 itens, mais recentes primeiro |

- Todos os filtros são opcionais e combináveis.
- `size` tem limite máximo de 100.
- `de` posterior a `ate` retorna 400 (`DADOS_INVALIDOS`).
- A resposta é um objeto próprio de página (`conteudo`, `pagina`, `tamanho`, `totalElementos`, `totalPaginas`), não o `Page` do Spring serializado diretamente, cujo formato JSON não é estável entre versões.
- O histórico não tem `PUT` nem `DELETE`.

Implementação sugerida: `JpaSpecificationExecutor` com uma `Specification` por filtro.

### 2. Documentação da API

- springdoc-openapi, com Swagger UI em `/swagger-ui.html`.
- Cada endpoint com resumo, exemplos de requisição e as respostas de erro possíveis.
- Antes de adicionar, confirme que a versão do springdoc é compatível com a versão do Spring Boot fixada na Etapa 1.

### 3. Collection do Postman (direto em `develop` no repositório `test-armazenagem-infra`)

Arquivos em `test-armazenagem-infra/postman/`:

- `armazenagem.postman_collection.json`
- `armazenagem-local.postman_environment.json`, com a variável `baseUrl` (`http://localhost:8080/api/v1`)

Pastas da collection:

1. **Ingredientes** — cadastrar, listar, detalhar, alterar, excluir.
2. **Compartimentos** — listar e detalhar.
3. **Movimentações** — entrada, saída e consulta do histórico com filtros.
4. **Regras de negócio** — uma requisição para cada erro: tipo incompatível, capacidade excedida, estoque insuficiente, troca de tipo no mesmo dia, dados inválidos, não encontrado, ingrediente duplicado.

Cada requisição tem um teste que confere o status e, nos erros, o `codigo`. Os ids criados são guardados em variáveis da collection para que ela rode de ponta a ponta, na ordem, sobre um banco limpo (`make clean` e `make up`).

O cenário "outro tipo no dia seguinte" não é reproduzível pelo Postman, porque depende da virada do dia. Ele fica coberto pelos testes unitários com `Clock` fixo.

### 4. Qualidade

- JaCoCo no build, com relatório em `target/site/jacoco`. Meta: 80% de linhas no pacote `service`.
- Log de uma linha em nível INFO para cada movimentação aceita e em nível WARN para cada recusa por regra de negócio.
- Spring Boot Actuator apenas com `/actuator/health`, usado pelo healthcheck do Compose.

### 5. README do repositório

- O que é o projeto e link para esta documentação.
- Como rodar: com `make up` na pasta de infra, ou localmente com `make db` e `mvn spring-boot:run`.
- Como rodar os testes e onde ver a cobertura.
- Tabela resumida dos endpoints e link para o Swagger UI.
- As decisões de interpretação das regras, resumidas de [projeto.md](projeto.md#52-como-o-projeto-interpreta-os-pontos-em-aberto).

## Testes

- **Unitários do serviço de consulta**: sem filtros, cada filtro isolado, filtros combinados, intervalo de datas inválido, limite de `size`.
- **Integração com H2**: grava movimentações em dias e compartimentos diferentes e confere que cada filtro traz o conjunto esperado. Inclui uma movimentação às 23:30 de São Paulo para confirmar que ela pertence ao dia local, não ao dia UTC.
- **`@WebMvcTest`**: formato da página e conversão dos parâmetros.
- Rodar a collection do Postman inteira sobre um banco limpo, sem falhas.

## Critérios de aceite

- [ ] O histórico mostra data e hora, operação, quantidade, tipo de ingrediente e responsável de cada movimentação.
- [ ] Filtros e paginação funcionam isolados e combinados.
- [ ] O Swagger UI abre e descreve todos os endpoints.
- [ ] A collection roda de ponta a ponta sobre um banco limpo.
- [ ] `mvn verify` passa e a cobertura do pacote `service` é de pelo menos 80%.
- [ ] O README permite a alguém de fora subir e testar o projeto sem ajuda.

## PR

- `test-armazenagem-back-java`: `feature/back-etapa-3` → `develop`
- `test-armazenagem-infra`: sem PR; as alterações vão direto em `develop`.

Na descrição, inclua o percentual de cobertura e o resultado da execução da collection.
