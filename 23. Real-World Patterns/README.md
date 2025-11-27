# 📘 **23. Real-World Patterns — Explained**

These patterns help **organize code, enforce type safety, and standardize data flow** across backend and frontend applications.

---

## **1. DTOs (Data Transfer Objects)**

- DTOs define the **shape of data** sent between layers (frontend ↔ backend).
- Helps enforce **type safety and validation**.

```ts
// user.dto.ts
export interface CreateUserDTO {
  name: string;
  email: string;
  password: string;
}

// Usage in Express controller
app.post("/users", (req, res) => {
  const user: CreateUserDTO = req.body; // Typed
});
```

- Advantages:

  - Prevents unexpected fields
  - Works well with validation libraries (e.g., `class-validator`)

---

## **2. Repository Pattern with Interfaces**

- Encapsulates **data access logic** in a separate layer.
- Use interfaces for type-safe contracts:

```ts
// user.repository.ts
export interface IUserRepository {
  findById(id: string): Promise<User | null>;
  create(data: CreateUserDTO): Promise<User>;
}

// Implementation
export class UserRepository implements IUserRepository {
  async findById(id: string) {
    /* ... */
  }
  async create(data: CreateUserDTO) {
    /* ... */
  }
}
```

- Benefits:

  - Decouples business logic from data access
  - Makes unit testing easier
  - Supports switching databases with minimal changes

---

## **3. Using Generics for API Responses**

- Create reusable **generic response types** for REST or GraphQL APIs.

```ts
interface ApiResponse<T> {
  data: T;
  error?: string;
}

const response: ApiResponse<User[]> = {
  data: [{ name: "Bilal", email: "bilal@example.com" }],
};
```

- Advantages:

  - Reduces boilerplate
  - Ensures **consistent typing** across APIs

---

## **4. Advanced Type-Safe APIs (Axios + TypeScript)**

- Axios with TypeScript allows **typed requests and responses**.

```ts
import axios from "axios";

interface User {
  id: number;
  name: string;
}

async function fetchUsers(): Promise<User[]> {
  const res = await axios.get<User[]>("/api/users");
  return res.data;
}
```

- Benefits:

  - Compile-time type safety
  - Autocomplete in IDE
  - Detect mismatched API structures early

- For POST requests:

```ts
interface CreateUserDTO {
  name: string;
  email: string;
}
const createUser = async (user: CreateUserDTO): Promise<User> => {
  const res = await axios.post<User>("/api/users", user);
  return res.data;
};
```

---

## **5. Type-Safe Configuration Files**

- Store configuration with **typed interfaces**:

```ts
// config.ts
export interface Config {
  PORT: number;
  DATABASE_URL: string;
}

export const config: Config = {
  PORT: parseInt(process.env.PORT || "3000"),
  DATABASE_URL: process.env.DATABASE_URL || "",
};
```

- Advantages:

  - Avoid runtime errors due to missing or invalid config
  - Useful for **environment-based settings** in Node or React

---

## **6. Practical MERN Tips**

- Use **DTOs** for all API inputs/outputs to enforce contracts.
- Use **repository pattern** for all database operations for modularity and testability.
- Make API responses **generic and typed** to reduce errors.
- Use **Axios with typed requests** for frontend-backend communication.
- Keep **config files type-safe** to prevent deployment issues.

---
