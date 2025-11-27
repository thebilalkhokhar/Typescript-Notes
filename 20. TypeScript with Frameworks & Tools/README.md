# 🧰 **20. TypeScript with Frameworks & Tools — Explained**

TypeScript integrates with both **backend** and **frontend frameworks**, providing type safety, better autocomplete, and maintainability.

---

## **1. TypeScript with Node.js**

- Node.js projects can fully use TS for:

  - Modules (`import` / `export`)
  - Async/await
  - Typed environment variables

- Example setup:

```bash
npm init -y
npm install typescript ts-node @types/node --save-dev
npx tsc --init
```

- Use `ts-node` for development to run `.ts` files without compiling.

---

## **2. TypeScript with Express**

- Provides **type safety for requests, responses, and middleware**.
- Install:

```bash
npm install express
npm install --save-dev @types/express
```

- Example:

```ts
import express, { Request, Response } from "express";

const app = express();

app.get("/users", (req: Request, res: Response) => {
  res.send("Hello TypeScript with Express!");
});
```

- **Benefits:** safer route handlers, typed params, query, and body.

---

## **3. TypeScript with React**

- Enables **typed props, state, refs, and events**.
- File extension: `.tsx`
- Example:

```ts
interface Props {
  name: string;
}

const Greeting: React.FC<Props> = ({ name }) => {
  return <h1>Hello, {name}</h1>;
};
```

- Use **Generics** for reusable components:

```ts
function List<T>({ items }: { items: T[] }) {
  /* ... */
}
```

- Integrates well with hooks (`useState`, `useRef`) and event types.

---

## **4. TypeScript with Next.js**

- Next.js fully supports TypeScript.
- Setup:

```bash
npx create-next-app@latest --ts
```

- Features:

  - Typed API routes
  - Typed `getServerSideProps` and `getStaticProps`
  - Component props and state typed

---

## **5. TypeScript with Angular**

- Angular is **built on TypeScript**.
- Benefits:

  - Strong typing for components, services, and DI
  - Compile-time error checks

- Decorators (`@Component`, `@Injectable`) are heavily used with TS.

---

## **6. TypeScript with Vue**

- Vue 3 supports TypeScript natively.
- Setup:

```bash
npm install vue@next
npm install --save-dev typescript
```

- Benefits:

  - Typed props, refs, computed properties
  - Vue components can use `.ts` or `<script lang="ts">`

- Supports class-based and composition API approaches.

---

## **7. Using TypeScript in Frontend Build Tools**

### **Vite**

- Modern, fast bundler
- Supports TypeScript out of the box

```bash
npm create vite@latest my-app -- --template react-ts
```

### **Webpack**

- Requires `ts-loader` or `babel-loader` with TypeScript

```bash
npm install ts-loader typescript --save-dev
```

### **Benefits**

- Type checking during build
- Faster development with hot module replacement
- Works seamlessly with React, Vue, or Angular

---

## **8. Practical MERN Tips**

- **Backend (Node/Express)**: Always type routes, request body, query params, and responses.
- **Frontend (React/Next.js)**: Type props, state, events, refs, and API responses.
- **Full-stack consistency**: Define shared types/interfaces for both frontend and backend.
- Use **Vite** for React/MERN frontend for faster development.
- Combine with **tsconfig paths** for cleaner imports.

---
