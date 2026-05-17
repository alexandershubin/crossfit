# Phase 0A: Monorepo & Backend Skeleton Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Working Turborepo monorepo with Docker Compose local infrastructure, NestJS API skeleton with a `/health` endpoint, root TypeScript/ESLint/Prettier configs, and GitHub Actions CI that runs lint + typecheck + test.

**Architecture:** pnpm + Turborepo monorepo. `apps/` for runnable apps (only `api` in this plan), `packages/` for shared libraries (`eslint-config`, `shared`). PostgreSQL 16 + Redis 7 via Docker Compose for local dev. NestJS 10 backend in TypeScript strict mode with Jest tests. CI runs on push and PR.

**Tech Stack:** Node.js 20 LTS, pnpm 9, Turborepo 2, TypeScript 5.5+, NestJS 10, Jest 29, PostgreSQL 16, Redis 7, Docker Compose v2, GitHub Actions, ESLint 9 (flat config), Prettier 3.

---

## File Structure

After this plan, repo layout will be:

```
crossfit/
├── .editorconfig                       — editor settings
├── .env.example                        — env template
├── .gitignore                          — already exists from earlier commit
├── .nvmrc                              — Node version pin
├── .prettierrc.json                    — Prettier config
├── docker-compose.yml                  — Postgres + Redis services
├── package.json                        — root, pnpm workspaces
├── pnpm-workspace.yaml                 — workspace declaration
├── tsconfig.base.json                  — base TS config extended by apps
├── turbo.json                          — Turborepo task pipelines
├── .github/
│   └── workflows/
│       └── ci.yml                      — lint + typecheck + test
├── apps/
│   └── api/
│       ├── package.json
│       ├── tsconfig.json               — extends ../../tsconfig.base.json
│       ├── nest-cli.json
│       ├── jest.config.ts
│       ├── eslint.config.mjs
│       └── src/
│           ├── main.ts                 — NestJS bootstrap
│           ├── app.module.ts           — root module
│           └── health/
│               ├── health.module.ts
│               ├── health.controller.ts
│               └── health.controller.spec.ts
├── packages/
│   ├── eslint-config/
│   │   ├── package.json
│   │   └── index.mjs                   — shared ESLint flat config
│   └── shared/
│       ├── package.json
│       ├── tsconfig.json
│       └── src/
│           └── index.ts                — empty barrel for now
└── docs/
    └── superpowers/                    — already exists
```

**Responsibilities by file:**
- `package.json` (root) — workspace orchestration via pnpm, runs Turborepo
- `pnpm-workspace.yaml` — tells pnpm which folders are workspaces
- `turbo.json` — defines `dev`/`build`/`lint`/`typecheck`/`test` pipelines and their dependencies
- `tsconfig.base.json` — strict TS config inherited by all packages/apps
- `docker-compose.yml` — local Postgres + Redis, isolated network, named volumes
- `apps/api/src/main.ts` — NestJS bootstrap with Helmet and CORS
- `apps/api/src/health/health.controller.ts` — single GET `/health` endpoint
- `packages/eslint-config/index.mjs` — shared lint rules, consumed by apps
- `packages/shared/src/index.ts` — placeholder for shared TS types (used in 0B+)
- `.github/workflows/ci.yml` — runs `pnpm install`, `pnpm lint`, `pnpm typecheck`, `pnpm test`

---

## Task 1: Initialize pnpm workspace at repo root

**Files:**
- Create: `package.json`
- Create: `pnpm-workspace.yaml`
- Create: `.nvmrc`

- [ ] **Step 1: Verify Node 20 LTS is available**

Run: `node --version`
Expected: `v20.x.x` (any patch version). If not 20.x, install via `nvm install 20 && nvm use 20`.

- [ ] **Step 2: Create `.nvmrc`**

Create file `.nvmrc`:

```
20
```

- [ ] **Step 3: Verify pnpm 9+ is installed**

Run: `pnpm --version`
Expected: `9.x.x` or higher. If not installed: `npm install -g pnpm@9`.

