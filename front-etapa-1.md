# Front — Etapa 1: Fundação

Repositório: `test-armazenagem-front` · Branch: `feature/front-etapa-1` · PR para: `develop`

Leia antes: [projeto.md](projeto.md), seções 4, 7 e 8. Depende de: [Back 1](back-etapa-1.md).

## Objetivo

Ter a aplicação Angular estruturada, rodando em container Nginx junto com o back por `make up`, e com a tela de ingredientes funcionando.

## Entregas

### 1. Projeto

- Criado com `npx @angular/cli@latest new`, na raiz do repositório. Não use o CLI global: ele é o 18.2.19 e não suporta o Node 24 da máquina.
- Opções: componentes standalone, roteamento, SCSS, sem SSR.
- Angular Material como biblioteca de UI.
- TypeScript em modo `strict`.
- Estrutura:

  ```
  src/app
  ├── core        serviços HTTP, modelos, interceptor de erro
  ├── shared      componentes e pipes reutilizados
  ├── layout      barra superior e navegação
  └── features
      ├── ingredientes
      ├── armazem       (Etapa 2)
      └── historico     (Etapa 3)
  ```

- Cada feature é uma rota carregada sob demanda (`loadComponent` ou `loadChildren`).

### 2. Acesso à API

- A URL base é sempre relativa: `/api/v1`.
- `proxy.conf.json` encaminha `/api` para `http://localhost:8080` durante o `ng serve`.
- Modelos TypeScript espelhando o contrato de [projeto.md](projeto.md#7-contrato-da-api): `Ingrediente`, `TipoIngrediente`, `Unidade`, `ErroApi`. Os de compartimento e movimentação entram na Etapa 2.
- `IngredienteService` com os cinco métodos do CRUD.
- Um interceptor HTTP converte a resposta de erro em `ErroApi` (`status`, `codigo`, `detail`, campos inválidos). Sem resposta do servidor, produz uma mensagem de "serviço indisponível".
- Um serviço de notificação exibe mensagens de sucesso e de erro com o snackbar do Material.

### 3. Layout

- Barra superior com o nome do sistema e a navegação: **Armazém**, **Ingredientes**, **Histórico**.
- Armazém e Histórico mostram um aviso de "em construção" até as próximas etapas.
- A rota inicial redireciona para Ingredientes nesta etapa; passa a ser Armazém na Etapa 2.
- Rota desconhecida leva a uma página de "não encontrado".
- Layout utilizável a partir de 360 px de largura.

### 4. Tela de ingredientes

- Tabela com nome e tipo, filtro por nome e por tipo.
- Botão para cadastrar e ações de editar e excluir em cada linha.
- Cadastro e edição em um diálogo, com formulário reativo: nome obrigatório, até 100 caracteres; tipo obrigatório.
- O tipo é exibido por extenso ("Seco", "Líquido", "Refrigerado"), com a unidade ao lado ("kg" ou "L").
- Exclusão pede confirmação.
- Os erros da API aparecem no lugar certo: `INGREDIENTE_DUPLICADO` no campo nome, `INGREDIENTE_EM_USO` no snackbar, `DADOS_INVALIDOS` nos campos correspondentes.
- Estados de carregando, lista vazia e falha ao carregar, este com botão de tentar de novo.

### 5. Container Nginx

- `Dockerfile` em dois estágios: build com Node, execução com `nginx:alpine`.
- `nginx.conf` no repositório, com:
  - a pasta do build como raiz (confira o caminho de saída gerado pelo CLI, normalmente `dist/<projeto>/browser`);
  - `try_files $uri $uri/ /index.html`, para que as rotas do Angular funcionem ao recarregar a página;
  - `location /api/` com `proxy_pass` para o serviço `back` na porta 8080.
- `.dockerignore` excluindo `node_modules` e `dist`.

### 6. Infra (direto em `develop` no repositório `test-armazenagem-infra`)

- Serviço `front` no `docker-compose.yml`, construído a partir de `../test-armazenagem-front`, dependente do `back`, publicado na porta 8081.
- Variável da porta do front no `.env.example`.
- Alvo `test-front` no Makefile.
- README da infra atualizado com o endereço do front.

## Testes

Use o executor de testes que o CLI configurar por padrão.

- `IngredienteService`: cada método chama o caminho e o verbo corretos (com o cliente HTTP de teste).
- Interceptor de erro: converte um `ProblemDetail` em `ErroApi`; trata a ausência de resposta.
- Componente da lista: mostra os ingredientes recebidos, o estado vazio e o estado de erro.
- Formulário: validação dos campos e exibição do erro de nome duplicado.

## Critérios de aceite

- [ ] `make up` sobe MySQL, back e front; a aplicação abre em `http://localhost:8081`.
- [ ] Recarregar a página em `/ingredientes` não dá 404.
- [ ] Cadastrar, filtrar, editar e excluir ingredientes funciona pelo navegador, no container e no `ng serve`.
- [ ] Um nome duplicado mostra a mensagem da API no campo nome.
- [ ] Com o back parado, a tela mostra um erro compreensível, não fica em branco.
- [ ] `ng test` e `ng build` passam sem erros nem avisos de lint.

## Fora desta etapa

Painel dos compartimentos, entrada e saída, histórico.

## PR

- `test-armazenagem-front`: `feature/front-etapa-1` → `develop`
- `test-armazenagem-infra`: sem PR; as alterações vão direto em `develop`.

Na descrição, inclua capturas da tela de ingredientes (lista, diálogo e erro) e o resultado dos testes.
