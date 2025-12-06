# Nuxt + Prisma Monorepo Issue Reproduction

This repository reproduces a bug in Nuxt 4 when using Prisma in a pnpm monorepo setup.

## 🐛 Issue Description

When running `pnpm dev` in a Nuxt 4 application that imports from a local workspace package containing Prisma Client, the generated `.nuxt/dev/index.mjs` file contains incorrect import paths.

**Expected:** 
```js
import { PrismaClient } from 'prisma-example'
```

**Actual (in `.nuxt/dev/index.mjs:8`):**
```js
import { PrismaClient } from '../../../../../../../../../packages/prisma-example/src/generated/client';
```

The path resolves directly to the internal generated Prisma client directory instead of using the workspace package name, causing module resolution issues.

## 🔴 Error

When visiting http://localhost:3000 after running `pnpm dev`, the following error occurs:

```
Error: Cannot find module '/packages/prisma-example/src/generated/client' imported from /Users/xuzuodong/javascript-projects/personal/nuxt-reproduct-prisma-monorepo-issue/apps/example-nuxt-app/.nuxt/dev/index.mjs
```

## Project Structure

```
.
├── apps/
│   └── example-nuxt-app/     # Nuxt 4 应用
├── packages/
│   └── prisma-example/        # Prisma 6 包 (schema + client)
├── pnpm-workspace.yaml        # pnpm workspace 配置
└── package.json               # 根 package.json
```

## Steps to Reproduce

1. Clone this repository
2. Install dependencies:
```bash
pnpm install
```

3. Generate Prisma Client:
```bash
pnpm db:generate
```

4. Start Nuxt dev server (this will trigger the bug):
```bash
pnpm dev
```

5. Visit http://localhost:3000 in your browser
6. Check the error in the console
7. Inspect the generated file `apps/example-nuxt-app/.nuxt/dev/index.mjs` around line 8

**Expected behavior:** The import should use the workspace package name `prisma-example`

**Actual behavior:** The import path is resolved to the deep internal path `../../../../../../../../../packages/prisma-example/src/generated/client`

## Key Files

### Workspace Package: `packages/prisma-example`

```json
{
  "name": "prisma-example",
  "exports": {
    ".": "./src/index.ts"
  }
}
```

**`src/index.ts`:**
```typescript
export * from './generated/client'
```

The Prisma Client is generated to `src/generated/client/` via the schema configuration.

### Nuxt App: `apps/example-nuxt-app`

**`package.json`:**
```json
{
  "dependencies": {
    "prisma-example": "workspace:*"
  }
}
```

**`prisma-client.ts`:**
```typescript
import { PrismaClient } from 'prisma-example'
export const prisma = new PrismaClient()
```

**`server/api/test.ts`:**
```typescript
import { prisma } from '~~/prisma-client'
console.log(prisma);
```

## Environment

- **Nuxt**: 4.2.1
- **Prisma**: 6.19.0
- **pnpm**: 10.12.3
- **Node.js**: v23.3.0 (or your version)
- **Package Manager**: pnpm workspace

## Problematic Generated Code

When running `pnpm dev`, Nuxt generates `apps/example-nuxt-app/.nuxt/dev/index.mjs` with:

```js
import { PrismaClient } from '../../../../../../../../../packages/prisma-example/src/generated/client';
```

This bypasses the workspace package exports and directly references internal implementation details, which:
1. Breaks the package encapsulation
2. Creates fragile deep relative paths
3. Causes module resolution failures ("Cannot find module")

## Expected Behavior

The generated import should respect the workspace package structure and use:

```js
import { PrismaClient } from 'prisma-example';
```

This would properly resolve through the package's `exports` field defined in `packages/prisma-example/package.json`.

