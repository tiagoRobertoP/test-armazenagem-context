# Projeto Armazenagem — visão geral

## 1. O que é

Um sistema para gerenciar o estoque e o armazenamento de ingredientes de uma fábrica de alimentos. Ele permite cadastrar ingredientes, registrar entradas e saídas nos compartimentos do armazém e consultar o estoque e o histórico.

É um teste técnico com duas partes:

- **Back**: API RESTful em Java + Spring Boot, com MySQL.
- **Front**: aplicação Angular (TypeScript), servida por Nginx em container.

A infra local sobe com GNU Make e Docker Compose. Não há autenticação: o responsável por uma movimentação é um texto informado na requisição.

## 2. Repositórios

Todos ficam em `E:\REPOS_ESTUDOS\armazenagem` e pertencem à conta `tiagoRobertoP` no GitHub.

| Pasta | Papel |
|---|---|
| `test-armazenagem-back-java` | API Spring Boot |
| `test-armazenagem-front` | Aplicação Angular + imagem Nginx |
| `test-armazenagem-infra` | Makefile, Docker Compose, collection do Postman |
| `test-armazenagem-context` | Esta documentação |

## 3. Fluxo de trabalho

- A branch de trabalho é **`develop`** em todos os repositórios.
- Back e front são feitos em **3 etapas cada**. Cada etapa é uma branch própria e **uma PR para `develop`**, no repositório do back ou do front.
- Nome das branches: `feature/back-etapa-1`, `feature/front-etapa-2` e assim por diante.
- **`infra` e `context` não têm PR nem branch de etapa.** Tudo neles é commitado direto em `develop`.
- **As três etapas do front foram para `develop` sem PR**, por decisão de 29/11/2026: um commit por etapa, enviados direto.
- Uma PR só é aberta com os testes passando e os critérios de aceite da etapa atendidos.
- O `gh` (GitHub CLI) não está instalado na máquina; as PRs são abertas pela interface web do GitHub.

### Situação das branches em 29/11/2026

A branch `develop` existe nos quatro repositórios, local e no GitHub, criada a partir do commit inicial de `main`. A branch padrão no GitHub continua sendo `main`.

| Repositório | Commit inicial de `main` |
|---|---|
| `test-armazenagem-back-java` | README gerado pelo GitHub |
| `test-armazenagem-front` | README gerado pelo GitHub |
| `test-armazenagem-infra` | README provisório |
| `test-armazenagem-context` | esta documentação |

## 4. Stack

| Camada | Escolha | Observação |
|---|---|---|
| Linguagem do back | Java 21 | já instalado (21.0.10) |
| Framework | Spring Boot 4.2.0 | versão indicada pelo Spring Initializr em 29/11/2026; usa Jackson 3 e Hibernate 7 |
| Build | Maven 3.9 | com Maven Wrapper no repositório |
| Banco | MySQL 8.4 | em container |
| Migrações | Flyway | cria o esquema e os 5 compartimentos |
| Testes do back | JUnit 5, Mockito, AssertJ | H2 em modo MySQL nos testes de integração |
| Front | Angular 22.3 | o `latest` em 29/11/2026; usa TypeScript 6 e roda sem zone.js; ver nota abaixo |
| UI | Angular Material 22.3 | tema próprio, minimalista; ícones servidos pela aplicação (pacote `material-icons`), sem CDN |
| Testes do front | Vitest 5 com jsdom | o executor padrão do CLI; lint com `angular-eslint` |
| Servidor do front | Nginx em container | também faz proxy de `/api` para o back |
| Infra local | GNU Make + Docker Compose | Docker 29, Make 3.81 |
| Testes manuais da API | Postman | collection no repositório de infra |

**Nota sobre o Angular.** O CLI global instalado é o 18.2.19, que não suporta o Node 24 da máquina. O projeto foi criado com `npx @angular/cli@latest new` e traz o próprio CLI: use `npx ng` ou os scripts do `package.json`, nunca o CLI global. O npm não é afetado pelo problema de certificado descrito abaixo para o Maven.

