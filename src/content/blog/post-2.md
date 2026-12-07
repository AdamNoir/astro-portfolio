---
title: Primsa - Cheatsheet
date: 2026-12-07
description: Pequeña hoja de atajos para configurar Primsa con Postgres, Mongo y Sqlite
---

**Nota**: Estos ejemplos trabajan [Bun](https://bun.com/)
# Prisma 7: hoja de atajos

## Postgresql

### 1. Instalar

```bash
bun add -d prisma@7 @types/pg
bun add @prisma/client@7 @prisma/adapter-pg pg dotenv
```

### 2. Inicializar

```bash
bunx prisma init --datasource-provider postgresql --output ../src/generated/prisma
```

El output debe quedar **dentro de src**; si no, Nest compila a dist/src/main.js y falla.

### 3. .env

``` 
DATABASE_URL="postgresql://postgres:PASSWORD@localhost:5432/mi_db?schema=public"
```

### 4. prisma/schema.prisma

``` js
generator client {
  provider = "prisma-client"
  output   = "../src/generated/prisma"
}

datasource db {
  provider = "postgresql"
}

model Order {
  id        String   @id @default(uuid())
  total     Float
  createdAt DateTime @default(now())
}
```

### 5. prisma.config.ts (raíz)

``` js
import 'dotenv/config';
import { defineConfig, env } from 'prisma/config';

export default defineConfig({
  schema: 'prisma/schema.prisma',
  migrations: { path: 'prisma/migrations' },
  datasource: { url: env('DATABASE_URL') },
});
```

### 6. Migrar y generar

``` bash
bunx prisma migrate dev --name init
bunx prisma generate
```

### 7. Servicio de Nest

``` js
import { Injectable, Logger, OnModuleInit } from '@nestjs/common';
import { PrismaPg } from '@prisma/adapter-pg';
import { PrismaClient } from '../generated/prisma/client';

@Injectable()
export class OrdersService extends PrismaClient implements OnModuleInit {
  private readonly logger = new Logger('ORDERS');

  constructor() {
    super({ adapter: new PrismaPg({ connectionString: process.env.DATABASE_URL }) });
  }

  async onModuleInit() {
    await this.$connect();
    this.logger.log('Connected');
  }
}
```

Carga el .env en la app: `import 'dotenv/config'` al inicio de main.ts, o ConfigModule.

### 8. .gitignore

```
src/generated
```

## Sqlite

### 1. Instalar

``` bash
bun add -d prisma@7 @types/better-sqlite3
bun add @prisma/client@7 @prisma/adapter-better-sqlite3 dotenv
```

### 2. Inicializar

``` bash
bunx prisma init --datasource-provider sqlite --output ../src/generated/prisma
```

### 3. .env

```
DATABASE_URL="file:./dev.db"
```

### 4. schema.prisma (cambia solo el provider)

``` js
generator client {
  provider = "prisma-client"
  output   = "../src/generated/prisma"
}

datasource db {
  provider = "sqlite"
}
```

### 5. prisma.config.ts

Idéntico al de Postgres.

``` js
import 'dotenv/config';
import { defineConfig, env } from 'prisma/config';

export default defineConfig({
  schema: 'prisma/schema.prisma',
  migrations: { path: 'prisma/migrations' },
  datasource: { url: env('DATABASE_URL') },
});
```

### 6. Migrar y generar

``` bash
bunx prisma migrate dev --name init
bunx prisma generate
```

### 7. Servicio de Nest

``` bash
import { Injectable, OnModuleInit } from '@nestjs/common';
import { PrismaBetterSqlite3 } from '@prisma/adapter-better-sqlite3';
import { PrismaClient } from '../generated/prisma/client';

@Injectable()
export class OrdersService extends PrismaClient implements OnModuleInit {
  constructor() {
    super({ adapter: new PrismaBetterSqlite3({ url: process.env.DATABASE_URL }) });
  }

  async onModuleInit() {
    await this.$connect();
  }
}
```

La ruta de `file:./dev.db` es relativa al directorio desde donde ejecutas el comando. Agrega `*.db` al .gitignore.

## MongoDB

**Prisma 7 aún no soporta MongoDB** (según su documentación oficial). Usa **Prisma 6.19**: sin adapter, sin prisma.config.ts obligatorio, y el cliente sale de `@prisma/client`. Revisa la doc por si ya cambió.

### 1. Instalar (v6)

``` bash
bun add -d prisma@6
bun add @prisma/client@6
```

### 2. Inicializar

``` bash
bunx prisma init --datasource-provider mongodb
```

### 3. .env

```
DATABASE_URL="mongodb://localhost:27017/mi_db?replicaSet=rs0"
```

Prisma usa transacciones internamente, así que MongoDB debe correr como **replica set** (Atlas ya lo es).

### 4. schema.prisma

``` js
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "mongodb"
  url      = env("DATABASE_URL")
}

model Order {
  id    String @id @default(auto()) @map("_id") @db.ObjectId
  total Float
}
```

### 5. Sincronizar (no hay migraciones)

``` bash
bunx prisma db push
bunx prisma generate
```

### 6. Servicio de Nest

``` js
import { Injectable, OnModuleInit } from '@nestjs/common';
import { PrismaClient } from '@prisma/client';

@Injectable()
export class OrdersService extends PrismaClient implements OnModuleInit {
  async onModuleInit() {
    await this.$connect();
  }
}
```

Prisma Studio no soporta MongoDB. Usa Compass o DataGrip.


## Comandos útiles

``` bash
bunx prisma generate           # regenera el cliente
bunx prisma migrate dev --name x   # migración en desarrollo
bunx prisma migrate deploy     # migraciones en producción
bunx prisma db push            # sincroniza sin migraciones
bunx prisma db pull            # introspección
bunx prisma migrate reset      # borra y recrea (solo dev)
bunx prisma studio             # UI (no en MongoDB)
bunx prisma format             # formatea el schema
```

## Checklist antes de arrancar

```
1. output del generator dentro de src
2. DATABASE_URL correcta y cargada en runtime
3. adapter instalado (solo v7 con SQL)
4. prisma generate ejecutado
5. import desde src/generated/prisma/client
6. rm -rf dist tsconfig.build.tsbuildinfo si algo raro persiste
```