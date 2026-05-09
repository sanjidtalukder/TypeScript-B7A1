# Mastering Generics: Building Reusable, Strictly-Typed Components in TypeScript

## Introduction

One of TypeScript's most powerful features is **Generics**—a way to write code that works with multiple data types while maintaining strict type safety. Generics allow you to create reusable functions, classes, and interfaces that can work with any data type you pass in, without sacrificing the compile-time type checking that makes TypeScript valuable. In this blog, we'll explore how generics enable you to build flexible, type-safe components.

## The Problem: Duplicating Functions for Different Types

Before understanding the power of generics, consider a common scenario. Suppose you need functions to return a value and log it:

```typescript
function returnString(value: string): string {
  console.log("Value:", value);
  return value;
}

function returnNumber(value: number): number {
  console.log("Value:", value);
  return value;
}

function returnBoolean(value: boolean): boolean {
  console.log("Value:", value);
  return value;
}
```

This approach violates the DRY principle—you're repeating the same logic for different types. As your application grows, maintaining multiple similar functions becomes tedious and error-prone.

## The Solution: Generics with Type Parameters

Generics introduce a **type parameter** (usually denoted as `<T>`) that acts as a placeholder for any type. This allows you to write a single function that works with multiple types while preserving type safety:

```typescript
function identity<T>(value: T): T {
  console.log("Value:", value);
  return value;
}

// TypeScript infers the type automatically
const result1 = identity("hello"); // T is string
const result2 = identity(42); // T is number
const result3 = identity(true); // T is boolean

// You can also explicitly specify the type
const result4 = identity<string>("world"); // T is explicitly string
```

In this example, the generic function `identity<T>` works with any type. When called with a string, `T` becomes `string`. When called with a number, `T` becomes `number`. The return type always matches the input type, maintaining strict type safety.

## Generic Functions: Practical Examples

Let's explore more practical uses of generic functions:

### Example 1: Generic Array Filtering

```typescript
function filterArray<T>(array: T[], predicate: (item: T) => boolean): T[] {
  return array.filter(predicate);
}

const numbers = [1, 2, 3, 4, 5];
const evenNumbers = filterArray(numbers, (n) => n % 2 === 0);
// Result: [2, 4]

const words = ["apple", "banana", "avocado"];
const wordsStartingWithA = filterArray(words, (w) => w.startsWith("a"));
// Result: ["apple", "avocado"]
```

### Example 2: Generic API Response Handler

```typescript
function handleApiResponse<T>(response: { data: T; status: number }): T {
  if (response.status === 200) {
    return response.data;
  }
  throw new Error("API Error");
}

interface User {
  id: number;
  name: string;
}

const userData = handleApiResponse<User>({
  data: { id: 1, name: "Alice" },
  status: 200,
});
// userData is strictly typed as User
```

## Generic Classes: Creating Flexible Data Structures

Generics shine in class definitions, allowing you to create flexible data structures that maintain type safety:

```typescript
class Stack<T> {
  private items: T[] = [];

  push(item: T): void {
    this.items.push(item);
  }

  pop(): T | undefined {
    return this.items.pop();
  }

  peek(): T | undefined {
    return this.items[this.items.length - 1];
  }

  isEmpty(): boolean {
    return this.items.length === 0;
  }
}

// Using the generic Stack with strings
const stringStack = new Stack<string>();
stringStack.push("hello");
stringStack.push("world");
console.log(stringStack.pop()); // "world"

// Using the same Stack class with numbers
const numberStack = new Stack<number>();
numberStack.push(1);
numberStack.push(2);
numberStack.push(3);
console.log(numberStack.pop()); // 3
```

Notice how a single `Stack` class works for any type while maintaining type safety. If you try to push a string to a `Stack<number>`, TypeScript will immediately catch the error.

## Generic Interfaces: Designing Flexible Contracts

Generic interfaces allow you to define contracts that work with any data type:

```typescript
interface Repository<T> {
  getById(id: number): T | undefined;
  getAll(): T[];
  save(item: T): void;
  delete(id: number): void;
}

interface User {
  id: number;
  name: string;
  email: string;
}

class UserRepository implements Repository<User> {
  private users: User[] = [];

  getById(id: number): User | undefined {
    return this.users.find((u) => u.id === id);
  }

  getAll(): User[] {
    return this.users;
  }

  save(item: User): void {
    this.users.push(item);
  }

  delete(id: number): void {
    this.users = this.users.filter((u) => u.id !== id);
  }
}

// The same interface can be used for any entity
interface Product {
  id: number;
  name: string;
  price: number;
}

class ProductRepository implements Repository<Product> {
  private products: Product[] = [];

  getById(id: number): Product | undefined {
    return this.products.find((p) => p.id === id);
  }

  getAll(): Product[] {
    return this.products;
  }

  save(item: Product): void {
    this.products.push(item);
  }

  delete(id: number): void {
    this.products = this.products.filter((p) => p.id !== id);
  }
}
```

## Generic Constraints: Restricting Type Parameters

Sometimes you need to restrict what types can be used with a generic. This is where **generic constraints** come in:

```typescript
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user = { name: "Alice", age: 30 };

const name = getProperty(user, "name"); // OK: "name" is a property of user
// const error = getProperty(user, "email"); // Error: "email" doesn't exist on user
```

In this example, `K extends keyof T` ensures that `K` is only a valid property key of `T`. This prevents runtime errors by catching incorrect property access at compile time.

Another common constraint is ensuring a type has certain properties:

```typescript
interface HasId {
  id: number;
}

function printId<T extends HasId>(obj: T): void {
  console.log("ID:", obj.id);
}

printId({ id: 1, name: "Alice" }); // OK
// printId({ name: "Bob" });            // Error: no 'id' property
```

## Benefits of Generics: Why They Matter

**1. Code Reusability:** Write once, use everywhere. A single generic function or class works for any type.

**2. Type Safety:** The compiler ensures that the types you use are consistent throughout your code.

**3. Prevention of Type Casting:** With generics, you avoid unsafe type casts like `as any` that compromise type safety.

```typescript
// Without generics (unsafe)
function getValue(data: any): any {
  return data.value;
}

// With generics (safe)
function getValue<T extends { value: unknown }>(data: T): T["value"] {
  return data.value;
}
```

**4. Better IDE Support:** IDEs can provide accurate autocompletion and error detection when generics are used.

**5. Self-Documenting Code:** Generic types make it clear what data structures your functions and classes work with.

## Real-World Example: A Generic HTTP Client

```typescript
interface ApiResponse<T> {
  data: T;
  status: number;
  message: string;
}

class HttpClient {
  async get<T>(url: string): Promise<ApiResponse<T>> {
    const response = await fetch(url);
    const data = await response.json();
    return {
      data: data as T,
      status: response.status,
      message: "Success",
    };
  }
}

interface Article {
  id: number;
  title: string;
  content: string;
}

const client = new HttpClient();

// The response is strictly typed as ApiResponse<Article>
const response = await client.get<Article>("/api/articles/1");
// response.data.title is recognized as a string
console.log(response.data.title);
```

## Conclusion

Generics are fundamental to writing professional, maintainable TypeScript code. They allow you to build reusable components and functions that work with any data type while maintaining strict type safety. By mastering generics, you'll write code that is more flexible, less error-prone, and easier to maintain—hallmarks of high-quality TypeScript development.
