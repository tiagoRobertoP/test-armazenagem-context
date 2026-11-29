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
4. **Regras de negócio** — uma requisição para cada erro: tipo incompatível, capacidade excedida nos três tipos, estoque insuficiente, troca de tipo no mesmo dia, dados inválidos, não encontrado, ingrediente duplicado.
5. **Endpoints Esperados** — acrescentada depois da etapa. Reúne só o que o enunciado pede, uma requisição por item, citando o trecho atendido. É independente das outras pastas e pode ser repetida sobre um banco já usado.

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

Conferidos em 29/11/2026, pelos testes e com os containers no ar (MySQL):

- [x] O histórico mostra data e hora, operação, quantidade, tipo de ingrediente e responsável de cada movimentação.
- [x] Filtros e paginação funcionam isolados e combinados.
- [x] O Swagger UI abre e descreve todos os endpoints.
- [x] A collection roda de ponta a ponta sobre um banco limpo: 33 requisições, 33 verificações, nenhuma falha. Depois da etapa ela passou a ter 48 requisições, com a pasta 5 e três casos a mais; a execução completa continua sem falhas.
- [x] `mvn verify` passa, com 168 testes, e a cobertura do pacote `service` é de 100% das linhas.
- [x] O README descreve como subir, testar e usar a API. Falta a leitura por alguém de fora para confirmar que basta.

## O que saiu diferente do planejado

- **springdoc 3.2.1.** É a linha 3.x que acompanha o Spring Boot 4. Um teste de integração consulta `/v3/api-docs` e falha se uma atualização futura quebrar a compatibilidade.
- **Os filtros são testados contra o banco, não no teste unitário.** Com repositório simulado não dá para conferir o efeito de um filtro. `HistoricoServiceTest` cobre paginação, ordenação e validação; `HistoricoIntegrationTest` cobre cada filtro isolado e combinado.
- **`sort` aceita só três campos**: `dataHora`, `quantidade` e `responsavel`. Qualquer outro retorna 400, em vez de expor nomes internos ou falhar com 500.
- **`size` acima de 100 é reduzido a 100**, sem erro. A resposta informa o tamanho usado.
- **`make test-api`** roda a collection com o Newman em container. Não estava previsto e dispensa instalar o Postman para conferir a API.
- **`make up` espera a API ficar pronta**, usando o healthcheck novo do back.
- **O aviso de "self-attaching" do Mockito foi resolvido**, carregando o Mockito como agente no `maven-surefire-plugin`.
- **O log de recusa fica no tratador de erros**, que é por onde todas passam. "Não encontrado" sai em nível de depuração, não de aviso.

## Para o front

- O contrato completo está em [projeto.md](projeto.md#7-contrato-da-api). O Swagger UI em `http://localhost:8080/swagger-ui.html` permite experimentar cada endpoint.
- O serviço `front` no Compose pode depender do `back` com `condition: service_healthy`.
- Para ter dados de exemplo ao desenvolver as telas: `make clean`, `make up` e `make test-api` deixam 3 ingredientes e 5 movimentações no banco.

## PR

- `test-armazenagem-back-java`: `feature/back-etapa-3` → `develop`
- `test-armazenagem-infra`: sem PR; as alterações vão direto em `develop`.

Na descrição, inclua o percentual de cobertura e o resultado da execução da collection.
