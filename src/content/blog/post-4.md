---
title: Nodejs Typescript y Prisma
date: 2026-12-14
description: Guia para poder trabajar con Typescritp en Nodejs y configurar prisma
---


### Node con TypeScript - TS-Node-dev

1. Instalar TypeScript y demás dependencias
```bash
npm i -D typescript @types/node ts-node-dev rimraf tsx
```
2. Inicializar el archivo de configuración de TypeScript ( Se puede configurar al gusto)
```bash
npx tsc --init --outDir dist/ --rootDir src
```

3. Crear scripts para dev, build y start ([Más sobre TS-Node-dev aquí](https://www.npmjs.com/package/ts-node-dev))
```bash
  "dev": "tsx watch --clear-screen src/app.ts,
  "build": "rimraf ./dist && tsc",
  "start": "npm run build && node dist/app.js"
```


### Instalar Primsa en Nodejs

1. Instala primsa (version 7)
```bash
npm install --save-dev @prisma/prisma7@7
npm install @prisma/client @prisma/adapter-pg pg @types/pg dotenv
npx prisma7 init --datasource-provider postgresql
```

2. Modifica tu url de conexion a la base de datos
```bash
DATABASE_URL="postgresql://usuario:password@localhost:5432/mi_base?schema=public"
```

3. Define los modelois
```javascript
model Post {
  id        Int     @id @default(autoincrement())
  title     String
  published Boolean @default(false)
  authorId  Int
  author    User    @relation(fields: [authorId], references: [id])
}
```
4. Genera las migraciones
```bash
npx prisma migrate dev --name init
npx prisma generate
```

## Imports en NodeJs con Typescritp
1. En package.json, deja:  `"type": "commonjs"`

2. En tsconfig.json, deja: `"verbatimModuleSyntax": false,`