**Visual do front.** Tema minimalista: fundo neutro, superfícies planas com borda fina e três cores primárias desaturadas, uma por família de ação. Azul para criar, confirmar e entrada; amarelo para editar e avisos; vermelho para excluir, saída e erros. Os tipos de ingrediente não usam essas cores: são identificados por ícone, nome por extenso e um tom neutro (areia, ardósia, gelo). A paleta fica em `src/styles.scss` do front.

**Nota sobre o Make.** A versão instalada é a 3.81 do GnuWin32, antiga e rodando no Windows com o `cmd.exe`. As receitas do Makefile devem conter apenas chamadas simples a `docker compose`, sem recursos de bash nem `.ONESHELL`, e os textos exibidos não levam acentos.

**Nota sobre o Maven nesta máquina.** O Norton inspeciona as conexões HTTPS e o Java não confia no certificado que ele apresenta, então o Maven falha ao baixar dependências (`PKIX path building failed`). A solução é fazer o Maven usar os certificados do Windows:

```
set MAVEN_OPTS=-Djavax.net.ssl.trustStoreType=Windows-ROOT -Djavax.net.ssl.trustStore=NUL
```

Os builds dentro do Docker não são afetados.

## 5. Regras de negócio

### 5.1 O que o enunciado define

1. O armazém tem **5 compartimentos**, chamados **C1, C2, C3, C4 e C5**.
2. Um compartimento armazena **um tipo de ingrediente por vez**.
3. A capacidade máxima depende do tipo armazenado:

   | Tipo | Capacidade | Unidade |
   |---|---|---|
   | `SECO` | 600 | kg |
   | `LIQUIDO` | 500 | L |
   | `REFRIGERADO` | 400 | kg |

4. Uma entrada só é aceita se houver espaço suficiente no compartimento.
5. Um compartimento que armazenou um tipo hoje só pode armazenar outro tipo amanhã.
6. Toda entrada e toda saída gera um registro de histórico com data e hora, tipo de operação (`ENTRADA` ou `SAIDA`), quantidade, tipo de ingrediente e responsável.
7. Não existe entrada ou saída sem histórico.
8. Violação de tipo ou de capacidade retorna **400 Bad Request** com mensagem clara.

### 5.2 Como o projeto interpreta os pontos em aberto

O enunciado deixa algumas decisões implícitas. Estas são as adotadas; se alguma estiver errada, corrija aqui antes de implementar a Etapa 2 do back.

- **Vários ingredientes do mesmo tipo podem dividir um compartimento.** Farinha e açúcar, ambos secos, cabem juntos em C1. A ocupação do compartimento é a soma dos saldos, e o saldo é controlado por ingrediente dentro de cada compartimento.
- **O tipo do compartimento é definido pelo que está nele.** Um compartimento nunca usado não tem tipo e aceita qualquer um.
- **Quando o compartimento esvazia, ele continua com o tipo até o fim do dia.** É assim que a regra 5 é aplicada: a troca de tipo exige saldo zero *e* que a última movimentação do compartimento tenha sido em um dia anterior.
- **"Dia" é o dia civil em `America/Sao_Paulo`.** Datas e horas são gravadas em UTC; a zona usada na regra é configurável.
- **Saída sem saldo suficiente do ingrediente naquele compartimento também retorna 400.**
- **O histórico é imutável.** Não há edição nem exclusão de movimentações.
- **A quantidade é decimal, maior que zero, com até 3 casas.** A unidade vem do tipo do ingrediente.
- **O nome do ingrediente é único sem diferenciar maiúsculas nem acentos.** "Açúcar", "AÇÚCAR" e "acucar" são o mesmo nome. A parte dos acentos vem da colação padrão do MySQL (`utf8mb4_0900_ai_ci`).

### 5.3 Validação de uma entrada

Para a entrada de um ingrediente de tipo `T` no compartimento `C`, na data de hoje:

1. Se `C` tem saldo e o tipo dele é diferente de `T`: recusa (`TIPO_INCOMPATIVEL`).
2. Se `C` está vazio, já teve um tipo diferente de `T` e a última movimentação dele foi hoje: recusa (`TROCA_DE_TIPO_NO_MESMO_DIA`).
3. Se o saldo de `C` mais a quantidade passa da capacidade de `T`: recusa (`CAPACIDADE_EXCEDIDA`).
4. Caso contrário: soma ao saldo do ingrediente, define o tipo de `C` como `T`, atualiza a data da última movimentação e grava o histórico. Tudo na mesma transação.

