# 🏗️ **8. Classes & OOP in TypeScript**

TypeScript enhances JavaScript classes with **strong typing**, **access modifiers**, and **abstract/interface support**, making OOP patterns safer and more predictable.

---

## **1. Class Syntax & Access Modifiers**

TypeScript supports three access levels:

```ts
class User {
  public name: string; // accessible anywhere
  private password: string; // accessible only inside this class
  protected role: string; // accessible in this class & subclasses

  constructor(name: string, password: string, role: string) {
    this.name = name;
    this.password = password;
    this.role = role;
  }
}
```

Usage:

```ts
const u = new User("Bilal", "secret", "admin");
console.log(u.name); // ✅ OK
console.log(u.password); // ❌ Error
```

---

## **2. Readonly Properties**

`readonly` ensures a property **cannot be changed after initialization**.

```ts
class Product {
  readonly id: number;
  constructor(id: number, public name: string) {
    this.id = id;
  }
}
```

`id` cannot be modified after creation.

---

## **3. Parameter Properties (Shorthand)**

You can define and initialize properties directly in the constructor:

```ts
class Employee {
  constructor(public name: string, private salary: number) {}
}

const emp = new Employee("Ali", 50000);
console.log(emp.name); // ✅ public
// console.log(emp.salary); // ❌ private
```

---

## **4. Inheritance**

TypeScript classes can **extend** other classes:

```ts
class Person {
  constructor(public name: string) {}
  greet() {
    console.log(`Hello ${this.name}`);
  }
}

class Student extends Person {
  constructor(name: string, public grade: number) {
    super(name); // call parent constructor
  }

  study() {
    console.log(`${this.name} is studying`);
  }
}

const s = new Student("Bilal", 10);
s.greet(); // Hello Bilal
s.study(); // Bilal is studying
```

---

## **5. Method Overriding**

Subclasses can **override parent methods**:

```ts
class Animal {
  speak() {
    console.log("Animal speaks");
  }
}

class Dog extends Animal {
  speak() {
    console.log("Dog barks");
  } // override
}

const dog = new Dog();
dog.speak(); // Dog barks
```

---

## **6. Getters and Setters**

Control access to properties:

```ts
class BankAccount {
  private _balance: number = 0;

  get balance() {
    return this._balance;
  }

  set balance(amount: number) {
    if (amount >= 0) this._balance = amount;
    else console.error("Invalid balance");
  }
}

const account = new BankAccount();
account.balance = 100; // setter
console.log(account.balance); // getter → 100
```

---

## **7. Static Members**

Properties/methods **belong to the class**, not instances:

```ts
class MathUtils {
  static PI = 3.1416;

  static circleArea(radius: number) {
    return MathUtils.PI * radius ** 2;
  }
}

console.log(MathUtils.circleArea(2)); // 12.5664
```

No need to create an instance to use them.

---

## **8. Abstract Classes**

Abstract classes **cannot be instantiated directly**.
They define a contract for subclasses.

```ts
abstract class Shape {
  abstract area(): number; // must be implemented
  describe() {
    console.log("I am a shape");
  }
}

class Circle extends Shape {
  constructor(public radius: number) {
    super();
  }
  area() {
    return Math.PI * this.radius ** 2;
  }
}
```

- `Shape` cannot be `new`ed
- `Circle` must implement `area()`

---

## **9. `implements` and `extends`**

- `extends` → inherit from a class
- `implements` → implement an interface contract

```ts
interface Flyable {
  fly(): void;
}

class Bird implements Flyable {
  fly() {
    console.log("Flying");
  }
}

class Eagle extends Bird {} // inherit from Bird
```

---

## **10. `super` Keyword Usage**

- Call **parent constructor**:

```ts
class Animal {
  constructor(public name: string) {}
}

class Dog extends Animal {
  constructor(name: string, public breed: string) {
    super(name); // parent constructor
  }
}
```

- Call **parent method**:

```ts
class Parent {
  greet() {
    console.log("Hello from parent");
  }
}

class Child extends Parent {
  greet() {
    super.greet(); // call parent's greet
    console.log("Hello from child");
  }
}
```

---

# ✅ **Quick Summary Table**

| Feature              | Description                             |
| -------------------- | --------------------------------------- |
| Class syntax         | Define structured objects               |
| Access modifiers     | `public`, `private`, `protected`        |
| Readonly             | Immutable properties                    |
| Parameter properties | Shorthand constructor initialization    |
| Inheritance          | `extends` to reuse code                 |
| Method overriding    | Customize behavior in subclasses        |
| Getters/Setters      | Controlled property access              |
| Static members       | Class-level properties/methods          |
| Abstract classes     | Cannot instantiate, define contract     |
| Implements/Extends   | Interface contract vs class inheritance |
| Super keyword        | Call parent constructor/methods         |

---