- [ ] **Step 4: Create root `package.json`**

Create file `package.json`:

```json
{
  "name": "crossfit-coach-platform",
  "version": "0.0.0",
  "private": true,
  "packageManager": "pnpm@9.12.0",
  "engines": {
    "node": ">=20.0.0",
    "pnpm": ">=9.0.0"
  },
  "scripts": {
    "dev": "turbo run dev",
    "build": "turbo run build",
    "lint": "turbo run lint",
    "typecheck": "turbo run typecheck",
    "test": "turbo run test",
    "format": "prettier --write ."
  },
  "devDependencies": {
    "prettier": "^3.3.3",
    "turbo": "^2.1.3",
    "typescript": "^5.5.4"
  }
}
```

- [ ] **Step 5: Create `pnpm-workspace.yaml`**

Create file `pnpm-workspace.yaml`:

```yaml
packages:
  - "apps/*"
  - "packages/*"
```

- [ ] **Step 6: Run `pnpm install` to bootstrap**

Run: `pnpm install`
Expected: completes without errors; creates `pnpm-lock.yaml` and `node_modules/`.

- [ ] **Step 7: Commit**

```bash
git add package.json pnpm-workspace.yaml pnpm-lock.yaml .nvmrc
git commit -m "chore: initialize pnpm workspace + Node 20 pin"
```

---

## Task 2: Add Turborepo configuration

**Files:**
- Create: `turbo.json`

- [ ] **Step 1: Create `turbo.json` with pipelines**

Create file `turbo.json`:

```json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "dev": {
      "cache": false,
      "persistent": true
    },
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**", ".next/**", "!.next/cache/**"]
    },
    "lint": {
      "dependsOn": ["^build"],
      "outputs": []
    },
    "typecheck": {
      "dependsOn": ["^build"],
      "outputs": []
    },
    "test": {
      "dependsOn": ["^build"],
      "outputs": ["coverage/**"]
    }
  }
}
```

- [ ] **Step 2: Verify turbo binary works**

Run: `pnpm exec turbo --version`
Expected: `2.x.x`.

- [ ] **Step 3: Try a dry-run to verify config parses**

Run: `pnpm exec turbo run build --dry-run`
Expected: lists "No tasks to run" (since no apps exist yet) without errors.

- [ ] **Step 4: Commit**

```bash
git add turbo.json
git commit -m "chore: add Turborepo pipeline config"
```

---

## Task 3: Add root TypeScript base config

**Files:**
- Create: `tsconfig.base.json`

- [ ] **Step 1: Create `tsconfig.base.json`**

Create file `tsconfig.base.json`:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "commonjs",
    "moduleResolution": "node",
    "lib": ["ES2022"],
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "declaration": true,
    "sourceMap": true,
    "incremental": true
  }
}
```

- [ ] **Step 2: Commit**

```bash
git add tsconfig.base.json
git commit -m "chore: add strict TypeScript base config"
```

---

## Task 4: Add Prettier and EditorConfig

**Files:**
- Create: `.prettierrc.json`
- Create: `.prettierignore`
- Create: `.editorconfig`

- [ ] **Step 1: Create `.prettierrc.json`**

Create file `.prettierrc.json`:

```json
{
  "semi": true,
  "trailingComma": "all",
  "singleQuote": true,
  "printWidth": 100,
  "tabWidth": 2,
  "useTabs": false,
  "arrowParens": "always",
  "endOfLine": "lf"
}
```

- [ ] **Step 2: Create `.prettierignore`**

Create file `.prettierignore`:

```
node_modules
dist
build
.next
.turbo
.expo
coverage
pnpm-lock.yaml
*.min.js
*.min.css
```

- [ ] **Step 3: Create `.editorconfig`**

Create file `.editorconfig`:

```ini
root = true

[*]
charset = utf-8
end_of_line = lf
indent_style = space
indent_size = 2
insert_final_newline = true
trim_trailing_whitespace = true

