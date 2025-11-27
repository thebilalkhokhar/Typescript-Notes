# 🌐 **16. DOM & Browser APIs in TypeScript**

TypeScript allows you to **safely interact with the DOM** and browser APIs while ensuring type safety.

---

## **1. Typing DOM Elements**

- Accessing elements using `document.querySelector` or `getElementById` requires **type assertions**.

```ts
const input = document.querySelector("#name") as HTMLInputElement;
input.value = "Bilal"; // ✅ safe
```

- Alternative using `HTMLElement` when type is unknown:

```ts
const div = document.getElementById("container");
if (div) {
  div.innerHTML = "Hello";
}
```

- Use `HTMLInputElement`, `HTMLButtonElement`, `HTMLDivElement`, etc., for precise typing.

---

## **2. Event Listeners & Event Types**

- Always type the **event object** in TypeScript.

```ts
const button = document.querySelector("button") as HTMLButtonElement;

button.addEventListener("click", (event: MouseEvent) => {
  console.log("Clicked!", event.clientX, event.clientY);
});
```

- Common event types:

  - `MouseEvent` → clicks, moves
  - `KeyboardEvent` → key presses
  - `FocusEvent` → focus/blur
  - `InputEvent` → typing/input changes

- Example for input typing:

```ts
const input = document.querySelector("input") as HTMLInputElement;
input.addEventListener("input", (e: Event) => {
  const target = e.target as HTMLInputElement;
  console.log(target.value);
});
```

---

## **3. Using `HTMLElement`, `Event`, etc.**

- `HTMLElement` → generic type for any HTML element
- `HTMLDivElement`, `HTMLInputElement`, etc. → specific element types
- `Event` → base type for all events

```ts
const div = document.querySelector("div") as HTMLElement;

div.addEventListener("click", (e: Event) => {
  console.log(e.type); // "click"
});
```

- Use **type narrowing** to handle specific elements safely.

---

## **4. Working with Fetch API in TypeScript**

- TypeScript can type **response JSON** for better safety.

```ts
interface User {
  id: number;
  name: string;
  email: string;
}

async function fetchUser(id: number): Promise<User> {
  const response = await fetch(
    `https://jsonplaceholder.typicode.com/users/${id}`
  );
  const data: User = await response.json();
  return data;
}

fetchUser(1).then((user) => console.log(user.name));
```

- Benefits:

  - Type-safe API responses
  - Catch errors at compile time
  - Autocomplete in VSCode for response properties

- For **arrays**:

```ts
async function fetchUsers(): Promise<User[]> {
  const res = await fetch("https://jsonplaceholder.typicode.com/users");
  const data: User[] = await res.json();
  return data;
}
```

---

## **5. Practical MERN Tips**

- Always type **HTML elements** and **events** in React or vanilla JS.
- For dynamic elements, use **`as` assertion** carefully.
- Always type **fetch API responses** to prevent runtime errors.
- Combine with **Generics** for reusable API fetch functions:

```ts
async function fetchData<T>(url: string): Promise<T> {
  const res = await fetch(url);
  const data: T = await res.json();
  return data;
}
```

- Then call as:

```ts
const user = await fetchData<User>("https://api/users/1");
```

---
