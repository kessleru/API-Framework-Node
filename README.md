# API Framework Node (Template)

Template de API em Node.js com TypeScript, roteador próprio, middlewares e SQLite.

> Este projeto foi tirado/adaptado do curso de Backend em Node da Origamid.

## Objetivo

Servir como base rápida para criar APIs pequenas e evoluir para um framework interno reutilizável.

## Requisitos

- Node.js 22+
- pnpm

## Começando

```bash
pnpm install
pnpm start
```

Servidor padrão: `http://localhost:3001`

## Comandos

- `pnpm start`: inicia a API
- `pnpm client:get-product`: executa o cliente de exemplo (`GET /products/notebook`)
- `pnpm format:check`: valida formatação com Prettier
- `pnpm format`: aplica formatação com Prettier

## Estrutura base

- `index.ts`: bootstrap da aplicação e registro das APIs
- `core/`: núcleo do framework (Core, Router, middlewares HTTP, utilitários)
- `api/`: módulos de domínio (cada módulo registra tabelas e rotas)
- `client.js`: exemplo simples de consumo da API local

## Como criar um novo módulo de API

1. Crie uma pasta em `api/<modulo>/`.
2. Crie uma classe que estenda `Api` (`core/utils/abstract.ts`).
3. Implemente:
   - `tables()` para criação/semente de tabelas
   - `routes()` para registrar endpoints
   - `handlers` como arrow functions
4. Registre o módulo em `index.ts` com `new SeuModuloApi(core).init();`.

## Publicando como template no GitHub

1. Suba este projeto para um repositório.
2. Em **Settings > General**, habilite **Template repository**.
3. Use **Use this template** para criar novos projetos.
