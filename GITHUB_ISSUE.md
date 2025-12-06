# GitHub Issue: Nuxt 4 generates incorrect import paths for workspace packages containing Prisma Client

## 🐛 Bug Report

### Description

When using Prisma Client in a pnpm monorepo workspace package, Nuxt 4 generates incorrect import paths in `.nuxt/dev/index.mjs`. Instead of respecting the workspace package name and its `exports` field, Nuxt resolves and hard-codes the deep internal path to the generated Prisma Client directory.

### Reproduction

Repository: [Add your repository URL here]

**Steps to reproduce:**

1. Clone the reproduction repository
2. Run `pnpm install`
3. Run `pnpm db:generate` to generate Prisma Client
4. Run `pnpm dev` to start Nuxt dev server
5. Check `apps/example-nuxt-app/.nuxt/dev/index.mjs` around line 8

### Expected Behavior

The generated `.nuxt/dev/index.mjs` should contain:

```js
import { PrismaClient } from 'prisma-example';
```

This respects:
- The workspace package structure
- The package's `exports` field
- Proper module encapsulation

### Actual Behavior

The generated `.nuxt/dev/index.mjs` contains:

```js
import { PrismaClient } from '../../../../../../../../../packages/prisma-example/src/generated/client';
```

This is problematic because:
1. ❌ It bypasses the package's `exports` field definition
2. ❌ It exposes internal implementation details
3. ❌ It creates fragile deep relative paths (10 levels!)
4. ❌ It breaks package encapsulation
5. ❌ It may fail in different directory structures or environments

### Monorepo Structure

```
.
├── apps/
│   └── example-nuxt-app/          # Nuxt 4 application
│       ├── prisma-client.ts       # imports from 'prisma-example'
│       ├── server/
│       │   └── api/
│       │       └── test.ts        # uses prisma-client.ts
│       └── package.json           # depends on "prisma-example": "workspace:*"
├── packages/
│   └── prisma-example/            # Workspace package
│       ├── prisma/
│       │   └── schema.prisma      # output = "../src/generated/client"
│       ├── src/
│       │   ├── index.ts           # exports from './generated/client'
│       │   └── generated/
│       │       └── client/        # Generated Prisma Client
│       └── package.json           # exports: { ".": "./src/index.ts" }
└── pnpm-workspace.yaml
```

### Key Configuration Files

**`packages/prisma-example/package.json`:**
```json
{
  "name": "prisma-example",
  "type": "module",
  "exports": {
    ".": "./src/index.ts"
  },
  "dependencies": {
    "@prisma/client": "^6.0.0"
  },
  "devDependencies": {
    "prisma": "^6.0.0"
  }
}
```

**`packages/prisma-example/src/index.ts`:**
```typescript
export * from './generated/client'
```

**`packages/prisma-example/prisma/schema.prisma`:**
```prisma
generator client {
  provider = "prisma-client-js"
  output   = "../src/generated/client"
}

datasource db {
  provider = "sqlite"
  url      = env("DATABASE_URL")
}

// ... models
```

**`apps/example-nuxt-app/package.json`:**
```json
{
  "name": "example-nuxt-app",
  "dependencies": {
    "nuxt": "^4.2.1",
    "prisma-example": "workspace:*"
  }
}
```

**`apps/example-nuxt-app/prisma-client.ts`:**
```typescript
import { PrismaClient } from 'prisma-example'  // ✅ Correct import

export const prisma = new PrismaClient()
```

**`apps/example-nuxt-app/server/api/test.ts`:**
```typescript
import { prisma } from '~~/prisma-client'

console.log(prisma);
```

### Environment

- **Nuxt**: 4.2.1
- **Vue**: 3.5.25
- **Prisma**: 6.19.0
- **@prisma/client**: 6.19.0
- **pnpm**: 10.12.3
- **Node.js**: 23.3.0
- **OS**: macOS (darwin 25.1.0)

### Additional Context

This issue appears to be related to how Nuxt's build process resolves module paths during development. The module resolution seems to follow symlinks or resolve to the actual file location rather than respecting the package name and exports field.

This pattern works correctly in other build tools (Vite, esbuild) and only manifests in Nuxt's dev mode compilation.

### Workaround

Currently, no known workaround exists without modifying the Nuxt build internals or restructuring the monorepo.

### Related Issues

- This might be related to how `vite-node` or `nitro` resolves workspace dependencies
- Similar issues might exist with other packages that generate code in nested directories

---

**Would appreciate any guidance on:**
1. Is this expected behavior or a bug?
2. Is there a recommended way to structure Prisma in a Nuxt monorepo?
3. Are there any Nuxt config options to control module resolution for workspace packages?

Thank you! 🙏