### 5.4 Validação de uma saída

1. Se o saldo do ingrediente em `C` é menor que a quantidade: recusa (`ESTOQUE_INSUFICIENTE`).
2. Caso contrário: subtrai do saldo, atualiza a data da última movimentação e grava o histórico, na mesma transação. O tipo de `C` é mantido mesmo que o saldo chegue a zero.

## 6. Modelo de dados

```
ingrediente                compartimento
-----------                -------------
id                         id
nome (único)               codigo (único: C1..C5)
tipo                       tipo_atual (nulo se nunca usado)
criado_em                  ultima_movimentacao_em (nulo se nunca usado)
atualizado_em

estoque                              movimentacao
-------                              ------------
id                                   id
compartimento_id  ─► compartimento   data_hora
ingrediente_id    ─► ingrediente     tipo_operacao (ENTRADA | SAIDA)
quantidade                           quantidade
único (compartimento, ingrediente)   tipo_ingrediente (cópia do momento)
                                     unidade (KG | L)
                                     responsavel
                                     compartimento_id ─► compartimento
                                     ingrediente_id   ─► ingrediente
```

- `movimentacao.tipo_ingrediente` é gravado como cópia para que o histórico não mude se o ingrediente for editado.
- `compartimento.tipo_atual` e `ultima_movimentacao_em` são atualizados na mesma transação da movimentação. Eles evitam consultar o histórico para aplicar a regra do dia.
- Quantidades usam `DECIMAL(10,3)` no banco e `BigDecimal` no Java.

## 7. Contrato da API

Base: `/api/v1`. Corpo em JSON. Enums sem acento (`SAIDA`, `LIQUIDO`).

### Ingredientes

| Método | Caminho | Descrição | Sucesso |
|---|---|---|---|
| `POST` | `/ingredientes` | Cadastra. Corpo: `nome`, `tipo` | 201 |
| `GET` | `/ingredientes` | Lista. Filtros opcionais: `nome`, `tipo` | 200 |
| `GET` | `/ingredientes/{id}` | Detalha | 200 |
| `PUT` | `/ingredientes/{id}` | Altera. O tipo só muda se o ingrediente não tiver movimentações | 200 |
| `DELETE` | `/ingredientes/{id}` | Exclui. Só se não tiver movimentações | 204 |

Exemplo de ingrediente. `unidade` é derivada do tipo; as datas vêm em UTC:

```json
{
  "id": 1,
  "nome": "Farinha de trigo",
  "tipo": "SECO",
  "unidade": "KG",
  "criadoEm": "2026-11-29T13:29:07.132476Z",
  "atualizadoEm": "2026-11-29T13:29:07.132476Z"
}
```

### Compartimentos

| Método | Caminho | Descrição | Sucesso |
|---|---|---|---|
| `GET` | `/compartimentos` | Lista os 5, com ocupação | 200 |
| `GET` | `/compartimentos/{codigo}` | Detalha um, com o saldo por ingrediente | 200 |

Exemplo de compartimento:

```json
{
  "codigo": "C1",
  "tipoAtual": "SECO",
  "unidade": "KG",
  "capacidadeMaxima": 600.000,
  "quantidadeOcupada": 250.000,
  "quantidadeDisponivel": 350.000,
  "vazio": false,
  "trocaDeTipoLiberadaEm": null,
  "itens": [
    { "ingredienteId": 1, "nome": "Farinha de trigo", "quantidade": 250.000 }
  ]
}
```

Um compartimento está **livre** quando nunca foi usado ou quando está vazio e a última movimentação foi em um dia anterior. Nesse caso `tipoAtual`, `unidade`, `capacidadeMaxima` e `quantidadeDisponivel` vêm nulos, porque a capacidade só é conhecida quando há um tipo.

Um compartimento esvaziado hoje não está livre: continua com `tipoAtual` preenchido, e `trocaDeTipoLiberadaEm` traz o dia a partir do qual ele aceita outro tipo.

O código na URL não diferencia maiúsculas: `/compartimentos/c1` funciona.

### Movimentações

