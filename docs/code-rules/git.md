# Git — Conventional Commits e Fluxo de Branches

## Conventional Commits

Todo commit segue o formato:

```
<tipo>(<escopo>): <descrição curta em imperativo>
```

### Tipos aceitos

| Tipo | Quando usar |
|---|---|
| `feat` | Nova funcionalidade visível ao usuário ou ao consumidor da API |
| `fix` | Correção de bug |
| `refactor` | Mudança de código que não adiciona feature nem corrige bug |
| `test` | Adiciona ou corrige testes |
| `chore` | Atualização de deps, configurações, scripts — sem mudança de lógica |
| `docs` | Apenas documentação |
| `perf` | Melhoria de performance mensurável |

### Escopo obrigatório

O escopo identifica o módulo ou área afetada. Use o nome do módulo em kebab-case:

```
feat(orders): add create order use case
fix(payments): handle pix validation timeout
refactor(orders): extract status transition logic to use case
test(orders): add integration test for GET /orders/:id
chore(deps): upgrade prisma to 5.14
docs(architecture): add sequence diagram for order flow
```

### Regras de escrita

- **Imperativo**: "add", "fix", "remove" — não "added", "fixing", "removes"
- **Minúsculo**: nunca capitalize a descrição
- **Sem ponto final**
- **Máximo 72 caracteres** na primeira linha
- Corpo do commit (opcional) separado por linha em branco, em português ou inglês

### Breaking changes

Use `!` após o tipo/escopo e descreva a quebra no rodapé:

```
feat(orders)!: change order status enum values

BREAKING CHANGE: status 'waiting_payment' renamed to 'pending_payment'.
Clients must update their status handling.
```

## Branch naming

```
feat/orders-kanban
fix/payment-pix-validation
refactor/order-repository-prisma
test/orders-integration
chore/upgrade-prisma
```

Regra: `<tipo>/<modulo>-<descricao-curta-em-kebab>`.

## Regras de commit

**Um commit = uma mudança atômica.**

Bons exemplos de atomicidade:
- Um use case novo + seus testes = **um commit** (`feat(orders): add update order status use case`)
- Correção de bug + teste que reproduz = **um commit** (`fix(orders): prevent duplicate order creation`)
- Refactor de uma função = **um commit** (`refactor(shared): simplify error envelope builder`)

**Nunca commite:**
- Código comentado
- `console.log` de debug
- `TODO` sem número de issue associada
- Arquivos `.env` com valores reais
- Arquivos gerados pelo build (`dist/`)

## Verificação antes de commitar

```bash
# Verificar o que está sendo commitado
git diff --staged

# Garantir que os tipos compilam
npx tsc --noEmit

# Rodar os testes relacionados ao que foi alterado
npx vitest run --reporter=verbose
```

## Mensagens ruins vs boas

```
# RUINS
fix stuff
wip
update orders
ajustes no controller
feat: add things

# BOAS
feat(orders): add create order use case with zod validation
fix(orders): return 404 when order not found instead of 500
refactor(shared): extract error envelope builder to helper function
test(orders): add supertest coverage for POST /orders endpoint
```
