# TypeScript Complete Course: Beginner to Advanced

![TypeScript](https://img.shields.io/badge/TypeScript-Language-blue?logo=typescript)
![Level](https://img.shields.io/badge/Level-Beginner%20to%20Advanced-success)
![Learning](https://img.shields.io/badge/Learning-Practical-orange)
![License](https://img.shields.io/badge/License-MIT-green)

Welcome to the **Complete TypeScript Learning Course**!

This repository is designed to teach TypeScript from absolute beginner to advanced level. Each chapter includes English explanations, syntax, complete code examples, and practical applications.

By completing this course, you will understand how to write strongly typed JavaScript applications and build scalable, maintainable projects.

---

# Table of Contents

## PART 1: TypeScript Fundamentals

1. [Introduction to TypeScript](#1-introduction-to-typescript)
2. [JavaScript vs TypeScript](#2-javascript-vs-typescript)
3. [Install and Setup TypeScript](#3-install-and-setup-typescript)
4. [Your First TypeScript Program](#4-your-first-typescript-program)
5. [Variables and Data Types](#5-variables-and-data-types)
6. [Type Inference](#6-type-inference)
7. [Type Annotations](#7-type-annotations)
8. [Operators](#8-operators)
9. [Conditional Statements](#9-conditional-statements)
10. [Loops](#10-loops)

## PART 2: Beginner to Intermediate

11. [Functions](#11-functions)
12. [Arrays](#12-arrays)
13. [Tuples](#13-tuples)
14. [Objects](#14-objects)
15. [Type Aliases](#15-type-aliases)
16. [Interfaces](#16-interfaces)
17. [Union Types](#17-union-types)
18. [Literal Types](#18-literal-types)
19. [Intersection Types](#19-intersection-types)
20. [Enums](#20-enums)
21. [Optional and Readonly Properties](#21-optional-and-readonly-properties)
22. [Null, Undefined, and Any](#22-null-undefined-and-any)
23. [Unknown and Never](#23-unknown-and-never)

## PART 3: Intermediate TypeScript

24. [Type Narrowing](#24-type-narrowing)
25. [Type Guards](#25-type-guards)
26. [Optional Chaining](#26-optional-chaining)
27. [Nullish Coalescing](#27-nullish-coalescing)
28. [Rest and Spread Operators](#28-rest-and-spread-operators)
29. [Destructuring](#29-destructuring)
30. [Function Overloading](#30-function-overloading)
31. [Classes and Objects](#31-classes-and-objects)
32. [Inheritance](#32-inheritance)
33. [Access Modifiers](#33-access-modifiers)
34. [Abstract Classes](#34-abstract-classes)
35. [Static Properties and Methods](#35-static-properties-and-methods)

## PART 4: Advanced TypeScript

36. [Generics](#36-generics)
37. [Generic Constraints](#37-generic-constraints)
38. [Generic Interfaces](#38-generic-interfaces)
39. [Keyof Operator](#39-keyof-operator)
40. [Typeof Operator](#40-typeof-operator)
41. [Indexed Access Types](#41-indexed-access-types)
42. [Mapped Types](#42-mapped-types)
43. [Conditional Types](#43-conditional-types)
44. [Template Literal Types](#44-template-literal-types)
45. [Utility Types](#45-utility-types)
46. [The Satisfies Operator](#46-the-satisfies-operator)
47. [Const Assertions](#47-const-assertions)
48. [Discriminated Unions](#48-discriminated-unions)
49. [Type Assertions](#49-type-assertions)
50. [Function Types](#50-function-types)

## PART 5: Real-World TypeScript

51. [Modules and Exports](#51-modules-and-exports)
52. [TypeScript with Promises](#52-typescript-with-promises)
53. [Async and Await](#53-async-and-await)
54. [Error Handling](#54-error-handling)
55. [Working with JSON](#55-working-with-json)
56. [Working with APIs](#56-working-with-apis)
57. [DOM Manipulation](#57-dom-manipulation)
58. [TypeScript Configuration](#58-typescript-configuration)
59. [Best Practices](#59-best-practices)
60. [Final Project: Task Management System](#60-final-project-task-management-system)

---

# PART 1: TypeScript Fundamentals

## 1. Introduction to TypeScript

### What is TypeScript?

TypeScript is a programming language developed by Microsoft. It is a strongly typed programming language built on top of JavaScript.

TypeScript adds a static type system to JavaScript, helping developers identify many errors before running their applications.

TypeScript code is compiled into JavaScript, which can run in browsers and JavaScript runtimes.

### Why use TypeScript?

- Detect many programming errors during development.
- Improve code readability and maintainability.
- Provide intelligent autocomplete in code editors.
- Make large applications easier to manage.
- Improve teamwork between developers.
- Support modern JavaScript features.

### Example

**JavaScript:**

```javascript
function add(a, b) {
    return a + b;
}

console.log(add(10, 20));
```

**TypeScript:**

```typescript
function add(a: number, b: number): number {
    return a + b;
}

console.log(add(10, 20));
```

**Explanation:**

- `a: number` means parameter `a` must be a number.
- `b: number` means parameter `b` must be a number.
- `: number` after the parentheses means the function returns a number.
- TypeScript reports an error if you provide incompatible argument types.

---

## 2. JavaScript vs TypeScript

| JavaScript | TypeScript |
|---|---|
| Dynamic typing | Static type checking |
| Uses `.js` files | Usually uses `.ts` files |
| Does not require compilation in browsers | Usually requires compilation or a TypeScript-aware build tool |
| Errors often appear at runtime | Many type errors are detected before runtime |
| No built-in static type annotations | Supports types and interfaces |
| Suitable for small and large projects | Particularly useful for large applications |

### Example

**JavaScript:**

```javascript
let age = 25;

age = "Twenty Five";

console.log(age);
```

JavaScript allows the variable to hold a string after previously holding a number.

**TypeScript:**

```typescript
let age: number = 25;

// TypeScript error
// age = "Twenty Five";

console.log(age);
```

TypeScript prevents assigning a string to a variable declared as a number.

**Important:** TypeScript types are primarily checked during development and compilation. They are removed from the generated JavaScript and do not automatically validate external data at runtime.

---

## 3. Install and Setup TypeScript

### Step 1: Install Node.js

Download Node.js:

https://nodejs.org/

Check whether Node.js and npm are installed:

```bash
node --version
npm --version
```

### Step 2: Create a project

```bash
mkdir typescript-course

cd typescript-course

npm init -y
```

### Step 3: Install TypeScript

```bash
npm install --save-dev typescript
```

For Node.js development, also install Node.js type definitions:

```bash
npm install --save-dev @types/node
```

### Step 4: Create a TypeScript configuration

```bash
npx tsc --init
```

Replace the generated configuration with:

**tsconfig.json**

```json
{
    "compilerOptions": {
        "target": "ES2022",
        "module": "NodeNext",
        "moduleResolution": "NodeNext",

        "rootDir": "./src",
        "outDir": "./dist",

        "strict": true,
        "noImplicitOverride": true,
        "noImplicitReturns": true,
        "noFallthroughCasesInSwitch": true,
        "noUncheckedIndexedAccess": true,
        "exactOptionalPropertyTypes": true,

        "esModuleInterop": true,
        "forceConsistentCasingInFileNames": true,
        "skipLibCheck": true,
        "noEmitOnError": true,

        "sourceMap": true
    },

    "include": ["src/**/*.ts"],

    "exclude": ["node_modules", "dist"]
}
```

### Step 5: Create the project structure

```text
typescript-course/
│
├── src/
│   └── index.ts
│
├── dist/
│
├── node_modules/
│
├── package.json
│
├── package-lock.json
│
└── tsconfig.json
```

### Step 6: Configure package.json

Replace the project configuration with:

**package.json**

```json
{
    "name": "typescript-course",
    "version": "1.0.0",
    "private": true,
    "type": "module",

    "scripts": {
        "build": "tsc",
        "start": "node dist/index.js",
        "dev": "tsc --watch"
    },

    "devDependencies": {
        "@types/node": "^0.0.0",
        "typescript": "*"
    }
}
```

**Important:** The `devDependencies` section above is illustrative. Keep the actual version numbers generated by npm when installing the packages; do not replace them with the placeholders. Your actual `package.json` will contain the installed versions.

### Step 7: Compile TypeScript

```bash
npx tsc
```

### Step 8: Run JavaScript output

```bash
npm start
```

TypeScript compiles `.ts` files from `src` into JavaScript files in `dist`.

---

## 4. Your First TypeScript Program

Create a file called `index.ts`.

```typescript
const message: string = "Hello TypeScript!";

console.log(message);
```

Compile:

```bash
npx tsc
```

Run:

```bash
node dist/index.js
```

Output:

```text
Hello TypeScript!
```

**Explanation:**

- `const` declares a variable that cannot be reassigned.
- `message` is the variable name.
- `string` defines its data type.
- `"Hello TypeScript!"` is the string value.
- `console.log()` prints the result.

---

## 5. Variables and Data Types

TypeScript supports several fundamental types.

### 5.1 String

Used to store text.

```typescript
let firstName: string = "John";

let lastName: string = "Smith";

console.log(firstName);
console.log(lastName);
```

### 5.2 Number

Used to store integers and decimal numbers.

```typescript
let age: number = 25;

let salary: number = 1500.50;

let temperature: number = 36.5;

console.log(age);
console.log(salary);
console.log(temperature);
```

### 5.3 Boolean

Used to store `true` or `false`.

```typescript
let isActive: boolean = true;

let isLoggedIn: boolean = false;

console.log(isActive);
console.log(isLoggedIn);
```

### 5.4 BigInt

Used for integers larger than the safe integer range of the JavaScript `number` type.

```typescript
let largeNumber: bigint = 9007199254740993n;

console.log(largeNumber);
```

### 5.5 Symbol

Creates a unique symbol value.

```typescript
const id1: symbol = Symbol("id");

const id2: symbol = Symbol("id");

console.log(id1 === id2);

// false
```

### 5.6 Null

Represents an intentional absence of a value.

```typescript
let selectedUser: string | null = null;

selectedUser = "John";

console.log(selectedUser);
```

### 5.7 Undefined

Represents a value that has not been assigned.

```typescript
let username: string | undefined;

console.log(username);

// undefined
```

### 5.8 Object

Used to represent structured data.

```typescript
let user: {
    name: string;
    age: number;
    isActive: boolean;
} = {
    name: "John",
    age: 25,
    isActive: true
};

console.log(user);
```

---

## 6. Type Inference

Type inference means TypeScript automatically determines the type of a variable based on its initial value.

### Example

```typescript
let username = "John";

let age = 25;

let isActive = true;

console.log(username);
console.log(age);
console.log(isActive);
```

TypeScript understands:

```typescript
let username: string = "John";

let age: number = 25;

let isActive: boolean = true;
```

You do not always need to write type annotations.

**Best Practice:** Allow TypeScript to infer obvious types. Add explicit annotations when they improve clarity or define public interfaces and function contracts.

---

## 7. Type Annotations

Type annotations explicitly define the expected type of a variable, function parameter, or return value.

### Example

```typescript
let username: string = "David";

let age: number = 22;

let isStudent: boolean = true;

function calculateAge(birthYear: number): number {
    return 2026 - birthYear;
}

console.log(calculateAge(2000));
```

### General syntax

```typescript
let variableName: dataType = value;
```

---

## 8. Operators

TypeScript supports standard JavaScript operators.

### Arithmetic Operators

```typescript
let a: number = 20;

let b: number = 10;

console.log(a + b);

console.log(a - b);

console.log(a * b);

console.log(a / b);

console.log(a % b);

console.log(a ** b);
```

### Comparison Operators

```typescript
let x: number = 10;

let y: number = 20;

console.log(x > y);

console.log(x < y);

console.log(x >= y);

console.log(x <= y);

console.log(x === y);

console.log(x !== y);
```

### Logical Operators

```typescript
let age: number = 25;

let hasID: boolean = true;

console.log(age >= 18 && hasID);

console.log(age < 18 || hasID);

console.log(!hasID);
```

### Assignment Operators

```typescript
let number: number = 10;

number += 5;

console.log(number);

number -= 3;

console.log(number);

number *= 2;

console.log(number);

number /= 4;

console.log(number);
```

---

## 9. Conditional Statements

Conditional statements allow programs to make decisions.

### 9.1 If Statement

```typescript
const age: number = 20;

if (age >= 18) {
    console.log("You are an adult.");
}
```

### 9.2 If Else Statement

```typescript
const age: number = 16;

if (age >= 18) {
    console.log("You are an adult.");
} else {
    console.log("You are a minor.");
}
```

### 9.3 If Else If Statement

```typescript
const score: number = 85;

if (score >= 90) {
    console.log("Grade A");
} else if (score >= 80) {
    console.log("Grade B");
} else if (score >= 70) {
    console.log("Grade C");
} else if (score >= 60) {
    console.log("Grade D");
} else {
    console.log("Grade F");
}
```

### 9.4 Switch Statement

```typescript
const day: number = 3;

switch (day) {
    case 1:
        console.log("Monday");
        break;

    case 2:
        console.log("Tuesday");
        break;

    case 3:
        console.log("Wednesday");
        break;

    case 4:
        console.log("Thursday");
        break;

    case 5:
        console.log("Friday");
        break;

    default:
        console.log("Weekend or invalid day");
}
```

### 9.5 Ternary Operator

A shorter way to write simple conditional expressions.

```typescript
const age: number = 20;

const result: string = age >= 18
    ? "Adult"
    : "Minor";

console.log(result);
```

---

## 10. Loops

Loops execute a block of code repeatedly.

### 10.1 For Loop

```typescript
for (let i: number = 1; i <= 5; i++) {
    console.log(i);
}
```

### 10.2 While Loop

```typescript
let i: number = 1;

while (i <= 5) {
    console.log(i);

    i++;
}
```

### 10.3 Do While Loop

```typescript
let number: number = 1;

do {
    console.log(number);

    number++;
} while (number <= 5);
```

### 10.4 For Of Loop

Used to iterate through iterable values such as arrays.

```typescript
const fruits: string[] = [
    "Apple",
    "Banana",
    "Orange"
];

for (const fruit of fruits) {
    console.log(fruit);
}
```

### 10.5 For In Loop

Used to iterate through object property keys.

```typescript
const user = {
    name: "John",
    age: 25,
    city: "Phnom Penh"
};

for (const key in user) {
    console.log(key);
}
```

---

# PART 2: Beginner to Intermediate

## 11. Functions

Functions are reusable blocks of code designed to perform specific tasks.

### 11.1 Basic Function

```typescript
function greet(): void {
    console.log("Hello TypeScript!");
}

greet();
```

`void` indicates that the function does not return a meaningful value.

### 11.2 Function with Parameters

```typescript
function greetUser(name: string): void {
    console.log(`Hello, ${name}!`);
}

greetUser("John");
```

### 11.3 Function with Return Value

```typescript
function add(a: number, b: number): number {
    return a + b;
}

const result: number = add(10, 20);

console.log(result);
```

### 11.4 Optional Parameters

```typescript
function introduce(
    name: string,
    age?: number
): string {
    if (age !== undefined) {
        return `My name is ${name} and I am ${age} years old.`;
    }

    return `My name is ${name}.`;
}

console.log(introduce("David"));

console.log(introduce("John", 25));
```

### 11.5 Default Parameters

```typescript
function welcome(
    name: string = "Guest"
): string {
    return `Welcome, ${name}!`;
}

console.log(welcome());

console.log(welcome("David"));
```

### 11.6 Arrow Functions

```typescript
const multiply = (a: number, b: number): number => {
    return a * b;
};

console.log(multiply(5, 4));
```

### 11.7 Function Expression

```typescript
const subtract = function (
    a: number,
    b: number
): number {
    return a - b;
};

console.log(subtract(20, 5));
```

---

## 12. Arrays

Arrays store multiple values in a single variable.

### 12.1 String Array

```typescript
const names: string[] = [
    "John",
    "David",
    "Sarah"
];

console.log(names);
```

### 12.2 Number Array

```typescript
const numbers: number[] = [
    10,
    20,
    30,
    40,
    50
];

console.log(numbers);
```

### 12.3 Boolean Array

```typescript
const statuses: boolean[] = [
    true,
    false,
    true
];

console.log(statuses);
```

### 12.4 Array Using Generic Syntax

```typescript
const scores: Array<number> = [
    80,
    90,
    95
];

console.log(scores);
```

### 12.5 Adding and Removing Elements

```typescript
const fruits: string[] = [
    "Apple",
    "Banana"
];

fruits.push("Orange");

fruits.pop();

fruits.unshift("Mango");

fruits.shift();

console.log(fruits);
```

### 12.6 Array Methods

```typescript
const numbers: number[] = [
    1,
    2,
    3,
    4,
    5
];

const doubled = numbers.map(
    (number: number): number => number * 2
);

const filtered = numbers.filter(
    (number: number): boolean => number > 2
);

const total = numbers.reduce(
    (sum: number, number: number): number => sum + number,
    0
);

console.log(doubled);

console.log(filtered);

console.log(total);
```

---

## 13. Tuples

A tuple is an array with a fixed structure and specified types at each position.

### Example

```typescript
let user: [number, string, boolean];

user = [
    1,
    "John",
    true
];

console.log(user);
```

### Tuple with Labels

```typescript
const employee: [
    id: number,
    name: string,
    salary: number
] = [
    101,
    "David",
    1500
];

console.log(employee);
```

### Readonly Tuple

```typescript
const coordinates: readonly [number, number] = [
    10,
    20
];

console.log(coordinates);
```

A readonly tuple prevents changing its elements through that tuple reference.

---

## 14. Objects

Objects store data using key-value pairs.

### Example

```typescript
const student: {
    id: number;
    name: string;
    age: number;
    isActive: boolean;
} = {
    id: 1,
    name: "John",
    age: 22,
    isActive: true
};

console.log(student.name);

console.log(student.age);

console.log(student);
```

### Object with Methods

```typescript
const user = {
    name: "David",

    age: 25,

    greet(): string {
        return `Hello, my name is ${this.name}.`;
    }
};

console.log(user.greet());
```

### Nested Objects

```typescript
const employee = {
    id: 101,

    name: "John",

    address: {
        city: "Phnom Penh",
        country: "Cambodia"
    }
};

console.log(employee.address.city);

console.log(employee.address.country);
```

---

## 15. Type Aliases

A type alias gives a name to an existing type or a custom type definition.

### Example

```typescript
type User = {
    id: number;
    name: string;
    age: number;
};

const user1: User = {
    id: 1,
    name: "John",
    age: 25
};

const user2: User = {
    id: 2,
    name: "Sarah",
    age: 23
};

console.log(user1);

console.log(user2);
```

### Type Alias for Primitive Types

```typescript
type Username = string;

type Age = number;

type IsActive = boolean;

const name: Username = "David";

const age: Age = 25;

const active: IsActive = true;

console.log(name, age, active);
```

### Type Alias for Union Types

```typescript
type ID = number | string;

const userId1: ID = 101;

const userId2: ID = "USER-101";

console.log(userId1);

console.log(userId2);
```

---

## 16. Interfaces

Interfaces define the structure that an object or class must follow.

### Basic Interface

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

const user: User = {
    id: 1,
    name: "John",
    email: "john@example.com"
};

console.log(user);
```

### Interface with Optional Property

```typescript
interface Employee {
    id: number;
    name: string;
    department?: string;
}

const employee: Employee = {
    id: 1,
    name: "David"
};

console.log(employee);
```

### Interface with Methods

```typescript
interface Person {
    name: string;

    greet(): string;
}

const person: Person = {
    name: "John",

    greet(): string {
        return `Hello, ${this.name}!`;
    }
};

console.log(person.greet());
```

### Interface Inheritance

```typescript
interface Person {
    name: string;
    age: number;
}

interface Employee extends Person {
    employeeId: number;
    salary: number;
}

const employee: Employee = {
    name: "David",
    age: 25,
    employeeId: 101,
    salary: 1500
};

console.log(employee);
```

### When Should You Use Interface or Type?

| Interface | Type |
|---|---|
| Defines object contracts | Defines many kinds of types |
| Supports `extends` | Supports intersections with `&` |
| Supports declaration merging | Does not support declaration merging |
| Common for object-oriented contracts | Useful for unions and advanced type operations |

Both are important in professional TypeScript development.

---

## 17. Union Types

Union types allow a variable to accept one of multiple possible types.

### Example

```typescript
let userId: number | string;

userId = 101;

console.log(userId);

userId = "USER-101";

console.log(userId);
```

### Union Type in Functions

```typescript
function printID(id: number | string): void {
    console.log(`Your ID is ${id}`);
}

printID(101);

printID("USER-101");
```

### Multiple Union Types

```typescript
type Data = string | number | boolean;

const first: Data = "Hello";

const second: Data = 100;

const third: Data = true;

console.log(first, second, third);
```

---

## 18. Literal Types

Literal types restrict a variable to specific values.

### String Literal Types

```typescript
type Status = "pending" | "approved" | "rejected";

let applicationStatus: Status = "pending";

applicationStatus = "approved";

console.log(applicationStatus);
```

### Number Literal Types

```typescript
type DiceNumber = 1 | 2 | 3 | 4 | 5 | 6;

const dice: DiceNumber = 5;

console.log(dice);
```

### Practical Example

```typescript
type UserRole = "admin" | "manager" | "customer";

function login(role: UserRole): void {
    console.log(`Logged in as ${role}`);
}

login("admin");

login("customer");
```

Passing an unsupported role produces a TypeScript error.

---

## 19. Intersection Types

Intersection types combine multiple types into one type.

### Example

```typescript
type Person = {
    name: string;
    age: number;
};

type Employee = {
    employeeId: number;
    salary: number;
};

type Staff = Person & Employee;

const staff: Staff = {
    name: "John",
    age: 25,
    employeeId: 101,
    salary: 1500
};

console.log(staff);
```

The `Staff` type must contain every required property from both types.

---

## 20. Enums

Enums define a set of named constants.

### Numeric Enum

```typescript
enum Direction {
    Up,
    Down,
    Left,
    Right
}

console.log(Direction.Up);

console.log(Direction.Down);
```

By default, numeric enum values start at zero.

### String Enum

```typescript
enum Role {
    Admin = "ADMIN",
    Manager = "MANAGER",
    Customer = "CUSTOMER"
}

const userRole: Role = Role.Admin;

console.log(userRole);
```

### Enum with Switch

```typescript
enum OrderStatus {
    Pending = "PENDING",
    Processing = "PROCESSING",
    Completed = "COMPLETED",
    Cancelled = "CANCELLED"
}

function checkOrder(status: OrderStatus): void {
    switch (status) {
        case OrderStatus.Pending:
            console.log("Waiting for confirmation");
            break;

        case OrderStatus.Processing:
            console.log("Order is processing");
            break;

        case OrderStatus.Completed:
            console.log("Order completed");
            break;

        case OrderStatus.Cancelled:
            console.log("Order cancelled");
            break;
    }
}

checkOrder(OrderStatus.Completed);
```

**Professional tip:** String literal unions are often a simpler alternative when you only need a restricted set of values.

---

## 21. Optional and Readonly Properties

### Optional Properties

Use `?` to mark a property as optional.

```typescript
interface User {
    name: string;
    age: number;
    email?: string;
}

const user: User = {
    name: "John",
    age: 25
};

console.log(user);
```

### Readonly Properties

Use `readonly` to prevent reassignment of a property through that object reference.

```typescript
interface Product {
    readonly id: number;
    name: string;
    price: number;
}

const product: Product = {
    id: 101,
    name: "Laptop",
    price: 1200
};

product.name = "Gaming Laptop";

console.log(product);
```

The `id` property cannot be reassigned after initialization.

Note that `readonly` is a TypeScript-level restriction, not automatic runtime immutability.

---

## 22. Null, Undefined, and Any

### Null

```typescript
let selectedUser: string | null = null;

selectedUser = "John";

console.log(selectedUser);
```

### Undefined

```typescript
let username: string | undefined;

username = "David";

console.log(username);
```

### Any

The `any` type disables most TypeScript checking for a value.

```typescript
let value: any = 100;

value = "Hello";

value = true;

console.log(value);
```

**Warning:** Avoid using `any` unnecessarily because it reduces type safety.

---

## 23. Unknown and Never

### Unknown

`unknown` represents a value whose type is not known yet. You must narrow or validate it before performing type-specific operations.

```typescript
let value: unknown = "Hello TypeScript";

if (typeof value === "string") {
    console.log(value.toUpperCase());
}
```

### Never

`never` represents values that should never occur, such as a function that never successfully returns.

```typescript
function throwError(message: string): never {
    throw new Error(message);
}

throwError("Something went wrong!");
```

Another example:

```typescript
function infiniteLoop(): never {
    while (true) {
        console.log("Running forever");
    }
}
```

---

# PART 3: Intermediate TypeScript

## 24. Type Narrowing

Type narrowing means reducing a broad type to a more specific type using conditions and checks.

### Example with typeof

```typescript
function displayValue(value: string | number): void {
    if (typeof value === "string") {
        console.log(value.toUpperCase());
    } else {
        console.log(value.toFixed(2));
    }
}

displayValue("typescript");

displayValue(100);
```

### Example with Array.isArray

```typescript
function displayItems(items: string | string[]): void {
    if (Array.isArray(items)) {
        console.log(items.join(", "));
    } else {
        console.log(items);
    }
}

displayItems("Apple");

displayItems(["Apple", "Banana", "Orange"]);
```

### Example with instanceof

```typescript
class Car {
    drive(): void {
        console.log("Driving a car");
    }
}

class Bike {
    ride(): void {
        console.log("Riding a bike");
    }
}

function useVehicle(vehicle: Car | Bike): void {
    if (vehicle instanceof Car) {
        vehicle.drive();
    } else {
        vehicle.ride();
    }
}

useVehicle(new Car());

useVehicle(new Bike());
```

---

## 25. Type Guards

Type guards are checks that help TypeScript identify a more specific type.

### Custom Type Guard

```typescript
interface User {
    name: string;
    age: number;
}

function isUser(value: unknown): value is User {
    if (typeof value !== "object" || value === null) {
        return false;
    }

    const candidate = value as Record<string, unknown>;

    return (
        typeof candidate.name === "string" &&
        typeof candidate.age === "number"
    );
}

const data: unknown = {
    name: "John",
    age: 25
};

if (isUser(data)) {
    console.log(data.name);

    console.log(data.age);
}
```

The `value is User` syntax tells TypeScript that a successful check means the value can be treated as a `User`.

### Using the in Operator

```typescript
interface Admin {
    username: string;
    permissions: string[];
}

interface Customer {
    username: string;
    purchaseHistory: number;
}

function showAccount(account: Admin | Customer): void {
    if ("permissions" in account) {
        console.log("Admin permissions:", account.permissions);
    } else {
        console.log("Purchase history:", account.purchaseHistory);
    }
}

const admin: Admin = {
    username: "admin",
    permissions: ["READ", "WRITE"]
};

showAccount(admin);
```

---

## 26. Optional Chaining

Optional chaining `?.` safely accesses nested properties when an intermediate value might be null or undefined.

### Example

```typescript
interface User {
    name: string;

    address?: {
        city: string;
        country: string;
    };
}

const user: User = {
    name: "John"
};

console.log(user.address?.city);

console.log(user.address?.country);
```

Without optional chaining, accessing `user.address.city` could throw a runtime error when `address` is undefined.

---

## 27. Nullish Coalescing

The `??` operator provides a default value when the left-hand side is `null` or `undefined`.

### Example

```typescript
const username: string | null = null;

const displayName = username ?? "Guest";

console.log(displayName);
```

Output:

```text
Guest
```

### Difference Between || and ??

```typescript
const value1 = 0 || 100;

const value2 = 0 ?? 100;

console.log(value1);

console.log(value2);
```

Output:

```text
100
0
```

`||` uses the right-hand value when the left side is falsy. `??` uses it only when the left side is null or undefined.

---

## 28. Rest and Spread Operators

### Rest Parameters

Rest parameters collect multiple arguments into an array.

```typescript
function calculateTotal(...numbers: number[]): number {
    return numbers.reduce(
        (total, number) => total + number,
        0
    );
}

console.log(calculateTotal(10, 20, 30, 40));
```

### Spread Operator with Arrays

```typescript
const firstNumbers: number[] = [1, 2, 3];

const secondNumbers: number[] = [4, 5, 6];

const allNumbers: number[] = [
    ...firstNumbers,
    ...secondNumbers
];

console.log(allNumbers);
```

### Spread Operator with Objects

```typescript
const user = {
    name: "John",
    age: 25
};

const updatedUser = {
    ...user,
    city: "Phnom Penh"
};

console.log(updatedUser);
```

Spread creates a shallow copy. Nested objects are still shared unless they are copied separately.

---

## 29. Destructuring

Destructuring extracts values from arrays and objects.

### Array Destructuring

```typescript
const fruits: string[] = [
    "Apple",
    "Banana",
    "Orange"
];

const [first, second, third] = fruits;

console.log(first);

console.log(second);

console.log(third);
```

### Object Destructuring

```typescript
const user = {
    name: "David",
    age: 25,
    city: "Phnom Penh"
};

const { name, age, city } = user;

console.log(name);

console.log(age);

console.log(city);
```

### Function Parameter Destructuring

```typescript
interface User {
    name: string;
    age: number;
}

function displayUser({ name, age }: User): void {
    console.log(`Name: ${name}`);

    console.log(`Age: ${age}`);
}

displayUser({
    name: "John",
    age: 25
});
```

---

## 30. Function Overloading

Function overloading allows one function to support multiple call signatures.

### Example

```typescript
function formatValue(value: string): string;

function formatValue(value: number): string;

function formatValue(value: string | number): string {
    if (typeof value === "number") {
        return value.toFixed(2);
    }

    return value.trim().toUpperCase();
}

console.log(formatValue("typescript"));

console.log(formatValue(100.5));
```

The overload signatures define the allowed inputs. The implementation handles all supported cases.

---

## 31. Classes and Objects

A class is a blueprint for creating objects.

### Basic Class

```typescript
class Person {
    name: string;

    age: number;

    constructor(name: string, age: number) {
        this.name = name;

        this.age = age;
    }

    introduce(): string {
        return `My name is ${this.name} and I am ${this.age} years old.`;
    }
}

const person1 = new Person("John", 25);

console.log(person1.introduce());
```

### Constructor Parameter Properties

```typescript
class Student {
    constructor(
        public name: string,
        public age: number,
        public grade: string
    ) {}

    display(): void {
        console.log(this.name);

        console.log(this.age);

        console.log(this.grade);
    }
}

const student = new Student(
    "David",
    22,
    "A"
);

student.display();
```

---

## 32. Inheritance

Inheritance allows one class to reuse properties and methods from another class.

### Example

```typescript
class Animal {
    constructor(public name: string) {}

    eat(): void {
        console.log(`${this.name} is eating.`);
    }
}

class Dog extends Animal {
    bark(): void {
        console.log(`${this.name} is barking.`);
    }
}

const dog = new Dog("Buddy");

dog.eat();

dog.bark();
```

### Method Overriding

```typescript
class Animal {
    makeSound(): void {
        console.log("Animal makes a sound");
    }
}

class Dog extends Animal {
    override makeSound(): void {
        console.log("Dog barks");
    }
}

const dog = new Dog();

dog.makeSound();
```

The `override` keyword indicates that a method replaces an inherited member.

---

## 33. Access Modifiers

Access modifiers control how class members can be accessed.

Three common modifiers are:

| Modifier | Meaning |
|---|---|
| public | Accessible from anywhere |
| private | Accessible inside its declaring class |
| protected | Accessible inside its class and subclasses |

### Example

```typescript
class BankAccount {
    public owner: string;

    private balance: number;

    protected accountType: string;

    constructor(
        owner: string,
        balance: number
    ) {
        this.owner = owner;

        this.balance = balance;

        this.accountType = "Savings";
    }

    public deposit(amount: number): void {
        this.balance += amount;
    }

    public getBalance(): number {
        return this.balance;
    }
}

const account = new BankAccount("John", 1000);

account.deposit(500);

console.log(account.owner);

console.log(account.getBalance());
```

The balance cannot be accessed directly because it is private.

**Note:** TypeScript's `private` is primarily a compile-time restriction. JavaScript's `#privateField` syntax provides runtime private fields.

---

## 34. Abstract Classes

An abstract class is a class that cannot be instantiated directly. It can define required methods for subclasses.

### Example

```typescript
abstract class Shape {
    abstract calculateArea(): number;

    display(): void {
        console.log("Calculating shape area");
    }
}

class Rectangle extends Shape {
    constructor(
        private width: number,
        private height: number
    ) {
        super();
    }

    calculateArea(): number {
        return this.width * this.height;
    }
}

const rectangle = new Rectangle(10, 5);

rectangle.display();

console.log(rectangle.calculateArea());
```

---

## 35. Static Properties and Methods

Static members belong to the class itself rather than individual objects.

### Example

```typescript
class MathUtility {
    static PI: number = 3.14159;

    static square(number: number): number {
        return number * number;
    }

    static circleArea(radius: number): number {
        return this.PI * radius * radius;
    }
}

console.log(MathUtility.PI);

console.log(MathUtility.square(5));

console.log(MathUtility.circleArea(10));
```

You do not need to create an object to use static members.

---

# PART 4: Advanced TypeScript

## 36. Generics

Generics allow developers to create reusable components, functions, classes, and interfaces that work with different types while preserving type information.

### Basic Generic Function

```typescript
function identity<T>(value: T): T {
    return value;
}

const numberResult = identity<number>(100);

const stringResult = identity<string>("Hello");

console.log(numberResult);

console.log(stringResult);
```

`T` is a type parameter. It represents the type supplied to the function.

### Generic Type Inference

```typescript
function identity<T>(value: T): T {
    return value;
}

const result1 = identity(100);

const result2 = identity("TypeScript");

console.log(result1);

console.log(result2);
```

TypeScript automatically determines the generic type from the argument.

### Generic Array Function

```typescript
function getFirstItem<T>(items: T[]): T | undefined {
    return items[0];
}

const numbers: number[] = [10, 20, 30];

const names: string[] = ["John", "David"];

console.log(getFirstItem(numbers));

console.log(getFirstItem(names));
```

---

## 37. Generic Constraints

Generic constraints restrict which types can be used as type parameters.

### Using extends

```typescript
interface HasLength {
    length: number;
}

function displayLength<T extends HasLength>(value: T): void {
    console.log(value.length);
}

displayLength("TypeScript");

displayLength([10, 20, 30]);

displayLength({
    length: 100
});
```

Only values with a `length` property of type number are accepted.

### Generic Constraint with Objects

```typescript
function getProperty<
    T,
    K extends keyof T
>(
    object: T,
    key: K
): T[K] {
    return object[key];
}

const user = {
    id: 1,
    name: "John",
    age: 25
};

const username = getProperty(user, "name");

const userAge = getProperty(user, "age");

console.log(username);

console.log(userAge);
```

---

## 38. Generic Interfaces

Interfaces can define generic structures.

### Example

```typescript
interface ResponseData<T> {
    success: boolean;
    message: string;
    data: T;
}

interface User {
    id: number;
    name: string;
}

const response: ResponseData<User> = {
    success: true,
    message: "User retrieved successfully",
    data: {
        id: 1,
        name: "John"
    }
};

console.log(response);
```

### Generic Interface with Arrays

```typescript
interface ApiResponse<T> {
    status: number;
    data: T[];
}

const usersResponse: ApiResponse<string> = {
    status: 200,
    data: [
        "John",
        "David",
        "Sarah"
    ]
};

console.log(usersResponse);
```

---

## 39. Keyof Operator

The `keyof` operator creates a union of an object's property names.

### Example

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

type UserKeys = keyof User;

// "id" | "name" | "email"

const key1: UserKeys = "id";

const key2: UserKeys = "name";

console.log(key1);

console.log(key2);
```

### Practical Example

```typescript
interface Product {
    id: number;
    name: string;
    price: number;
}

function getValue<T, K extends keyof T>(
    object: T,
    key: K
): T[K] {
    return object[key];
}

const product: Product = {
    id: 1,
    name: "Laptop",
    price: 1200
};

console.log(getValue(product, "name"));

console.log(getValue(product, "price"));
```

---

## 40. Typeof Operator

The `typeof` operator can be used in expressions and type positions.

### JavaScript Runtime typeof

```typescript
const name: string = "John";

console.log(typeof name);

// string
```

### TypeScript Typeof

Use `typeof` to create a type from an existing variable or constant.

```typescript
const user = {
    id: 1,
    name: "John",
    isActive: true
};

type User = typeof user;

const anotherUser: User = {
    id: 2,
    name: "David",
    isActive: false
};

console.log(anotherUser);
```

---

## 41. Indexed Access Types

Indexed access types allow you to retrieve the type of a specific property.

### Example

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

type UserID = User["id"];

type UserName = User["name"];

const id: UserID = 101;

const name: UserName = "John";

console.log(id);

console.log(name);
```

### Multiple Properties

```typescript
interface Product {
    id: number;
    name: string;
    price: number;
}

type ProductDetails = Product["name" | "price"];

const productName: ProductDetails = "Laptop";

const productPrice: ProductDetails = 1200;

console.log(productName);

console.log(productPrice);
```

---

## 42. Mapped Types

Mapped types create new types by transforming the properties of an existing type.

### Example

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

type OptionalUser = {
    [K in keyof User]?: User[K];
};

const user: OptionalUser = {
    name: "John"
};

console.log(user);
```

### Make All Properties Readonly

```typescript
interface Product {
    id: number;
    name: string;
    price: number;
}

type ReadonlyProduct = {
    readonly [K in keyof Product]: Product[K];
};

const product: ReadonlyProduct = {
    id: 1,
    name: "Laptop",
    price: 1200
};

console.log(product);
```

### Remove Optional Properties

```typescript
interface User {
    id?: number;
    name?: string;
}

type RequiredUser = {
    [K in keyof User]-?: User[K];
};

const user: RequiredUser = {
    id: 1,
    name: "John"
};

console.log(user);
```

---

## 43. Conditional Types

Conditional types select a type based on a condition.

### Basic Syntax

```typescript
type Result<T> = T extends string
    ? string
    : number;
```

### Example

```typescript
type CheckType<T> = T extends string
    ? "This is a string"
    : "This is not a string";

type StringResult = CheckType<string>;

type NumberResult = CheckType<number>;
```

### Practical Example

```typescript
type IsArray<T> = T extends any[]
    ? true
    : false;

type Result1 = IsArray<string[]>;

type Result2 = IsArray<number>;
```

### Using infer

The `infer` keyword allows TypeScript to infer a type inside a conditional type.

```typescript
type GetReturnType<T> =
    T extends (...args: never[]) => infer R
        ? R
        : never;

function getUsername(): string {
    return "John";
}

type Username = GetReturnType<typeof getUsername>;
```

---

## 44. Template Literal Types

Template literal types construct string types using template literal syntax.

### Example

```typescript
type EventName = "click" | "change" | "submit";

type EventHandler = `on${Capitalize<EventName>}`;

const event1: EventHandler = "onClick";

const event2: EventHandler = "onChange";

const event3: EventHandler = "onSubmit";

console.log(event1, event2, event3);
```

### Another Example

```typescript
type Direction = "top" | "bottom" | "left" | "right";

type MarginClass = `margin-${Direction}`;

const marginTop: MarginClass = "margin-top";

const marginLeft: MarginClass = "margin-left";

console.log(marginTop);

console.log(marginLeft);
```

---

## 45. Utility Types

Utility types are built-in TypeScript tools for transforming existing types.

### 45.1 Partial

Makes all properties optional.

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

type UpdateUser = Partial<User>;

const update: UpdateUser = {
    name: "David"
};

console.log(update);
```

### 45.2 Required

Makes all properties required.

```typescript
interface User {
    id?: number;
    name?: string;
}

type RequiredUser = Required<User>;

const user: RequiredUser = {
    id: 1,
    name: "John"
};

console.log(user);
```

### 45.3 Readonly

Makes properties readonly.

```typescript
interface Product {
    id: number;
    name: string;
}

type ReadonlyProduct = Readonly<Product>;

const product: ReadonlyProduct = {
    id: 1,
    name: "Laptop"
};

console.log(product);
```

### 45.4 Pick

Selects specific properties from a type.

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    password: string;
}

type PublicUser = Pick<User, "id" | "name" | "email">;

const user: PublicUser = {
    id: 1,
    name: "John",
    email: "john@example.com"
};

console.log(user);
```

### 45.5 Omit

Removes specified properties from a type.

```typescript
interface User {
    id: number;
    name: string;
    password: string;
}

type SafeUser = Omit<User, "password">;

const user: SafeUser = {
    id: 1,
    name: "John"
};

console.log(user);
```

### 45.6 Record

Creates an object type with specified keys and value types.

```typescript
type UserRole = "admin" | "manager" | "customer";

const permissions: Record<UserRole, string[]> = {
    admin: ["CREATE", "READ", "UPDATE", "DELETE"],
    manager: ["READ", "UPDATE"],
    customer: ["READ"]
};

console.log(permissions);
```

### 45.7 Exclude

Removes types from a union.

```typescript
type Status = "pending" | "approved" | "rejected";

type ActiveStatus = Exclude<Status, "rejected">;

const status: ActiveStatus = "approved";

console.log(status);
```

### 45.8 Extract

Keeps only the matching types from a union.

```typescript
type Status = "pending" | "approved" | "rejected";

type SelectedStatus = Extract<Status, "approved" | "rejected">;

const status: SelectedStatus = "approved";

console.log(status);
```

### 45.9 NonNullable

Removes null and undefined from a type.

```typescript
type UserName = string | null | undefined;

type ValidName = NonNullable<UserName>;

const name: ValidName = "John";

console.log(name);
```

### 45.10 ReturnType

Extracts the return type of a function.

```typescript
function getUser() {
    return {
        id: 1,
        name: "John"
    };
}

type User = ReturnType<typeof getUser>;

const user: User = {
    id: 2,
    name: "David"
};

console.log(user);
```

### 45.11 Parameters

Extracts a function's parameter types as a tuple.

```typescript
function createUser(
    name: string,
    age: number
): void {
    console.log(name, age);
}

type CreateUserParameters = Parameters<typeof createUser>;

const parameters: CreateUserParameters = [
    "John",
    25
];

createUser(...parameters);
```

### 45.12 Awaited

Extracts the resolved type of a Promise-like type.

```typescript
async function getUsername(): Promise<string> {
    return "John";
}

type Username = Awaited<ReturnType<typeof getUsername>>;

const username: Username = "David";

console.log(username);
```

---

## 46. The Satisfies Operator

The `satisfies` operator checks that a value matches a type without replacing the more specific inferred type of that value.

### Example

```typescript
type Color = "red" | "green" | "blue";

type RGB = readonly [number, number, number];

const colors = {
    red: [255, 0, 0],
    green: [0, 255, 0],
    blue: [0, 0, 255]
} satisfies Record<Color, RGB>;

console.log(colors.red);
```

**Explanation:**

- Every required color key must exist.
- Every value must match the RGB tuple structure.
- The original inferred property information is preserved.

---

## 47. Const Assertions

A const assertion uses `as const` to preserve literal types and create readonly properties and tuples.

### Example

```typescript
const user = {
    name: "John",
    age: 25,
    role: "admin"
} as const;

console.log(user.name);

console.log(user.role);
```

### Array Example

```typescript
const roles = [
    "admin",
    "manager",
    "customer"
] as const;

type Role = typeof roles[number];

const userRole: Role = "admin";

console.log(userRole);
```

The resulting `Role` type is:

```typescript
"admin" | "manager" | "customer"
```

---

## 48. Discriminated Unions

Discriminated unions use a shared property with different literal values to identify each member of a union.

### Example

```typescript
interface SuccessResponse {
    status: "success";
    data: string;
}

interface ErrorResponse {
    status: "error";
    message: string;
}

type ApiResponse = SuccessResponse | ErrorResponse;

function handleResponse(response: ApiResponse): void {
    if (response.status === "success") {
        console.log(response.data);
    } else {
        console.log(response.message);
    }
}

handleResponse({
    status: "success",
    data: "Data loaded successfully"
});
```

### Exhaustive Checking with never

```typescript
type Payment =
    | { type: "cash"; amount: number }
    | { type: "card"; amount: number; cardNumber: string }
    | { type: "bank"; amount: number; accountNumber: string };

function processPayment(payment: Payment): void {
    switch (payment.type) {
        case "cash":
            console.log("Cash payment:", payment.amount);
            break;

        case "card":
            console.log("Card payment:", payment.amount);
            break;

        case "bank":
            console.log("Bank payment:", payment.amount);
            break;

        default: {
            const impossible: never = payment;

            throw new Error(`Unsupported payment: ${impossible}`);
        }
    }
}

processPayment({
    type: "cash",
    amount: 100
});
```

This pattern helps ensure that every possible union member is handled.

---

## 49. Type Assertions

Type assertions tell TypeScript to treat a value as a particular type.

They do not perform runtime conversion or validation.

### Example

```typescript
const value: unknown = "Hello TypeScript";

const message: string = value as string;

console.log(message.toUpperCase());
```

### HTML DOM Example

```typescript
const input = document.getElementById(
    "username"
) as HTMLInputElement | null;

if (input !== null) {
    console.log(input.value);
}
```

**Important:** Only use a type assertion when you have sufficient evidence that the value really has the asserted type.

---

## 50. Function Types

Function types describe the parameters and return value that a function must follow.

### Example

```typescript
type Operation = (
    a: number,
    b: number
) => number;

const add: Operation = (a, b) => {
    return a + b;
};

const subtract: Operation = (a, b) => {
    return a - b;
};

console.log(add(10, 20));

console.log(subtract(20, 10));
```

### Callback Functions

```typescript
function processUser(
    name: string,
    callback: (username: string) => void
): void {
    callback(name);
}

processUser("John", (username) => {
    console.log(`Welcome ${username}`);
});
```

---

# PART 5: Real-World TypeScript

## 51. Modules and Exports

Modules allow developers to organize code into reusable files.

### Project Structure

```text
src/
│
├── index.ts
│
├── math.ts
│
└── user.ts
```

### math.ts

```typescript
export function add(
    a: number,
    b: number
): number {
    return a + b;
}

export function subtract(
    a: number,
    b: number
): number {
    return a - b;
}
```

### user.ts

```typescript
export interface User {
    id: number;
    name: string;
    email: string;
}

export function createUser(
    name: string,
    email: string
): User {
    return {
        id: 1,
        name,
        email
    };
}
```

### index.ts

```typescript
import { add, subtract } from "./math.js";

import { createUser } from "./user.js";

console.log(add(10, 20));

console.log(subtract(20, 10));

const user = createUser(
    "John",
    "john@example.com"
);

console.log(user);
```

**Note:** These `.js` import specifiers are intentional for the NodeNext ESM configuration used in this course. TypeScript resolves the corresponding `.ts` source files during compilation.

### Default Export

**calculator.ts**

```typescript
export default class Calculator {
    add(a: number, b: number): number {
        return a + b;
    }

    multiply(a: number, b: number): number {
        return a * b;
    }
}
```

**index.ts**

```typescript
import Calculator from "./calculator.js";

const calculator = new Calculator();

console.log(calculator.add(10, 20));

console.log(calculator.multiply(5, 5));
```

---

## 52. TypeScript with Promises

Promises represent the eventual completion or failure of an asynchronous operation.

### Example

```typescript
function getUser(): Promise<string> {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve("John");
        }, 1000);
    });
}

getUser()
    .then((username) => {
        console.log(username);
    })
    .catch((error: unknown) => {
        console.error(error);
    });
```

### Promise with Objects

```typescript
interface User {
    id: number;
    name: string;
}

function getUser(): Promise<User> {
    return Promise.resolve({
        id: 1,
        name: "John"
    });
}

getUser().then((user) => {
    console.log(user.name);
});
```

---

## 53. Async and Await

`async` and `await` make asynchronous JavaScript code easier to read and manage.

### Basic Example

```typescript
async function getMessage(): Promise<string> {
    return "Hello from TypeScript";
}

async function main(): Promise<void> {
    const message = await getMessage();

    console.log(message);
}

main().catch(console.error);
```

### Async Function with Delay

```typescript
function delay(milliseconds: number): Promise<void> {
    return new Promise((resolve) => {
        setTimeout(resolve, milliseconds);
    });
}

async function main(): Promise<void> {
    console.log("Loading...");

    await delay(2000);

    console.log("Completed!");
}

main().catch(console.error);
```

---

## 54. Error Handling

Error handling helps applications handle unexpected situations safely.

### Try Catch

```typescript
function divide(
    a: number,
    b: number
): number {
    if (b === 0) {
        throw new Error("Cannot divide by zero.");
    }

    return a / b;
}

try {
    const result = divide(10, 0);

    console.log(result);
} catch (error: unknown) {
    if (error instanceof Error) {
        console.error(error.message);
    } else {
        console.error("An unknown error occurred.");
    }
} finally {
    console.log("Operation finished.");
}
```

### Custom Error

```typescript
class ValidationError extends Error {
    constructor(message: string) {
        super(message);

        this.name = "ValidationError";
    }
}

function validateAge(age: number): void {
    if (age < 18) {
        throw new ValidationError(
            "User must be at least 18 years old."
        );
    }

    console.log("Age validated successfully.");
}

try {
    validateAge(16);
} catch (error: unknown) {
    if (error instanceof ValidationError) {
        console.error(error.message);
    } else {
        console.error("Unexpected error.");
    }
}
```

---

## 55. Working with JSON

JSON is a common format for storing and exchanging application data.

### Convert Object to JSON

```typescript
interface User {
    id: number;
    name: string;
}

const user: User = {
    id: 1,
    name: "John"
};

const json: string = JSON.stringify(user);

console.log(json);
```

### Convert JSON to Object

```typescript
const json: string = `
{
    "id": 1,
    "name": "John"
}
`;

const parsed: unknown = JSON.parse(json);

console.log(parsed);
```

Because external JSON data must be validated, use a type guard before treating it as a specific interface.

### Safe JSON Validation

```typescript
interface User {
    id: number;
    name: string;
}

function isUser(value: unknown): value is User {
    if (typeof value !== "object" || value === null) {
        return false;
    }

    const candidate = value as Record<string, unknown>;

    return (
        typeof candidate.id === "number" &&
        typeof candidate.name === "string"
    );
}

const json: string = `
{
    "id": 1,
    "name": "John"
}
`;

try {
    const parsed: unknown = JSON.parse(json);

    if (isUser(parsed)) {
        console.log(parsed.id);

        console.log(parsed.name);
    } else {
        console.log("Invalid user data.");
    }
} catch (error: unknown) {
    console.error("Invalid JSON.");
}
```

---

## 56. Working with APIs

TypeScript is commonly used to work with REST APIs.

### Example: Fetch API

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

async function getUsers(): Promise<User[]> {
    const response = await fetch(
        "https://jsonplaceholder.typicode.com/users"
    );

    if (!response.ok) {
        throw new Error(
            `Request failed: ${response.status}`
        );
    }

    const data: unknown = await response.json();

    if (!Array.isArray(data)) {
        throw new Error("Invalid API response.");
    }

    return data.map((item: unknown) => {
        if (
            typeof item !== "object" ||
            item === null
        ) {
            throw new Error("Invalid user object.");
        }

        const user = item as Record<string, unknown>;

        if (
            typeof user.id !== "number" ||
            typeof user.name !== "string" ||
            typeof user.email !== "string"
        ) {
            throw new Error("Invalid user properties.");
        }

        return {
            id: user.id,
            name: user.name,
            email: user.email
        };
    });
}

async function main(): Promise<void> {
    try {
        const users = await getUsers();

        console.log(users);

        users.forEach((user) => {
            console.log(user.name);
        });
    } catch (error: unknown) {
        if (error instanceof Error) {
            console.error(error.message);
        }
    }
}

main().catch(console.error);
```

**Explanation:**

1. `fetch()` sends an HTTP request.
2. `response.ok` checks whether the HTTP response indicates success.
3. `response.json()` reads the response body.
4. `unknown` prevents trusting external data without validation.
5. The code validates each user before returning it.
6. `async` and `await` handle asynchronous operations.

---

## 57. DOM Manipulation

TypeScript can interact with HTML elements in a browser.

### index.html

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>TypeScript DOM Example</title>
</head>

<body>

    <h1 id="title">Hello</h1>

    <button id="changeButton">
        Change Text
    </button>

    <script src="./dist/index.js" defer></script>

</body>

</html>
```

### src/index.ts

```typescript
const title = document.getElementById(
    "title"
);

const button = document.getElementById(
    "changeButton"
);

if (
    title instanceof HTMLHeadingElement &&
    button instanceof HTMLButtonElement
) {
    button.addEventListener("click", () => {
        title.textContent = "Hello TypeScript!";
    });
}
```

Compile:

```bash
npx tsc
```

Open `index.html` through a local development server.

**Important:** This example is browser code. It must run in a browser environment with the DOM available, not directly through Node.js.

---

## 58. TypeScript Configuration

The `tsconfig.json` file controls how TypeScript checks and compiles your code.

### Important Compiler Options

| Option | Description |
|---|---|
| target | JavaScript version to output |
| module | Module format |
| moduleResolution | How modules are resolved |
| rootDir | Source directory |
| outDir | Compiled output directory |
| strict | Enables strict type checking |
| noImplicitAny | Reports inferred any types |
| strictNullChecks | Checks null and undefined |
| noImplicitReturns | Checks function return paths |
| noEmitOnError | Prevents output when compilation has errors |
| sourceMap | Generates source maps |
| skipLibCheck | Skips checking declaration files |

### Recommended Strict Configuration

```json
{
    "compilerOptions": {
        "target": "ES2022",
        "module": "NodeNext",
        "moduleResolution": "NodeNext",
        "rootDir": "./src",
        "outDir": "./dist",

        "strict": true,
        "noImplicitOverride": true,
        "noImplicitReturns": true,
        "noFallthroughCasesInSwitch": true,
        "noUncheckedIndexedAccess": true,
        "exactOptionalPropertyTypes": true,

        "esModuleInterop": true,
        "forceConsistentCasingInFileNames": true,
        "skipLibCheck": true,
        "noEmitOnError": true,
        "sourceMap": true
    },

    "include": ["src/**/*.ts"],
    "exclude": ["node_modules", "dist"]
}
```

---

## 59. Best Practices

Professional TypeScript development requires more than knowing syntax. Developers should also write maintainable, readable, and reliable code.

### 59.1 Enable Strict Mode

```json
{
    "compilerOptions": {
        "strict": true
    }
}
```

Strict mode enables important type-checking rules.

### 59.2 Avoid Any

Bad:

```typescript
let value: any = "Hello";
```

Better:

```typescript
let value: unknown = "Hello";

if (typeof value === "string") {
    console.log(value.toUpperCase());
}
```

### 59.3 Use Interfaces for Object Contracts

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}
```

### 59.4 Use Union Types for Restricted Values

```typescript
type Status = "pending" | "approved" | "rejected";
```

### 59.5 Use Meaningful Names

Bad:

```typescript
function c(a: number, b: number): number {
    return a + b;
}
```

Better:

```typescript
function calculateTotal(
    price: number,
    quantity: number
): number {
    return price * quantity;
}
```

### 59.6 Validate External Data

Do not assume that API responses, user input, or parsed JSON match your TypeScript interfaces.

### 59.7 Avoid Unnecessary Type Assertions

Bad:

```typescript
const user = data as User;
```

Better: Validate `data` first, then narrow its type.

### 59.8 Use Reusable Functions

```typescript
function calculateTax(
    amount: number,
    taxRate: number
): number {
    return amount * taxRate;
}

console.log(calculateTax(1000, 0.1));

console.log(calculateTax(2000, 0.15));
```

### 59.9 Separate Your Code into Modules

```text
src/
│
├── controllers/
├── services/
├── models/
├── types/
├── utils/
└── index.ts
```

### 59.10 Keep Functions Focused

Each function should generally have one clear responsibility.

---

# 60. Final Project: Task Management System

Let's combine what you have learned by creating a simple Task Management System using TypeScript.

### Features

- Add new tasks.
- Display all tasks.
- Update task status.
- Delete tasks.
- Search tasks.
- Use interfaces and union types.
- Use functions and arrays.
- Apply type-safe programming.

### Project Structure

```text
task-management/
│
├── src/
│   └── index.ts
│
├── dist/
│
├── package.json
│
└── tsconfig.json
```

### src/index.ts

```typescript
// ========================================
// TASK MANAGEMENT SYSTEM
// ========================================

// 1. Define Task Status

type TaskStatus =
    | "todo"
    | "in-progress"
    | "completed";

// 2. Define Task Interface

interface Task {
    readonly id: number;

    title: string;

    description: string;

    status: TaskStatus;
}

// 3. Task Storage

const tasks: Task[] = [];

let nextId: number = 1;

// 4. Add Task

function addTask(
    title: string,
    description: string
): Task {
    const newTask: Task = {
        id: nextId++,
        title,
        description,
        status: "todo"
    };

    tasks.push(newTask);

    console.log("Task added successfully!");

    return newTask;
}

// 5. Display All Tasks

function displayTasks(): void {
    if (tasks.length === 0) {
        console.log("No tasks found.");

        return;
    }

    console.log("\n========== TASK LIST ==========");

    tasks.forEach((task) => {
        console.log(`ID: ${task.id}`);

        console.log(`Title: ${task.title}`);

        console.log(`Description: ${task.description}`);

        console.log(`Status: ${task.status}`);

        console.log("-------------------------------");
    });
}

// 6. Update Task Status

function updateTaskStatus(
    id: number,
    status: TaskStatus
): Task | undefined {
    const task = tasks.find(
        (item) => item.id === id
    );

    if (!task) {
        console.log("Task not found!");

        return undefined;
    }

    task.status = status;

    console.log("Task updated successfully!");

    return task;
}

// 7. Delete Task

function deleteTask(id: number): boolean {
    const index = tasks.findIndex(
        (task) => task.id === id
    );

    if (index === -1) {
        console.log("Task not found!");

        return false;
    }

    tasks.splice(index, 1);

    console.log("Task deleted successfully!");

    return true;
}

// 8. Search Task

function searchTask(keyword: string): Task[] {
    const searchResult = tasks.filter((task) =>
        task.title
            .toLowerCase()
            .includes(keyword.toLowerCase())
    );

    return searchResult;
}

// 9. Count Tasks

function countTasks(): void {
    const totalTasks = tasks.length;

    const completedTasks = tasks.filter(
        (task) => task.status === "completed"
    ).length;

    const pendingTasks = tasks.filter(
        (task) => task.status !== "completed"
    ).length;

    console.log("\n========== TASK SUMMARY ==========");

    console.log(`Total Tasks: ${totalTasks}`);

    console.log(`Completed Tasks: ${completedTasks}`);

    console.log(`Pending Tasks: ${pendingTasks}`);
}

// ========================================
// TEST THE SYSTEM
// ========================================

// Add Tasks

addTask(
    "Learn TypeScript",
    "Study TypeScript fundamentals and advanced concepts"
);

addTask(
    "Build REST API",
    "Create a REST API using Express and TypeScript"
);

addTask(
    "Build POS System",
    "Develop an inventory and sales management system"
);

// Display Tasks

displayTasks();

// Update Status

updateTaskStatus(1, "completed");

updateTaskStatus(2, "in-progress");

// Display Updated Tasks

displayTasks();

// Search Task

console.log("\n========== SEARCH RESULT ==========");

const results = searchTask("POS");

console.log(results);

// Count Tasks

countTasks();

// Delete Task

deleteTask(3);

// Display Final Tasks

displayTasks();
```

### Run the Project

Install TypeScript:

```bash
npm install --save-dev typescript
```

Compile:

```bash
npx tsc
```

Run:

```bash
node dist/index.js
```

### Expected Output

```text
Task added successfully!
Task added successfully!
Task added successfully!

========== TASK LIST ==========

ID: 1
Title: Learn TypeScript
Description: Study TypeScript fundamentals and advanced concepts
Status: todo

ID: 2
Title: Build REST API
Description: Create a REST API using Express and TypeScript
Status: todo

ID: 3
Title: Build POS System
Description: Develop an inventory and sales management system
Status: todo

Task updated successfully!
Task updated successfully!

========== TASK SUMMARY ==========

Total Tasks: 3
Completed Tasks: 1
Pending Tasks: 2
```

The example output is abbreviated. The actual program also displays search results, updated task lists, and the final task list after deletion.

---

# TypeScript Learning Roadmap

Follow this sequence to develop your skills progressively.

| Level | Topics | Goal |
|---|---|---|
| Beginner | Variables, types, functions, loops | Understand TypeScript syntax |
| Elementary | Arrays, objects, interfaces, aliases | Build structured applications |
| Intermediate | Classes, inheritance, narrowing, unions | Develop reusable code |
| Upper Intermediate | Generics, type guards, utility types | Write more flexible applications |
| Advanced | Conditional types, mapped types, infer | Master advanced type systems |
| Professional | APIs, async, modules, configuration | Build real-world applications |

# Practice Exercises

Test your understanding by solving these exercises without looking at the solutions.

### Beginner Exercises

- [ ] Create a program that displays your name, age, and address.
- [ ] Create a function that adds two numbers.
- [ ] Create a function that checks whether a number is even or odd.
- [ ] Create a program that calculates student grades.
- [ ] Create an array containing 10 student names.
- [ ] Find the largest number in an array.
- [ ] Reverse a string.

### Intermediate Exercises

- [ ] Create a Student Management System using interfaces.
- [ ] Create an Employee Management System using classes.
- [ ] Implement inheritance using Animal and Dog classes.
- [ ] Create a function using generic types.
- [ ] Create a login function using union types.
- [ ] Create a shopping cart using interfaces and arrays.
- [ ] Create an API response handler.

### Advanced Exercises

- [ ] Create a reusable generic repository.
- [ ] Build custom utility types.
- [ ] Create conditional types using `infer`.
- [ ] Implement a type-safe API response structure.
- [ ] Create a reusable validation system.
- [ ] Build a complete TypeScript REST API.
- [ ] Develop a full-stack application using TypeScript.

# Recommended Technologies to Learn Next

After mastering TypeScript fundamentals, continue with these technologies.

| Technology | Purpose |
|---|---|
| JavaScript ES6+ | Modern JavaScript |
| React.js | Frontend development |
| Next.js | Full-stack React framework |
| Node.js | JavaScript runtime |
| Express.js | Backend API development |
| NestJS | Structured backend development |
| MySQL | Relational database |
| Prisma | Database ORM |
| Zod | Runtime data validation |
| Jest / Vitest | Software testing |

# Useful TypeScript Resources

Official documentation and learning resources:

1. **TypeScript Official Documentation**  
   https://www.typescriptlang.org/docs/

2. **TypeScript Handbook**  
   https://www.typescriptlang.org/docs/handbook/intro.html

3. **Everyday Types**  
   https://www.typescriptlang.org/docs/handbook/2/everyday-types.html

4. **Type Narrowing**  
   https://www.typescriptlang.org/docs/handbook/2/narrowing.html

5. **Generics**  
   https://www.typescriptlang.org/docs/handbook/2/generics.html

6. **Type Manipulation**  
   https://www.typescriptlang.org/docs/handbook/2/types-from-types.html

7. **Utility Types**  
   https://www.typescriptlang.org/docs/handbook/utility-types.html

8. **TSConfig Reference**  
   https://www.typescriptlang.org/tsconfig/

9. **TypeScript Playground**  
   https://www.typescriptlang.org/play/

---

# Conclusion

Congratulations on completing the TypeScript Beginner to Advanced Course!

You have learned the fundamental concepts of TypeScript, including variables, functions, arrays, objects, interfaces, classes, inheritance, generics, utility types, advanced type manipulation, modules, asynchronous programming, and real-world applications.

**Remember:**

- Practice writing code every day.
- Understand concepts instead of memorizing syntax.
- Build real projects to improve your programming skills.
- Always write readable and maintainable code.
- Learn how to solve problems independently.

The best way to master TypeScript is to use it in real-world applications.

**Happy Coding!**

---

**Author:** TypeScript Learning Repository

**Language:** English

**Level:** Beginner to Advanced

**Purpose:** Programming Education and Practical Development

**License:** MIT
