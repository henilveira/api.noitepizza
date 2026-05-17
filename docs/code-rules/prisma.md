# Prisma — Padrões de Uso

## Singleton do PrismaClient

Nunca instancie `PrismaClient` diretamente em repositories ou use cases. Use o singleton compartilhado:

```typescript
// src/shared/infra/prisma.ts
import { PrismaClient } from '@prisma/client'

const globalForPrisma = globalThis as unknown as { prisma?: PrismaClient }

export const prisma =
  globalForPrisma.prisma ??
  new PrismaClient({
    log: process.env.NODE_ENV === 'development' ? ['query', 'warn', 'error'] : ['error'],
  })

if (process.env.NODE_ENV !== 'production') {
  globalForPrisma.prisma = prisma
}
```

## Padrão de Repository com interface

A interface é definida no lado do use case (camada de domínio). A implementação concreta com Prisma fica em `infra/`.

```typescript
// src/modules/orders/orders.repository.ts — interface (domínio)
import type { Order, CreateOrderInput, UpdateOrderStatusInput } from './orders.schema'

export interface IOrderRepository {
  create(input: CreateOrderInput): Promise<Order>
  findById(id: string): Promise<Order | null>
  findAll(filters?: { status?: string }): Promise<Order[]>
  updateStatus(id: string, status: string): Promise<Order>
}

// src/modules/orders/infra/prisma-order.repository.ts — implementação
import { prisma } from '../../../shared/infra/prisma'
import type { IOrderRepository } from '../orders.repository'
import type { Order, CreateOrderInput } from '../orders.schema'

export class PrismaOrderRepository implements IOrderRepository {
  async create(input: CreateOrderInput): Promise<Order> {
    return prisma.order.create({
      data: {
        buyerName: input.buyerName,
        buyerPhone: input.buyerPhone,
        channel: input.channel,
        items: {
          create: input.items,
        },
      },
      include: { items: true },
    })
  }

  async findById(id: string): Promise<Order | null> {
    return prisma.order.findUnique({
      where: { id },
      include: { items: true },
    })
  }

  async updateStatus(id: string, status: string): Promise<Order> {
    return prisma.order.update({
      where: { id },
      data: { status },
      include: { items: true },
    })
  }
}
```

## Transactions

Use `$transaction` quando múltiplas operações precisam ser atômicas — ou todas funcionam, ou nenhuma:

```typescript
async createOrderWithPayment(orderInput: CreateOrderInput, paymentInput: CreatePaymentInput) {
  return prisma.$transaction(async (tx) => {
    const order = await tx.order.create({ data: orderInput })
    const payment = await tx.payment.create({
      data: { ...paymentInput, orderId: order.id },
    })
    return { order, payment }
  })
}
```

Para transactions longas ou que dependem de lógica externa (ex: chamada de API no meio), use `$transaction` com timeout explícito ou `$begin`/`$commit` interativo.

## Tratando erros do Prisma

Importe `Prisma` para acessar os tipos de erro e não logue stack desnecessário:

```typescript
import { Prisma } from '@prisma/client'
import { ConflictError, NotFoundError } from '../../../shared/errors'

async create(input: CreateOrderInput): Promise<Order> {
  try {
    return await prisma.order.create({ data: input })
  } catch (error) {
    if (error instanceof Prisma.PrismaClientKnownRequestError) {
      if (error.code === 'P2002') {
        // Unique constraint violation
        throw new ConflictError('DUPLICATE_ORDER', 'Pedido já cadastrado')
      }
      if (error.code === 'P2025') {
        // Record not found (ex: update em ID inexistente)
        throw new NotFoundError('ORDER_NOT_FOUND', 'Pedido não encontrado')
      }
    }
    throw error  // relança erros desconhecidos para o error middleware global
  }
}
```

### Códigos Prisma mais comuns

| Código | Significado |
|---|---|
| `P2002` | Unique constraint violation |
| `P2003` | Foreign key constraint violation |
| `P2025` | Record not found (findUniqueOrThrow, update, delete) |
| `P2016` | Query interpretation error |

## Migrations

**Nunca edite um arquivo de migration gerado.** Se precisar corrigir, crie uma nova.

```bash
# Criar migration após alterar schema.prisma
npx prisma migrate dev --name add_order_number_field

# Aplicar migrations em produção
npx prisma migrate deploy

# Ver status das migrations
npx prisma migrate status

# Regenerar o Prisma Client após mudar o schema
npx prisma generate
```

## Regras de schema

- Sempre defina `@@map` para nomear tabelas em `snake_case` no banco
- Sempre defina `@map` para nomear colunas diferentes do campo Prisma
- Use `cuid()` ou `uuid()` como default para IDs — nunca auto-increment exposto
- Defina `createdAt` e `updatedAt` em todos os models com `@default(now())` e `@updatedAt`

```prisma
model Order {
  id          String      @id @default(cuid())
  buyerName   String      @map("buyer_name")
  buyerPhone  String      @map("buyer_phone")
  status      OrderStatus @default(PENDING_PAYMENT)
  channel     Channel
  items       OrderItem[]
  createdAt   DateTime    @default(now()) @map("created_at")
  updatedAt   DateTime    @updatedAt @map("updated_at")

  @@map("orders")
}
```