[*.md]
trim_trailing_whitespace = false
```

- [ ] **Step 4: Run `pnpm format` to verify**

Run: `pnpm format`
Expected: formats existing JSON/MD/YAML files, no errors.

- [ ] **Step 5: Commit**

```bash
git add .prettierrc.json .prettierignore .editorconfig
git commit -m "chore: add Prettier 3 + EditorConfig"
```

---

## Task 5: Create shared ESLint config package

**Files:**
- Create: `packages/eslint-config/package.json`
- Create: `packages/eslint-config/index.mjs`

- [ ] **Step 1: Create package directory and `package.json`**

Run: `mkdir -p packages/eslint-config`

Create file `packages/eslint-config/package.json`:

```json
{
  "name": "@crossfit/eslint-config",
  "version": "0.0.0",
  "private": true,
  "type": "module",
  "main": "./index.mjs",
  "peerDependencies": {
    "eslint": "^9.10.0"
  },
  "dependencies": {
    "@eslint/js": "^9.10.0",
    "typescript-eslint": "^8.5.0",
    "eslint-plugin-import": "^2.30.0",
    "eslint-config-prettier": "^9.1.0"
  }
}
```

- [ ] **Step 2: Create flat ESLint config**

Create file `packages/eslint-config/index.mjs`:

```javascript
import js from '@eslint/js';
import tseslint from 'typescript-eslint';
import importPlugin from 'eslint-plugin-import';
import prettier from 'eslint-config-prettier';

export default tseslint.config(
  js.configs.recommended,
  ...tseslint.configs.recommendedTypeChecked,
  {
    plugins: { import: importPlugin },
    rules: {
      '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
      '@typescript-eslint/consistent-type-imports': 'error',
      '@typescript-eslint/no-floating-promises': 'error',
      'import/order': ['error', { 'newlines-between': 'always' }],
      'no-console': ['warn', { allow: ['warn', 'error'] }],
    },
  },
  prettier,
  {
    ignores: ['dist/**', 'build/**', '.next/**', '.turbo/**', 'node_modules/**', 'coverage/**'],
  },
);
```

- [ ] **Step 3: Install dependencies**

Run: `pnpm install`
Expected: installs the new package's deps; `node_modules/@crossfit/eslint-config` symlink appears.

- [ ] **Step 4: Commit**

```bash
git add packages/eslint-config/ pnpm-lock.yaml
git commit -m "chore: add shared @crossfit/eslint-config package"
```

---

## Task 6: Create empty `@crossfit/shared` package

**Files:**
- Create: `packages/shared/package.json`
- Create: `packages/shared/tsconfig.json`
- Create: `packages/shared/src/index.ts`

- [ ] **Step 1: Create directory and `package.json`**

Run: `mkdir -p packages/shared/src`

Create file `packages/shared/package.json`:

```json
{
  "name": "@crossfit/shared",
  "version": "0.0.0",
  "private": true,
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "require": "./dist/index.js"
    }
  },
  "scripts": {
    "build": "tsc -p tsconfig.json",
    "typecheck": "tsc -p tsconfig.json --noEmit",
    "lint": "eslint .",
    "test": "echo 'no tests yet' && exit 0"
  },
  "devDependencies": {
    "@crossfit/eslint-config": "workspace:*",
    "typescript": "^5.5.4",
    "eslint": "^9.10.0"
  }
}
```

- [ ] **Step 2: Create TS config**

Create file `packages/shared/tsconfig.json`:

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src/**/*"],
  "exclude": ["dist", "node_modules"]
}
```

- [ ] **Step 3: Create barrel file**

Create file `packages/shared/src/index.ts`:

```typescript
// Shared types and zod schemas live here.
// Populated incrementally by later plans (0B onwards).
export {};
```

- [ ] **Step 4: Add `eslint.config.mjs` for the package**

Create file `packages/shared/eslint.config.mjs`:

