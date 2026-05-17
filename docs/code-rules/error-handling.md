# Error Handling — Classes de Erro e Envelope de Resposta

## Envelope de resposta de erro

Todo erro retornado pela API segue o mesmo formato:

```json
{
  "error": {
    "code": "ORDER_NOT_FOUND",
    "message": "Pedido não encontrado",
    "details": null
  }
}
```

`code` é um identificador único em `UPPER_SNAKE_CASE` que o cliente pode usar para tratar o erro programaticamente. `message` é legível por humanos. `details` é opcional — usado em erros de validação para detalhar campo a campo.

## Hierarquia de classes de erro

```typescript
// src/shared/errors/app-error.ts
export abstract class AppError extends Error {
  abstract readonly statusCode: number
  abstract readonly code: string

  constructor(
    message: string,
    public readonly details?: unknown
  ) {
    super(message)
    this.name = this.constructor.name
  }
}
```

```typescript
// src/shared/errors/not-found-error.ts
import { AppError } from './app-error'

export class NotFoundError extends AppError {
  readonly statusCode = 404

  constructor(
    readonly code: string,
    message: string
  ) {
    super(message)
  }
}

// Uso: throw new NotFoundError('ORDER_NOT_FOUND', 'Pedido não encontrado')
```

```typescript
// src/shared/errors/validation-error.ts
export class ValidationError extends AppError {
  readonly statusCode = 400

  constructor(
    readonly code: string,
    message: string,
    details?: { field: string; message: string }[]
  ) {
    super(message, details)
  }
}
```

```typescript
// src/shared/errors/conflict-error.ts
export class ConflictError extends AppError {
  readonly statusCode = 409

  constructor(readonly code: string, message: string) {
    super(message)
  }
}
```

```typescript
// src/shared/errors/unauthorized-error.ts
export class UnauthorizedError extends AppError {
  readonly statusCode = 401

  constructor(message = 'Não autorizado') {
    super(message)
  }

  readonly code = 'UNAUTHORIZED'
}
```

## HTTP status codes por tipo de erro

| Classe | Status | Quando usar |
|---|---|---|
| `ValidationError` | 400 | Dados de entrada inválidos (Zod, regras de negócio de formato) |
| `UnauthorizedError` | 401 | Não autenticado |
| `ForbiddenError` | 403 | Autenticado mas sem permissão |
| `NotFoundError` | 404 | Recurso não encontrado |
| `ConflictError` | 409 | Estado conflitante (ex: pedido já pago, nome duplicado) |
| Erros inesperados | 500 | Qualquer erro não tratado — nunca exponha o stack trace |

## Error middleware global

Registrado **como último middleware** no `app.ts`:

```typescript
// src/shared/middlewares/error-handler.middleware.ts
import { Request, Response, NextFunction } from 'express'
import { AppError } from '../errors'

export function errorHandler(
  error: unknown,
  req: Request,
  res: Response,
  next: NextFunction  // obrigatório mesmo sem uso — Express exige 4 parâmetros
): void {
  if (error instanceof AppError) {
    res.status(error.statusCode).json({
      error: {
        code: error.code,
        message: error.message,
        details: error.details ?? null,
      },
    })
    return
  }

  // Erro inesperado — loga internamente, nunca expõe ao cliente
  console.error('[UnhandledError]', error)
  res.status(500).json({
    error: {
      code: 'INTERNAL_ERROR',
      message: 'Erro interno do servidor',
      details: null,
    },
  })
}
```

```typescript
// src/app.ts
import { errorHandler } from './shared/middlewares'

app.use('/orders', ordersRouter)
// ... outras rotas

app.use(errorHandler)  // SEMPRE o último middleware
```

## Regras de uso

**No use case:** lance `AppError` ou subclasse quando uma regra de negócio for violada.
```typescript
if (!order) throw new NotFoundError('ORDER_NOT_FOUND', 'Pedido não encontrado')
if (order.status === 'delivered') throw new ConflictError('ALREADY_DELIVERED', 'Pedido já foi entregue')
```

**No controller:** nunca faça `res.status(400).json(...)` manualmente para erros. Sempre passe para `next`:
```typescript
try {
  const result = await useCase.execute(body)
  res.status(200).json(result)
} catch (error) {
  next(error)  // o error middleware cuida do formato
}
```

**Nunca:**
- Retornar stack trace para o cliente
- Usar `res.json({ error: 'alguma coisa' })` fora do padrão do envelope
- Deixar uma Promise rejeitada sem `.catch()` ou `try/catch`
- Criar códigos de erro genéricos como `'ERROR'` ou `'FAILED'` — seja específico