| Método | Caminho | Descrição | Sucesso |
|---|---|---|---|
| `POST` | `/movimentacoes` | Registra entrada ou saída | 201 |
| `GET` | `/movimentacoes` | Histórico paginado | 200 |

Corpo do `POST`:

```json
{
  "tipoOperacao": "ENTRADA",
  "compartimento": "C1",
  "ingredienteId": 1,
  "quantidade": 250.000,
  "responsavel": "Maria Silva"
}
```

A quantidade deve ser maior que zero, com até 7 dígitos inteiros e 3 casas decimais. O código do compartimento não diferencia maiúsculas.

Resposta do `POST` (e, na Etapa 3, cada item do histórico). `tipoIngrediente` e `unidade` são os do momento da movimentação:

```json
{
  "id": 1,
  "dataHora": "2026-11-29T13:51:36.349780Z",
  "tipoOperacao": "ENTRADA",
  "quantidade": 250.500,
  "unidade": "KG",
  "tipoIngrediente": "SECO",
  "responsavel": "Maria Silva",
  "compartimento": "C1",
  "ingrediente": { "id": 1, "nome": "Farinha de trigo" }
}
```

Parâmetros do `GET`, todos opcionais e combináveis:

| Parâmetro | Efeito |
|---|---|
| `compartimento` | código, de C1 a C5; não diferencia maiúsculas |
| `ingredienteId` | id do ingrediente |
| `tipoIngrediente` | `SECO`, `LIQUIDO` ou `REFRIGERADO`, como era no momento da movimentação |
| `tipoOperacao` | `ENTRADA` ou `SAIDA` |
| `responsavel` | trecho do nome, sem diferenciar maiúsculas |
| `de`, `ate` | dias no formato `AAAA-MM-DD`, inclusive, contados no horário de São Paulo |
| `page` | número da página, começando em 0; padrão 0 |
| `size` | itens por página; padrão 20; acima de 100 é reduzido a 100 |
| `sort` | `campo,direcao`, com campo `dataHora`, `quantidade` ou `responsavel` e direção `asc` ou `desc`; o padrão é `dataHora,desc` |

Um filtro por compartimento ou ingrediente que não existe devolve uma página vazia, não 404. `de` posterior a `ate`, `page` negativa, `size` menor que 1 e `sort` desconhecido retornam 400 (`DADOS_INVALIDOS`).

Resposta do `GET`. Cada item de `conteudo` tem o mesmo formato da resposta do `POST`:

```json
{
  "conteudo": [ { "id": 3, "dataHora": "2026-11-29T14:14:11.746Z", "tipoOperacao": "SAIDA", "...": "..." } ],
  "pagina": 0,
  "tamanho": 20,
  "totalElementos": 3,
  "totalPaginas": 1
}
```

### Documentação e saúde

| Caminho | O que é |
|---|---|
| `/swagger-ui.html` | documentação interativa (Swagger UI) |
| `/v3/api-docs` | especificação OpenAPI em JSON |
| `/actuator/health` | verificação de saúde, usada pelo healthcheck do Compose; é o único endpoint do Actuator exposto |

### Erros

Formato `ProblemDetail` do Spring (RFC 9457), com um campo extra `codigo` para o front identificar o caso:

```json
{
  "type": "about:blank",
  "title": "Bad Request",
  "status": 400,
  "detail": "O compartimento C1 comporta 600 kg de ingredientes secos e tem 350 kg livres; a entrada de 400 kg não cabe.",
  "instance": "/api/v1/movimentacoes",
  "codigo": "CAPACIDADE_EXCEDIDA"
}
```

