# Validação — Zod

## Regra fundamental

**Nunca confie em dados de `req.body`, `req.params` ou `req.query` sem passar pelo schema Zod.**

Dados de entrada são território hostil. O schema é o contrato entre o cliente e a API.

## Criando schemas por módulo

Cada módulo tem um arquivo `<modulo>.schema.ts` com todos os schemas de entrada:

```typescript
// src/modules/orders/orders.schema.ts
import { z } from 'zod'

export const createOrderSchema = z.object({
  body: z.object({
    buyerName: z.string().min(1, 'Nome é obrigatório').max(100),
    buyerPhone: z.string().regex(/^\d{10,11}$/, 'Telefone inválido'),
    channel: z.enum(['pre_sale', 'on_site']),
    items: z.array(
      z.object({
        flavorId: z.string().uuid(),
        quantity: z.number().int().min(1).max(10),
        deliveryType: z.enum(['raw_to_go', 'baked_to_go', 'eat_here']),
      })
    ).min(1, 'Pedido deve ter ao menos um item'),
  }),
})

export const updateOrderStatusSchema = z.object({
  params: z.object({
    id: z.string().uuid('ID de pedido inválido'),
  }),
  body: z.object({
    status: z.enum(['paid', 'in_production', 'delivered']),
  }),
})

export const getOrderSchema = z.object({
  params: z.object({
    id: z.string().uuid(),
  }),
})
```

## Inferindo tipos TypeScript a partir do schema

Nunca duplique tipos. Se o schema existe, infira o tipo a partir dele:

```typescript
// RUIM — duplicação
interface CreateOrderInput {
  buyerName: string
  items: { flavorId: string; quantity: number }[]
}

// BOM — inferência direta do schema
export type CreateOrderInput = z.infer<typeof createOrderSchema>['body']
export type UpdateOrderStatusInput = z.infer<typeof updateOrderStatusSchema>['body']
export type UpdateOrderStatusParams = z.infer<typeof updateOrderStatusSchema>['params']
```

## Middleware de validação reutilizável

Um único middleware valida `body`, `params` e `query` a partir de qualquer schema:

```typescript
// src/shared/middlewares/validate.middleware.ts
import { Request, Response, NextFunction } from 'express'
import { ZodSchema, ZodError } from 'zod'
import { ValidationError } from '../errors'

export function validate(schema: ZodSchema) {
  return (req: Request, res: Response, next: NextFunction): void => {
    const result = schema.safeParse({
      body: req.body,
      params: req.params,
      query: req.query,
    })

    if (!result.success) {
      const details = result.error.errors.map((e) => ({
        field: e.path.join('.'),
        message: e.message,
      }))
      return next(new ValidationError('VALIDATION_FAILED', 'Dados inválidos', details))
    }

    // Substitui os dados originais pelos dados validados e transformados pelo Zod
    req.body = result.data.body ?? req.body
    req.params = result.data.params ?? req.params
    Object.assign(req.query, result.data.query ?? req.query)

    next()
  }
}
```

## Usando o middleware nas rotas

```typescript
// src/modules/orders/orders.routes.ts
import { Router } from 'express'
import { validate } from '../../shared/middlewares'
import { createOrderSchema, updateOrderStatusSchema } from './orders.schema'
import { CreateOrderController } from './orders.controller'

const router = Router()
const controller = new CreateOrderController(...)

router.post('/', validate(createOrderSchema), (req, res, next) =>
  controller.create(req, res, next)
)

router.patch('/:id/status', validate(updateOrderStatusSchema), (req, res, next) =>
  controller.updateStatus(req, res, next)
)

export { router as ordersRouter }
```

## Padrão de resposta de erro de validação

Quando a validação falha, o cliente recebe campos detalhados:

```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "Dados inválidos",
    "details": [
      { "field": "body.buyerName", "message": "Nome é obrigatório" },
      { "field": "body.items.0.quantity", "message": "Expected number, received string" }
    ]
  }
}
```

## Transformações úteis no schema

Use `.transform()` para normalizar dados antes de chegarem ao use case:

```typescript
const createOrderSchema = z.object({
  body: z.object({
    buyerName: z.string().min(1).transform((s) => s.trim()),  // remove espaços
    buyerPhone: z.string().transform((s) => s.replace(/\D/g, '')),  // só dígitos
    items: z.array(...).min(1),
  }),
})
```

## Schemas para query params

Query params chegam sempre como `string`. Converta explicitamente:

```typescript
export const listOrdersSchema = z.object({
  query: z.object({
    status: z.enum(['pending_payment', 'paid', 'in_production', 'delivered']).optional(),
    page: z.string().regex(/^\d+$/).transform(Number).default('1'),
    limit: z.string().regex(/^\d+$/).transform(Number).default('20'),
  }),
})
```
