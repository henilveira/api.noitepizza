# Testes — Vitest (unit) + Supertest (integração)

## Onde ficam os testes

Testes ficam **ao lado do arquivo que testam**, com sufixo `.spec.ts`:

```
src/modules/orders/use-cases/
├── create-order.use-case.ts
├── create-order.use-case.spec.ts     ← unit test
└── update-order-status.use-case.ts

src/modules/orders/
├── orders.routes.ts
└── orders.routes.spec.ts             ← integration test (Supertest)
```

Nunca crie uma pasta `__tests__/` separada — testes longe do código que testam ficam desatualizados.

## vitest.config.ts

```typescript
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: {
    globals: true,
    environment: 'node',
    coverage: {
      reporter: ['text', 'lcov'],
      exclude: ['src/server.ts', 'src/shared/infra/prisma.ts', '**/*.spec.ts'],
    },
  },
})
```

## Unit tests — Use Cases

Unit tests testam a **lógica de negócio em isolamento**. O repository é mockado — o use case não deve depender de banco real.

### Estrutura: Arrange → Act → Assert

```typescript
// create-order.use-case.spec.ts
import { describe, it, expect, vi, beforeEach } from 'vitest'
import { CreateOrderUseCase } from './create-order.use-case'
import type { IOrderRepository } from '../orders.repository'
import { ValidationError } from '../../../shared/errors'

describe('CreateOrderUseCase', () => {
  let repository: IOrderRepository
  let useCase: CreateOrderUseCase

  beforeEach(() => {
    // Arrange — cria um mock do repository que implementa a interface
    repository = {
      create: vi.fn(),
      findById: vi.fn(),
      findAll: vi.fn(),
      updateStatus: vi.fn(),
    }
    useCase = new CreateOrderUseCase(repository)
  })

  it('should create an order successfully', async () => {
    // Arrange
    const input = {
      buyerName: 'João Silva',
      buyerPhone: '11999999999',
      channel: 'on_site' as const,
      items: [{ flavorId: 'uuid-1', quantity: 2, deliveryType: 'eat_here' as const }],
    }
    const expectedOrder = { id: 'order-1', ...input, status: 'pending_payment' }
    vi.mocked(repository.create).mockResolvedValue(expectedOrder)

    // Act
    const result = await useCase.execute(input)

    // Assert
    expect(repository.create).toHaveBeenCalledWith(input)
    expect(result).toEqual(expectedOrder)
  })

  it('should throw ValidationError when items list is empty', async () => {
    // Arrange
    const input = { buyerName: 'João', buyerPhone: '11999999999', channel: 'on_site' as const, items: [] }

    // Act & Assert
    await expect(useCase.execute(input)).rejects.toThrow(ValidationError)
    await expect(useCase.execute(input)).rejects.toMatchObject({
      code: 'ORDER_EMPTY',
    })
    expect(repository.create).not.toHaveBeenCalled()
  })
})
```

### O que testar em um use case

- Caminho feliz (happy path) — input válido, resultado esperado
- Cada regra de negócio que pode falhar — um `it` por regra
- Que o repository foi chamado com os argumentos corretos
- Que o repository **não** foi chamado quando a validação falha
- Comportamento com dados de borda (listas vazias, valores limite)

**Não teste:** formatação HTTP, schemas Zod (esses têm seus próprios testes), comportamento do Prisma.

## Integration tests — Rotas (Supertest)

Integration tests testam o **fluxo HTTP completo**: do request à resposta, passando por validação, use case e repository. Aqui o banco pode ser real (banco de teste) ou mockado por módulo.

```typescript
// orders.routes.spec.ts
import { describe, it, expect, beforeAll, afterAll } from 'vitest'
import request from 'supertest'
import { app } from '../../../app'
import { prisma } from '../../../shared/infra/prisma'

describe('POST /orders', () => {
  afterAll(async () => {
    await prisma.orderItem.deleteMany()
    await prisma.order.deleteMany()
    await prisma.$disconnect()
  })

  it('should create an order and return 201', async () => {
    const response = await request(app)
      .post('/orders')
      .send({
        buyerName: 'Maria Oliveira',
        buyerPhone: '11988887777',
        channel: 'on_site',
        items: [{ flavorId: 'flavor-uuid', quantity: 1, deliveryType: 'eat_here' }],
      })

    expect(response.status).toBe(201)
    expect(response.body).toMatchObject({
      buyerName: 'Maria Oliveira',
      status: 'pending_payment',
    })
  })

  it('should return 400 when items is empty', async () => {
    const response = await request(app)
      .post('/orders')
      .send({ buyerName: 'Teste', buyerPhone: '11900000000', channel: 'on_site', items: [] })

    expect(response.status).toBe(400)
    expect(response.body.error.code).toBe('VALIDATION_FAILED')
  })

  it('should return 400 when buyerName is missing', async () => {
    const response = await request(app)
      .post('/orders')
      .send({ items: [{ flavorId: 'id', quantity: 1, deliveryType: 'eat_here' }] })

    expect(response.status).toBe(400)
    expect(response.body.error.details).toEqual(
      expect.arrayContaining([
        expect.objectContaining({ field: 'body.buyerName' }),
      ])
    )
  })
})
```

### Importante: nunca use `app.listen` nos testes

`app.ts` exporta o `app` sem chamar `.listen`. O Supertest abre a porta internamente. Nunca chame `server.listen` nos testes.

## Cobertura mínima esperada por camada

| Camada | O que cobrir |
|---|---|
| Use Cases | 100% dos caminhos de lógica de negócio |
| Controllers | Testados indiretamente pelos integration tests |
| Repositories | Testados pelos integration tests; não precisam de unit test próprio |
| Middlewares shared | Unit test do `validate` e `errorHandler` |

## Comandos

```bash
# Rodar todos os testes
npx vitest run

# Rodar em modo watch (desenvolvimento)
npx vitest

# Com cobertura
npx vitest run --coverage

# Filtrar por arquivo
npx vitest run orders
```
