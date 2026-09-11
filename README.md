# TypeScript — Beginner to Advanced

> A complete TypeScript learning guide from **Beginner → Intermediate → Advanced**, with English and Khmer explanations.

---

## 📚 Table of Contents

1. [What is TypeScript?](#1-what-is-typescript)
2. [Why TypeScript?](#2-why-typescript)
3. [Installation](#3-installation)
4. [First TypeScript Program](#4-first-typescript-program)
5. [Variables and Types](#5-variables-and-types)
6. [Primitive Types](#6-primitive-types)
7. [Arrays](#7-arrays)
8. [Tuples](#8-tuples)
9. [Objects](#9-objects)
10. [Type Aliases](#10-type-aliases)
11. [Interfaces](#11-interfaces)
12. [Union Types](#12-union-types)
13. [Literal Types](#13-literal-types)
14. [Functions](#14-functions)
15. [Optional Parameters](#15-optional-parameters)
16. [Default Parameters](#16-default-parameters)
17. [Rest Parameters](#17-rest-parameters)
18. [Enums](#18-enums)
19. [any, unknown, never, void](#19-any-unknown-never-void)
20. [Type Assertions](#20-type-assertions)
21. [Type Narrowing](#21-type-narrowing)
22. [Generics](#22-generics)
23. [Generic Constraints](#23-generic-constraints)
24. [Generic Interfaces](#24-generic-interfaces)
25. [Generic Classes](#25-generic-classes)
26. [Classes](#26-classes)
27. [Access Modifiers](#27-access-modifiers)
28. [Inheritance](#28-inheritance)
29. [Abstract Classes](#29-abstract-classes)
30. [Getters and Setters](#30-getters-and-setters)
31. [Static Members](#31-static-members)
32. [Modules](#32-modules)
33. [Utility Types](#33-utility-types)
34. [keyof](#34-keyof)
35. [typeof](#35-typeof)
36. [Indexed Access Types](#36-indexed-access-types)
37. [Conditional Types](#37-conditional-types)
38. [Mapped Types](#38-mapped-types)
39. [Template Literal Types](#39-template-literal-types)
40. [Discriminated Unions](#40-discriminated-unions)
41. [Function Overloads](#41-function-overloads)
42. [Type Predicates](#42-type-predicates)
43. [Declaration Files](#43-declaration-files)
44. [TypeScript with JavaScript](#44-typescript-with-javascript)
45. [TypeScript with Node.js](#45-typescript-with-nodejs)
46. [TypeScript with Express](#46-typescript-with-express)
47. [TypeScript with React](#47-typescript-with-react)
48. [Async/Await](#48-asyncawait)
49. [Error Handling](#49-error-handling)
50. [tsconfig.json](#50-tsconfigjson)
51. [Strict Mode](#51-strict-mode)
52. [Best Practices](#52-best-practices)
53. [Common Mistakes](#53-common-mistakes)
54. [Advanced Project Example](#54-advanced-project-example)
55. [Learning Roadmap](#55-learning-roadmap)

---

# 1. What is TypeScript?

## English

**TypeScript** is a programming language developed by Microsoft.

It is a **superset of JavaScript**, meaning that JavaScript code can generally be used in TypeScript.

TypeScript adds:

* Static typing
* Interfaces
* Generics
* Type aliases
* Advanced type manipulation
* Better IDE support
* Compile-time error checking

TypeScript code is compiled/transpiled into JavaScript.

```text
TypeScript
    ↓
TypeScript Compiler
    ↓
JavaScript
    ↓
Browser / Node.js
```

## Khmer

**TypeScript** គឺជាភាសាសរសេរកម្មវិធីដែលបង្កើតដោយ Microsoft។

វាជា **Superset របស់ JavaScript** មានន័យថា JavaScript ជាច្រើនអាចប្រើនៅក្នុង TypeScript បាន។

TypeScript បន្ថែម៖

* Static Typing
* Interface
* Generic
* Type Alias
* Advanced Type System
* Error Checking មុនពេល Run
* IDE Autocomplete ប្រសើរជាងមុន

---

# 2. Why TypeScript?

## JavaScript

```javascript
function add(a, b) {
  return a + b;
}

console.log(add(10, 20));
```

JavaScript មិនបង្ខំឱ្យយើងកំណត់ Type ទេ។

## TypeScript

```typescript
function add(a: number, b: number): number {
  return a + b;
}

console.log(add(10, 20));
```

If we do this:

```typescript
add("10", 20);
```

TypeScript reports an error.

### Benefits

| Feature               |     JavaScript | TypeScript |
| --------------------- | -------------: | ---------: |
| Static Types          |              ❌ |          ✅ |
| Interfaces            |              ❌ |          ✅ |
| Generics              |              ❌ |          ✅ |
| Compile-time checking |        Limited |          ✅ |
| IDE support           |           Good |  Excellent |
| Large projects        | More difficult |     Easier |

## Khmer

TypeScript មានប្រយោជន៍ខ្លាំងនៅពេល Project ធំ ព្រោះវាជួយរក Error មុនពេល Application Run។

---

# 3. Installation

## Install TypeScript

```bash
npm install -D typescript
```

Check version:

```bash
npx tsc --version
```

Initialize TypeScript:

```bash
npx tsc --init
```

This creates:

```text
tsconfig.json
```

---

# 4. First TypeScript Program

Create:

```text
src/
└── index.ts
```

## `index.ts`

```typescript
const message: string = "Hello TypeScript";

console.log(message);
```

Compile:

```bash
npx tsc
```

Run JavaScript:

```bash
node dist/index.js
```

---

# 5. Variables and Types

TypeScript allows us to specify the type of a variable.

```typescript
let username: string = "Heng";
let age: number = 20;
let isStudent: boolean = true;

console.log(username);
console.log(age);
console.log(isStudent);
```

## Khmer

```typescript
let username: string = "Heng";
```

មានន័យថា `username` ត្រូវតែជា `string`។

```typescript
let age: number = 20;
```

`age` ត្រូវតែជា `number`។

```typescript
let isStudent: boolean = true;
```

`isStudent` ត្រូវតែជា `boolean`។

---

# 6. Primitive Types

Common primitive types:

```typescript
let username: string = "Heng";

let age: number = 20;

let active: boolean = true;

let nothing: null = null;

let notDefined: undefined = undefined;

let bigNumber: bigint = 100n;

let uniqueId: symbol = Symbol("id");
```

---

## String

```typescript
const firstName: string = "Heng";

console.log(firstName);
```

---

## Number

```typescript
const age: number = 21;

const price: number = 19.99;

console.log(age);
console.log(price);
```

---

## Boolean

```typescript
const isLoggedIn: boolean = true;

if (isLoggedIn) {
  console.log("Welcome");
}
```

---

# 7. Arrays

## String Array

```typescript
const names: string[] = [
  "Heng",
  "Dara",
  "Sokha"
];

console.log(names);
```

Another syntax:

```typescript
const names: Array<string> = [
  "Heng",
  "Dara",
  "Sokha"
];
```

## Number Array

```typescript
const numbers: number[] = [
  10,
  20,
  30,
  40
];

console.log(numbers);
```

## Mixed Array

Use union types:

```typescript
const values: (string | number)[] = [
  "Heng",
  20,
  "TypeScript",
  100
];
```

---

# 8. Tuples

A tuple defines a fixed number of elements and their types.

```typescript
const user: [string, number] = [
  "Heng",
  20
];

console.log(user[0]);
console.log(user[1]);
```

The first element must be a string.

The second element must be a number.

## Khmer

Tuple គឺជា Array ដែលយើងកំណត់ចំនួន និង Type របស់ Element តាមទីតាំង។

```typescript
const student: [string, number] = [
  "Heng",
  20
];
```

មានន័យថា៖

```text
index 0 → string
index 1 → number
```

---

# 9. Objects

```typescript
const user: {
  name: string;
  age: number;
  active: boolean;
} = {
  name: "Heng",
  age: 20,
  active: true
};

console.log(user.name);
```

A better approach for reusable objects is an interface or type alias.

---

# 10. Type Aliases

A type alias allows us to create a custom type.

```typescript
type User = {
  id: number;
  name: string;
  email: string;
};

const user: User = {
  id: 1,
  name: "Heng",
  email: "heng@example.com"
};

console.log(user);
```

## Khmer

`type` អាចប្រើសម្រាប់បង្កើត Type ផ្ទាល់ខ្លួន។

```typescript
type User = {
  id: number;
  name: string;
  email: string;
};
```

បន្ទាប់មកយើងអាចប្រើ:

```typescript
const user: User = {
  id: 1,
  name: "Heng",
  email: "heng@example.com"
};
```

---

# 11. Interfaces

Interfaces are commonly used to describe object structures.

```typescript
interface User {
  id: number;
  name: string;
  email: string;
}

const user: User = {
  id: 1,
  name: "Heng",
  email: "heng@example.com"
};
```

## Optional Properties

```typescript
interface User {
  id: number;
  name: string;
  email?: string;
}

const user: User = {
  id: 1,
  name: "Heng"
};
```

`email?` means the property is optional.

## Readonly

```typescript
interface Product {
  readonly id: number;
  name: string;
  price: number;
}

const product: Product = {
  id: 1,
  name: "Laptop",
  price: 1000
};

product.name = "Gaming Laptop";

// Error:
// product.id = 2;
```

---

# 12. Union Types

A union allows a value to have multiple possible types.

```typescript
let id: string | number;

id = 100;

id = "ABC100";
```

Function example:

```typescript
function printId(id: string | number): void {
  console.log(id);
}

printId(100);
printId("ABC100");
```

## Khmer

Union Type មានន័យថា Variable មួយអាចទទួល Type ច្រើន។

```typescript
let id: string | number;
```

មានន័យថា `id` អាចជា:

```text
string
OR
number
```

---

# 13. Literal Types

Literal types restrict a value to specific values.

```typescript
let status: "success" | "error" | "loading";

status = "success";

status = "error";

// Error:
// status = "hello";
```

Useful for states:

```typescript
type Status =
  | "pending"
  | "approved"
  | "rejected";

function updateStatus(status: Status): void {
  console.log(`Status: ${status}`);
}

updateStatus("approved");
```

---

# 14. Functions

## Basic Function

```typescript
function add(
  a: number,
  b: number
): number {
  return a + b;
}

const result = add(10, 20);

console.log(result);
```

## Void

If a function does not return a value:

```typescript
function greet(name: string): void {
  console.log(`Hello ${name}`);
}

greet("Heng");
```

## Arrow Function

```typescript
const multiply = (
  a: number,
  b: number
): number => {
  return a * b;
};

console.log(multiply(5, 10));
```

---

# 15. Optional Parameters

Use `?`.

```typescript
function greet(
  name: string,
  age?: number
): void {
  if (age !== undefined) {
    console.log(
      `Hello ${name}, age ${age}`
    );
  } else {
    console.log(`Hello ${name}`);
  }
}

greet("Heng");

greet("Heng", 20);
```

---

# 16. Default Parameters

```typescript
function greet(
  name: string,
  language: string = "English"
): void {
  console.log(
    `Hello ${name}, language: ${language}`
  );
}

greet("Heng");

greet("Heng", "Khmer");
```

---

# 17. Rest Parameters

Rest parameters allow multiple values.

```typescript
function sum(...numbers: number[]): number {
  return numbers.reduce(
    (total, number) => total + number,
    0
  );
}

console.log(sum(10, 20));

console.log(sum(10, 20, 30, 40));
```

---

# 18. Enums

Enums allow us to define named constants.

```typescript
enum Role {
  ADMIN = "ADMIN",
  USER = "USER",
  GUEST = "GUEST"
}

const role: Role = Role.ADMIN;

console.log(role);
```

A common alternative is a union:

```typescript
type Role =
  | "ADMIN"
  | "USER"
  | "GUEST";

const role: Role = "ADMIN";
```

For many modern TypeScript projects, union types are often simpler when runtime enum behavior is not needed.

---

# 19. any, unknown, never, void

## `any`

```typescript
let value: any = 10;

value = "Hello";

value = true;

value = {
  name: "Heng"
};
```

`any` disables much of TypeScript's type checking.

### Avoid unnecessary `any`.

---

## `unknown`

`unknown` is safer than `any`.

```typescript
let value: unknown = "Hello";

if (typeof value === "string") {
  console.log(value.toUpperCase());
}
```

You must check the type before using the value.

---

## `void`

Used when a function doesn't return a value.

```typescript
function logMessage(
  message: string
): void {
  console.log(message);
}
```

---

## `never`

Used for functions that never successfully finish.

```typescript
function throwError(
  message: string
): never {
  throw new Error(message);
}
```

Another example:

```typescript
function infiniteLoop(): never {
  while (true) {
    console.log("Running...");
  }
}
```

---

# 20. Type Assertions

Type assertions tell TypeScript how you want to treat a value.

```typescript
const value: unknown = "Hello TypeScript";

const message = value as string;

console.log(message.toUpperCase());
```

Alternative syntax:

```typescript
const message =
  <string>value;
```

The `as` syntax is generally preferred, especially in TSX/React projects.

### Important

Type assertions do **not** convert the runtime value.

This:

```typescript
const value = "100" as unknown as number;
```

does not actually convert `"100"` into `100`.

---

# 21. Type Narrowing

Type narrowing allows TypeScript to determine a more specific type.

## `typeof`

```typescript
function printValue(
  value: string | number
): void {
  if (typeof value === "string") {
    console.log(
      value.toUpperCase()
    );
  } else {
    console.log(
      value.toFixed(2)
    );
  }
}

printValue("hello");

printValue(100);
```

## `Array.isArray`

```typescript
function printData(
  value: string | string[]
): void {
  if (Array.isArray(value)) {
    console.log(value.join(", "));
  } else {
    console.log(value);
  }
}

printData("Hello");

printData([
  "HTML",
  "CSS",
  "TypeScript"
]);
```

---

# 22. Generics

Generics allow reusable and type-safe code.

## Basic Generic Function

```typescript
function identity<T>(
  value: T
): T {
  return value;
}

const numberValue =
  identity<number>(100);

const stringValue =
  identity<string>("Hello");

console.log(numberValue);
console.log(stringValue);
```

TypeScript can often infer the type:

```typescript
const numberValue = identity(100);

const stringValue = identity("Hello");
```

---

# 23. Generic Constraints

Use `extends` to restrict generic types.

```typescript
function getLength<T extends { length: number }>(
  value: T
): number {
  return value.length;
}

console.log(
  getLength("Hello")
);

console.log(
  getLength([1, 2, 3])
);
```

This works because both strings and arrays have a `length` property.

---

# 24. Generic Interfaces

```typescript
interface ApiResponse<T> {
  success: boolean;
  data: T;
  message: string;
}

interface User {
  id: number;
  name: string;
}

const response: ApiResponse<User> = {
  success: true,
  data: {
    id: 1,
    name: "Heng"
  },
  message: "Success"
};

console.log(response.data.name);
```

---

# 25. Generic Classes

```typescript
class Storage<T> {
  private items: T[] = [];

  add(item: T): void {
    this.items.push(item);
  }

  getAll(): T[] {
    return this.items;
  }
}

const userStorage =
  new Storage<User>();

userStorage.add({
  id: 1,
  name: "Heng"
});

console.log(
  userStorage.getAll()
);
```

---

# 26. Classes

```typescript
class User {
  name: string;
  age: number;

  constructor(
    name: string,
    age: number
  ) {
    this.name = name;
    this.age = age;
  }

  greet(): void {
    console.log(
      `Hello, my name is ${this.name}`
    );
  }
}

const user = new User(
  "Heng",
  20
);

user.greet();
```

---

# 27. Access Modifiers

TypeScript provides:

* `public`
* `private`
* `protected`

## Public

```typescript
class User {
  public name: string;

  constructor(name: string) {
    this.name = name;
  }
}

const user = new User("Heng");

console.log(user.name);
```

## Private

```typescript
class BankAccount {
  private balance: number;

  constructor(balance: number) {
    this.balance = balance;
  }

  getBalance(): number {
    return this.balance;
  }
}

const account =
  new BankAccount(1000);

console.log(
  account.getBalance()
);

// Error:
// console.log(account.balance);
```

## Protected

```typescript
class Animal {
  protected name: string;

  constructor(name: string) {
    this.name = name;
  }
}

class Dog extends Animal {
  bark(): void {
    console.log(
      `${this.name} says Woof!`
    );
  }
}

const dog = new Dog("Buddy");

dog.bark();
```

---

# 28. Inheritance

```typescript
class Animal {
  constructor(
    public name: string
  ) {}

  move(): void {
    console.log(
      `${this.name} is moving`
    );
  }
}

class Dog extends Animal {
  bark(): void {
    console.log(
      `${this.name} says Woof!`
    );
  }
}

const dog = new Dog("Buddy");

dog.move();

dog.bark();
```

---

# 29. Abstract Classes

An abstract class cannot be instantiated directly.

```typescript
abstract class Animal {
  constructor(
    public name: string
  ) {}

  abstract makeSound(): void;

  move(): void {
    console.log(
      `${this.name} is moving`
    );
  }
}

class Dog extends Animal {
  makeSound(): void {
    console.log("Woof!");
  }
}

const dog = new Dog("Buddy");

dog.move();

dog.makeSound();
```

---

# 30. Getters and Setters

```typescript
class User {
  private _name: string;

  constructor(name: string) {
    this._name = name;
  }

  get name(): string {
    return this._name;
  }

  set name(value: string) {
    if (value.length < 3) {
      throw new Error(
        "Name must contain at least 3 characters"
      );
    }

    this._name = value;
  }
}

const user = new User("Heng");

console.log(user.name);

user.name = "Dara";

console.log(user.name);
```

---

# 31. Static Members

Static members belong to the class rather than an instance.

```typescript
class MathUtils {
  static add(
    a: number,
    b: number
  ): number {
    return a + b;
  }
}

console.log(
  MathUtils.add(10, 20)
);
```

No object is required.

---

# 32. Modules

Modules allow us to split code into multiple files.

## `math.ts`

```typescript
export function add(
  a: number,
  b: number
): number {
  return a + b;
}

export function multiply(
  a: number,
  b: number
): number {
  return a * b;
}
```

## `index.ts`

```typescript
import {
  add,
  multiply
} from "./math";

console.log(
  add(10, 20)
);

console.log(
  multiply(10, 20)
);
```

---

# 33. Utility Types

TypeScript provides many built-in utility types.

Common ones:

```text
Partial
Required
Readonly
Pick
Omit
Record
Exclude
Extract
NonNullable
ReturnType
Parameters
Awaited
```

---

## Partial

Makes all properties optional.

```typescript
interface User {
  id: number;
  name: string;
  email: string;
}

const updateUser: Partial<User> = {
  name: "Dara"
};
```

---

## Required

Makes all properties required.

```typescript
interface User {
  id?: number;
  name?: string;
}

const user: Required<User> = {
  id: 1,
  name: "Heng"
};
```

---

## Readonly

```typescript
interface User {
  id: number;
  name: string;
}

const user: Readonly<User> = {
  id: 1,
  name: "Heng"
};

// Error:
// user.name = "Dara";
```

---

## Pick

Select specific properties.

```typescript
interface User {
  id: number;
  name: string;
  email: string;
  password: string;
}

type UserPreview =
  Pick<User, "id" | "name">;

const user: UserPreview = {
  id: 1,
  name: "Heng"
};
```

---

## Omit

Remove specific properties.

```typescript
interface User {
  id: number;
  name: string;
  email: string;
  password: string;
}

type PublicUser =
  Omit<User, "password">;

const user: PublicUser = {
  id: 1,
  name: "Heng",
  email: "heng@example.com"
};
```

---

## Record

```typescript
type UserRoles =
  Record<
    string,
    "ADMIN" | "USER"
  >;

const roles: UserRoles = {
  heng: "ADMIN",
  dara: "USER"
};
```

---

# 34. keyof

`keyof` creates a union of an object's keys.

```typescript
interface User {
  id: number;
  name: string;
  email: string;
}

type UserKey = keyof User;
```

The result is:

```typescript
"id" | "name" | "email"
```

Example:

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

const user: User = {
  id: 1,
  name: "Heng",
  email: "heng@example.com"
};

console.log(
  getProperty(user, "name")
);

console.log(
  getProperty(user, "email")
);
```

---

# 35. typeof

`typeof` can be used in a type position.

```typescript
const user = {
  id: 1,
  name: "Heng",
  active: true
};

type User = typeof user;
```

Now `User` becomes equivalent to:

```typescript
type User = {
  id: number;
  name: string;
  active: boolean;
};
```

---

# 36. Indexed Access Types

Indexed access types allow us to access a property's type.

```typescript
interface User {
  id: number;
  name: string;
  email: string;
}

type UserName =
  User["name"];
```

`UserName` is:

```typescript
string
```

Multiple properties:

```typescript
type UserData =
  User["name" | "email"];
```

Result:

```typescript
string
```

---

# 37. Conditional Types

Conditional types work like type-level `if`.

```typescript
type IsString<T> =
  T extends string
    ? true
    : false;

type A = IsString<string>;

type B = IsString<number>;
```

Result:

```text
A → true
B → false
```

Another example:

```typescript
type Message<T> =
  T extends string
    ? "String value"
    : "Non-string value";

type A = Message<string>;

type B = Message<number>;
```

---

# 38. Mapped Types

Mapped types allow us to transform existing types.

```typescript
interface User {
  id: number;
  name: string;
  email: string;
}

type OptionalUser = {
  [K in keyof User]?: User[K];
};
```

Equivalent to:

```typescript
type OptionalUser = {
  id?: number;
  name?: string;
  email?: string;
};
```

A readonly mapped type:

```typescript
type ReadonlyUser = {
  readonly [K in keyof User]: User[K];
};
```

---

# 39. Template Literal Types

Template literal types allow us to create string patterns.

```typescript
type Direction =
  "top" |
  "bottom" |
  "left" |
  "right";

type Margin =
  `margin-${Direction}`;
```

Possible values:

```text
margin-top
margin-bottom
margin-left
margin-right
```

Another example:

```typescript
type EventName =
  "click" |
  "change" |
  "submit";

type HandlerName =
  `on${Capitalize<EventName>}`;
```

Result:

```text
onClick
onChange
onSubmit
```

---

# 40. Discriminated Unions

Discriminated unions are very useful for state management and API responses.

```typescript
type SuccessResponse = {
  status: "success";
  data: string;
};

type ErrorResponse = {
  status: "error";
  message: string;
};

type ApiResponse =
  | SuccessResponse
  | ErrorResponse;

function handleResponse(
  response: ApiResponse
): void {
  if (response.status === "success") {
    console.log(response.data);
  } else {
    console.log(response.message);
  }
}
```

---

# 41. Function Overloads

Function overloads allow a function to have multiple call signatures.

```typescript
function format(value: string): string;
function format(value: number): string;

function format(
  value: string | number
): string {
  if (typeof value === "string") {
    return value.toUpperCase();
  }

  return value.toFixed(2);
}

console.log(
  format("hello")
);

console.log(
  format(100)
);
```

---

# 42. Type Predicates

A type predicate tells TypeScript that a value is a specific type.

```typescript
interface User {
  name: string;
}

function isUser(
  value: unknown
): value is User {
  return (
    typeof value === "object" &&
    value !== null &&
    "name" in value &&
    typeof (value as { name: unknown }).name === "string"
  );
}

const value: unknown = {
  name: "Heng"
};

if (isUser(value)) {
  console.log(value.name);
}
```

The important part is:

```typescript
value is User
```

---

# 43. Declaration Files

Declaration files usually use:

```text
.d.ts
```

Example:

```typescript
// global.d.ts

declare const API_URL: string;
```

Then TypeScript knows:

```typescript
console.log(API_URL);
```

Declaration files are commonly used when TypeScript needs type information for JavaScript libraries or other existing code.

---

# 44. TypeScript with JavaScript

You can gradually migrate JavaScript projects to TypeScript.

Example JavaScript:

```javascript
function add(a, b) {
  return a + b;
}
```

TypeScript:

```typescript
function add(
  a: number,
  b: number
): number {
  return a + b;
}
```

A common migration approach:

```text
JavaScript Project
       ↓
Add TypeScript
       ↓
Rename files gradually
       ↓
Add types
       ↓
Enable strict checking
       ↓
Remove remaining JS
```

---

# 45. TypeScript with Node.js

Example project:

```text
my-api/
├── src/
│   └── index.ts
├── package.json
└── tsconfig.json
```

Install:

```bash
npm install -D typescript @types/node
```

Initialize:

```bash
npx tsc --init
```

## `src/index.ts`

```typescript
import http from "node:http";

const server = http.createServer(
  (_request, response) => {
    response.writeHead(200, {
      "Content-Type": "text/plain"
    });

    response.end(
      "Hello from TypeScript!"
    );
  }
);

server.listen(3000, () => {
  console.log(
    "Server running on port 3000"
  );
});
```

Compile:

```bash
npx tsc
```

Run:

```bash
node dist/index.js
```

---

# 46. TypeScript with Express

Install:

```bash
npm install express
```

Development type packages:

```bash
npm install -D @types/express
```

## `src/server.ts`

```typescript
import express, {
  Request,
  Response
} from "express";

const app = express();

app.use(express.json());

interface User {
  id: number;
  name: string;
}

const users: User[] = [
  {
    id: 1,
    name: "Heng"
  }
];

app.get(
  "/users",
  (
    _req: Request,
    res: Response
  ) => {
    res.json(users);
  }
);

app.get(
  "/users/:id",
  (
    req: Request,
    res: Response
  ) => {
    const id = Number(req.params.id);

    const user = users.find(
      user => user.id === id
    );

    if (!user) {
      res.status(404).json({
        message: "User not found"
      });

      return;
    }

    res.json(user);
  }
);

app.listen(3000, () => {
  console.log(
    "Server running on port 3000"
  );
});
```

---

# 47. TypeScript with React

TypeScript is commonly used with React.

Create a React project:

```bash
npm create vite@latest my-react-app -- --template react-ts
```

Example component:

```tsx
interface UserCardProps {
  name: string;
  age: number;
}

function UserCard({
  name,
  age
}: UserCardProps) {
  return (
    <div>
      <h2>{name}</h2>
      <p>Age: {age}</p>
    </div>
  );
}

export default UserCard;
```

Usage:

```tsx
import UserCard from "./UserCard";

function App() {
  return (
    <main>
      <UserCard
        name="Heng"
        age={20}
      />
    </main>
  );
}

export default App;
```

---

# 48. Async/Await

TypeScript works with Promises.

```typescript
interface User {
  id: number;
  name: string;
}

async function getUser(
  id: number
): Promise<User> {
  const response =
    await fetch(
      `https://api.example.com/users/${id}`
    );

  if (!response.ok) {
    throw new Error(
      "Failed to fetch user"
    );
  }

  const user =
    await response.json() as User;

  return user;
}
```

Usage:

```typescript
async function main(): Promise<void> {
  const user =
    await getUser(1);

  console.log(user.name);
}

main().catch(error => {
  console.error(error);
});
```

> For real applications, validate external API data at runtime instead of assuming that `as User` proves the server response is valid.

---

# 49. Error Handling

A common pattern:

```typescript
async function main(): Promise<void> {
  try {
    const response =
      await fetch(
        "https://api.example.com/users"
      );

    if (!response.ok) {
      throw new Error(
        `HTTP error: ${response.status}`
      );
    }

    const data =
      await response.json();

    console.log(data);
  } catch (error: unknown) {
    if (error instanceof Error) {
      console.error(
        error.message
      );
    } else {
      console.error(
        "Unknown error"
      );
    }
  }
}

main();
```

Using `unknown` for caught errors is safer than assuming every thrown value is an `Error`.

---

# 50. tsconfig.json

A common strict configuration:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "rootDir": "./src",
    "outDir": "./dist",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  },
  "include": ["src"]
}
```

For browser applications, the exact `module`, `moduleResolution`, and library settings may differ depending on the build tool.

---

# 51. Strict Mode

One of the most important TypeScript settings is:

```json
{
  "compilerOptions": {
    "strict": true
  }
}
```

Strict mode enables stronger type checking.

It helps detect problems such as:

```typescript
let name: string;

console.log(name);
```

Or:

```typescript
function greet(
  name: string
): string {
  return name;
}

// Error:
// greet(null);
```

## Recommended

For new projects:

```json
{
  "compilerOptions": {
    "strict": true
  }
}
```

---

# 52. Best Practices

## 1. Avoid `any`

Bad:

```typescript
function processData(
  data: any
): any {
  return data;
}
```

Better:

```typescript
function processData<T>(
  data: T
): T {
  return data;
}
```

---

## 2. Prefer `unknown` for unknown data

Bad:

```typescript
const data: any = getData();
```

Better:

```typescript
const data: unknown = getData();
```

Then narrow it:

```typescript
if (
  typeof data === "string"
) {
  console.log(
    data.toUpperCase()
  );
}
```

---

## 3. Use meaningful names

Bad:

```typescript
const x: number = 100;
```

Better:

```typescript
const productPrice: number = 100;
```

---

## 4. Use interfaces/types consistently

Instead of repeating:

```typescript
const user: {
  id: number;
  name: string;
} = {
  id: 1,
  name: "Heng"
};
```

Use:

```typescript
interface User {
  id: number;
  name: string;
}

const user: User = {
  id: 1,
  name: "Heng"
};
```

---

## 5. Let TypeScript infer obvious types

Instead of:

```typescript
const name: string = "Heng";
const age: number = 20;
const active: boolean = true;
```

You can write:

```typescript
const name = "Heng";
const age = 20;
const active = true;
```

TypeScript already knows their types.

Explicit annotations are useful when they improve clarity, define APIs, or prevent unwanted inference.

---

# 53. Common Mistakes

## Mistake 1 — Using `any` everywhere

```typescript
const user: any = {};
```

### Problem

You lose much of TypeScript's safety.

### Better

```typescript
interface User {
  id: number;
  name: string;
}

const user: User = {
  id: 1,
  name: "Heng"
};
```

---

## Mistake 2 — Confusing `unknown` and `any`

`any`:

```typescript
let value: any = "hello";

value.toUpperCase();
value.foo.bar();
```

TypeScript allows unsafe operations.

`unknown`:

```typescript
let value: unknown = "hello";

if (typeof value === "string") {
  value.toUpperCase();
}
```

Much safer.

---

## Mistake 3 — Thinking TypeScript validates runtime data

This does not validate data:

```typescript
const user =
  data as User;
```

It only tells the compiler how you want to treat `data`.

For untrusted external data, use runtime validation.

---

## Mistake 4 — Using non-null assertion carelessly

```typescript
const element =
  document.getElementById("app")!;
```

The `!` tells TypeScript:

> "Trust me, this isn't null."

If that assumption is false, runtime code can fail.

Safer:

```typescript
const element =
  document.getElementById("app");

if (element) {
  element.textContent =
    "Hello";
}
```

---

# 54. Advanced Project Example

Let's build a small type-safe User API structure.

## Project Structure

```text
typescript-api/
│
├── src/
│   ├── types/
│   │   └── user.ts
│   │
│   ├── services/
│   │   └── userService.ts
│   │
│   ├── controllers/
│   │   └── userController.ts
│   │
│   └── index.ts
│
├── package.json
└── tsconfig.json
```

---

## `src/types/user.ts`

```typescript
export interface User {
  id: number;
  name: string;
  email: string;
}

export interface CreateUserInput {
  name: string;
  email: string;
}

export interface UpdateUserInput {
  name?: string;
  email?: string;
}
```

---

## `src/services/userService.ts`

```typescript
import {
  User,
  CreateUserInput,
  UpdateUserInput
} from "../types/user";

export class UserService {
  private users: User[] = [];

  private nextId = 1;

  create(
    input: CreateUserInput
  ): User {
    const user: User = {
      id: this.nextId++,
      name: input.name,
      email: input.email
    };

    this.users.push(user);

    return user;
  }

  findAll(): User[] {
    return this.users;
  }

  findById(
    id: number
  ): User | undefined {
    return this.users.find(
      user => user.id === id
    );
  }

  update(
    id: number,
    input: UpdateUserInput
  ): User | undefined {
    const user =
      this.findById(id);

    if (!user) {
      return undefined;
    }

    if (input.name !== undefined) {
      user.name = input.name;
    }

    if (input.email !== undefined) {
      user.email = input.email;
    }

    return user;
  }

  delete(
    id: number
  ): boolean {
    const index =
      this.users.findIndex(
        user => user.id === id
      );

    if (index === -1) {
      return false;
    }

    this.users.splice(index, 1);

    return true;
  }
}
```

---

## `src/index.ts`

```typescript
import { UserService } from "./services/userService";

const userService =
  new UserService();

const user =
  userService.create({
    name: "Heng",
    email: "heng@example.com"
  });

console.log("Created:");
console.log(user);

console.log("All users:");
console.log(
  userService.findAll()
);

userService.update(
  user.id,
  {
    name: "Heng Updated"
  }
);

console.log("Updated:");
console.log(
  userService.findById(user.id)
);

userService.delete(
  user.id
);

console.log("After delete:");
console.log(
  userService.findAll()
);
```

---

# 55. Learning Roadmap

## 🟢 Beginner

Learn these first:

```text
1. What is TypeScript?
2. Installation
3. Variables
4. Primitive types
5. Arrays
6. Objects
7. Functions
8. Interfaces
9. Type aliases
10. Union types
11. Optional properties
12. Type inference
```

Example:

```typescript
interface User {
  id: number;
  name: string;
}

function printUser(
  user: User
): void {
  console.log(
    `${user.id}: ${user.name}`
  );
}

printUser({
  id: 1,
  name: "Heng"
});
```

---

# 🟡 Intermediate

Next learn:

```text
1. Generics
2. Classes
3. Inheritance
4. Access modifiers
5. Abstract classes
6. Modules
7. Enums
8. Type narrowing
9. Type predicates
10. Utility types
11. Async/Await
12. Error handling
13. API integration
```

Example:

```typescript
interface ApiResponse<T> {
  success: boolean;
  data: T;
}

interface Product {
  id: number;
  name: string;
  price: number;
}

const response: ApiResponse<Product[]> = {
  success: true,
  data: [
    {
      id: 1,
      name: "Laptop",
      price: 1000
    }
  ]
};

console.log(
  response.data[0].name
);
```

---

# 🔴 Advanced

Learn:

```text
1. keyof
2. typeof
3. Indexed access types
4. Conditional types
5. Mapped types
6. Template literal types
7. Discriminated unions
8. Function overloads
9. Type predicates
10. Declaration files
11. Generic constraints
12. Advanced utility types
13. Type-safe API architecture
14. Runtime validation
15. TypeScript compiler configuration
```

---

# 🧠 TypeScript Mental Model

A useful way to understand TypeScript:

```text
                    TypeScript
                        │
        ┌───────────────┼───────────────┐
        │               │               │
      Types          Tooling        Compiler
        │               │               │
   ┌────┼────┐      IDE Support      JavaScript
   │    │    │
 string number object
        │
   ┌────┼─────────┐
   │    │         │
interface type   generic
```

---

# 🛠 Recommended Project Structure

For a larger TypeScript application:

```text
src/
│
├── config/
│   └── config.ts
│
├── controllers/
│   └── userController.ts
│
├── services/
│   └── userService.ts
│
├── repositories/
│   └── userRepository.ts
│
├── models/
│   └── user.ts
│
├── types/
│   └── user.ts
│
├── utils/
│   └── helper.ts
│
├── routes/
│   └── userRoutes.ts
│
└── index.ts
```

This separation makes large applications easier to maintain.

---

# 🇰🇭 Important Khmer Summary

## TypeScript គឺជាអ្វី?

TypeScript គឺជា Superset របស់ JavaScript ដែលបន្ថែម Type System ទៅលើ JavaScript។

```text
TypeScript
     ↓
Compile
     ↓
JavaScript
     ↓
Browser / Node.js
```

## Type សំខាន់ៗ

```typescript
string
number
boolean
null
undefined
bigint
symbol
object
unknown
any
never
void
```

## Concept ដែលត្រូវចេះ

```text
Variable
     ↓
Primitive Types
     ↓
Array
     ↓
Object
     ↓
Interface / Type
     ↓
Function
     ↓
Union
     ↓
Generic
     ↓
Class
     ↓
Module
     ↓
Utility Types
     ↓
Advanced Types
```

---

# 💡 TypeScript Cheat Sheet

## Variables

```typescript
let name: string = "Heng";
let age: number = 20;
let active: boolean = true;
```

## Array

```typescript
const names: string[] = [
  "Heng",
  "Dara"
];
```

## Object

```typescript
interface User {
  id: number;
  name: string;
}
```

## Function

```typescript
function add(
  a: number,
  b: number
): number {
  return a + b;
}
```

## Union

```typescript
let id: string | number;
```

## Generic

```typescript
function identity<T>(
  value: T
): T {
  return value;
}
```

## Optional

```typescript
interface User {
  name: string;
  email?: string;
}
```

## Readonly

```typescript
interface User {
  readonly id: number;
}
```

## keyof

```typescript
type UserKey = keyof User;
```

## typeof

```typescript
const user = {
  id: 1,
  name: "Heng"
};

type User = typeof user;
```

## Partial

```typescript
type UpdateUser =
  Partial<User>;
```

## Pick

```typescript
type UserPreview =
  Pick<User, "id" | "name">;
```

## Omit

```typescript
type PublicUser =
  Omit<User, "password">;
```

## Record

```typescript
type Users =
  Record<string, User>;
```

---

# 🚀 Final TypeScript Checklist

Before saying you know TypeScript, make sure you understand:

* [ ] Variables
* [ ] Type inference
* [ ] Primitive types
* [ ] Arrays
* [ ] Tuples
* [ ] Objects
* [ ] Interfaces
* [ ] Type aliases
* [ ] Union types
* [ ] Literal types
* [ ] Functions
* [ ] Optional parameters
* [ ] Default parameters
* [ ] Rest parameters
* [ ] Enums
* [ ] `any`
* [ ] `unknown`
* [ ] `never`
* [ ] `void`
* [ ] Type assertions
* [ ] Type narrowing
* [ ] Generics
* [ ] Generic constraints
* [ ] Generic interfaces
* [ ] Generic classes
* [ ] Classes
* [ ] Access modifiers
* [ ] Inheritance
* [ ] Abstract classes
* [ ] Getters/setters
* [ ] Static members
* [ ] Modules
* [ ] Utility types
* [ ] `keyof`
* [ ] `typeof`
* [ ] Indexed access types
* [ ] Conditional types
* [ ] Mapped types
* [ ] Template literal types
* [ ] Discriminated unions
* [ ] Function overloads
* [ ] Type predicates
* [ ] Declaration files
* [ ] Async/Await
* [ ] Error handling
* [ ] `tsconfig.json`
* [ ] Strict mode
* [ ] Node.js + TypeScript
* [ ] Express + TypeScript
* [ ] React + TypeScript
* [ ] Type-safe API architecture
* [ ] Runtime validation

---

# 🎯 Recommended Learning Order

```text
BEGINNER
   │
   ├── JavaScript fundamentals
   │
   ├── TypeScript basics
   │
   ├── Primitive types
   │
   ├── Arrays / Objects
   │
   ├── Functions
   │
   └── Interface / Type
   │
   ▼
INTERMEDIATE
   │
   ├── Union / Intersection
   ├── Generics
   ├── Classes
   ├── Modules
   ├── Type Narrowing
   ├── Utility Types
   └── Async/Await
   │
   ▼
ADVANCED
   │
   ├── keyof
   ├── typeof
   ├── Conditional Types
   ├── Mapped Types
   ├── Template Literal Types
   ├── Discriminated Unions
   ├── Type Predicates
   └── Advanced Generics
   │
   ▼
PROFESSIONAL
   │
   ├── Node.js
   ├── Express
   ├── React
   ├── API Architecture
   ├── Runtime Validation
   ├── Testing
   ├── Database Types
   └── Large-scale Project Architecture
```

---

# ⭐ Final Advice

TypeScript is not just about adding types like:

```typescript
const name: string = "Heng";
```

The real power comes from designing **safe and reusable types**:

```typescript
interface ApiResponse<T> {
  success: boolean;
  data: T;
}

type UserResponse =
  ApiResponse<User>;

type UserListResponse =
  ApiResponse<User[]>;
```

Then combine these concepts:

```text
TypeScript
   +
JavaScript
   +
Generics
   +
Interfaces
   +
Type Narrowing
   +
Utility Types
   +
API Design
   +
Runtime Validation
   +
Clean Architecture
   =
Professional TypeScript Development
```

> **English:** Learn the basic type system first, then generics and narrowing, and finally advanced type manipulation.
>
> **ខ្មែរ:** រៀន Type មូលដ្ឋានជាមុន បន្ទាប់មក Generics និង Type Narrowing ហើយចុងក្រោយរៀន Advanced Types។ កុំចាប់ផ្តើមពី Advanced Types មុនពេលយល់ពី JavaScript និង TypeScript fundamentals។
