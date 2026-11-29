# test-armazenagem-context

Documentação do projeto **Armazenagem**: uma API REST em Java + Spring Boot e um front em Angular para gerenciar o estoque de ingredientes de uma fábrica de alimentos.

Esta pasta guarda apenas textos em Markdown. O código fica nos outros repositórios, todos em `E:\REPOS_ESTUDOS\armazenagem`.

## Documentos

| Documento | Conteúdo |
|---|---|
| [projeto.md](projeto.md) | Visão geral: repositórios, stack, regras de negócio, modelo de dados, contrato da API, infra e fluxo de branches |
| [back-etapa-1.md](back-etapa-1.md) | Back 1 — Fundação: projeto Spring Boot, banco, cadastro de ingredientes, infra base |
| [back-etapa-2.md](back-etapa-2.md) | Back 2 — Movimentações: entrada, saída e todas as regras de armazenamento |
| [back-etapa-3.md](back-etapa-3.md) | Back 3 — Histórico e fechamento: consultas, Postman, documentação da API |
| [front-etapa-1.md](front-etapa-1.md) | Front 1 — Fundação: projeto Angular, container Nginx, tela de ingredientes |
| [front-etapa-2.md](front-etapa-2.md) | Front 2 — Armazém: painel dos compartimentos, entrada e saída |
| [front-etapa-3.md](front-etapa-3.md) | Front 3 — Histórico e fechamento: tela de histórico, acabamento, testes |

## Ordem sugerida

Cada etapa do front depende da etapa de mesmo número do back:

```
Back 1 → Back 2 → Back 3
   ↓        ↓        ↓
Front 1 → Front 2 → Front 3
```

Comece por [projeto.md](projeto.md): os documentos de etapa assumem as decisões registradas lá.
