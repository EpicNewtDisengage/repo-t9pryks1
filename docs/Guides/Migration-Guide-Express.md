# Migration Guide: Express to Fastify

This guide helps developers migrate existing Express applications to
Fastify. It covers common patterns found in Express applications and
their Fastify equivalents.

## Why Migrate?

Fastify provides significant advantages over Express:

- **Performance**: Fastify can handle significantly more requests per
  second with lower latency.
- **Schema-based validation**: Built-in request/response validation
  using JSON Schema.
- **Logging**: Integrated structured logging with
  [Pino](https://github.com/pinojs/pino).
- **Plugin system**: Powerful encapsulation model for organizing code.
- **TypeScript**: First-class TypeScript support.
- **Developer experience**: Better error messages, lifecycle hooks, and
  a rich ecosystem.

## Installation

Replace Express with Fastify in your dependencies:

```sh
npm remove express
npm i fastify
```

## Application Setup

### Express

```js
const express = require('express')
const app = express()

app.listen(3000, () => {
  console.log('Server listening on port 3000')
})
```

### Fastify

```js
const fastify = require('fastify')({ logger: true })

fastify.listen({ port: 3000 }, (err, address) => {
  if (err) {
    fastify.log.error(err)
    process.exit(1)
  }
})
```

Fastify enables structured logging by default. The `logger: true`
option activates [Pino](https://github.com/pinojs/pino) for
high-performance JSON logging.

## Routing

### Basic Routes

#### Express

```js
app.get('/', (req, res) => {
  res.json({ hello: 'world' })
})

app.post('/users', (req, res) => {
  const user = req.body
  res.status(201).json(user)
})
```

#### Fastify

```js
fastify.get('/', (request, reply) => {
  return { hello: 'world' }
})

fastify.post('/users', (request, reply) => {
  const user = request.body
  reply.code(201)
  return user
})
```

Key differences:
- Return the payload directly instead of calling `res.json()`.
- Use `reply.code()` instead of `res.status()`.
- The request and reply objects are named `request` and `reply`
  (not `req` and `res`).

### Route Parameters

#### Express

```js
app.get('/users/:id', (req, res) => {
  const { id } = req.params
  res.json({ id })
})
```

#### Fastify

```js
fastify.get('/users/:id', (request, reply) => {
  const { id } = request.params
  return { id }
})
```

Route parameters work the same way. However, Fastify encourages adding
a schema for validation:

```js
fastify.get('/users/:id', {
  schema: {
    params: {
      type: 'object',
      properties: {
        id: { type: 'string' }
      },
      required: ['id']
    }
  }
}, (request, reply) => {
  const { id } = request.params
  return { id }
})
```

### Route Shorthand Options

In Fastify, you can pass an options object as the second argument to
attach schema, hooks, and other configurations per route:

```js
fastify.post('/users', {
  schema: {
    body: {
      type: 'object',
      properties: {
        name: { type: 'string' },
        email: { type: 'string', format: 'email' }
      },
      required: ['name', 'email']
    },
    response: {
      201: {
        type: 'object',
        properties: {
          id: { type: 'string' },
          name: { type: 'string' },
          email: { type: 'string' }
        }
      }
    }
  }
}, (request, reply) => {
  const user = createUser(request.body)
  reply.code(201)
  return user
})
```

## Middleware

Express relies heavily on middleware. Fastify uses
[hooks](../Reference/Hooks.md) and
[plugins](../Reference/Plugins.md) instead.

### Application-Level Middleware

#### Express

```js
app.use((req, res, next) => {
  console.log(`${req.method} ${req.url}`)
  next()
})
```

#### Fastify

```js
fastify.addHook('onRequest', (request, reply, done) => {
  request.log.info({ url: request.url, method: request.method })
  done()
})
```

Or with async/await:

```js
fastify.addHook('onRequest', async (request, reply) => {
  request.log.info({ url: request.url, method: request.method })
})
```

### Using Existing Express Middleware

If you need to reuse existing Express middleware,
[`@fastify/express`](https://github.com/fastify/fastify-express) or
[`@fastify/middie`](https://github.com/fastify/middie) provide
compatibility layers:

```js
await fastify.register(require('@fastify/middie'))
fastify.use(require('cors')())
```

However, prefer native Fastify plugins when available. See the
[Middleware](../Reference/Middleware.md) reference for details.

### Common Middleware Replacements

| Express Middleware | Fastify Plugin |
|--------------------|----------------|
| `cors` | [`@fastify/cors`](https://github.com/fastify/fastify-cors) |
| `helmet` | [`@fastify/helmet`](https://github.com/fastify/fastify-helmet) |
| `serve-static` | [`@fastify/static`](https://github.com/fastify/fastify-static) |
| `body-parser` | Built-in (JSON and text parsing included) |
| `cookie-parser` | [`@fastify/cookie`](https://github.com/fastify/fastify-cookie) |
| `express-session` | [`@fastify/session`](https://github.com/fastify/session) |
| `multer` | [`@fastify/multipart`](https://github.com/fastify/fastify-multipart) |
| `compression` | [`@fastify/compress`](https://github.com/fastify/fastify-compress) |
| `express-rate-limit` | [`@fastify/rate-limit`](https://github.com/fastify/fastify-rate-limit) |

## Request and Reply

### Accessing Request Data

| Express | Fastify |
|---------|---------|
| `req.body` | `request.body` |
| `req.query` | `request.query` |
| `req.params` | `request.params` |
| `req.headers` | `request.headers` |
| `req.ip` | `request.ip` |
| `req.hostname` | `request.hostname` |
| `req.method` | `request.method` |
| `req.url` | `request.url` |

### Sending Responses

#### Express

```js
// JSON response
res.json({ message: 'ok' })

// Status code + JSON
res.status(201).json({ id: 1 })

// Set header
res.set('X-Custom-Header', 'value')

// Redirect
res.redirect('/new-path')

// Send a specific content type
res.type('text/html').send('<h1>Hello</h1>')
```

#### Fastify

```js
// JSON response (automatic serialization)
return { message: 'ok' }

// Status code + JSON
reply.code(201)
return { id: 1 }

// Set header
reply.header('X-Custom-Header', 'value')
return { message: 'ok' }

// Redirect
reply.redirect('/new-path')

// Send a specific content type
reply.type('text/html')
return '<h1>Hello</h1>'
```

## Error Handling

### Express

```js
// Throw in route
app.get('/error', (req, res, next) => {
  next(new Error('Something went wrong'))
})

// Error-handling middleware
app.use((err, req, res, next) => {
  console.error(err.stack)
  res.status(500).json({ error: err.message })
})
```

### Fastify

```js
// Throw in route
fastify.get('/error', (request, reply) => {
  throw new Error('Something went wrong')
})

// Custom error handler
fastify.setErrorHandler((error, request, reply) => {
  request.log.error(error)
  reply.code(error.statusCode || 500)
  return { error: error.message }
})
```

Fastify also provides a built-in
[`httpErrors`](../Reference/Errors.md) integration for standard HTTP
errors:

```js
fastify.get('/not-found', (request, reply) => {
  reply.callNotFound()
})

fastify.get('/unauthorized', (request, reply) => {
  reply.code(401)
  return { error: 'Unauthorized' }
})
```

## Plugins (Replacing Express Routers)

Express uses `Router` to organize code into modules. Fastify uses
[plugins](../Reference/Plugins.md) with built-in encapsulation.

### Express Router

```js
// routes/users.js
const router = require('express').Router()

router.get('/', (req, res) => {
  res.json([{ id: 1, name: 'Alice' }])
})

router.get('/:id', (req, res) => {
  res.json({ id: req.params.id, name: 'Alice' })
})

module.exports = router

// app.js
app.use('/users', require('./routes/users'))
```

### Fastify Plugin

```js
// routes/users.js
async function userRoutes(fastify, options) {
  fastify.get('/', (request, reply) => {
    return [{ id: 1, name: 'Alice' }]
  })

  fastify.get('/:id', (request, reply) => {
    return { id: request.params.id, name: 'Alice' }
  })
}

module.exports = userRoutes

// app.js
fastify.register(require('./routes/users'), { prefix: '/users' })
```

Fastify plugins provide encapsulation. Decorators, hooks, and plugins
registered inside a plugin are scoped to that context. Use
[`fastify-plugin`](https://github.com/fastify/fastify-plugin) to break
encapsulation when needed (e.g., for shared decorators). See
[Encapsulation](../Reference/Encapsulation.md) for more details.

## Hooks (Replacing Middleware Chains)

Fastify [hooks](../Reference/Hooks.md) provide more granular control
than Express middleware. They map to specific points in the
[request lifecycle](../Reference/Lifecycle.md):

| Purpose | Express | Fastify Hook |
|---------|---------|--------------|
| Before routing | `app.use(...)` | `onRequest` |
| After parsing | — | `preParsing` |
| Before validation | — | `preValidation` |
| Before handler | — | `preHandler` |
| Before serialization | — | `preSerialization` |
| After response sent | — | `onResponse` |
| On error | error middleware | `onError` |
| On timeout | — | `onTimeout` |

### Authentication Example

#### Express

```js
function authenticate(req, res, next) {
  const token = req.headers.authorization
  if (!token) {
    return res.status(401).json({ error: 'Unauthorized' })
  }
  req.user = verifyToken(token)
  next()
}

app.get('/profile', authenticate, (req, res) => {
  res.json(req.user)
})
```

#### Fastify

```js
fastify.decorate('authenticate', async (request, reply) => {
  const token = request.headers.authorization
  if (!token) {
    reply.code(401)
    throw new Error('Unauthorized')
  }
  request.user = verifyToken(token)
})

fastify.get('/profile', {
  preHandler: [fastify.authenticate]
}, (request, reply) => {
  return request.user
})
```

## Decorators

Fastify uses [decorators](../Reference/Decorators.md) to extend the
server, request, or reply instances. This replaces patterns such as
attaching properties to `req` in Express.

### Express

```js
app.use((req, res, next) => {
  req.db = databaseConnection
  next()
})

app.get('/users', (req, res) => {
  const users = req.db.query('SELECT * FROM users')
  res.json(users)
})
```

### Fastify

```js
fastify.decorate('db', databaseConnection)

fastify.get('/users', (request, reply) => {
  const users = fastify.db.query('SELECT * FROM users')
  return users
})
```

Or use `decorateRequest` for per-request properties:

```js
fastify.decorateRequest('user', null)

fastify.addHook('preHandler', async (request, reply) => {
  request.user = await getUserFromToken(request.headers.authorization)
})
```

## Validation and Serialization

Fastify provides built-in [validation and
serialization](../Reference/Validation-and-Serialization.md) using
JSON Schema. This replaces libraries like `joi`, `express-validator`,
or manual validation in Express.

### Express (with manual validation)

```js
app.post('/users', (req, res) => {
  const { name, email, age } = req.body
  if (!name || !email) {
    return res.status(400).json({ error: 'Name and email required' })
  }
  if (age && typeof age !== 'number') {
    return res.status(400).json({ error: 'Age must be a number' })
  }
  // Create user...
  res.status(201).json({ name, email, age })
})
```

### Fastify (with JSON Schema)

```js
fastify.post('/users', {
  schema: {
    body: {
      type: 'object',
      properties: {
        name: { type: 'string' },
        email: { type: 'string', format: 'email' },
        age: { type: 'integer', minimum: 0 }
      },
      required: ['name', 'email']
    },
    response: {
      201: {
        type: 'object',
        properties: {
          name: { type: 'string' },
          email: { type: 'string' },
          age: { type: 'integer' }
        }
      }
    }
  }
}, (request, reply) => {
  reply.code(201)
  return request.body
})
```

Fastify validates the request automatically and returns a `400` error
with details if validation fails. The response schema also enables
serialization performance improvements through
[`fast-json-stringify`](https://github.com/fastify/fast-json-stringify).

## Serving Static Files

### Express

```js
const path = require('node:path')
app.use(express.static(path.join(__dirname, 'public')))
```

### Fastify

```js
const path = require('node:path')
fastify.register(require('@fastify/static'), {
  root: path.join(__dirname, 'public')
})
```

## Template Rendering

### Express

```js
app.set('view engine', 'ejs')
app.set('views', './views')

app.get('/', (req, res) => {
  res.render('index', { title: 'Home' })
})
```

### Fastify

```js
fastify.register(require('@fastify/view'), {
  engine: { ejs: require('ejs') },
  root: './views'
})

fastify.get('/', (request, reply) => {
  return reply.view('index.ejs', { title: 'Home' })
})
```

## 404 Handling

### Express

```js
app.use((req, res) => {
  res.status(404).json({ error: 'Not Found' })
})
```

### Fastify

```js
fastify.setNotFoundHandler((request, reply) => {
  reply.code(404)
  return { error: 'Not Found' }
})
```

## Testing

Express apps typically require starting the server for integration
tests. Fastify provides a built-in `inject` method for lightweight
testing without binding to a port.

### Express (with supertest)

```js
const request = require('supertest')
const app = require('./app')

test('GET / returns hello', async () => {
  const res = await request(app).get('/')
  expect(res.status).toBe(200)
  expect(res.body).toEqual({ hello: 'world' })
})
```

### Fastify (with inject)

```js
const buildApp = require('./app')

test('GET / returns hello', async () => {
  const app = buildApp()
  const res = await app.inject({
    method: 'GET',
    url: '/'
  })
  expect(res.statusCode).toBe(200)
  expect(JSON.parse(res.payload)).toEqual({ hello: 'world' })
})
```

See the [Testing](./Testing.md) guide for comprehensive testing
patterns.

## TypeScript

Fastify has first-class TypeScript support. Unlike Express, which
requires `@types/express`, Fastify ships its type definitions built-in.

```ts
import Fastify, { FastifyRequest, FastifyReply } from 'fastify'

const fastify = Fastify({ logger: true })

interface UserParams {
  id: string
}

fastify.get<{ Params: UserParams }>(
  '/users/:id',
  async (request, reply) => {
    const { id } = request.params // typed as string
    return { id }
  }
)
```

See the [TypeScript](../Reference/TypeScript.md) reference for full
details.

## Migration Strategy

A gradual migration is recommended:

1. **Start with `@fastify/express`**: Register your existing Express
   middleware and routes using the compatibility layer. This allows
   Fastify to run Express middleware with `fastify.use()`.

2. **Convert routes incrementally**: Move routes one by one from Express
   `Router` modules into Fastify plugins.

3. **Replace middleware with hooks**: Swap Express middleware functions
   for Fastify lifecycle hooks.

4. **Replace middleware with plugins**: Swap community Express
   middleware (e.g., `cors`, `helmet`) for their Fastify equivalents
   from the [ecosystem](./Ecosystem.md).

5. **Add schemas**: Add JSON Schema validation to routes for improved
   performance and automatic validation.

6. **Remove compatibility layer**: Once all routes and middleware are
   converted, remove `@fastify/express` or `@fastify/middie`.

## Key Differences Summary

| Concept | Express | Fastify |
|---------|---------|---------|
| Middleware | `app.use(fn)` | Hooks / Plugins |
| Routing modules | `express.Router()` | `fastify.register()` |
| Body parsing | `body-parser` middleware | Built-in |
| Validation | Manual / external libs | JSON Schema (built-in) |
| Serialization | `res.json()` | Automatic / `fast-json-stringify` |
| Error handling | Error middleware | `setErrorHandler` |
| Logging | External (morgan, etc.) | Built-in (Pino) |
| 404 handling | Catch-all middleware | `setNotFoundHandler` |
| Testing | `supertest` | `inject` method |
| TypeScript | `@types/express` | Built-in types |
| Encapsulation | None | Plugin-based scoping |

## Further Reading

- [Getting Started](./Getting-Started.md)
- [Plugins Guide](./Plugins-Guide.md)
- [Hooks](../Reference/Hooks.md)
- [Lifecycle](../Reference/Lifecycle.md)
- [Validation and Serialization](../Reference/Validation-and-Serialization.md)
- [Encapsulation](../Reference/Encapsulation.md)
- [Ecosystem](./Ecosystem.md)
