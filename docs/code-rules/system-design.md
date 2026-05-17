# System Design — Estrutura de Pastas

## Árvore completa do projeto

```
api.noitepizza/
├── src/
│   ├── app.ts                    ← Configuração do Express (sem listen)
│   ├── server.ts                 ← Apenas chama app.listen
│   ├── modules/
│   │   ├── orders/               ← Exemplo de módulo completo
│   │   │   ├── orders.routes.ts          ← Registra rotas, injeta dependências
│   │   │   ├── orders.controller.ts      ← Adapta HTTP ↔ Use Case
│   │   │   ├── orders.schema.ts          ← Schemas Zod + tipos inferidos
│   │   │   ├── orders.repository.ts      ← Interface IOrderRepository
│   │   │   ├── use-cases/
│   │   │   │   ├── create-order.use-case.ts
│   │   │   │   ├── create-order.use-case.spec.ts
│   │   │   │   ├── get-order.use-case.ts
│   │   │   │   ├── get-order.use-case.spec.ts
│   │   │   │   └── update-order-status.use-case.ts
│   │   │   ├── infra/
│   │   │   │   └── prisma-order.repository.ts  ← Implementação concreta
│   │   │   └── index.ts                  ← Barrel export do módulo
│   │   └── payments/
│   │       └── ...               ← Mesma estrutura
│   ├── shared/
│   │   ├── errors/
│   │   │   ├── app-error.ts              ← Classe base AppError
│   │   │   ├── not-found-error.ts
│   │   │   ├── validation-error.ts
│   │   │   ├── conflict-error.ts
│   │   │   └── index.ts
│   │   ├── middlewares/
│   │   │   ├── error-handler.middleware.ts   ← Error middleware global
│   │   │   ├── validate.middleware.ts         ← Validação Zod genérica
│   │   │   └── index.ts
│   │   ├── infra/
│   │   │   └── prisma.ts                 ← Singleton do PrismaClient
│   │   └── types/
│   │       └── express.d.ts              ← Augmentação de tipos do Express
├── prisma/
│   ├── schema.prisma
│   └── migrations/
├── docs/
│   └── code-rules/               ← Você está aqui
├── package.json
├── tsconfig.json
├── vitest.config.ts
└── .env.example
```

## Convenções de nomenclatura

| Tipo | Convenção | Exemplo |
|---|---|---|
| Arquivos | `kebab-case` | `create-order.use-case.ts` |
| Classes | `PascalCase` | `CreateOrderUseCase` |
| Interfaces | `PascalCase` com prefixo `I` | `IOrderRepository` |
| Schemas Zod | `camelCase` com sufixo `Schema` | `createOrderSchema` |
| Tipos inferidos | `PascalCase` com sufixo `Input`/`Output` | `CreateOrderInput` |
| Variáveis/funções | `camelCase` | `createOrder`, `orderRepository` |
| Constantes | `UPPER_SNAKE_CASE` | `MAX_ITEMS_PER_ORDER` |

## Regras de organização

**O que vai em `src/modules/<modulo>/`**
- Tudo relacionado a um domínio específico (orders, payments, events)
- Interfaces do repository ficam aqui, ao lado do use case que as usa
- Schemas Zod do módulo ficam aqui

**O que vai em `src/shared/`**
- Código reutilizado por mais de um módulo
- Classes de erro, middlewares, o singleton do Prisma
- Nunca coloque lógica de negócio em `shared/`

**O que NÃO colocar na raiz de `src/`**
- Lógica de negócio solta
- Arquivos de um módulo específico
- Configurações que pertencem a um módulo

## Barrel exports

Todo módulo exporta um `index.ts` que centraliza o que é público:

```typescript
// src/modules/orders/index.ts
export { ordersRouter } from './orders.routes'
export type { CreateOrderInput, UpdateOrderStatusInput } from './orders.schema'
```

O `app.ts` importa apenas do `index.ts` do módulo, nunca de um arquivo interno diretamente.

## Separação entre `app.ts` e `server.ts`

`app.ts` configura o Express e exporta o `app` — sem chamar `.listen`. Isso permite que os testes de integração com Supertest importem o `app` sem abrir porta alguma.

```typescript
// src/app.ts
import express from 'express'
import { ordersRouter } from './modules/orders'
import { errorHandler } from './shared/middlewares'

export const app = express()
app.use(express.json())
app.use('/orders', ordersRouter)
app.use(errorHandler)  // sempre o último

// src/server.ts
import { app } from './app'
app.listen(3000, () => console.log('API running on port 3000'))
```
