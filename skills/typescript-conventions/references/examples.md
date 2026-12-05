# TypeScript convention examples

## Import sorting

```ts
// External module imports
import { betterAuth } from 'better-auth'
import { env } from 'cloudflare:workers'

// Internal monorepo imports
import { accountTable } from '@duckhub/db'
import { t } from '@duckhub/i18n'

// Alias and Relative imports within the current workspace
import { resolveDbContext } from '#composition'
import { MainMenu } from '../components/main-menu'
import { useCreateOwner } from './hooks/use-create-owner'
```

## Switch case blocks

```ts
// Correct: Braces give each branch its own scope
switch (action) {
  case 'start': {
    start()
    break
  }
  case 'stop': {
    stop()
    break
  }
  default: {
    handleUnknown()
  }
}

// Incorrect: Case bodies have no braces
switch (action) {
  case 'start':
    start()
    break
  case 'stop':
    stop()
    break
  default:
    handleUnknown()
}
```

## Interfaces and type aliases

```ts
// Correct: Use an interface for an object shape
interface MyInterface {
  firstName: string
  lastName: string
}

// Incorrect: Uses a type alias for a plain object shape
type MyType = {
  firstName: string
  lastName: string
}
```

## Undefined over null

```ts
// Correct: Use undefined for a missing value
interface MyInterface {
  firstName: string
  lastName: string | undefined
}

// Incorrect: Uses null for a missing value
interface MyInterface {
  firstName: string
  lastName: string | null
}
```

## Optional properties

```ts
// Correct: Allows omission or explicit undefined
interface MyInterface {
  firstName: string
  lastName?: string | undefined
}

// Incorrect: Allows null on an optional property
interface MyInterface {
  firstName: string
  lastName?: string | undefined | null
}
```

## Guard clauses

```ts
// Correct: Handle invalid or empty input with early returns
function processOrder(order: Order) {
  if (!order.isValid) {
    return
  }
  if (order.items.length === 0) {
    return
  }
  process(order)
}

// Incorrect: Nests the empty-input check inside the validity check
function processOrder(order: Order) {
  if (order.isValid) {
    if (order.items.length > 0) {
      process(order)
    }
  }
}
```

## Switch over complex conditionals

```ts
// Correct: Branch on one value with a switch
function getShippingCost(order: Order) {
  switch (order.tier) {
    case 'premium': {
      return 0
    }
    case 'standard': {
      return order.weight > 10 ? 15 : 5
    }
    case 'economy': {
      return 5
    }
    default: {
      return calculateDefaultCost(order)
    }
  }
}

// Incorrect: Repeats the tier check in an if/else chain
function getShippingCost(order: Order) {
  if (order.tier === 'premium') {
    return 0
  } else if (order.tier === 'standard') {
    if (order.weight > 10) {
      return 15
    } else {
      return 5
    }
  } else if (order.tier === 'economy') {
    return 5
  } else {
    return calculateDefaultCost(order)
  }
}
```

## Async code

```ts
// Correct: Await in the function body without a nested callback
async function loadOrderItems(orderId: string) {
  const order = await getOrder(orderId)
  return getItems(order.id)
}

// Incorrect: Uses a promise chain with a nested async callback
async function loadOrderItems(orderId: string) {
  return getOrder(orderId).then(async order => {
    return await getItems(order.id)
  })
}
```

## Pass only necessary arguments

```ts
// Correct: Pass only the value the function needs
createEnqueueEmailOtp(env.EMAIL_OTP_QUEUE)

// Correct: Use an options object for additional values
createEnqueueEmailOtp(env.EMAIL_OTP_QUEUE, { to, from, html })

// Correct: Alternatively, use the named arguments pattern instead of positional arguments.
createEnqueueEmailOtp({ queue, to, from, html })

// Incorrect: Passes the entire object
createEnqueueEmailOtp(env)
```
