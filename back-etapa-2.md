# Back — Etapa 2: Movimentações e regras de armazenamento

Repositório: `test-armazenagem-back-java` · Branch: `feature/back-etapa-2` · PR para: `develop`

Leia antes: [projeto.md](projeto.md), seção 5. Depende de: [Back 1](back-etapa-1.md).

## Objetivo

Registrar entradas e saídas respeitando todas as regras do armazém, com o histórico gravado obrigatoriamente na mesma operação. Esta é a etapa central do teste.

## Entregas

### 1. Endpoint

`POST /api/v1/movimentacoes`

```json
{
  "tipoOperacao": "ENTRADA",
  "compartimento": "C1",
  "ingredienteId": 1,
  "quantidade": 250.000,
  "responsavel": "Maria Silva"
}
```

Validação dos campos: todos obrigatórios; `quantidade` maior que zero, com até 3 casas decimais; `responsavel` com até 100 caracteres e não vazio; `compartimento` é o código (`C1` a `C5`).

Resposta `201 Created` com a movimentação gravada: `id`, `dataHora`, `tipoOperacao`, `quantidade`, `unidade`, `tipoIngrediente`, `responsavel`, `compartimento` e o ingrediente (`id` e `nome`).

### 2. Serviço de movimentação

Um único `MovimentacaoService`, com um método `@Transactional`, é o **único ponto do sistema que altera o estoque**. Ele executa, nesta ordem:

