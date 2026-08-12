# Projeto Backend com TypeScript e Express

## 1. Preparar o ambiente

Execute os seguintes comandos no terminal:

```bash
npm init -y
npm i -D typescript @types/node tsx
npx tsc --init
```

## 2. Instalar o Express

Execute:

```bash
npm install express
npm install -D @types/express
```

## 3. Criar o arquivo do servidor

Crie a pasta `src` e, dentro dela, o arquivo:

```text
src/app.ts
```

A estrutura do projeto ficará assim:

```text
meu-projeto-backend
│
├── node_modules
├── src
│   └── app.ts
├── package.json
└── tsconfig.json
```

## 4. Criar o servidor com Express

No arquivo `src/app.ts`, adicione:

```typescript
// Importa a biblioteca Express e o tipo Express
import express from "express";
import type { Express } from "express";

// Cria a aplicação Express
const app: Express = express();

// Define a porta do servidor
const PORT: number = 8081;

// Inicia o servidor
app.listen(PORT, () => {
  console.log(`Servidor rodando em http://localhost:${PORT}`);
});
```

## 5. Configurar o script de execução

Abra o arquivo `package.json` e altere a seção `"scripts"` para:

```json
"scripts": {
  "dev": "tsx watch src/app.ts"
}
```

## 6. Executar o servidor

No terminal, execute:

```bash
npm run dev
```

Se tudo estiver correto, aparecerá:

```text
Servidor rodando em http://localhost:8081
```

O servidor estará disponível em:

**http://localhost:8081**

## 7. Resumo

Neste projeto foram configurados:

* Node.js e npm;
* TypeScript;
* Express;
* `tsx` para executar o TypeScript;
* Servidor Express na porta `8081`;
* Script `npm run dev` para iniciar o servidor.