```javascript
import config from '@crossfit/eslint-config';

export default [
  ...config,
  {
    languageOptions: {
      parserOptions: {
        project: './tsconfig.json',
        tsconfigRootDir: import.meta.dirname,
      },
    },
  },
];
```

- [ ] **Step 5: Build and verify**

Run: `pnpm install`
Then: `pnpm --filter @crossfit/shared build`
Expected: produces `packages/shared/dist/index.js` and `.d.ts`.

- [ ] **Step 6: Lint shared package**

Run: `pnpm --filter @crossfit/shared lint`
Expected: no errors, no warnings.

- [ ] **Step 7: Commit**

```bash
git add packages/shared/ pnpm-lock.yaml
git commit -m "chore: add empty @crossfit/shared package"
```

---

## Task 7: Create Docker Compose for Postgres + Redis

**Files:**
- Create: `docker-compose.yml`
- Create: `.env.example`

- [ ] **Step 1: Verify Docker is installed and running**

Run: `docker --version && docker compose version`
Expected: Docker 24+ and Compose v2. If missing, install Docker Desktop.

- [ ] **Step 2: Create `docker-compose.yml`**

Create file `docker-compose.yml`:

```yaml
services:
  postgres:
    image: postgres:16-alpine
    container_name: crossfit_postgres
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${POSTGRES_USER:-crossfit}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-crossfit_dev_pw}
      POSTGRES_DB: ${POSTGRES_DB:-crossfit}
    ports:
      - "${POSTGRES_PORT:-5432}:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-crossfit}"]
      interval: 5s
      timeout: 3s
      retries: 5

  redis:
    image: redis:7-alpine
    container_name: crossfit_redis
    restart: unless-stopped
    ports:
      - "${REDIS_PORT:-6379}:6379"
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5

volumes:
  postgres_data:
  redis_data:
```

- [ ] **Step 3: Create `.env.example`**

Create file `.env.example`:

```
# Postgres
POSTGRES_USER=crossfit
POSTGRES_PASSWORD=crossfit_dev_pw
POSTGRES_DB=crossfit
POSTGRES_PORT=5432
DATABASE_URL=postgresql://crossfit:crossfit_dev_pw@localhost:5432/crossfit?schema=public

# Redis
REDIS_PORT=6379
REDIS_URL=redis://localhost:6379

# API
PORT=4000
NODE_ENV=development

# Auth (filled in Plan 0B)
JWT_ACCESS_SECRET=change-me-access
JWT_REFRESH_SECRET=change-me-refresh
JWT_ACCESS_TTL_SEC=900
JWT_REFRESH_TTL_SEC=2592000
```

- [ ] **Step 4: Copy `.env.example` to `.env` for local dev**

Run: `cp .env.example .env`
Note: `.env` is gitignored — never commit secrets.

- [ ] **Step 5: Start Docker services**

Run: `docker compose up -d`
Expected: pulls images (first time only), starts both containers. Last lines should show both healthy.

- [ ] **Step 6: Verify Postgres is reachable**

Run: `docker exec crossfit_postgres pg_isready -U crossfit`
Expected: `/var/run/postgresql:5432 - accepting connections`.

- [ ] **Step 7: Verify Redis is reachable**

Run: `docker exec crossfit_redis redis-cli ping`
Expected: `PONG`.

- [ ] **Step 8: Stop services**

Run: `docker compose down`
Expected: containers stop, volumes preserved.

- [ ] **Step 9: Commit**

```bash
git add docker-compose.yml .env.example
git commit -m "chore: add Docker Compose for Postgres 16 + Redis 7"
```

---

## Task 8: Initialize NestJS app in `apps/api`

**Files:**
- Create: `apps/api/package.json`
- Create: `apps/api/tsconfig.json`
- Create: `apps/api/nest-cli.json`
- Create: `apps/api/src/main.ts`
- Create: `apps/api/src/app.module.ts`

- [ ] **Step 1: Create directory**

Run: `mkdir -p apps/api/src`

- [ ] **Step 2: Create `apps/api/package.json`**

