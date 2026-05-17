# Arquitetura — Clean Architecture

## Visão geral das camadas

```
┌─────────────────────────────────────────────────┐
│              HTTP / Express Layer               │  ← Mundo externo
│         (routes, middlewares, app.ts)           │
└────────────────────┬────────────────────────────┘
                     │ chama
┌────────────────────▼────────────────────────────┐
│                 Controller                      │  ← Adapta HTTP ↔ Use Case
│   valida entrada · chama use case · formata     │
└────────────────────┬────────────────────────────┘
                     │ chama
┌────────────────────▼────────────────────────────┐
│                  Use Case                       │  ← Lógica de negócio
│    orquestra regras · não conhece Express       │
└────────────────────┬────────────────────────────┘
                     │ usa interface de
┌────────────────────▼────────────────────────────┐
│                Repository                       │  ← Abstração de dados
│    interface definida no use case               │
│    implementação usa Prisma                     │
└─────────────────────────────────────────────────┘
```

## Regra de dependência

**As camadas internas nunca conhecem as camadas externas.**

- Use Case não importa nada do Express (`Request`, `Response`, etc.)
- Use Case não importa Prisma diretamente — só a interface do repository
- Controller não acessa o banco de dados
- Repository não contém lógica de negócio

## O que pertence a cada camada

### HTTP / Express Layer
- Configuração do Express (`app.ts`)
- Registro de rotas (`*.routes.ts`)
- Middlewares globais (autenticação, logging, error handler)
- Nada de lógica de negócio aqui

### Controller
- Extrai dados validados de `req.body`, `req.params`, `req.query`
- Instancia e chama o use case
- Converte o resultado em resposta HTTP (`res.json`, status codes)
- Captura erros e passa para `next(error)`
- **Nunca** contém `if` de regra de negócio

```typescript
// BOM
export class CreateOrderController {
  async handle(req: Request, res: Response, next: NextFunction): Promise<void> {
    try {
      const body = createOrderSchema.parse(req.body)
      const useCase = new CreateOrderUseCase(new PrismaOrderRepository())
      const order = await useCase.execute(body)
      res.status(201).json(order)
    } catch (error) {
      next(error)
    }
  }
}

// RUIM — lógica de negócio no controller
export class CreateOrderController {
  async handle(req: Request, res: Response): Promise<void> {
    if (req.body.items.length === 0) {  // ← isso é regra de negócio, vai no use case
      res.status(400).json({ error: 'Pedido sem itens' })
      return
    }
  }
}
```

### Use Case

- Recebe dependências (repositories) por injeção no construtor
- Contém toda a lógica de negócio
- Lança `AppError` ou subclasses quando uma regra é violada
- Retorna dados do domínio — sem formatar para HTTP

```typescript
export class CreateOrderUseCase {
  constructor(private readonly orderRepository: IOrderRepository) {}

  async execute(input: CreateOrderInput): Promise<Order> {
    if (input.items.length === 0) {
      throw new ValidationError('ORDER_EMPTY', 'Pedido deve ter ao menos um item')
    }
    return this.orderRepository.create(input)
  }
}
```

### Repository

- Define a interface dentro do módulo (lado do use case)
- A implementação concreta fica em `infra/`
- Nunca lança erros de negócio — só erros de infraestrutura

```typescript
// Interface (dentro do módulo, ao lado do use case)
export interface IOrderRepository {
  create(input: CreateOrderInput): Promise<Order>
  findById(id: string): Promise<Order | null>
  findAll(): Promise<Order[]>
  update(id: string, data: Partial<Order>): Promise<Order>
}

// Implementação (em infra/)
export class PrismaOrderRepository implements IOrderRepository {
  async create(input: CreateOrderInput): Promise<Order> {
    return prisma.order.create({ data: input })
  }
}
```

## Injeção de dependência

Sem framework de DI. Instancie as dependências no controller ou em um arquivo de composição.

```typescript
// Em orders.routes.ts
const repository = new PrismaOrderRepository()
const useCase = new CreateOrderUseCase(repository)
const controller = new CreateOrderController(useCase)

router.post('/', validate(createOrderSchema), (req, res, next) =>
  controller.handle(req, res, next)
)
```

## Fluxo de erro entre camadas

Use Case lança `AppError` → Controller captura e passa para `next(error)` → Error middleware global formata e responde.

Nunca retorne erro direto no controller sem passar pelo `next`.
