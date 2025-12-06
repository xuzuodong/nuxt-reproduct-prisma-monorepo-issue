# 🐛 Bug Report: Incorrect Import Path Resolution for Workspace Packages in Generated `.nuxt/dev/index.mjs`

## Description

When using Nuxt 4 in a pnpm monorepo with a workspace package that exports Prisma Client, the generated `.nuxt/dev/index.mjs` file contains incorrect import paths. Instead of using the workspace package name, Nuxt resolves the import to a deep relative path pointing directly to internal generated files, causing module resolution failures.

## Reproduction

Repository: **[Your GitHub Repo URL Here]**

### Steps to Reproduce

1. Clone the reproduction repository
2. Run `pnpm install`
3. Run `pnpm db:generate` (to generate Prisma Client)
4. Run `pnpm dev` (start Nuxt dev server)
5. Visit http://localhost:3000
6. Observe the error in the browser/console
7. Check `apps/example-nuxt-app/.nuxt/dev/index.mjs` line 8

### Expected Behavior

The generated import in `.nuxt/dev/index.mjs` should use the workspace package name:

```js
import { PrismaClient } from 'prisma-example';
```

### Actual Behavior

The generated import uses a deep relative path:

```js
import { PrismaClient } from '../../../../../../../../../packages/prisma-example/src/generated/client';
```

This causes a runtime error:

```
Error: Cannot find module '/packages/prisma-example/src/generated/client' 
imported from /Users/xuzuodong/javascript-projects/personal/nuxt-reproduct-prisma-monorepo-issue/apps/example-nuxt-app/.nuxt/dev/index.mjs
```

## Project Structure

```
monorepo/
├── apps/
│   └── example-nuxt-app/          # Nuxt 4 app
│       ├── package.json           # depends on "prisma-example": "workspace:*"
│       ├── prisma-client.ts       # imports from 'prisma-example'
│       └── server/
│           └── api/
│               └── test.ts        # uses prisma from prisma-client.ts
├── packages/
│   └── prisma-example/            # Workspace package
│       ├── package.json           # exports: { ".": "./src/index.ts" }
│       ├── src/
│       │   ├── index.ts           # re-exports from './generated/client'
│       │   └── generated/
│       │       └── client/        # Prisma Client (generated)
│       └── prisma/
│           └── schema.prisma      # generator output = "../src/generated/client"
└── pnpm-workspace.yaml
```

### Key Configuration

**`packages/prisma-example/package.json`:**
```json
{
  "name": "prisma-example",
  "type": "module",
  "exports": {
    ".": "./src/index.ts"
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
```

**`apps/example-nuxt-app/package.json`:**
```json
{
  "dependencies": {
    "nuxt": "^4.2.1",
    "prisma-example": "workspace:*"
  }
}
```

**`apps/example-nuxt-app/prisma-client.ts`:**
```typescript
import { PrismaClient } from 'prisma-example'
export const prisma = new PrismaClient()
```

**`apps/example-nuxt-app/server/api/test.ts`:**
```typescript
import { prisma } from '~~/prisma-client'
console.log(prisma);
```

## Environment

- **Nuxt**: 4.2.1
- **Vue**: 3.5.25
- **Prisma**: 6.19.0
- **@prisma/client**: 6.19.0
- **pnpm**: 10.12.3
- **Node**: v23.3.0
- **OS**: macOS (darwin 25.1.0)

## Analysis

The issue occurs because Nuxt's build process resolves the `prisma-example` import transitively through its exports until it reaches the actual Prisma Client files, then generates a relative path from `.nuxt/dev/index.mjs` to those files instead of preserving the original package name.

This behavior:
1. ❌ Breaks package encapsulation (bypasses the `exports` field)
2. ❌ Creates brittle relative paths that fail at runtime
3. ❌ Violates workspace package conventions
4. ❌ Makes the code non-portable across different monorepo structures

## Workaround

None found yet. The relative path generated is incorrect and causes runtime errors.

## Related

This might be related to how Nuxt handles workspace protocol dependencies or how it resolves transitive imports during the build process.

## Additional Context

This issue specifically manifests when:
- Using pnpm workspaces
- A workspace package re-exports from generated code (like Prisma Client)
- The Nuxt app imports from that workspace package
- Running in dev mode (`nuxi dev`)

The problem does not occur with regular npm packages, only with `workspace:*` dependencies.

---

Would appreciate any guidance on:
1. Is this expected behavior?
2. Is there a configuration option to preserve workspace package names in generated imports?
3. Should Nuxt respect the `exports` field of workspace packages?

Thank you! 🙏