Create file `apps/api/package.json`:

```json
{
  "name": "@crossfit/api",
  "version": "0.0.0",
  "private": true,
  "scripts": {
    "dev": "nest start --watch",
    "build": "nest build",
    "start": "node dist/main.js",
    "lint": "eslint .",
    "typecheck": "tsc -p tsconfig.json --noEmit",
    "test": "jest"
  },
  "dependencies": {
    "@nestjs/common": "^10.4.4",
    "@nestjs/config": "^3.2.3",
    "@nestjs/core": "^10.4.4",
    "@nestjs/platform-express": "^10.4.4",
    "@crossfit/shared": "workspace:*",
    "helmet": "^7.1.0",
    "reflect-metadata": "^0.2.2",
    "rxjs": "^7.8.1",
    "zod": "^3.23.8"
  },
  "devDependencies": {
    "@crossfit/eslint-config": "workspace:*",
    "@nestjs/cli": "^10.4.5",
    "@nestjs/schematics": "^10.1.4",
    "@nestjs/testing": "^10.4.4",
    "@types/jest": "^29.5.13",
    "@types/node": "^20.16.5",
    "@types/supertest": "^6.0.2",
    "eslint": "^9.10.0",
    "jest": "^29.7.0",
    "supertest": "^7.0.0",
    "ts-jest": "^29.2.5",
    "ts-node": "^10.9.2",
    "tsconfig-paths": "^4.2.0",
    "typescript": "^5.5.4"
  }
}
```

- [ ] **Step 3: Create `apps/api/tsconfig.json`**

Create file `apps/api/tsconfig.json`:

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "./dist",
    "rootDir": "./src",
    "baseUrl": "./",
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,
    "strictPropertyInitialization": false
  },
  "include": ["src/**/*"],
  "exclude": ["dist", "node_modules", "**/*.spec.ts"]
}
```

- [ ] **Step 4: Create `apps/api/nest-cli.json`**

Create file `apps/api/nest-cli.json`:

```json
{
  "$schema": "https://json.schemastore.org/nest-cli",
  "collection": "@nestjs/schematics",
  "sourceRoot": "src",
  "compilerOptions": {
    "deleteOutDir": true
  }
}
```

- [ ] **Step 5: Create root module**

Create file `apps/api/src/app.module.ts`:

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      envFilePath: ['.env'],
    }),
  ],
})
export class AppModule {}
```

- [ ] **Step 6: Create bootstrap file**

Create file `apps/api/src/main.ts`:

```typescript
import 'reflect-metadata';

import { NestFactory } from '@nestjs/core';
import { ConfigService } from '@nestjs/config';
import helmet from 'helmet';

import { AppModule } from './app.module';

async function bootstrap(): Promise<void> {
  const app = await NestFactory.create(AppModule);

  app.use(helmet());
  app.enableCors({ origin: true, credentials: true });

  const config = app.get(ConfigService);
  const port = Number(config.get('PORT') ?? 4000);

  await app.listen(port, '0.0.0.0');
  console.warn(`API listening on http://localhost:${port}`);
}

void bootstrap();
```

- [ ] **Step 7: Install dependencies**

Run: `pnpm install`
Expected: installs all NestJS deps in `apps/api/node_modules` (or root via hoisting).

- [ ] **Step 8: Build to verify**

Run: `pnpm --filter @crossfit/api build`
Expected: produces `apps/api/dist/main.js` and `app.module.js`. No TS errors.

- [ ] **Step 9: Start in dev mode and check it boots**

Run: `pnpm --filter @crossfit/api dev`
Expected: console output ending with `API listening on http://localhost:4000`. Leave it running for the next step.

- [ ] **Step 10: Verify the process is alive**