1. Carrega o compartimento **com bloqueio de escrita** (`PESSIMISTIC_WRITE`) e o ingrediente. Se algum não existir, 404.
2. Aplica as validações da entrada ou da saída, descritas em [projeto.md](projeto.md#53-validação-de-uma-entrada).
3. Atualiza o saldo em `estoque`. Cria a linha se for a primeira entrada do ingrediente naquele compartimento.
4. Atualiza `tipo_atual` e `ultima_movimentacao_em` do compartimento.
5. Grava a `Movimentacao`, copiando o tipo e a unidade do ingrediente.

O bloqueio no passo 1 impede que duas entradas simultâneas, cada uma cabendo sozinha, ultrapassem a capacidade juntas.

Como estoque e histórico são gravados na mesma transação, uma falha ao gravar o histórico desfaz a alteração do saldo. É isso que garante a regra "não existe movimentação sem histórico".

### 3. Regra do dia

- A data e a hora vêm de um `Clock` injetado como bean. Nenhuma classe chama `LocalDate.now()` ou `Instant.now()` sem ele. Isso permite testar "hoje" e "amanhã" sem esperar.
- A comparação de dias usa a zona da propriedade `armazem.zona`, com padrão `America/Sao_Paulo`.
- Quando o compartimento esvazia, `tipo_atual` é mantido. Uma entrada de outro tipo só é aceita se `ultima_movimentacao_em` cair em um dia anterior ao de hoje.

### 4. Erros de negócio

Todos retornam 400, com `codigo` e uma mensagem que diz o que aconteceu e os números envolvidos:

| `codigo` | Exemplo de mensagem |
|---|---|
| `TIPO_INCOMPATIVEL` | O compartimento C1 está armazenando ingredientes secos e não pode receber um ingrediente líquido. |
| `TROCA_DE_TIPO_NO_MESMO_DIA` | O compartimento C1 armazenou ingredientes secos hoje e só pode receber outro tipo a partir de 30/11/2026. |
| `CAPACIDADE_EXCEDIDA` | O compartimento C1 comporta 600 kg de ingredientes secos e tem 350 kg livres; a entrada de 400 kg não cabe. |
| `ESTOQUE_INSUFICIENTE` | O compartimento C1 tem 100 kg de Farinha de trigo; não é possível retirar 150 kg. |
| `ESTOQUE_INSUFICIENTE` (sem saldo algum) | O compartimento C1 não tem Açúcar em estoque; não é possível retirar 10 kg. |

### 5. Compartimentos com dados reais

`GET /api/v1/compartimentos` e `GET /api/v1/compartimentos/{codigo}` passam a refletir o estoque: tipo, ocupação, espaço disponível, itens e a data em `trocaDeTipoLiberadaEm` quando o compartimento está vazio e ainda preso ao tipo do dia.

## Testes

Os testes unitários do `MovimentacaoService` são a principal evidência desta etapa. Use Mockito para os repositórios e um `Clock` fixo. Um teste por linha:

**Entrada**

- em compartimento nunca usado: aceita e define o tipo;
- do mesmo tipo, com espaço: aceita e soma ao saldo;
- de um segundo ingrediente do mesmo tipo: aceita e cria nova linha de estoque;
- que ocupa exatamente a capacidade: aceita;
- que passa da capacidade por qualquer valor: recusa com `CAPACIDADE_EXCEDIDA`;
- a capacidade aplicada é a do tipo: 600 para seco, 500 para líquido, 400 para refrigerado;
- de tipo diferente com o compartimento ocupado: recusa com `TIPO_INCOMPATIVEL`;
- de tipo diferente com o compartimento esvaziado hoje: recusa com `TROCA_DE_TIPO_NO_MESMO_DIA`;
- de tipo diferente com o compartimento esvaziado ontem: aceita e troca o tipo;
- do mesmo tipo com o compartimento esvaziado hoje: aceita.

**Saída**

- parcial: aceita e subtrai;
- total: aceita, zera o saldo e mantém o tipo do compartimento;
- maior que o saldo do ingrediente: recusa com `ESTOQUE_INSUFICIENTE`;
- de ingrediente que não está no compartimento: recusa com `ESTOQUE_INSUFICIENTE`.

**Histórico**

- toda operação aceita grava exatamente uma `Movimentacao`, com data e hora do `Clock`, operação, quantidade, tipo do ingrediente e responsável;
- nenhuma operação recusada grava movimentação nem altera saldo;
- compartimento ou ingrediente inexistente: 404, sem gravar nada.

**Limite do dia**

- uma saída às 23:59 e uma entrada de outro tipo às 00:01 do dia seguinte, no horário de São Paulo: aceita.

**Outros níveis**

- `@WebMvcTest` do controller: 201 no sucesso, 400 com campos inválidos, repasse do `codigo` nos erros de negócio.
- Um teste de integração com H2 que força uma falha ao gravar a movimentação e confirma que o saldo não mudou.

## Critérios de aceite

Conferidos em 29/11/2026, pelos testes e por chamadas à API com os containers no ar (MySQL):

- [x] Entrada e saída válidas retornam 201 e aparecem em `GET /api/v1/compartimentos`.
- [x] Cada uma das quatro violações retorna 400 com o `codigo` e a mensagem correspondentes.
- [x] Depois de esvaziar um compartimento, uma entrada de outro tipo no mesmo dia é recusada.
- [x] Não há caminho no código que altere `estoque` fora do `MovimentacaoService`.
- [x] Todos os testes listados acima existem e passam com `mvn test`: 116 testes no total.

## Onde está cada regra e o teste que a cobre

Os testes unitários ficam em `MovimentacaoServiceTest`, agrupados em `Entrada`, `Saida`, `Historico` e `ViradaDoDia`.

| Regra | Código | Teste |
|---|---|---|
| Um tipo por compartimento | `MovimentacaoService.validarTipo` | `Entrada.deTipoDiferenteComOCompartimentoOcupadoRecusa` |
| Capacidade por tipo (600, 500, 400) | `MovimentacaoService.validarCapacidade`, `TipoIngrediente` | `Entrada.aCapacidadeEADoTipoDoIngrediente`, `quePassaDaCapacidadePorUmGramaRecusa`, `queOcupaExatamenteACapacidadeAceita` |
| A capacidade soma todos os ingredientes | `EstoqueRepository.somarQuantidadePorCompartimento` | `Entrada.aCapacidadeContaTodosOsIngredientesDoCompartimento` |
| Outro tipo só no dia seguinte | `Compartimento.diaDaLiberacao` | `Entrada.deTipoDiferenteComOCompartimentoEsvaziadoHojeRecusa`, `...EsvaziadoOntemAceitaETrocaOTipo`, grupo `ViradaDoDia` |
| Saída limitada ao saldo | `MovimentacaoService.darSaida` | `Saida.maiorQueOSaldoDoIngredienteRecusa`, `deIngredienteQueNaoEstaNoCompartimentoRecusa` |
| Histórico com data e hora, operação, quantidade, tipo e responsável | `Movimentacao`, `MovimentacaoService.registrar` | `Historico.entradaAceitaGravaUmaMovimentacaoComTodosOsDados`, `saidaAceita...` |
| Operação recusada não grava nada | exceção antes de qualquer gravação | verificação `nadaFoiGravado` em todos os testes de recusa |
| Sem histórico, sem movimentação | `@Transactional` em `registrar` | `MovimentacaoIntegrationTest.seOHistoricoNaoPuderSerGravadoOEstoqueNaoMuda` |
| Entradas simultâneas não passam da capacidade | `CompartimentoRepository.findByCodigoParaAtualizacao` | `MovimentacaoIntegrationTest.entradasSimultaneasNaoUltrapassamACapacidade` |

## O que saiu diferente do planejado

- **A regra do dia fica na entidade**, em `Compartimento.diaDaLiberacao`, usada tanto pela consulta dos compartimentos quanto pela validação da entrada. Não há segunda implementação.
- **`RelogioDoArmazem`** junta o `Clock` com a zona do armazém. Os três serviços o usam; nenhum lê o relógio direto.
- **A falha do histórico é provocada sem simulação.** O teste chama o serviço com um responsável de 150 caracteres, que a API rejeitaria mas a coluna não comporta: o banco recusa a gravação do histórico e a transação desfaz o saldo.
- **Os testes de integração usam um relógio ajustável** (`RelogioAjustavel`), o que permitiu testar a virada do dia de ponta a ponta: esvazia, é recusado às 23:59, é aceito às 00:01.
- **Teste de concorrência a mais**: 10 entradas simultâneas de 100 kg em um compartimento de 600 kg resultam em 6 aceitas e 4 recusadas. Conferido também no MySQL com requisições paralelas.
- **`ESTOQUE_INSUFICIENTE` tem duas mensagens**, uma para saldo menor que o pedido e outra para ingrediente sem saldo no compartimento.

## Para a Etapa 3

- `MovimentacaoResponse` já tem o formato do item do histórico; a consulta só precisa da paginação e dos filtros.
- Os logs de movimentação aceita e recusada ficaram para a Etapa 3, como planejado.
- O aviso do Mockito sobre "self-attaching" aparece nos testes. Não afeta o Java 21; a correção é configurar o agente no `maven-surefire-plugin`.

## Fora desta etapa

Consulta do histórico (`GET /api/v1/movimentacoes`), documentação OpenAPI e collection do Postman.

## PR

`test-armazenagem-back-java`: `feature/back-etapa-2` → `develop`

Na descrição, liste as regras implementadas e aponte o teste que cobre cada uma.
