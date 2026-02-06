# 📦 Stock Management — Tutorial Completo

  

> **Sistema de gerenciamento de estoque** construído com **TypeScript** de ponta a ponta: PostgreSQL + TypeORM no banco, Express no backend e React no frontend.

  

---

  

## 📑 Sumário

  

| #   | Seção                                                                                        | Camada     |

| --- | -------------------------------------------------------------------------------------------- | ---------- |

| 1   | [Visão Geral do Projeto](#1--visão-geral-do-projeto)                                         | —          |

| 2   | [Por que TypeScript?](#2--por-que-typescript)                                                | —          |

| 3   | [Schemas compartilhados com Zod](#3--schemas-compartilhados-com-zod)                         | Shared     |

| 4   | [Banco de Dados — PostgreSQL](#4--banco-de-dados--postgresql)                                | Banco      |

| 5   | [TypeORM — Configuração e Conexão](#5--typeorm--configuração-e-conexão)                      | Banco      |

| 6   | [Entidades e Relacionamentos](#6--entidades-e-relacionamentos)                               | Banco      |

| 7   | [Migrations — Versionamento do Schema](#7--migrations--versionamento-do-schema)              | Banco      |

| 8   | [Seed — Dados Iniciais](#8--seed--dados-iniciais)                                            | Banco      |

| 9   | [Backend — Arquitetura em Camadas](#9--backend--arquitetura-em-camadas)                      | Backend    |

| 10  | [Express — Inicialização e Middlewares](#10--express--inicialização-e-middlewares)           | Backend    |

| 11  | [Rotas e Validação com Zod](#11--rotas-e-validação-com-zod)                                  | Backend    |

| 12  | [Controller — Orquestrando Requisições](#12--controller--orquestrando-requisições)           | Backend    |

| 13  | [Service — Lógica de Negócio](#13--service--lógica-de-negócio)                               | Backend    |

| 14  | [Error Handler — Tratamento Global de Erros](#14--error-handler--tratamento-global-de-erros) | Backend    |

| 15  | [Frontend — React + Vite + Tailwind](#15--frontend--react--vite--tailwind)                   | Frontend   |

| 16  | [Roteamento com React Router](#16--roteamento-com-react-router)                              | Frontend   |

| 17  | [Serviço de API (Fetch Client)](#17--serviço-de-api-fetch-client)                            | Frontend   |

| 18  | [Formulários com React Hook Form + Zod](#18--formulários-com-react-hook-form--zod)           | Frontend   |

| 19  | [Componentes — Estrutura e Composição](#19--componentes--estrutura-e-composição)             | Frontend   |

| 20  | [Fluxo Completo — Da UI ao Banco](#20--fluxo-completo--da-ui-ao-banco)                       | Full-Stack |

  

---

  

## 1 — Visão Geral do Projeto

  

<!--

Explicar:

- O que o sistema faz (CRUD de produtos com categorias e tags)

- Stack escolhida e por quê (monorepo simples, sem framework full-stack)

- Estrutura de pastas de alto nível

-->

  

### Estrutura de pastas

  

```

stock-management/

├── shared/              # Tipos e schemas compartilhados (Zod)

│   └── types/

│       └── productSchema.ts

├── server/              # Backend (Express + TypeORM)

│   └── src/

│       ├── index.ts

│       ├── controllers/

│       ├── database/

│       ├── entities/

│       ├── middleware/

│       ├── migrations/

│       ├── routes/

│       ├── services/

│       └── validators/

├── src/                 # Frontend (React + Vite)

│   ├── App.tsx

│   ├── main.tsx

│   ├── components/

│   ├── pages/

│   └── services/

├── package.json

├── vite.config.ts

└── tsconfig.json

```

  

### Scripts principais

  

```jsonc

{

  "dev": "vite", // Frontend dev server

  "dev:server": "tsx watch …", // Backend dev server (hot-reload)

  "seed": "tsx … seed.ts", // Popular banco com dados iniciais

  "migration:generate": "…", // Gerar migration a partir das entidades

  "migration:run": "…", // Executar migrations pendentes

  "start": "npm run dev & npm run dev:server", // Ambos simultaneamente

}

```

  

---

  

## 2 — Por que TypeScript?

  

<!--

Explicar:

- Tipagem estática vs JavaScript dinâmico

- Erros em tempo de compilação vs runtime

- Como a tipagem se propaga: entidade → schema Zod → formulário React

- "Contrato único" entre backend e frontend via pasta shared/

-->

  

### Comparação rápida

  

```typescript

// ❌ JavaScript — erro só aparece em runtime

function calcularPreco(produto) {

  return produto.preco * 1.1; // "preco" ou "price"? Nenhum aviso.

}

  

// ✅ TypeScript — erro aparece no editor

function calcularPreco(produto: Product): number {

  return produto.price * 1.1; // ← autocomplete + verificação

}

```

  

### Benefício no projeto

  

```

shared/types/productSchema.ts   ← Define o "contrato" (Zod + TS)

        │

        ├──▶ server/src/validators/   ← Backend valida com o MESMO schema

        │

        └──▶ src/components/          ← Frontend valida com o MESMO schema

```

  

---

  

## 3 — Schemas compartilhados com Zod

  

<!--

Explicar:

- O que é Zod e por que validação em runtime é necessária mesmo com TS

- Diferença entre tipagem estática (TS) e validação runtime (Zod)

- Como z.infer<> gera tipos TS a partir do schema

- Constantes compartilhadas: CATEGORIES, DEFAULT_TAGS

- Dois schemas: createProductSchema (input) e productSchema (completo com id/datas)

-->

  

### Arquivo: `shared/types/productSchema.ts`

  

```typescript

import { z } from "zod";

  

// Constantes reutilizáveis

export const CATEGORIES = [

  "computadores",

  "perifericos",

  "acessorios",

] as const;

export const DEFAULT_TAGS = [

  "Laptops",

  "Desktops",

  "Monitores" /* … */,

] as const;

  

// Schema de criação (input do formulário / body do POST)

export const createProductSchema = z.object({

  name: z.string().min(3, { message: "Nome é obrigatório" }),

  price: z.coerce.number().positive(),

  category: z.enum(CATEGORIES),

  active: z.boolean(),

  tags: z.array(z.string()).min(1),

});

  

// Schema completo (registro salvo no banco)

export const productSchema = createProductSchema.extend({

  id: z.string(),

  createdAt: z.string().or(z.date()),

  updatedAt: z.string().or(z.date()),

});

  

// Tipos derivados automaticamente

export type Product = z.infer<typeof productSchema>;

export type CreateProductInput = z.infer<typeof createProductSchema>;

```

  

> **Ponto-chave:** `z.infer<>` elimina duplicação — o tipo TypeScript nasce do schema Zod.

  

---

  

## 4 — Banco de Dados — PostgreSQL

  

<!--

Explicar:

- Por que PostgreSQL (relacional, suporte a UUID, tipos ricos)

- Pré-requisito: instalar PostgreSQL e criar o banco

- Variáveis de ambiente (.env) e por que não commitá-las

- Estrutura do .env esperado

-->

  

### Variáveis de ambiente esperadas

  

```env

# server/.env

DB_HOST=localhost

DB_PORT=5432

DB_USER=seu_usuario

DB_PASSWORD=sua_senha

DB_NAME=stockManagement

PORT=3000

```

  

### Criando o banco manualmente

  

```sql

-- No terminal psql ou ferramenta gráfica:

CREATE DATABASE "stockManagement";

```

  

---

  

## 5 — TypeORM — Configuração e Conexão

  

<!--

Explicar:

- O que é um ORM e por que usar um (abstração sobre SQL)

- Por que TypeORM (suporte nativo a decorators TS, migrations, relações)

- DataSource: ponto central de conexão

- synchronize: false — por que NÃO usar sync em produção

- Registro de entidades e migrations

-->

  

### Arquivo: `server/src/database/connection.ts`

  

```typescript

import { DataSource } from "typeorm";

import dotenv from "dotenv";

  

dotenv.config({ path: "server/.env" });

  

export const AppDataSource = new DataSource({

  type: "postgres",

  host: process.env.DB_HOST || "localhost",

  port: parseInt(process.env.DB_PORT || "5432"),

  username: process.env.DB_USER,

  password: process.env.DB_PASSWORD,

  database: process.env.DB_NAME || "stockManagement",

  entities: [

    /* Product, Category, Tag */

  ],

  migrations: ["server/src/migrations/**/*.ts"],

  synchronize: false, // ⚠️ NUNCA true em produção

  logging: true,

});

```

  

> **`synchronize: false`** — alterações no schema só acontecem via **migrations**, garantindo rastreabilidade e segurança.

  

---

  

## 6 — Entidades e Relacionamentos

  

<!--

Explicar:

- O que são entidades no TypeORM (classes TS → tabelas SQL)

- BaseEntity abstrata: id (UUID), createdAt, updatedAt

- Herança: Product, Category e Tag estendem BaseEntity

- Decorators: @Entity, @Column, @ManyToOne, @ManyToMany, @JoinTable

- Relacionamentos:

    Product ──ManyToOne──▶ Category

    Product ◀──ManyToMany──▶ Tag (tabela pivot: product_tag)

-->

  

### Diagrama de relacionamentos

  

```

┌────────────┐       ┌────────────┐       ┌──────────┐

│  Category   │◄──1:N──│  Product   │──N:M──►│   Tag    │

│             │       │            │        │          │

│ id (UUID)   │       │ id (UUID)  │        │ id (UUID)│

│ name        │       │ name       │        │ name     │

│ createdAt   │       │ price      │        │ createdAt│

│ updatedAt   │       │ active     │        │ updatedAt│

└────────────┘       │ category   │        └──────────┘

                      │ tags       │

                      │ category_id│ (FK)

                      │ createdAt  │

                      │ updatedAt  │

                      └────────────┘

                             │

                     ┌───────┴───────┐

                     │  product_tag  │  (tabela pivot)

                     │ product_id    │

                     │ tag_id        │

                     └───────────────┘

```

  

### `BaseEntity` — Classe base abstrata

  

```typescript

export abstract class BaseEntity extends TypeOrmBaseEntity {

  @PrimaryGeneratedColumn("uuid")

  id!: string;

  

  @CreateDateColumn()

  createdAt!: Date;

  

  @UpdateDateColumn()

  updatedAt!: Date;

}

```

  

### `Product` — Entidade principal

  

```typescript

@Entity("product")

export class Product extends BaseEntity {

  @Column({ type: "varchar", length: 255 })

  name!: string;

  

  @Column("decimal", { precision: 10, scale: 2 })

  price!: number;

  

  @Column({ type: "boolean", default: true })

  active!: boolean;

  

  @ManyToOne(() => Category, (c) => c.products, { nullable: true })

  @JoinColumn({ name: "category_id" })

  categoryRelation?: Category;

  

  @ManyToMany(() => Tag, (t) => t.products, { cascade: false })

  @JoinTable({ name: "product_tag" /* … */ })

  tagsRelation?: Tag[];

}

```

  

### `Category` e `Tag`

  

```typescript

// Category — lado "1" do 1:N

@Entity("category")

export class Category extends BaseEntity {

  @Column({ type: "varchar", length: 100, unique: true })

  name!: string;

  

  @OneToMany(() => Product, (p) => p.categoryRelation)

  products!: Product[];

}

  

// Tag — lado inverso do N:M

@Entity("tag")

export class Tag extends BaseEntity {

  @Column({ type: "varchar", length: 100, unique: true })

  name!: string;

  

  @ManyToMany(() => Product, (p) => p.tagsRelation)

  products!: Product[];

}

```

  

---

  

## 7 — Migrations — Versionamento do Schema

  

<!--

Explicar:

- O que são migrations (controle de versão do banco)

- Diferença entre synchronize e migrations

- Comandos: migration:generate, migration:run, migration:revert

- Anatomia de uma migration: up() cria, down() desfaz

- Idempotência e segurança

-->

  

### Comandos

  

```bash

# Gerar migration baseada nas diferenças entidade ↔ banco

npm run migration:generate

  

# Aplicar migrations pendentes

npm run migration:run

  

# Reverter a última migration

npm run migration:revert

```

  

### Anatomia de uma migration

  

```typescript

export class InitialSchema implements MigrationInterface {

  public async up(queryRunner: QueryRunner): Promise<void> {

    // CREATE TABLE "tag" (…)

    // CREATE TABLE "category" (…)

    // CREATE TABLE "product" (…)

    // CREATE TABLE "product_tag" (…)

    // ALTER TABLE … ADD CONSTRAINT (foreign keys)

  }

  

  public async down(queryRunner: QueryRunner): Promise<void> {

    // DROP em ordem reversa (respeitando dependências)

  }

}

```

  

> **`up()`** aplica a mudança; **`down()`** desfaz. Isso permite avançar e reverter o banco de forma segura.

  

---

  

## 8 — Seed — Dados Iniciais

  

<!--

Explicar:

- Para que serve o seed (ambiente de desenvolvimento / testes)

- Fluxo: limpar tabelas → criar categorias → criar tags → criar produtos

- Uso de TRUNCATE CASCADE para limpar relações

- Importação de constantes de shared/ (CATEGORY_LABELS, DEFAULT_TAGS)

-->

  

### Fluxo do seed

  

```

1. Conecta ao banco (AppDataSource.initialize)

2. TRUNCATE em todas as tabelas (CASCADE)

3. Cria categorias a partir de CATEGORY_LABELS

4. Cria tags a partir de DEFAULT_TAGS

5. Cria produtos de exemplo com relações

```

  

### Comando

  

```bash

npm run seed

```

  

---

  

## 9 — Backend — Arquitetura em Camadas

  

<!--

Explicar:

- Padrão de camadas: Routes → Controller → Service → Repository

- Por que separar (SoC — Separation of Concerns)

- Cada camada tem UMA responsabilidade

- Fluxo de uma requisição HTTP através das camadas

-->

  

### Diagrama do fluxo de uma requisição

  

```

Cliente HTTP (fetch / browser)

       │

       ▼

┌─────────────────────────────────────────────┐

│  Express App                                │

│                                             │

│  1. cors()          ← Middleware global     │

│  2. express.json()  ← Parse do body JSON   │

│  3. Router          ← Define as rotas      │

│     │                                       │

│     ├─ validateBody(zodSchema)  ← Validação │

│     │                                       │

│     └─ Controller   ← Orquestra req/res    │

│          │                                  │

│          └─ Service  ← Lógica de negócio   │

│               │                             │

│               └─ Repository (TypeORM)       │

│                    │                        │

│                    └─ PostgreSQL             │

│                                             │

│  4. errorHandler()  ← Captura erros        │

└─────────────────────────────────────────────┘

```

  

### Mapeamento de arquivos

  

| Camada     | Arquivo                            | Responsabilidade                   |

| ---------- | ---------------------------------- | ---------------------------------- |

| Entrada    | `index.ts`                         | Bootstrap, middlewares, listen     |

| Rotas      | `routes/productRouter.ts`          | Mapear HTTP verbs → controller     |

| Validação  | `validators/productValidator.ts`   | Middleware Zod para body           |

| Controller | `controllers/productController.ts` | Tratar req/res, delegar ao service |

| Service    | `services/productService.ts`       | Lógica de negócio, usar repository |

| Middleware | `middleware/errorHandler.ts`       | Captura global de erros            |

  

---

  

## 10 — Express — Inicialização e Middlewares

  

<!--

Explicar:

- Criação do app Express

- Ordem dos middlewares (importa!)

- cors() → express.json() → rotas → errorHandler

- Inicialização do DataSource ANTES de registrar rotas

- Injeção de dependência manual: Repository → Service → Controller

-->

  

### Arquivo: `server/src/index.ts`

  

```typescript

import "reflect-metadata"; // Necessário para decorators do TypeORM

import express from "express";

import cors from "cors";

  

const app = express();

  

// 1️⃣ Middlewares globais (executam em TODA requisição)

app.use(cors()); // Libera CORS

app.use(express.json()); // Parseia JSON do body

  

// 2️⃣ Inicializa o banco e monta as rotas

AppDataSource.initialize().then(() => {

  // Injeção de dependência manual

  const repository = AppDataSource.getRepository(Product);

  const service = new ProductService(repository);

  const controller = new ProductController(service);

  

  // 3️⃣ Rotas (com validação Zod embutida)

  app.use("/api", createProductRouter(controller));

  

  // 4️⃣ Error handler (SEMPRE o último middleware)

  app.use(errorHandler);

  

  app.listen(3000);

});

```

  

> **Ordem dos middlewares:**

> `cors → json → rotas (com validação) → errorHandler`

> Se o error handler viesse antes das rotas, ele nunca capturaria erros.

  

---

  

## 11 — Rotas e Validação com Zod

  

<!--

Explicar:

- Definição RESTful das rotas: GET, POST, DELETE

- Middleware de validação: validateBody()

- Como o validateBody funciona: schema.parse(req.body)

- Se válido → next(); se inválido → 400 com erros formatados

- O schema é o MESMO do shared/ (single source of truth)

-->

  

### Arquivo: `server/src/routes/productRouter.ts`

  

```typescript

export const createProductRouter = (controller: ProductController) => {

  const router = Router();

  

  router.get("/products", controller.list.bind(controller));

  router.get("/products/:id", controller.getById.bind(controller));

  router.post(

    "/products",

    validateBody(createProductSchema), // ← Middleware de validação

    controller.create.bind(controller),

  );

  router.delete("/products/:id", controller.delete.bind(controller));

  

  return router;

};

```

  

### Middleware `validateBody`

  

```typescript

export const validateBody = (schema: z.ZodSchema<any>) => {

  return (req: Request, res: Response, next: NextFunction) => {

    try {

      req.body = schema.parse(req.body); // Valida E transforma

      next(); // ✅ Dados válidos → próximo middleware

    } catch (error) {

      if (error instanceof z.ZodError) {

        return res.status(400).json({

          // ❌ Dados inválidos → 400

          message: "Validation error",

          errors: error,

        });

      }

      return next(error); // Erro inesperado → errorHandler

    }

  };

};

```

  

> O `schema.parse()` não apenas valida — ele também **transforma** os dados (ex: `z.coerce.number()` converte string para número).

  

---

  

## 12 — Controller — Orquestrando Requisições

  

<!--

Explicar:

- Responsabilidade: receber req/res, delegar ao service, retornar resposta

- Padrão try/catch com next(error) para delegar erros

- Não contém lógica de negócio

- HTTP status codes: 200, 201, 204, 404

-->

  

### Arquivo: `server/src/controllers/productController.ts`

  

```typescript

export class ProductController {

  constructor(private productService: ProductService) {}

  

  async list(req: Request, res: Response, next: NextFunction) {

    try {

      const products = await this.productService.getAllProducts();

      return res.json(products); // 200 OK (implícito)

    } catch (error) {

      return next(error); // Delega ao errorHandler

    }

  }

  

  async create(req: Request, res: Response, next: NextFunction) {

    try {

      const created = await this.productService.createProduct(req.body);

      return res.status(201).json(created); // 201 Created

    } catch (error) {

      return next(error);

    }

  }

  

  async delete(req: Request, res: Response, next: NextFunction) {

    try {

      await this.productService.deleteProduct(req.params.id);

      return res.status(204).send(); // 204 No Content

    } catch (error) {

      return next(error);

    }

  }

}

```

  

---

  

## 13 — Service — Lógica de Negócio

  

<!--

Explicar:

- Responsabilidade: conter a lógica de negócio

- Recebe o Repository via construtor (injeção de dependência)

- Usa métodos do TypeORM: find, findOne, create, save, delete

- relations: ["categoryRelation", "tagsRelation"] para carregar relações

-->

  

### Arquivo: `server/src/services/productService.ts`

  

```typescript

export class ProductService {

  constructor(private productRepository: Repository<Product>) {}

  

  async createProduct(data: Partial<Product>): Promise<Product> {

    const product = this.productRepository.create(data);

    return await this.productRepository.save(product);

  }

  

  async getAllProducts(): Promise<Product[]> {

    return await this.productRepository.find({

      relations: ["categoryRelation", "tagsRelation"],

    });

  }

  

  async getProductById(id: string): Promise<Product | null> {

    return await this.productRepository.findOne({

      where: { id },

      relations: ["categoryRelation", "tagsRelation"],

    });

  }

  

  async deleteProduct(id: string): Promise<void> {

    await this.productRepository.delete(id);

  }

}

```

  

---

  

## 14 — Error Handler — Tratamento Global de Erros

  

<!--

Explicar:

- O que é um error-handling middleware no Express (4 parâmetros)

- Captura QUALQUER erro não tratado

- Normaliza a resposta de erro (status + message)

- Por que deve ser o ÚLTIMO middleware registrado

-->

  

### Arquivo: `server/src/middleware/errorHandler.ts`

  

```typescript

export function errorHandler(

  err: any,

  req: Request,

  res: Response,

  next: NextFunction,

) {

  console.error(err);

  

  const status = err?.status ?? err?.statusCode ?? 500;

  const message = err?.message ?? "Internal Server Error";

  

  res.status(status).send({

    success: false,

    error: message,

  });

}

```

  

> **4 parâmetros** `(err, req, res, next)` — é assim que o Express identifica um middleware de erro. Se tivesse apenas 3, seria um middleware comum.

  

---

  

## 15 — Frontend — React + Vite + Tailwind

  

<!--

Explicar:

- Por que React (componentização, ecossistema, estado declarativo)

- Vite como bundler (rápido, HMR, suporte nativo a TS)

- Tailwind CSS (utility-first, produtividade)

- Estrutura: pages/ para rotas, components/ para UI, services/ para API

- Alias @shared no vite.config.ts para importar schemas

-->

  

### Configuração do Vite

  

```typescript

// vite.config.ts

export default defineConfig({

  plugins: [react(), tailwindcss()],

  resolve: {

    alias: {

      "@shared": path.resolve(__dirname, "./shared"),

    },

  },

});

```

  

### Ponto de entrada

  

```tsx

// src/main.tsx

createRoot(document.getElementById("root")!).render(

  <StrictMode>

    <App />

  </StrictMode>,

);

```

  

---

  

## 16 — Roteamento com React Router

  

<!--

Explicar:

- SPA (Single Page Application) — navegação sem reload

- BrowserRouter, Routes, Route

- Rotas definidas: /, /create, /list, /detail/:id, * (404)

- useNavigate para navegação programática

- useParams para capturar parâmetros da URL

-->

  

### Arquivo: `src/App.tsx`

  

```tsx

function App() {

  return (

    <BrowserRouter>

      <Routes>

        <Route path="/" element={<Create />} />

        <Route path="/create" element={<Create />} />

        <Route path="/list" element={<List />} />

        <Route path="/detail/:id" element={<Detail />} />

        <Route path="*" element={<NotFound />} />

      </Routes>

    </BrowserRouter>

  );

}

```

  

### Mapa de rotas

  

| Rota          | Página              | Descrição                   |

| ------------- | ------------------- | --------------------------- |

| `/`           | `CreateProductPage` | Formulário de criação       |

| `/create`     | `CreateProductPage` | Formulário de criação       |

| `/list`       | `ListPage`          | Catálogo com busca e filtro |

| `/detail/:id` | `DetailPage`        | Detalhes de um produto      |

| `*`           | `NotFoundPage`      | Página 404                  |

  

---

  

## 17 — Serviço de API (Fetch Client)

  

<!--

Explicar:

- Centralização das chamadas HTTP em um único arquivo

- Uso do fetch nativo (sem axios)

- Tipagem dos retornos com os tipos do shared/

- Tratamento de erros (response.ok)

- Cada método mapeia 1:1 com uma rota do backend

-->

  

### Arquivo: `src/services/api.ts`

  

```typescript

const API_BASE_URL = "http://localhost:3000/api";

  

export const api = {

  createProduct: async (data: CreateProductInput): Promise<Product> => {

    const response = await fetch(`${API_BASE_URL}/products`, {

      method: "POST",

      headers: { "Content-Type": "application/json" },

      body: JSON.stringify(data),

    });

    if (!response.ok) throw new Error("Failed to create product");

    return response.json();

  },

  

  getAllProducts: async (): Promise<Product[]> => {

    /* GET /products */

  },

  getProductById: async (id: string): Promise<Product> => {

    /* GET /products/:id */

  },

  deleteProduct: async (id: string): Promise<void> => {

    /* DELETE /products/:id */

  },

};

```

  

### Mapeamento API → Backend

  

| Método API           | HTTP Verb | Rota Backend        |

| -------------------- | --------- | ------------------- |

| `createProduct()`    | POST      | `/api/products`     |

| `getAllProducts()`   | GET       | `/api/products`     |

| `getProductById(id)` | GET       | `/api/products/:id` |

| `deleteProduct(id)`  | DELETE    | `/api/products/:id` |

  

---

  

## 18 — Formulários com React Hook Form + Zod

  

<!--

Explicar:

- Por que React Hook Form (performance, sem re-renders desnecessários)

- zodResolver: conecta o schema Zod ao formulário

- O MESMO createProductSchema é usado no frontend E no backend

- register() para conectar inputs ao form

- handleSubmit() para submissão tipada

- formState.errors para exibir mensagens de erro

- watch() para observar valores em tempo real (ex: tags)

-->

  

### Integração React Hook Form + Zod

  

```tsx

import { useForm } from "react-hook-form";

import { zodResolver } from "@hookform/resolvers/zod";

import {

  createProductSchema,

  type CreateProductInput,

} from "@shared/types/productSchema";

  

const {

  register, // Conecta inputs ao form

  handleSubmit, // Wrapper para onSubmit com validação

  watch, // Observa valores em tempo real

  setValue, // Define valores programaticamente

  formState: {

    errors, // Erros de validação (mensagens do Zod)

    isSubmitting, // Estado de loading

  },

} = useForm<CreateProductInput>({

  resolver: zodResolver(createProductSchema), // ← Zod valida aqui

  defaultValues: {

    active: true,

    tags: [],

  },

});

```

  

### Fluxo de validação

  

```

Usuário preenche form

        │

        ▼

handleSubmit(onSubmit)

        │

        ▼

zodResolver valida com createProductSchema

        │

        ├── ✅ Válido → onSubmit(data) → api.createProduct(data)

        │

        └── ❌ Inválido → formState.errors atualizado

                          → mensagens do Zod exibidas nos inputs

```

  

> **Validação dupla:** o mesmo schema valida no **frontend** (UX rápida) e no **backend** (segurança). Mesmo que o frontend seja burlado, o backend rejeita dados inválidos.

  

---

  

## 19 — Componentes — Estrutura e Composição

  

<!--

Explicar:

- Árvore de componentes e como se compõem

- ProductForm: formulário completo com todos os campos

- ProductList: listagem com busca, loading, erro

- ProductDetail: visualização com ações (editar, deletar)

- Tag / TagLabel: seleção de tags (checkbox grid)

- Category: dropdown de categorias

- Lucide React para ícones

-->

  

### Árvore de componentes

  

```

App

├── CreateProductPage

│   └── ProductForm

│       ├── Tag

│       │   └── TagLabel (× N)

│       └── (inputs: name, price, category, active)

│

├── ListPage

│   └── ProductList

│       └── ProductCard (× N)

│

├── DetailPage

│   └── ProductDetail

│

└── NotFoundPage

```

  

### Componentes e suas responsabilidades

  

| Componente      | Props principais               | Responsabilidade                        |

| --------------- | ------------------------------ | --------------------------------------- |

| `ProductForm`   | `formId`, `onSubmittingChange` | Formulário de criação com validação Zod |

| `ProductList`   | —                              | Listagem, busca, loading/erro           |

| `ProductDetail` | `id`                           | Exibição de detalhes, exclusão          |

| `Tag`           | `selectedTags`, `onTagChange`  | Grid de seleção de tags                 |

| `TagLabel`      | `name`, `checked`, `onChange`  | Checkbox individual de tag              |

| `Category`      | —                              | Dropdown de categorias                  |

  

---

  

## 20 — Fluxo Completo — Da UI ao Banco

  

<!--

Explicar:

- Percurso completo de um POST /products

- Desde o clique no botão "Salvar" até o INSERT no PostgreSQL

- E o caminho de volta (resposta 201 → navegação para /list)

-->

  

### Exemplo: Criando um novo produto

  

```

1. Usuário preenche o formulário (ProductForm)

   └─▶ React Hook Form + Zod validam no FRONTEND

  

2. handleSubmit → api.createProduct(data)

   └─▶ fetch POST /api/products com JSON

  

3. Express recebe a requisição

   └─▶ cors() → express.json() → Router

  

4. validateBody(createProductSchema)

   └─▶ Zod valida no BACKEND (mesma regra!)

  

5. ProductController.create()

   └─▶ Recebe req.body já validado

  

6. ProductService.createProduct(data)

   └─▶ repository.create(data) → repository.save()

  

7. TypeORM gera o SQL

   └─▶ INSERT INTO product (...) VALUES (...)

  

8. PostgreSQL persiste os dados

   └─▶ Retorna o registro com id (UUID) gerado

  

9. Resposta sobe: DB → TypeORM → Service → Controller → Express → fetch

   └─▶ 201 Created + JSON do produto

  

10. Frontend recebe → navigate("/list")

    └─▶ ProductList faz GET /api/products e exibe o novo item

```

  

---

  

## 📚 Referências

  

<!--

Adicionar links para documentação oficial de cada tecnologia usada

-->

  

| Tecnologia      | Documentação                         |

| --------------- | ------------------------------------ |

| TypeScript      | https://www.typescriptlang.org/docs/ |

| Zod             | https://zod.dev/                     |

| PostgreSQL      | https://www.postgresql.org/docs/     |

| TypeORM         | https://typeorm.io/                  |

| Express         | https://expressjs.com/               |

| React           | https://react.dev/                   |

| React Router    | https://reactrouter.com/             |

| React Hook Form | https://react-hook-form.com/         |

| Vite            | https://vite.dev/                    |

| Tailwind CSS    | https://tailwindcss.com/docs/        |

  

---

  

> **Este tutorial segue a progressão: Banco de Dados → Backend → Frontend**, refletindo o fluxo real dos dados no sistema. Cada seção constrói sobre a anterior, formando uma visão completa da arquitetura full-stack.