In a second terminal: `curl -i http://localhost:4000/`
Expected: HTTP 404 (no routes defined yet, but server responds — confirms it's running).

Then stop the dev process (Ctrl+C in the first terminal).

- [ ] **Step 11: Commit**

```bash
git add apps/api/ pnpm-lock.yaml
git commit -m "feat(api): scaffold NestJS app with Helmet + CORS"
```

---

## Task 9: Add `/health` endpoint with passing test (TDD)

**Files:**
- Create: `apps/api/src/health/health.module.ts`
- Create: `apps/api/src/health/health.controller.ts`
- Create: `apps/api/src/health/health.controller.spec.ts`
- Modify: `apps/api/src/app.module.ts`
- Create: `apps/api/jest.config.ts`
- Create: `apps/api/eslint.config.mjs`

- [ ] **Step 1: Create Jest config**

Create file `apps/api/jest.config.ts`:

```typescript
import type { Config } from 'jest';

const config: Config = {
  preset: 'ts-jest',
  testEnvironment: 'node',
  rootDir: 'src',
  moduleFileExtensions: ['ts', 'js', 'json'],
  testRegex: '.*\\.spec\\.ts$',
  transform: {
    '^.+\\.ts$': ['ts-jest', { tsconfig: 'tsconfig.json' }],
  },
  collectCoverageFrom: ['**/*.(t|j)s'],
  coverageDirectory: '../coverage',
};

export default config;
```

- [ ] **Step 2: Create ESLint config for the api app**

Create file `apps/api/eslint.config.mjs`:

```javascript
import config from '@crossfit/eslint-config';

export default [
  ...config,
  {
    languageOptions: {
      parserOptions: {
        project: './tsconfig.json',
        tsconfigRootDir: import.meta.dirname,
      },
    },
    rules: {
      '@typescript-eslint/no-extraneous-class': 'off',
    },
  },
  {
    ignores: ['dist/**', 'coverage/**'],
  },
];
```

- [ ] **Step 3: Write the failing test FIRST**

Create file `apps/api/src/health/health.controller.spec.ts`:

```typescript
import { Test, type TestingModule } from '@nestjs/testing';

import { HealthController } from './health.controller';

describe('HealthController', () => {
  let controller: HealthController;

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      controllers: [HealthController],
    }).compile();

    controller = module.get<HealthController>(HealthController);
  });

  it('returns ok status with timestamp', () => {
    const result = controller.check();

    expect(result.status).toBe('ok');
    expect(typeof result.timestamp).toBe('string');
    expect(new Date(result.timestamp).toString()).not.toBe('Invalid Date');
  });

  it('returns the configured service name', () => {
    const result = controller.check();
    expect(result.service).toBe('crossfit-api');
  });
});
```

- [ ] **Step 4: Run the test to confirm it fails**

Run: `pnpm --filter @crossfit/api test`
Expected: FAIL with `Cannot find module './health.controller'`.

- [ ] **Step 5: Implement the controller (minimum to pass)**

Create file `apps/api/src/health/health.controller.ts`:

```typescript
import { Controller, Get } from '@nestjs/common';

export interface HealthResponse {
  status: 'ok';
  service: 'crossfit-api';
  timestamp: string;
}

@Controller('health')
export class HealthController {
  @Get()
  check(): HealthResponse {
    return {
      status: 'ok',
      service: 'crossfit-api',
      timestamp: new Date().toISOString(),
    };
  }
}
```

- [ ] **Step 6: Run the test to confirm it passes**

Run: `pnpm --filter @crossfit/api test`
Expected: PASS — 2 tests passed.

- [ ] **Step 7: Create the HealthModule**

Create file `apps/api/src/health/health.module.ts`:

```typescript
import { Module } from '@nestjs/common';

import { HealthController } from './health.controller';

@Module({
  controllers: [HealthController],
})
export class HealthModule {}
```

- [ ] **Step 8: Register HealthModule in AppModule**

Modify file `apps/api/src/app.module.ts`:

Change content to:

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';

import { HealthModule } from './health/health.module';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      envFilePath: ['.env'],
    }),
    HealthModule,
  ],
})
export class AppModule {}
```

- [ ] **Step 9: Start the API and curl the endpoint**

Run: `pnpm --filter @crossfit/api dev`

In a second terminal: `curl -s http://localhost:4000/health | jq`
Expected:

```json
{
  "status": "ok",
  "service": "crossfit-api",
  "timestamp": "2026-05-17T..."
}
```

Stop the dev process.

- [ ] **Step 10: Run lint and typecheck**

Run: `pnpm --filter @crossfit/api lint && pnpm --filter @crossfit/api typecheck`
Expected: both succeed with no errors/warnings.

- [ ] **Step 11: Commit**

```bash
git add apps/api/src/health/ apps/api/src/app.module.ts apps/api/jest.config.ts apps/api/eslint.config.mjs
git commit -m "feat(api): add /health endpoint with tests"
```

---

## Task 10: Add GitHub Actions CI workflow

**Files:**
- Create: `.github/workflows/ci.yml`

- [ ] **Step 1: Create directory**

Run: `mkdir -p .github/workflows`

- [ ] **Step 2: Create CI workflow**

Create file `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [main, master]
  pull_request:
    branches: [main, master]

jobs:
  ci:
    name: Lint + Typecheck + Test
    runs-on: ubuntu-latest
    timeout-minutes: 15

    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_USER: crossfit
          POSTGRES_PASSWORD: crossfit_dev_pw
          POSTGRES_DB: crossfit
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 5s
          --health-timeout 3s
          --health-retries 10
      redis:
        image: redis:7-alpine
        ports:
          - 6379:6379
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 5s
          --health-timeout 3s
          --health-retries 10

    env:
      DATABASE_URL: postgresql://crossfit:crossfit_dev_pw@localhost:5432/crossfit?schema=public
      REDIS_URL: redis://localhost:6379
      JWT_ACCESS_SECRET: ci-access
      JWT_REFRESH_SECRET: ci-refresh
      JWT_ACCESS_TTL_SEC: 900
      JWT_REFRESH_TTL_SEC: 2592000

    steps:
      - uses: actions/checkout@v4

      - uses: pnpm/action-setup@v4
        with:
          version: 9

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: pnpm

      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      - name: Lint
        run: pnpm lint

      - name: Typecheck
        run: pnpm typecheck

      - name: Test
        run: pnpm test
```

- [ ] **Step 3: Run all checks locally to mimic CI**

Run: `pnpm lint && pnpm typecheck && pnpm test`
Expected: all three pass. If anything fails, fix before committing.

- [ ] **Step 4: Commit**

```bash
git add .github/workflows/ci.yml
git commit -m "ci: add GitHub Actions for lint + typecheck + test"
```

---

## Task 11: Add a developer README at repo root

**Files:**
- Create: `README.md`

- [ ] **Step 1: Create `README.md`**

Create file `README.md`:

```markdown
# CrossFit Coach Platform

Monorepo for the CrossFit / functional fitness coaching SaaS.

See `docs/superpowers/specs/2026-05-17-crossfit-coach-platform-design.md` for the product spec.
Implementation plans live in `docs/superpowers/plans/`.

## Requirements

- Node.js 20 LTS (see `.nvmrc`)
- pnpm 9+
- Docker Desktop 24+ with Compose v2

## Quick start

```bash
# 1. Install dependencies
pnpm install

# 2. Copy env template
cp .env.example .env

# 3. Start local Postgres + Redis
docker compose up -d

# 4. Start the API in dev mode
pnpm --filter @crossfit/api dev

# 5. In another terminal, verify health:
curl http://localhost:4000/health
```

## Common scripts

- `pnpm dev` — run all apps in dev mode
- `pnpm build` — build all apps and packages
- `pnpm lint` — lint everything
- `pnpm typecheck` — TypeScript check across the monorepo
- `pnpm test` — run all tests
- `pnpm format` — Prettier the entire repo

## Repo layout

- `apps/` — runnable applications (`api`, later `web`, `mobile`)
- `packages/` — shared libraries (`eslint-config`, `shared`, later `i18n`)
- `docs/` — specs, plans, design artifacts
```

