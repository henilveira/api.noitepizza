# TypeScript — Padrões e Boas Práticas

## Regra zero: nunca use `any`

`any` desliga o TypeScript. Use `unknown` e aplique narrowing quando o tipo for incerto.

```typescript
// RUIM
function parseBody(body: any) {
  return body.items
}

// BOM
function parseBody(body: unknown): Item[] {
  if (!isValidBody(body)) throw new ValidationError('INVALID_BODY', 'Corpo inválido')
  return body.items  // TypeScript sabe o tipo aqui
}

function isValidBody(body: unknown): body is { items: Item[] } {
  return (
    typeof body === 'object' &&
    body !== null &&
    'items' in body &&
    Array.isArray((body as any).items)
  )
}
```

## `type` vs `interface`

| Use `type` quando... | Use `interface` quando... |
|---|---|
| União de tipos: `type Status = 'active' \| 'inactive'` | Objeto que pode ser estendido: `interface IRepository` |
| Interseção: `type AdminUser = User & { role: 'admin' }` | Contratos que serão implementados por classes |
| Alias de primitivos ou utilitários | Tipos de domínio que crescem com o tempo |

```typescript
// type para unions e valores fixos
type OrderStatus = 'pending_payment' | 'paid' | 'in_production' | 'delivered'
type DeliveryType = 'raw_to_go' | 'baked_to_go' | 'eat_here'

// interface para objetos do domínio e contratos
interface Order {
  id: string
  buyerName: string
  status: OrderStatus
  items: OrderItem[]
  createdAt: Date
}

interface IOrderRepository {
  create(input: CreateOrderInput): Promise<Order>
  findById(id: string): Promise<Order | null>
}
```

## Tipagem do Request do Express

Nunca acesse `req.body` sem tipar. Use generics do Express para tipar o request após validação Zod.

```typescript
import { Request, Response, NextFunction } from 'express'
import { z } from 'zod'

const createOrderSchema = z.object({
  buyerName: z.string().min(1),
  items: z.array(z.object({ flavorId: z.string(), quantity: z.number().int().min(1) }))
})

type CreateOrderBody = z.infer<typeof createOrderSchema>

// Controller tipado
async function handle(
  req: Request<{}, {}, CreateOrderBody>,  // <Params, ResBody, ReqBody>
  res: Response,
  next: NextFunction
): Promise<void> {
  const { buyerName, items } = req.body  // TypeScript sabe o tipo aqui
}
```

## Result type (para erros explícitos sem throw)

Para use cases onde falha é esperada e faz parte do fluxo normal, use Result em vez de throw:

```typescript
type Result<T, E = AppError> =
  | { ok: true; value: T }
  | { ok: false; error: E }

// Helpers
const ok = <T>(value: T): Result<T> => ({ ok: true, value })
const fail = <E extends AppError>(error: E): Result<never, E> => ({ ok: false, error })

// Use case com Result
async execute(input: ValidatePaymentInput): Promise<Result<Order>> {
  const order = await this.orderRepository.findById(input.orderId)
  if (!order) return fail(new NotFoundError('ORDER_NOT_FOUND', 'Pedido não encontrado'))
  if (order.status !== 'pending_payment') {
    return fail(new ConflictError('ALREADY_PAID', 'Pedido já foi pago'))
  }
  const updated = await this.orderRepository.updateStatus(order.id, 'paid')
  return ok(updated)
}

// Controller consumindo Result
const result = await useCase.execute(body)
if (!result.ok) return next(result.error)
res.json(result.value)
```

## Barrel exports

Cada módulo expõe um `index.ts` que define a API pública do módulo. Nunca importe de arquivos internos de outro módulo.

```typescript
// src/modules/orders/index.ts
export { ordersRouter } from './orders.routes'
export type { CreateOrderInput } from './orders.schema'
// NÃO exporte: use cases internos, repository, implementações

// Em outro lugar — BOM
import { ordersRouter } from '../orders'

// Em outro lugar — RUIM
import { CreateOrderUseCase } from '../orders/use-cases/create-order.use-case'
```

## Utilitários de tipo úteis

```typescript
// Torna campos opcionais para updates
type PartialOrder = Partial<Pick<Order, 'buyerName' | 'status'>>

// Remove campos internos antes de retornar na resposta
type OrderResponse = Omit<Order, 'internalNotes' | 'deletedAt'>

// Garante que ao menos um campo está presente
type AtLeastOne<T> = { [K in keyof T]: Pick<T, K> }[keyof T]
```

## tsconfig.json mínimo recomendado

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "outDir": "dist",
    "rootDir": "src",
    "esModuleInterop": true,
    "skipLibCheck": true
  }
}
```

`strict: true` ativa todas as verificações — nunca desative flags individuais do strict para "facilitar".
