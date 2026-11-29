# Front — Etapa 2: Armazém e movimentações

Repositório: `test-armazenagem-front` · Branch: `feature/front-etapa-2` · PR para: `develop`

Leia antes: [projeto.md](projeto.md), seção 5. Depende de: [Front 1](front-etapa-1.md) e [Back 2](back-etapa-2.md).

## Objetivo

Mostrar a situação dos 5 compartimentos e permitir registrar entradas e saídas pelo navegador, com as recusas da API explicadas ao usuário.

## Entregas

### 1. Acesso à API

- Modelos `Compartimento`, `ItemEstoque`, `Movimentacao`, `TipoOperacao` e `NovaMovimentacao`.
- `CompartimentoService`: listar e detalhar.
- `MovimentacaoService`: registrar.

### 2. Painel do armazém

Passa a ser a rota inicial da aplicação. Mostra um cartão para cada compartimento, de C1 a C5, sempre nessa ordem.

Cada cartão mostra:

- o código do compartimento;
- o tipo atual, com uma cor e um ícone por tipo, ou "Livre" se nunca foi usado;
- uma barra de ocupação com os números: "250 de 600 kg";
- o espaço disponível;
- a lista de ingredientes com o saldo de cada um;
- quando está vazio mas ainda preso ao tipo do dia: "Vazio — aceita outro tipo a partir de 30/11/2026", usando `trocaDeTipoLiberadaEm`;
- os botões **Entrada** e **Saída**. Saída fica desabilitado se o compartimento está vazio.

A cor nunca é o único indicador do tipo: o nome aparece sempre por extenso.

O painel tem um botão de atualizar e é recarregado depois de cada movimentação registrada.

### 3. Formulário de entrada

Abre em um diálogo, a partir do cartão, com o compartimento já definido.

- **Ingrediente**: lista com busca. Se o compartimento tem um tipo e não pode trocar hoje, a lista mostra só os ingredientes daquele tipo.
- **Quantidade**: número maior que zero, com até 3 casas decimais, aceitando vírgula como separador. A unidade aparece ao lado e muda conforme o ingrediente escolhido.
- **Responsável**: texto obrigatório. O último nome usado é lembrado no navegador (`localStorage`) e vem preenchido.
- Abaixo da quantidade, o espaço livre do compartimento para o tipo escolhido.

O formulário avisa quando a quantidade passa do espaço livre, mas quem decide é a API: a validação do front é uma ajuda, não a regra.

### 4. Formulário de saída

Mesmo diálogo, com estas diferenças:

- **Ingrediente**: só os que têm saldo naquele compartimento, com o saldo ao lado.
- Um atalho "retirar tudo" preenche a quantidade com o saldo.

### 5. Erros de negócio

A mensagem exibida é o `detail` enviado pela API, sem reescrita. O `codigo` define onde ela aparece:

| `codigo` | Onde aparece |
|---|---|
| `CAPACIDADE_EXCEDIDA`, `ESTOQUE_INSUFICIENTE` | no campo quantidade |
| `TIPO_INCOMPATIVEL`, `TROCA_DE_TIPO_NO_MESMO_DIA` | no campo ingrediente |
| `DADOS_INVALIDOS` | nos campos indicados |
| qualquer outro | em um alerta no topo do diálogo |

Em caso de erro, o diálogo continua aberto e mantém o que foi digitado. Em caso de sucesso, fecha, mostra uma confirmação e atualiza o painel.

O botão de confirmar fica desabilitado enquanto a requisição está em andamento, para evitar movimentação duplicada por clique duplo.

## Testes

- Serviços: caminhos, verbos e corpo enviado.
- Cartão do compartimento: os estados livre, ocupado, cheio e vazio preso ao tipo do dia; botão de saída desabilitado quando vazio.
- Formulário de entrada: validação dos campos, filtro de ingredientes por tipo, aviso de espaço insuficiente.
- Formulário de saída: lista apenas ingredientes com saldo; "retirar tudo" preenche o valor certo.
- Erros: cada `codigo` leva a mensagem ao lugar indicado na tabela; o diálogo continua aberto.
- Sucesso: o painel é recarregado.
- Conversão da quantidade: "12,5" é enviado como `12.5`.

## Critérios de aceite

Conferidos em 29/11/2026, pelos testes e pelo navegador, com os containers no ar:

- [x] O painel mostra os 5 compartimentos com ocupação e itens corretos.
- [x] É possível registrar entrada e saída, e o painel reflete a mudança sem recarregar a página.
- [x] Cada uma das quatro recusas de negócio da API aparece para o usuário com a mensagem recebida.
- [x] Um compartimento esvaziado hoje mostra a data em que aceita outro tipo.
- [x] Clique duplo em confirmar gera uma única movimentação, conferido pelo total do histórico na API.
- [x] `ng test` (73 testes até esta etapa), `ng build` e `ng lint` passam.

## O que saiu diferente do planejado

- **`TIPO_INCOMPATIVEL` e `TROCA_DE_TIPO_NO_MESMO_DIA` só chegam à API com o painel desatualizado.** Como o formulário de entrada lista só os ingredientes do tipo do compartimento, o usuário não consegue escolher um tipo errado. As duas recusas foram conferidas abrindo o formulário em um navegador e mudando o compartimento por fora antes de enviar.
- **O botão Entrada continua habilitado em compartimento cheio.** O cartão avisa "Cheio", mas quem recusa é a API, como manda a seção 3.
- **A capacidade por tipo (600, 500, 400) está repetida no front**, só para mostrar o espaço livre de um compartimento livre, cuja capacidade a API devolve nula. Não é usada para bloquear nada.
- **Depois de uma recusa da API em um campo, é preciso alterar aquele campo para enviar de novo.** O erro fica no próprio controle do formulário e some quando o valor muda.
- **A busca de ingrediente exige escolher um item da lista** e não diferencia maiúsculas nem acentos.
- **Na saída, a lista vem do próprio compartimento**, sem consultar o cadastro de ingredientes.
- **Fim de linha LF no repositório do front** (`.gitattributes`), porque o `Dockerfile` e o `nginx.conf` são lidos em containers Linux.

## Fora desta etapa

Tela de histórico.

## PR

`test-armazenagem-front`: `feature/front-etapa-2` → `develop`

Na descrição, inclua capturas do painel, dos dois formulários e de pelo menos um erro de negócio.
