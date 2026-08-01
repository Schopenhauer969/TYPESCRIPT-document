# 🔷 TypeScript — Complete Guide (Beginner to Advanced)

> A complete, hands-on guide to TypeScript — from your first typed variable to generics, advanced types, and production-ready configuration.

---

## 📚 Table of Contents

1. [Introduction](#1-introduction)
2. [Prerequisites & Setup](#2-prerequisites--setup)
3. [Your First TypeScript File](#3-your-first-typescript-file)
4. [Basic Types](#4-basic-types)
5. [Interfaces & Type Aliases](#5-interfaces--type-aliases)
6. [Functions](#6-functions)
7. [Arrays & Tuples](#7-arrays--tuples)
8. [Enums](#8-enums)
9. [Union & Intersection Types](#9-union--intersection-types)
10. [Classes & OOP](#10-classes--oop)
11. [Generics](#11-generics)
12. [Type Narrowing & Guards](#12-type-narrowing--guards)
13. [Utility Types](#13-utility-types)
14. [Advanced Types](#14-advanced-types)
15. [Modules](#15-modules)
16. [Async/Await & Promises](#16-asyncawait--promises)
17. [Working with the DOM](#17-working-with-the-dom)
18. [tsconfig.json](#18-tsconfigjson)
19. [Best Practices](#19-best-practices)
20. [Full Example Project](#20-full-example-project)
21. [Resources](#21-resources)

---

## 1. Introduction

TypeScript is a strongly-typed superset of JavaScript developed by Microsoft. It adds **static type checking** on top of JavaScript, catching errors at compile time instead of at runtime, then compiles ("transpiles") down to plain JavaScript.

**Key facts:**
- Every valid JavaScript file is also valid TypeScript
- Types are checked at compile time, then erased — they don't exist at runtime
- Improves editor autocomplete, refactoring safety, and documentation
- Compiles to plain JavaScript via the `tsc` compiler

---

## 2. Prerequisites & Setup

- Solid JavaScript fundamentals
- **Node.js** installed
- A code editor: **VS Code** (has first-class TypeScript support built in)

```bash
# Install TypeScript globally
npm install -g typescript

# Verify installation
tsc --version
```

**Setting up a project:**

```bash
mkdir my-ts-project
cd my-ts-project
npm init -y
npm install typescript --save-dev
npx tsc --init   # Creates a tsconfig.json file
```

---

## 3. Your First TypeScript File

```typescript
// hello.ts
function greet(name: string): string {
    return `Hello, ${name}!`;
}

console.log(greet("Sophea"));
```

```bash
# Compile .ts to .js
tsc hello.ts

# This creates hello.js, then run it with Node
node hello.js

# Or run directly without a separate compile step (using ts-node)
npm install -g ts-node
ts-node hello.ts
```

**What changed from JavaScript:** the `: string` after both `name` and the function's closing parenthesis are **type annotations** — they tell the compiler exactly what types are expected and returned.

---

## 4. Basic Types

```typescript
// Primitive types
let age: number = 25;
let price: number = 19.99;
let username: string = "sophea_dev";
let isActive: boolean = true;

// Arrays
let scores: number[] = [90, 85, 78];
let names: Array<string> = ["Dara", "Sophea"]; // Generic syntax, same meaning

// Tuples — fixed-length array with known types at each position
let coordinate: [number, number] = [10, 20];
let entry: [string, number] = ["age", 25];

// any — disables type checking (avoid when possible)
let anything: any = "could be anything";
anything = 42; // No error, but you lose all type safety

// unknown — safer alternative to `any`, forces a type check before use
let userInput: unknown = "hello";
if (typeof userInput === "string") {
    console.log(userInput.toUpperCase()); // OK, narrowed to string
}

// void — for functions that return nothing
function logMessage(message: string): void {
    console.log(message);
}

// null and undefined
let empty: null = null;
let notSet: undefined = undefined;

// never — for functions that never return (always throw or loop forever)
function throwError(message: string): never {
    throw new Error(message);
}

// object
let user: object = { name: "Sophea", age: 25 };

// Type inference — TypeScript infers the type automatically when possible
let inferred = "Hello"; // Inferred as `string`, no annotation needed
```

---

## 5. Interfaces & Type Aliases

```typescript
// Interface — describes the shape of an object
interface User {
    id: number;
    name: string;
    email: string;
    isAdmin?: boolean;      // Optional property (may be undefined)
    readonly createdAt: Date; // Cannot be reassigned after creation
}

const user: User = {
    id: 1,
    name: "Sophea",
    email: "sophea@example.com",
    createdAt: new Date()
};

// user.createdAt = new Date(); // Error — readonly property

// Extending interfaces
interface Admin extends User {
    permissions: string[];
}

const admin: Admin = {
    id: 2,
    name: "Dara",
    email: "dara@example.com",
    createdAt: new Date(),
    permissions: ["read", "write", "delete"]
};

// Type aliases — similar to interfaces, but more flexible (can alias any type)
type ID = number | string;
type Point = { x: number; y: number };

// Function type using an interface
interface MathOperation {
    (a: number, b: number): number;
}

const add: MathOperation = (a, b) => a + b;

// Index signatures — for objects with dynamic keys
interface StringDictionary {
    [key: string]: string;
}

const translations: StringDictionary = {
    hello: "Sousdey",
    goodbye: "Lea Heuy"
};
```

**Interface vs type alias:** Use `interface` for defining object shapes that might be extended later; use `type` for unions, tuples, or more complex compositions. Both are valid — many teams pick one convention and stick to it.

---

## 6. Functions

```typescript
// Basic typed function
function multiply(a: number, b: number): number {
    return a * b;
}

// Arrow function with types
const divide = (a: number, b: number): number => a / b;

// Optional parameters (must come after required ones)
function greet(name: string, greeting?: string): string {
    return `${greeting ?? "Hello"}, ${name}!`;
}

// Default parameters
function createUser(name: string, role: string = "user"): object {
    return { name, role };
}

// Rest parameters
function sum(...numbers: number[]): number {
    return numbers.reduce((total, n) => total + n, 0);
}

// Function overloads — multiple signatures for the same function
function combine(a: string, b: string): string;
function combine(a: number, b: number): number;
function combine(a: any, b: any): any {
    return a + b;
}

console.log(combine("Hello, ", "World")); // string overload
console.log(combine(5, 10));               // number overload

// Typed callback parameters
function processArray(arr: number[], callback: (item: number) => void): void {
    arr.forEach(callback);
}

processArray([1, 2, 3], (n) => console.log(n * 2));
```

---

## 7. Arrays & Tuples

```typescript
// Typed arrays
let numbers: number[] = [1, 2, 3];
let matrix: number[][] = [[1, 2], [3, 4]];

// readonly arrays — cannot be mutated
let fixedList: readonly number[] = [1, 2, 3];
// fixedList.push(4); // Error — push doesn't exist on a readonly array

// Tuples with named labels (improves readability)
type HttpResponse = [status: number, message: string];
const response: HttpResponse = [200, "OK"];

// Tuples with optional elements
type Coordinate3D = [number, number, number?];
const point2D: Coordinate3D = [10, 20];
const point3D: Coordinate3D = [10, 20, 30];

// Tuples with rest elements
type StringNumberBooleans = [string, number, ...boolean[]];
const data: StringNumberBooleans = ["hello", 42, true, false, true];
```

---

## 8. Enums

```typescript
// Numeric enum (values auto-increment starting from 0)
enum Direction {
    Up,      // 0
    Down,    // 1
    Left,    // 2
    Right    // 3
}

let move: Direction = Direction.Up;
console.log(move); // 0
console.log(Direction[0]); // "Up" — reverse mapping

// String enum (more readable when debugging/logging)
enum Status {
    Pending = "PENDING",
    Approved = "APPROVED",
    Rejected = "REJECTED"
}

function checkStatus(status: Status): string {
    return `Current status: ${status}`;
}

console.log(checkStatus(Status.Approved)); // "Current status: APPROVED"

// const enum — inlined at compile time for better performance, no runtime object
const enum LogLevel {
    Info,
    Warning,
    Error
}

// Alternative modern approach: "as const" object (often preferred over enums)
const Colors = {
    Red: "RED",
    Green: "GREEN",
    Blue: "BLUE"
} as const;

type Color = typeof Colors[keyof typeof Colors]; // "RED" | "GREEN" | "BLUE"
```

---

## 9. Union & Intersection Types

```typescript
// Union types — a value can be one of several types
type ID = number | string;

function printId(id: ID): void {
    console.log(`ID: ${id}`);
}

printId(101);
printId("abc-123");

// Union of literal types (very useful for constrained options)
type Direction = "north" | "south" | "east" | "west";

function move(direction: Direction): void {
    console.log(`Moving ${direction}`);
}

move("north"); // OK
// move("up");  // Error — not a valid Direction

// Intersection types — combine multiple types into one
interface Named {
    name: string;
}

interface Aged {
    age: number;
}

type Person = Named & Aged; // Must have BOTH name and age

const person: Person = { name: "Sophea", age: 25 };

// Union of object types (discriminated union — very powerful pattern)
interface Circle {
    kind: "circle";
    radius: number;
}

interface Square {
    kind: "square";
    sideLength: number;
}

type Shape = Circle | Square;

function getArea(shape: Shape): number {
    switch (shape.kind) {
        case "circle":
            return Math.PI * shape.radius ** 2; // TS knows this is a Circle here
        case "square":
            return shape.sideLength ** 2;         // TS knows this is a Square here
    }
}
```

---

## 10. Classes & OOP

```typescript
class Animal {
    // Access modifiers: public (default), private, protected
    protected name: string;
    private energy: number = 100;
    readonly species: string;

    constructor(name: string, species: string) {
        this.name = name;
        this.species = species;
    }

    makeSound(): string {
        return `${this.name} makes a sound`;
    }

    protected rest(): void {
        this.energy = 100;
    }
}

class Dog extends Animal {
    private breed: string;

    constructor(name: string, breed: string) {
        super(name, "Canine"); // Call the parent constructor
        this.breed = breed;
    }

    // Override the parent method
    override makeSound(): string {
        return `${this.name} barks! (${this.breed})`;
    }

    fetch(): string {
        return `${this.name} fetches the ball!`;
    }
}

const dog = new Dog("Rex", "Golden Retriever");
console.log(dog.makeSound()); // "Rex barks! (Golden Retriever)"

// Shorthand constructor properties (very common in modern TS)
class Point {
    constructor(
        public x: number,
        public y: number,
        private label: string = "point"
    ) {} // No need to manually assign this.x = x, etc.

    toString(): string {
        return `${this.label}(${this.x}, ${this.y})`;
    }
}

const p = new Point(10, 20);
console.log(p.toString()); // "point(10, 20)"

// Implementing an interface with a class
interface Playable {
    play(): void;
}

class MusicPlayer implements Playable {
    play(): void {
        console.log("Playing music...");
    }
}

// Abstract classes
abstract class Shape {
    abstract getArea(): number; // Must be implemented by subclasses

    describe(): string {
        return `This shape has an area of ${this.getArea()}`;
    }
}

class Rectangle extends Shape {
    constructor(private width: number, private height: number) {
        super();
    }

    getArea(): number {
        return this.width * this.height;
    }
}

const rect = new Rectangle(10, 5);
console.log(rect.describe()); // "This shape has an area of 50"

// Static members
class Counter {
    static count: number = 0;

    static increment(): number {
        return ++Counter.count;
    }
}

console.log(Counter.increment()); // 1
console.log(Counter.increment()); // 2
```

---

## 11. Generics

```typescript
// A generic function — works with any type, decided when called
function identity<T>(value: T): T {
    return value;
}

const num = identity<number>(42);      // Explicit type argument
const str = identity("Hello");          // Inferred as string

// Generic interfaces
interface Box<T> {
    contents: T;
}

const stringBox: Box<string> = { contents: "Hello" };
const numberBox: Box<number> = { contents: 42 };

// Generic classes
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

    get isEmpty(): boolean {
        return this.items.length === 0;
    }
}

const numberStack = new Stack<number>();
numberStack.push(1);
numberStack.push(2);
console.log(numberStack.pop()); // 2

// Generic constraints — restrict T to types that have certain properties
interface HasLength {
    length: number;
}

function logLength<T extends HasLength>(item: T): void {
    console.log(`Length: ${item.length}`);
}

logLength("Hello");        // OK — strings have .length
logLength([1, 2, 3]);      // OK — arrays have .length
// logLength(42);           // Error — numbers don't have .length

// Multiple type parameters
function mergeObjects<T, U>(a: T, b: U): T & U {
    return { ...a, ...b };
}

const merged = mergeObjects({ name: "Sophea" }, { age: 25 });
// merged is typed as { name: string } & { age: number }

// Default generic type parameters
interface ApiResponse<T = unknown> {
    data: T;
    status: number;
}

const response: ApiResponse<string[]> = { data: ["a", "b"], status: 200 };
```

---

## 12. Type Narrowing & Guards

```typescript
// typeof narrowing
function printValue(value: string | number): void {
    if (typeof value === "string") {
        console.log(value.toUpperCase()); // TS knows it's a string here
    } else {
        console.log(value.toFixed(2));     // TS knows it's a number here
    }
}

// Truthiness narrowing
function printName(name: string | null): void {
    if (name) {
        console.log(name.toUpperCase()); // name is narrowed to `string`
    } else {
        console.log("No name provided");
    }
}

// instanceof narrowing
class Cat {
    meow(): void { console.log("Meow!"); }
}
class Dog {
    bark(): void { console.log("Woof!"); }
}

function makeSound(animal: Cat | Dog): void {
    if (animal instanceof Cat) {
        animal.meow();
    } else {
        animal.bark();
    }
}

// "in" operator narrowing
interface Fish { swim(): void; }
interface Bird { fly(): void; }

function move(animal: Fish | Bird): void {
    if ("swim" in animal) {
        animal.swim();
    } else {
        animal.fly();
    }
}

// Custom type guard functions (using "is")
interface Car { drive(): void; }
interface Boat { sail(): void; }

function isCar(vehicle: Car | Boat): vehicle is Car {
    return (vehicle as Car).drive !== undefined;
}

function operate(vehicle: Car | Boat): void {
    if (isCar(vehicle)) {
        vehicle.drive(); // Narrowed to Car
    } else {
        vehicle.sail();  // Narrowed to Boat
    }
}

// Non-null assertion operator (use sparingly — you're telling TS "trust me")
function getLength(str: string | null): number {
    return str!.length; // Asserts str is not null (risky if wrong!)
}
```

---

## 13. Utility Types

TypeScript ships with built-in utility types for common transformations:

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    password: string;
}

// Partial<T> — makes all properties optional
type UserUpdate = Partial<User>;
const update: UserUpdate = { name: "New Name" }; // Only some fields required

// Required<T> — makes all properties required (opposite of Partial)
interface Config {
    debug?: boolean;
}
type FullConfig = Required<Config>; // debug is now mandatory

// Readonly<T> — makes all properties readonly
type ImmutableUser = Readonly<User>;

// Pick<T, K> — select a subset of properties
type PublicUser = Pick<User, "id" | "name" | "email">; // Excludes password

// Omit<T, K> — exclude specific properties
type SafeUser = Omit<User, "password">; // Same result as Pick above, different approach

// Record<K, T> — build an object type with specific keys and value type
type UserRoles = Record<string, "admin" | "editor" | "viewer">;
const roles: UserRoles = {
    sophea: "admin",
    dara: "editor"
};

// Exclude<T, U> / Extract<T, U> — filter union types
type AllStatus = "pending" | "approved" | "rejected" | "cancelled";
type ActiveStatus = Exclude<AllStatus, "cancelled">; // "pending" | "approved" | "rejected"
type FinalStatus = Extract<AllStatus, "approved" | "rejected">; // "approved" | "rejected"

// ReturnType<T> — extract a function's return type
function createUser() {
    return { id: 1, name: "Sophea" };
}
type NewUser = ReturnType<typeof createUser>; // { id: number; name: string }

// Parameters<T> — extract a function's parameter types as a tuple
function greet(name: string, age: number): void {}
type GreetParams = Parameters<typeof greet>; // [string, number]

// NonNullable<T> — remove null and undefined from a type
type MaybeString = string | null | undefined;
type DefiniteString = NonNullable<MaybeString>; // string
```

---

## 14. Advanced Types

```typescript
// Mapped types — build a new type by transforming each property of another
type Optional<T> = {
    [K in keyof T]?: T[K];
};

interface Product {
    name: string;
    price: number;
}

type OptionalProduct = Optional<Product>; // Same effect as Partial<Product>

// Conditional types — types that depend on a condition
type IsString<T> = T extends string ? true : false;
type A = IsString<"hello">; // true
type B = IsString<42>;       // false

// Extracting types conditionally
type ElementType<T> = T extends (infer U)[] ? U : T;
type Item = ElementType<string[]>; // string

// Template literal types — build string types from patterns
type EventName = "click" | "hover" | "focus";
type HandlerName = `on${Capitalize<EventName>}`; // "onClick" | "onHover" | "onFocus"

// Combining mapped + template literal types
type EventHandlers = {
    [E in EventName as `on${Capitalize<E>}`]: () => void;
};
// Result: { onClick: () => void; onHover: () => void; onFocus: () => void }

// keyof operator — get the union of an object's keys
interface Settings {
    theme: string;
    fontSize: number;
}
type SettingsKey = keyof Settings; // "theme" | "fontSize"

// typeof operator (in type context) — get the type of a value
const config = { debug: true, retries: 3 };
type ConfigType = typeof config; // { debug: boolean; retries: number }
```

---

## 15. Modules

```typescript
// mathUtils.ts — named exports
export function add(a: number, b: number): number {
    return a + b;
}

export const PI = 3.14159;

export interface Point {
    x: number;
    y: number;
}
```

```typescript
// user.ts — default export
export default class User {
    constructor(public name: string) {}
}
```

```typescript
// main.ts — importing
import { add, PI, Point } from "./mathUtils";
import User from "./user"; // Default import

console.log(add(2, 3)); // 5
const user = new User("Sophea");

// Importing everything as a namespace
import * as MathUtils from "./mathUtils";
console.log(MathUtils.add(1, 2));

// Type-only imports (explicitly imports only for type-checking, removed at compile time)
import type { Point as PointType } from "./mathUtils";
```

---

## 16. Async/Await & Promises

```typescript
// Typed Promises
function fetchUser(id: number): Promise<{ id: number; name: string }> {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            if (id > 0) {
                resolve({ id, name: "Sophea" });
            } else {
                reject(new Error("Invalid user ID"));
            }
        }, 1000);
    });
}

// async/await with typed return values
async function getUser(id: number): Promise<void> {
    try {
        const user = await fetchUser(id);
        console.log(user.name);
    } catch (error) {
        if (error instanceof Error) {
            console.error(error.message);
        }
    }
}

// Typed fetch wrapper (common real-world pattern)
interface ApiUser {
    id: number;
    name: string;
    email: string;
}

async function getUserFromApi(id: number): Promise<ApiUser> {
    const response = await fetch(`https://api.example.com/users/${id}`);

    if (!response.ok) {
        throw new Error(`HTTP error: ${response.status}`);
    }

    const data: ApiUser = await response.json();
    return data;
}

// Running multiple promises in parallel
async function fetchMultipleUsers(ids: number[]): Promise<ApiUser[]> {
    const promises = ids.map(id => getUserFromApi(id));
    return Promise.all(promises);
}
```

---

## 17. Working with the DOM

```typescript
// TypeScript understands DOM types out of the box (lib.dom.d.ts)

// querySelector returns `Element | null`, so narrowing is required
const button = document.querySelector<HTMLButtonElement>("#submit-btn");

if (button) {
    button.addEventListener("click", (event: MouseEvent) => {
        console.log("Button clicked!", event.target);
    });
}

// getElementById with a type assertion
const input = document.getElementById("username") as HTMLInputElement;
input.value = "Sophea"; // TS now knows this is an input element with a .value property

// Typing a custom event handler
function handleFormSubmit(event: SubmitEvent): void {
    event.preventDefault();
    const form = event.target as HTMLFormElement;
    const formData = new FormData(form);
    console.log(formData.get("username"));
}

const form = document.querySelector<HTMLFormElement>("#my-form");
form?.addEventListener("submit", handleFormSubmit);
```

---

## 18. tsconfig.json

The `tsconfig.json` file controls how TypeScript compiles your project.

```json
{
  "compilerOptions": {
    "target": "ES2020",              // JavaScript version to compile down to
    "module": "commonjs",             // Module system (or "ESNext" for modern bundlers)
    "lib": ["ES2020", "DOM"],         // Available built-in type definitions
    "outDir": "./dist",               // Where compiled .js files go
    "rootDir": "./src",               // Where your .ts source files live

    "strict": true,                   // Enables ALL strict type-checking options (recommended)
    "noImplicitAny": true,            // Error on variables with an implicit `any` type
    "strictNullChecks": true,         // null/undefined must be handled explicitly
    "noUnusedLocals": true,           // Error on unused local variables
    "noUnusedParameters": true,       // Error on unused function parameters

    "esModuleInterop": true,          // Better interop between CommonJS and ES modules
    "skipLibCheck": true,             // Skip type-checking of .d.ts files (faster builds)
    "forceConsistentCasingInFileNames": true,

    "declaration": true,              // Generate .d.ts type declaration files
    "sourceMap": true                 // Generate source maps for debugging
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

```bash
# Compile the whole project according to tsconfig.json
tsc

# Watch mode — recompiles automatically on file changes
tsc --watch
```

---

## 19. Best Practices

- ✅ Enable `strict: true` in `tsconfig.json` — catches far more bugs at compile time
- ✅ Avoid `any` — use `unknown` when the type is genuinely uncertain, then narrow it
- ✅ Prefer `interface` for object shapes, `type` for unions/intersections/complex compositions
- ✅ Let TypeScript infer types where obvious (`let x = 5`) — only annotate when it adds clarity
- ✅ Use utility types (`Partial`, `Pick`, `Omit`) instead of duplicating similar interfaces
- ✅ Use discriminated unions instead of optional fields for mutually exclusive states
- ✅ Avoid non-null assertions (`!`) unless you are certain — prefer proper narrowing
- ✅ Keep types close to where they're used; share common types in a dedicated `types.ts`
- ✅ Use `readonly` and `as const` to prevent accidental mutation
- ✅ Run `tsc --noEmit` in CI to type-check without generating output files

---

## 20. Full Example Project

A simple **Task Manager** demonstrating interfaces, generics, enums, and classes together:

```typescript
// types.ts
export enum Priority {
    Low = "LOW",
    Medium = "MEDIUM",
    High = "HIGH"
}

export interface Task {
    id: number;
    title: string;
    completed: boolean;
    priority: Priority;
    dueDate?: Date;
}
```

```typescript
// taskManager.ts
import { Task, Priority } from "./types";

export class TaskManager {
    private tasks: Task[] = [];
    private nextId: number = 1;

    addTask(title: string, priority: Priority = Priority.Medium, dueDate?: Date): Task {
        const task: Task = {
            id: this.nextId++,
            title,
            completed: false,
            priority,
            dueDate
        };
        this.tasks.push(task);
        return task;
    }

    completeTask(id: number): Task | undefined {
        const task = this.tasks.find(t => t.id === id);
        if (task) {
            task.completed = true;
        }
        return task;
    }

    getTasksByPriority(priority: Priority): Task[] {
        return this.tasks.filter(t => t.priority === priority);
    }

    getPendingTasks(): Task[] {
        return this.tasks.filter(t => !t.completed);
    }

    getSummary(): Record<Priority, number> {
        const summary = {
            [Priority.Low]: 0,
            [Priority.Medium]: 0,
            [Priority.High]: 0
        };

        this.tasks.forEach(task => {
            summary[task.priority]++;
        });

        return summary;
    }
}
```

```typescript
// main.ts
import { TaskManager } from "./taskManager";
import { Priority } from "./types";

const manager = new TaskManager();

manager.addTask("Write documentation", Priority.High);
manager.addTask("Fix login bug", Priority.High);
manager.addTask("Update dependencies", Priority.Low);
manager.addTask("Review pull request", Priority.Medium);

console.log("Pending tasks:", manager.getPendingTasks().length); // 4

manager.completeTask(1);
console.log("Pending after completing #1:", manager.getPendingTasks().length); // 3

console.log("High-priority tasks:", manager.getTasksByPriority(Priority.High).length); // 2

console.log("Summary:", manager.getSummary());
// { LOW: 1, MEDIUM: 1, HIGH: 2 }
```

---

## 21. Resources

- Official docs: `https://www.typescriptlang.org/docs/`
- TypeScript Playground (try it online): `https://www.typescriptlang.org/play`
- Type Challenges (practice advanced types): `https://github.com/type-challenges/type-challenges`

---

<p align="center">
  Made with ❤️ for developers learning TypeScript.
</p>
