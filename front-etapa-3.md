# Front — Etapa 3: Histórico e fechamento

Repositório: `test-armazenagem-front` · Branch: `feature/front-etapa-3` · PR para: `develop`

Depende de: [Front 2](front-etapa-2.md) e [Back 3](back-etapa-3.md).

## Objetivo

Entregar a tela de histórico e deixar a aplicação pronta para avaliação: acabamento, testes e README.

## Entregas

### 1. Acesso à API

- Modelos `Pagina<T>` e `FiltroHistorico`.
- `MovimentacaoService.listar(filtro, pagina)`, enviando apenas os filtros preenchidos.

### 2. Tela de histórico

Tabela, da movimentação mais recente para a mais antiga, com as colunas:

| Coluna | Formato |
|---|---|
| Data e hora | `dd/MM/yyyy HH:mm`, no horário do navegador |
| Operação | "Entrada" ou "Saída", com ícone e cor distintos |
| Compartimento | código |
| Ingrediente | nome |
| Tipo | por extenso |
| Quantidade | número com a unidade: "250 kg" |
| Responsável | texto |

Filtros, acima da tabela: compartimento, ingrediente, tipo de ingrediente, operação, responsável e período (de, até).

- Os filtros ficam na URL, como parâmetros de consulta. Recarregar a página ou compartilhar o endereço mantém a mesma consulta.
- O campo de texto do responsável espera uma pausa na digitação antes de consultar.
- Um botão "limpar filtros" volta ao estado inicial.
- Paginação do Material, com 20 itens por página como padrão e opções de 10, 20 e 50.
- Mudar um filtro volta para a primeira página.
- Em telas estreitas, a tabela rola na horizontal ou vira uma lista de cartões.

### 3. Atalhos entre telas

- No cartão de cada compartimento, um link "ver histórico" abre a tela já filtrada por ele.
- Na lista de ingredientes, a mesma coisa por ingrediente.

### 4. Acabamento

- Todas as telas com os três estados: carregando, vazio e erro com opção de tentar de novo.
- Mensagens de vazio específicas: "Nenhuma movimentação encontrada com esses filtros" é diferente de "Ainda não há movimentações".
- Datas e números no padrão `pt-BR` (registrar o locale na aplicação).
- Título da aba do navegador por rota.
- Acessibilidade básica: navegação por teclado nos diálogos e na tabela, rótulos em todos os campos, contraste adequado.
- Remover o aviso de "em construção" e qualquer código que sobrou das etapas anteriores.

### 5. Nginx

Ajustes no `nginx.conf`:

- compressão gzip para JS, CSS e JSON;
- cache longo para os arquivos com hash no nome e nenhum cache para o `index.html`;
- `X-Content-Type-Options: nosniff` nas respostas.

### 6. README do repositório

- O que é a aplicação e link para esta documentação.
- Como rodar: com `make up` na pasta de infra, ou com `ng serve` e o back no ar.
- Como rodar os testes.
- Estrutura de pastas e as telas, com capturas.

## Testes

- Serviço: monta os parâmetros corretos e omite filtros vazios.
- Tela de histórico: exibe as linhas, formata data e quantidade, mostra os dois estados de vazio.
- Filtros: alteram a URL e disparam a consulta; a URL inicial preenche os filtros; mudar filtro volta à primeira página.
- Paginação: troca de página e de tamanho.
- Atalhos: o link do cartão abre o histórico com o filtro certo.
- Revisão final da cobertura das etapas anteriores, completando o que faltar.

Roteiro manual de ponta a ponta, sobre um banco limpo (`make clean` e `make up`):

1. Cadastrar um ingrediente seco e um líquido.
2. Dar entrada do seco em C1.
3. Tentar entrada do líquido em C1: recusada.
4. Tentar entrada do seco acima da capacidade: recusada.
5. Retirar todo o seco de C1.
6. Tentar entrada do líquido em C1: recusada, com a data de liberação.
7. Abrir o histórico e conferir as duas movimentações aceitas e nenhuma das recusadas.

## Critérios de aceite

- [ ] O histórico mostra data e hora, operação, quantidade, tipo de ingrediente e responsável.
- [ ] Todos os filtros funcionam, isolados e combinados, e sobrevivem ao recarregar a página.
- [ ] A paginação funciona.
- [ ] O roteiro manual passa do início ao fim em `http://localhost:8081`.
- [ ] `ng test` e `ng build` passam.
- [ ] O README permite a alguém de fora subir e usar a aplicação sem ajuda.

## PR

`test-armazenagem-front`: `feature/front-etapa-3` → `develop`

Na descrição, inclua capturas do histórico com e sem filtros e o resultado do roteiro manual.