- [ ] **Step 2: Commit**

```bash
git add README.md
git commit -m "docs: add repo README with quickstart"
```

---

## Task 12: End-to-end smoke test of the foundation

This task has no code — it's verification that everything works together. If any step fails, fix it before declaring Plan 0A complete.

- [ ] **Step 1: Clean checkout test**

Run:

```bash
git status
```

Expected: `nothing to commit, working tree clean`.

- [ ] **Step 2: Verify Docker services come up cleanly**

Run: `docker compose down -v && docker compose up -d`
Wait ~10 seconds, then:

```bash
docker compose ps
```

Expected: both `crossfit_postgres` and `crossfit_redis` show status `healthy`.

- [ ] **Step 3: Verify pnpm install from scratch works**

Run:

```bash
rm -rf node_modules apps/*/node_modules packages/*/node_modules
pnpm install --frozen-lockfile
```

Expected: completes without errors.

- [ ] **Step 4: Verify all CI commands pass locally**

Run: `pnpm lint && pnpm typecheck && pnpm test && pnpm build`
Expected: every command exits 0.

- [ ] **Step 5: Verify API boots and `/health` responds**

Run: `pnpm --filter @crossfit/api dev` in one terminal.
In another: `curl -s http://localhost:4000/health | jq`
Expected: JSON `{ "status": "ok", "service": "crossfit-api", "timestamp": "..." }`.
Stop the dev process.

- [ ] **Step 6: Verify GitHub Actions workflow file is valid YAML**

Run: `pnpm exec yaml-lint .github/workflows/ci.yml` (or any YAML linter you have)
Alternative if no linter: `python3 -c "import yaml; yaml.safe_load(open('.github/workflows/ci.yml'))"`
Expected: no parse errors.

- [ ] **Step 7: Push and verify CI green**

If a GitHub remote is configured:

```bash
git push -u origin master
```

Then open the Actions tab on GitHub and confirm the workflow runs to completion (green check).

If no remote yet: skip this step and document it as a follow-up for Plan 0E.

- [ ] **Step 8: Tag the milestone**

```bash
git tag -a phase-0a-complete -m "Phase 0A: monorepo + backend skeleton + CI"
```

- [ ] **Step 9: Final commit (if anything was tweaked during smoke test)**

```bash
git status
# if there are changes:
git add -A
git commit -m "chore: smoke test fixes for Phase 0A"
```

---

## Definition of Done (Plan 0A)

- ✅ `pnpm install --frozen-lockfile` succeeds from a clean checkout
- ✅ `docker compose up -d` brings Postgres + Redis to healthy
- ✅ `pnpm --filter @crossfit/api dev` starts the API on port 4000
- ✅ `curl http://localhost:4000/health` returns the expected JSON
- ✅ `pnpm lint && pnpm typecheck && pnpm test && pnpm build` all pass
- ✅ `.github/workflows/ci.yml` is valid and (when pushed) runs green
- ✅ `phase-0a-complete` git tag is in place

## What this plan does NOT include

These are intentionally deferred to later plans — do not bloat 0A by adding them:

- ❌ Prisma schema and migrations → **Plan 0B**
- ❌ Auth (signup/login/JWT/refresh) → **Plan 0B**
- ❌ i18n setup → **Plan 0B**
- ❌ Cron / scheduler → **Plan 0B**
- ❌ Email / Resend / Expo Push → **Plan 0B**
- ❌ Frontend (Next.js coach web) → **Plan 0C**
- ❌ Mobile (Expo RN athlete) → **Plan 0D**
- ❌ Vercel / Railway / EAS deploy → **Plan 0E**
- ❌ CLAUDE.md, .claude/skills/ → **Plan 0E**
- ❌ Excalidraw flows + frontend-design prototypes → **Plan 0F**

## Next plan

After 0A is green: **Plan 0B — Prisma + Auth + i18n + Scheduler** (will be written next via `superpowers:writing-plans`).