| Situação | Status | `codigo` |
|---|---|---|
| Campo inválido ou ausente | 400 | `DADOS_INVALIDOS` (com a lista de campos) |
| Tipo diferente do que está no compartimento | 400 | `TIPO_INCOMPATIVEL` |
| Troca de tipo no mesmo dia | 400 | `TROCA_DE_TIPO_NO_MESMO_DIA` |
| Entrada maior que o espaço livre | 400 | `CAPACIDADE_EXCEDIDA` |
| Saída maior que o saldo | 400 | `ESTOQUE_INSUFICIENTE` |
| Ingrediente ou compartimento inexistente | 404 | `NAO_ENCONTRADO` |
| Nome de ingrediente já cadastrado | 409 | `INGREDIENTE_DUPLICADO` |
| Alterar tipo ou excluir ingrediente com movimentações | 409 | `INGREDIENTE_EM_USO` |
| Caminho que não é um endpoint | 404 | `NAO_ENCONTRADO` |
| Outro erro de protocolo (método não permitido, tipo de mídia) | 405, 415 etc. | `REQUISICAO_INVALIDA` |
| Falha inesperada no servidor | 500 | `ERRO_INTERNO` (mensagem genérica; o detalhe fica no log) |

Em `DADOS_INVALIDOS` por validação de campos, a resposta traz também a lista `campos`:

```json
"campos": [
  { "campo": "nome", "mensagem": "O nome é obrigatório." },
  { "campo": "tipo", "mensagem": "O tipo é obrigatório." }
]
```

## 8. Infra local

O repositório `test-armazenagem-infra` concentra o que é preciso para subir tudo:

```
test-armazenagem-infra/
├── Makefile
├── docker-compose.yml
├── .env.example
├── postman/
│   ├── armazenagem.postman_collection.json
│   └── armazenagem-local.postman_environment.json
└── README.md
```

O Compose constrói as imagens a partir das pastas vizinhas (`../test-armazenagem-back-java` e `../test-armazenagem-front`). Cada aplicação mantém o próprio `Dockerfile`.

| Serviço | Imagem | Porta local |
|---|---|---|
| `mysql` | `mysql:8.4` | 3306 |
| `back` | build do repositório do back | 8080 |
| `front` | build do repositório do front (Nginx) | 8081 |

As portas e as credenciais do banco têm valor padrão no Compose, então o projeto sobe sem configuração. Para mudá-las, copie `.env.example` para `.env`. O `.env` não é versionado.

Alvos do Makefile:

| Alvo | O que faz |
|---|---|
| `make help` | Lista os alvos |
| `make up` | Constrói, sobe tudo em segundo plano e espera os serviços ficarem prontos |
| `make down` | Para e remove os containers |
| `make build` | Reconstrói as imagens |
| `make logs` | Acompanha os logs |
| `make ps` | Mostra o estado dos serviços |
| `make db` | Sobe apenas o MySQL, para rodar back e front fora do Docker |
| `make clean` | Derruba tudo e apaga os volumes (dados do banco e cache do Maven) |
| `make test-back` | Roda os testes do back em um container Maven, sem depender do JDK local |
| `make test-api` | Roda a collection do Postman contra a API, com o Newman em container; exige banco limpo |
| `make test-front` | Roda os testes do front em um container Node, sem depender do Node local |

O front acessa a API sempre por caminho relativo (`/api/v1`). No container, o Nginx encaminha `/api` para o serviço `back`; em desenvolvimento, o `ng serve` faz o mesmo com `proxy.conf.json`. Com isso não é preciso configurar CORS.

## 9. O que cada etapa entrega

| Etapa | Entrega | Mexe na infra? |
|---|---|---|
| [Back 1](back-etapa-1.md) | Projeto, banco, compartimentos C1–C5, CRUD de ingredientes, tratamento de erros | Sim: Compose com MySQL e back, Makefile |
| [Back 2](back-etapa-2.md) | Entrada e saída com todas as regras e histórico obrigatório | Não |
| [Back 3](back-etapa-3.md) | Consulta do histórico, documentação OpenAPI, cobertura de testes | Sim: collection do Postman |
| [Front 1](front-etapa-1.md) | Projeto Angular, layout, tela de ingredientes, container Nginx | Sim: serviço `front` no Compose |
| [Front 2](front-etapa-2.md) | Painel dos compartimentos, formulários de entrada e saída | Não |
| [Front 3](front-etapa-3.md) | Tela de histórico, acabamento, testes, README | Não |

## 10. Fora do escopo

- Autenticação e perfis de usuário.
- Cadastro, edição ou exclusão de compartimentos: são sempre os 5 criados pela migração.
- Transferência entre compartimentos em uma única operação: faz-se uma saída e uma entrada.
- Deploy fora da máquina local e pipeline de CI.
