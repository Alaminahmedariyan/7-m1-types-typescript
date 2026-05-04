# 📘 TypeScript এক্সপার্ট গাইড – সম্পূর্ণ বিস্তারিত

> **লক্ষ্য:** এই একটি ফাইল পড়লে TypeScript-এর Beginner থেকে Expert পর্যন্ত সব কিছু বুঝতে পারবেন।  
> **ফরম্যাট:** প্রতিটি টপিকে — বাংলা ব্যাখ্যা → কোড উদাহরণ → কেন ব্যবহার করবেন → সাধারণ ভুল

---

## 📚 সূচিপত্র

1. [Conditional Types](#1-conditional-types)
2. [Mapped Types](#2-mapped-types)
3. [Template Literal Types](#3-template-literal-types)
4. [Recursive Types](#4-recursive-types)
5. [Variadic Tuple Types](#5-variadic-tuple-types)
6. [Intrinsic String Manipulation Types](#6-intrinsic-string-manipulation-types)
7. [Type System Deep Dive](#7-type-system-deep-dive)
8. [Generics Mastery](#8-generics-mastery)
9. [Decorators (Stage 3)](#9-decorators-stage-3)
10. [Module & Declaration Merging](#10-module--declaration-merging)
11. [Utility Types (Built-in + Custom)](#11-utility-types-built-in--custom)
12. [Compiler API & AST Manipulation](#12-compiler-api--ast-manipulation)
13. [Configuration & Project References](#13-configuration--project-references)
14. [Performance & Scaling](#14-performance--scaling)
15. [Advanced Design Patterns](#15-advanced-design-patterns)
16. [Meta-Programming](#16-meta-programming)
17. [Runtime & Compilation](#17-runtime--compilation)
18. [Testing & Tooling](#18-testing--tooling)
19. [Advanced Interop with JavaScript](#19-advanced-interop-with-javascript)
20. [Latest Features (TS 5.x)](#20-latest-features-ts-5x)
21. [Missing Topics (নতুন যোগ করা)](#21-missing-topics)

---

## 1. Conditional Types

### 📖 বাংলা ব্যাখ্যা

Conditional Types হলো TypeScript-এর **টাইপ লেভেলের `if-else`**। মানে আপনি যেভাবে প্রোগ্রামে শর্ত দিয়ে কিছু করেন, ঠিক সেভাবে টাইপ লেভেলেও শর্ত দিয়ে টাইপ নির্ধারণ করতে পারবেন।

**সিনট্যাক্স:** `T extends U ? X : Y`  
→ যদি `T` টাইপ `U` এর মধ্যে পড়ে, তাহলে টাইপ হবে `X`, নাহলে `Y`।

### `infer` কীওয়ার্ড

`infer` দিয়ে conditional type-এর ভেতর থেকে কোনো টাইপ **বের করে নেওয়া** যায়। যেন বলছেন — "এই জায়গায় যা টাইপ আছে, সেটা `R` নামে ধরে নাও।"

### Distributive Conditional Types

যখন generic parameter-এ Union টাইপ দেওয়া হয়, TypeScript স্বয়ংক্রিয়ভাবে Union-এর **প্রতিটি সদস্যের জন্য আলাদাভাবে** conditional type evaluate করে।

```typescript
// ─── Basic Conditional Type ───────────────────────────────────────────────────
type IsString<T> = T extends string ? "yes" : "no";

type A = IsString<"hello">;   // "yes"
type B = IsString<42>;        // "no"
type C = IsString<string>;    // "yes"

// ─── infer দিয়ে ফাংশনের রিটার্ন টাইপ বের করা ─────────────────────────────────
type ReturnTypeOf<T> = T extends (...args: any[]) => infer R ? R : never;

function greet(name: string): string { return `Hello, ${name}`; }
function add(a: number, b: number): number { return a + b; }

type GreetReturn = ReturnTypeOf<typeof greet>; // string
type AddReturn   = ReturnTypeOf<typeof add>;   // number
type NotAFunc    = ReturnTypeOf<boolean>;       // never

// ─── infer দিয়ে Promise-এর ভেতরের টাইপ বের করা ──────────────────────────────
type UnwrapPromise<T> = T extends Promise<infer Inner> ? Inner : T;

type A2 = UnwrapPromise<Promise<string>>;   // string
type B2 = UnwrapPromise<Promise<number[]>>; // number[]
type C2 = UnwrapPromise<boolean>;           // boolean (Promise না হলে নিজেই)

// ─── infer দিয়ে Array-এর Element টাইপ বের করা ───────────────────────────────
type ElementOf<T> = T extends (infer E)[] ? E : never;

type E1 = ElementOf<string[]>;  // string
type E2 = ElementOf<number[]>;  // number

// ─── Distributive Conditional Types ──────────────────────────────────────────
// Union-এর প্রতিটি member-এ আলাদাভাবে apply হয়
type ToArray<T> = T extends any ? T[] : never;

type Res = ToArray<string | number>; 
// string[] | number[]   (NOT (string | number)[])

// Distributive behavior বন্ধ করতে tuple এ wrap করুন:
type ToArrayNonDist<T> = [T] extends [any] ? T[] : never;
type Res2 = ToArrayNonDist<string | number>; // (string | number)[]

// ─── Nested Conditional Types ─────────────────────────────────────────────────
type TypeName<T> =
  T extends string  ? "string"  :
  T extends number  ? "number"  :
  T extends boolean ? "boolean" :
  T extends null    ? "null"    :
  T extends undefined ? "undefined" :
  "object";

type T1 = TypeName<"hello">;    // "string"
type T2 = TypeName<42>;         // "number"
type T3 = TypeName<true>;       // "boolean"
type T4 = TypeName<{a: 1}>;     // "object"
```

**⚠️ সাধারণ ভুল:**
- `infer` শুধুমাত্র conditional type-এর `extends` অংশে ব্যবহার করা যায়, অন্য জায়গায় নয়।
- Distributive behavior চাইলে generic parameter bare রাখুন, না চাইলে `[T]` দিয়ে wrap করুন।

---

## 2. Mapped Types

### 📖 বাংলা ব্যাখ্যা

Mapped Type হলো একটি টাইপের **সব property-তে লুপ করে** নতুন টাইপ তৈরির উপায়। যেমন JavaScript-এ `Array.map()` দিয়ে array-এর প্রতিটি element transform করেন, ঠিক তেমনি Mapped Type দিয়ে Object type-এর প্রতিটি property transform করতে পারবেন।

**`as` clause:** TS 4.1+ এ `as` দিয়ে key-ও rename করা যায়।

```typescript
// ─── Basic Mapped Type ────────────────────────────────────────────────────────
type Optional<T> = {
  [Property in keyof T]?: T[Property];  // সব property optional করে দাও
};

interface User {
  name: string;
  age: number;
  email: string;
}

type PartialUser = Optional<User>;
// { name?: string; age?: number; email?: string; }

// ─── Modifier যোগ/বাদ দেওয়া ──────────────────────────────────────────────────
// + যোগ করতে, - বাদ দিতে
type AllRequired<T>   = { [P in keyof T]-?: T[P] };   // optional বাদ দাও
type AllReadonly<T>   = { +readonly [P in keyof T]: T[P] }; // readonly যোগ
type AllMutable<T>    = { -readonly [P in keyof T]: T[P] }; // readonly বাদ দাও

// ─── Key Remapping with `as` ──────────────────────────────────────────────────
// প্রতিটি property-র জন্য getter method তৈরি
type Getters<T> = {
  [P in keyof T as `get${Capitalize<string & P>}`]: () => T[P]
};

interface Person { name: string; age: number; }

type PersonGetters = Getters<Person>;
// { getName: () => string; getAge: () => number; }

// ─── Key ফিল্টার করা (null দিয়ে exclude) ────────────────────────────────────
// শুধু string value-এর property রাখো
type OnlyStringProps<T> = {
  [P in keyof T as T[P] extends string ? P : never]: T[P]
};

interface Mixed { name: string; age: number; active: boolean; role: string; }
type StringOnly = OnlyStringProps<Mixed>;
// { name: string; role: string; }

// ─── Mapped Type + Conditional Type একসাথে ──────────────────────────────────
type Nullable<T> = {
  [P in keyof T]: T[P] | null;
};

type NullableUser = Nullable<User>;
// { name: string | null; age: number | null; email: string | null; }

// ─── Event Handler তৈরি ──────────────────────────────────────────────────────
type EventHandlers<T> = {
  [P in keyof T as `on${Capitalize<string & P>}Change`]: (value: T[P]) => void;
};

type FormHandlers = EventHandlers<User>;
// { onNameChange: (value: string) => void; onAgeChange: (value: number) => void; ... }
```

**⚠️ সাধারণ ভুল:**
- `keyof T` শুধু `string | number | symbol` দেয়। `as` clause এ `string & P` ব্যবহার করুন `Capitalize` ইত্যাদির জন্য।

---

## 3. Template Literal Types

### 📖 বাংলা ব্যাখ্যা

Template Literal Types হলো JavaScript-এর template string `` `Hello ${name}` `` এর মতো, কিন্তু এটা **টাইপ লেভেলে** কাজ করে। এর মাধ্যমে string টাইপগুলোকে combine করে নতুন টাইপ তৈরি করা যায়, এবং `infer` দিয়ে string-এর ভেতর থেকে অংশ বের করা যায়।

```typescript
// ─── Basic Template Literal Type ─────────────────────────────────────────────
type Greeting = `Hello, ${string}!`;

// ─── Union দিয়ে অনেক combination তৈরি ───────────────────────────────────────
type Direction = "top" | "right" | "bottom" | "left";
type CSSProperty = `margin-${Direction}` | `padding-${Direction}`;
// "margin-top" | "margin-right" | ... | "padding-bottom" | "padding-left"

// ─── Event Name টাইপ ─────────────────────────────────────────────────────────
type EventName<T extends string> = `on${Capitalize<T>}`;

type ClickEvent = EventName<"click">;   // "onClick"
type ChangeEvent = EventName<"change">; // "onChange"

// ─── Pattern Matching (infer দিয়ে string parse করা) ─────────────────────────
// URL path থেকে segment বের করা
type ExtractPath<T extends string> = 
  T extends `/api/${infer Route}` ? Route : never;

type R1 = ExtractPath<"/api/users">;          // "users"
type R2 = ExtractPath<"/api/posts/comments">; // "posts/comments"
type R3 = ExtractPath<"/other">;              // never

// ─── HTTP Method + Route combination ─────────────────────────────────────────
type HttpMethod = "GET" | "POST" | "PUT" | "DELETE";
type ApiRoute = "/users" | "/posts" | "/comments";
type Endpoint = `${HttpMethod} ${ApiRoute}`;
// "GET /users" | "GET /posts" | "POST /users" | ...

// ─── String Split টাইপ (recursive) ──────────────────────────────────────────
type Split<S extends string, D extends string> = 
  S extends `${infer Head}${D}${infer Tail}` 
    ? [Head, ...Split<Tail, D>] 
    : [S];

type Parts = Split<"a.b.c", ".">; // ["a", "b", "c"]

// ─── Object Path টাইপ (nested key access) ───────────────────────────────────
type NestedPaths<T, Prefix extends string = ""> = {
  [K in keyof T & string]: T[K] extends object
    ? NestedPaths<T[K], `${Prefix}${K}.`>
    : `${Prefix}${K}`;
}[keyof T & string];

interface Config {
  db: { host: string; port: number };
  server: { port: number };
}
type ConfigPaths = NestedPaths<Config>;
// "db.host" | "db.port" | "server.port"
```

**⚠️ সাধারণ ভুল:**
- Template Literal Types শুধু `string`, `number`, `boolean`, `null`, `undefined` এবং এদের union দিয়ে কাজ করে। Object টাইপ সরাসরি দেওয়া যায় না।

---

## 4. Recursive Types

### 📖 বাংলা ব্যাখ্যা

Recursive Type হলো এমন একটি টাইপ যেটা **নিজের সংজ্ঞায় নিজেকে ব্যবহার করে**। Tree structure, nested JSON, linked list — এই ধরনের ডেটা স্ট্রাকচার represent করতে Recursive Types ব্যবহার করতহয়।

```typescript
// ─── JSON টাইপ (Classic Example) ────────────────────────────────────────────
type JSONValue = 
  | string 
  | number 
  | boolean 
  | null 
  | JSONObject 
  | JSONArray;

interface JSONObject { 
  [key: string]: JSONValue; 
}

interface JSONArray extends Array<JSONValue> {}

// ব্যবহার:
const data: JSONValue = {
  name: "John",
  age: 30,
  hobbies: ["coding", "reading"],
  address: { city: "Dhaka", zip: null }
};

// ─── Tree Structure ───────────────────────────────────────────────────────────
type TreeNode<T> = {
  value: T;
  children?: TreeNode<T>[];
};

const fileSystem: TreeNode<string> = {
  value: "root",
  children: [
    {
      value: "src",
      children: [
        { value: "index.ts" },
        { value: "utils.ts" }
      ]
    },
    { value: "package.json" }
  ]
};

// ─── Linked List ──────────────────────────────────────────────────────────────
type LinkedList<T> = {
  head: T;
  tail: LinkedList<T> | null;
};

const list: LinkedList<number> = {
  head: 1,
  tail: {
    head: 2,
    tail: {
      head: 3,
      tail: null
    }
  }
};

// ─── Deep Partial (নেস্টেড অবজেক্টেও optional) ───────────────────────────────
type DeepPartial<T> = T extends object
  ? { [P in keyof T]?: DeepPartial<T[P]> }
  : T;

interface Settings {
  theme: { color: string; fontSize: number };
  notifications: { email: boolean; sms: boolean };
}

type PartialSettings = DeepPartial<Settings>;
// সব level-এ optional, nested-ও!

// ─── Flatten Type ────────────────────────────────────────────────────────────
// Nested array কে flat করার টাইপ
type Flatten<T> = T extends Array<infer Item> ? Flatten<Item> : T;

type F1 = Flatten<number[][]>;       // number
type F2 = Flatten<string[][][]>;     // string
type F3 = Flatten<boolean>;          // boolean
```

**⚠️ সাধারণ ভুল:**
- অনেক বেশি nested recursive type TypeScript-এর depth limit অতিক্রম করতে পারে। `Type instantiation is excessively deep` error দেখলে বুঝবেন।

---

## 5. Variadic Tuple Types

### 📖 বাংলা ব্যাখ্যা

Variadic Tuple Types (TS 4.0+) দিয়ে Tuple-এর ভেতরে `...spread` ব্যবহার করে **dynamic length-এর tuple** তৈরি করা যায়। এটা function composition, pipeline, currying ইত্যাদিতে খুব কাজে লাগে।

```typescript
// ─── Basic Tuple Spread ──────────────────────────────────────────────────────
type Concat<A extends any[], B extends any[]> = [...A, ...B];

type R1 = Concat<[1, 2], [3, 4]>;        // [1, 2, 3, 4]
type R2 = Concat<[string], [number, boolean]>; // [string, number, boolean]

// ─── Prepend & Append ────────────────────────────────────────────────────────
type Prepend<T, Arr extends any[]> = [T, ...Arr];
type Append<Arr extends any[], T>  = [...Arr, T];

type P = Prepend<0, [1, 2, 3]>; // [0, 1, 2, 3]
type A = Append<[1, 2, 3], 4>;  // [1, 2, 3, 4]

// ─── Function Parameter Manipulation ────────────────────────────────────────
// একাধিক function-এর parameter type একসাথে
function merge<T extends any[], U extends any[]>(
  a: T, 
  b: U
): [...T, ...U] {
  return [...a, ...b];
}

const merged = merge([1, "hello"], [true, 42]);
// type: [number, string, boolean, number]

// ─── Curry Helper ────────────────────────────────────────────────────────────
type Tail<T extends any[]> = T extends [any, ...infer Rest] ? Rest : never;
type Head<T extends any[]> = T extends [infer H, ...any[]] ? H : never;

type H = Head<[string, number, boolean]>; // string
type T = Tail<[string, number, boolean]>; // [number, boolean]

// ─── Pipeline Type ───────────────────────────────────────────────────────────
// প্রতিটি function আগেরটার output নেয়
type Pipeline<T extends any[]> = 
  T extends [infer F] 
    ? F
    : T extends [infer F, infer S, ...infer Rest]
      ? Pipeline<[S, ...Rest]>
      : never;

// ─── Zip (দুটো Tuple একসাথে) ────────────────────────────────────────────────
type Zip<A extends any[], B extends any[]> = 
  A extends [infer AHead, ...infer ATail]
    ? B extends [infer BHead, ...infer BTail]
      ? [[AHead, BHead], ...Zip<ATail, BTail>]
      : []
    : [];

type Z = Zip<[1, 2, 3], ["a", "b", "c"]>;
// [[1, "a"], [2, "b"], [3, "c"]]
```

---

## 6. Intrinsic String Manipulation Types

### 📖 বাংলা ব্যাখ্যা

TypeScript built-in কিছু utility type দেয় string-এর case পরিবর্তনের জন্য। এগুলো সরাসরি TypeScript কম্পাইলারে built-in, তাই `lib.d.ts`-এ নেই।

```typescript
// ─── চারটি Built-in String Utility ──────────────────────────────────────────
type U = Uppercase<"hello">;      // "HELLO"
type L = Lowercase<"WORLD">;      // "world"
type C = Capitalize<"typeScript">; // "TypeScript"
type Unc = Uncapitalize<"React">; // "react"

// ─── Template Literal এর সাথে ───────────────────────────────────────────────
type PropEventSource<T> = {
  on<K extends string & keyof T>(
    event: `${K}Changed`,
    callback: (newValue: T[K]) => void
  ): void;
};

interface Circle { radius: number; color: string; }

declare function makeWatchedObject<T>(obj: T): T & PropEventSource<T>;

const circle = makeWatchedObject({ radius: 10, color: "red" });
circle.on("radiusChanged", (val) => console.log(val)); // val: number
circle.on("colorChanged",  (val) => console.log(val)); // val: string

// ─── CSS Class Name generator ────────────────────────────────────────────────
type BEM<
  Block extends string,
  Element extends string,
  Modifier extends string
> = `${Block}__${Element}--${Modifier}`;

type CardClass = BEM<"card", "title", "large">;
// "card__title--large"
```

---

## 7. Type System Deep Dive

### 7.1 Type Inference in Generic Functions

### 📖 বাংলা ব্যাখ্যা

TypeScript অনেক সময় নিজেই টাইপ বের করতে পারে — এটাকে **Type Inference** বলে। Generic function call করার সময় argument দেখে TypeScript নিজেই `T` কী হবে বের করে নেয়।

```typescript
// ─── Basic Inference ─────────────────────────────────────────────────────────
function identity<T>(arg: T): T { return arg; }

const a = identity(42);        // T = number (নিজে বুঝে নিয়েছে)
const b = identity("hello");   // T = string
const c = identity([1, 2, 3]); // T = number[]

// ─── Return Type Inference ────────────────────────────────────────────────────
function pair<A, B>(first: A, second: B): [A, B] {
  return [first, second];
}

const p = pair("name", 42); // [string, number]

// ─── Contextual Typing ────────────────────────────────────────────────────────
// TypeScript context দেখে টাইপ বোঝে
const numbers = [1, 2, 3];
numbers.forEach(n => {
  console.log(n.toFixed()); // n: number (context থেকে বুঝেছে)
});

// ─── Inference এ Control ─────────────────────────────────────────────────────
// const assertion দিয়ে literal type force করা
function getConfig<T extends readonly string[]>(options: T): T {
  return options;
}

const config = getConfig(["dev", "prod"] as const);
// type: readonly ["dev", "prod"]   (string[] নয়!)
```

### 7.2 Type Guards & Custom Type Predicates

### 📖 বাংলা ব্যাখ্যা

Type Guard হলো একটি check যেটা করার পর TypeScript বুঝতে পারে এই ব্লকের মধ্যে variable-টার টাইপ কী। `value is string` মানে "এই function true return করলে বুঝবে value একটি string।"

```typescript
// ─── Built-in Type Guards ─────────────────────────────────────────────────────
function process(val: string | number) {
  if (typeof val === "string") {
    console.log(val.toUpperCase()); // এখানে val: string
  } else {
    console.log(val.toFixed());     // এখানে val: number
  }
}

// ─── instanceof Guard ────────────────────────────────────────────────────────
class Dog { bark() { return "woof"; } }
class Cat { meow() { return "meow"; } }

function makeSound(animal: Dog | Cat) {
  if (animal instanceof Dog) {
    animal.bark(); // animal: Dog
  } else {
    animal.meow(); // animal: Cat
  }
}

// ─── Custom Type Predicate (is) ───────────────────────────────────────────────
// নিজের শর্ত দিয়ে টাইপ guard তৈরি
interface Fish { swim(): void; }
interface Bird { fly(): void; }

function isFish(pet: Fish | Bird): pet is Fish {
  return (pet as Fish).swim !== undefined;
}

function move(pet: Fish | Bird) {
  if (isFish(pet)) {
    pet.swim(); // pet: Fish
  } else {
    pet.fly();  // pet: Bird
  }
}

// ─── in operator guard ───────────────────────────────────────────────────────
interface Admin { role: "admin"; permissions: string[]; }
interface User2  { role: "user";  name: string; }

function handleUser(user: Admin | User2) {
  if ("permissions" in user) {
    console.log(user.permissions); // user: Admin
  } else {
    console.log(user.name); // user: User2
  }
}

// ─── Discriminated Union (সবচেয়ে কার্যকর pattern) ──────────────────────────
type Shape =
  | { kind: "circle"; radius: number }
  | { kind: "square"; side: number }
  | { kind: "rectangle"; width: number; height: number };

function area(shape: Shape): number {
  switch (shape.kind) {
    case "circle":    return Math.PI * shape.radius ** 2;
    case "square":    return shape.side ** 2;
    case "rectangle": return shape.width * shape.height;
  }
}
```

### 7.3 Assertion Functions

### 📖 বাংলা ব্যাখ্যা

`asserts val is Type` দিয়ে এমন function লেখা যায় যেটা call করার পর TypeScript ধরে নেয় variable-টা সেই টাইপের। যদি শর্ত পূরণ না হয়, function একটি error throw করে।

```typescript
// ─── Basic Assertion Function ─────────────────────────────────────────────────
function assertIsString(val: unknown): asserts val is string {
  if (typeof val !== "string") {
    throw new TypeError(`Expected string, got ${typeof val}`);
  }
}

let value: unknown = "hello";
assertIsString(value);
console.log(value.toUpperCase()); // value: string (এখন নিরাপদ)

// ─── assert দিয়ে Non-null check ───────────────────────────────────────────────
function assertDefined<T>(val: T | null | undefined): asserts val is T {
  if (val == null) {
    throw new Error("Value must be defined");
  }
}

const user: User | null = getUser();
assertDefined(user);
console.log(user.name); // user: User (null check হয়ে গেছে)

// ─── Generic Assertion ────────────────────────────────────────────────────────
function assertInstanceOf<T>(
  val: unknown, 
  constructor: new (...args: any[]) => T
): asserts val is T {
  if (!(val instanceof constructor)) {
    throw new TypeError(`Expected instance of ${constructor.name}`);
  }
}

assertInstanceOf(someValue, Date);
someValue.getFullYear(); // someValue: Date
```

### 7.4 `never` Type & Exhaustive Checking

### 📖 বাংলা ব্যাখ্যা

`never` হলো "এই জায়গায় কখনো পৌঁছানো উচিত নয়" — এটা TypeScript-এর **bottom type**। Exhaustive check-এ ব্যবহার করলে নতুন case যোগ করলে compile error দেয়, যা অনেক bug prevent করে।

```typescript
// ─── Exhaustive Switch ────────────────────────────────────────────────────────
type Color = "red" | "green" | "blue";

function getHex(color: Color): string {
  switch (color) {
    case "red":   return "#FF0000";
    case "green": return "#00FF00";
    case "blue":  return "#0000FF";
    default:
      // যদি নতুন color "yellow" যোগ করা হয় এবং case না দেওয়া হয়,
      // TypeScript এখানে error দেবে!
      const _exhaustiveCheck: never = color;
      throw new Error(`Unhandled color: ${_exhaustiveCheck}`);
  }
}

// ─── never দিয়ে Impossible State ──────────────────────────────────────────────
type StringOrNumber = string | number;

function impossibleType(val: StringOrNumber): string {
  if (typeof val === "string") return val;
  if (typeof val === "number") return val.toString();
  // এখানে val-এর টাইপ never, কারণ সব case cover হয়ে গেছে
  return val; // TypeScript error দেবে না, কারণ never সব type-এ assignable
}

// ─── never Filter করতে ───────────────────────────────────────────────────────
type FilterNever<T> = T extends never ? never : T;
type NonNeverValues<T> = { [K in keyof T]: T[K] extends never ? never : K }[keyof T];
```

### 7.5 `unknown` vs `any` vs `object`

```typescript
// ─── any: টাইপ চেক সম্পূর্ণ বন্ধ (এড়িয়ে চলুন) ──────────────────────────────
let dangerousAny: any = "hello";
dangerousAny.nonExistentMethod(); // TypeScript চুপ থাকে (runtime error!)
dangerousAny = 42;                 // যেকোনো টাইপ assign করা যায়

// ─── unknown: নিরাপদ any (ব্যবহারের আগে check করতে হবে) ─────────────────────
let safeUnknown: unknown = "hello";
// safeUnknown.toUpperCase(); // Error! আগে type check করতে হবে

if (typeof safeUnknown === "string") {
  safeUnknown.toUpperCase(); // এখন নিরাপদ
}

// unknown থেকে specific type-এ convert:
function parseJSON(json: string): unknown {
  return JSON.parse(json); // return unknown, কারণ আসলে জানি না কী আসবে
}

// ─── object: non-primitive (null বাদে) ───────────────────────────────────────
let obj: object = {};
obj = [];          // ✅ Array is object
obj = new Date();  // ✅ Date is object
// obj = 42;       // ❌ primitive
// obj = "hello";  // ❌ primitive
// obj = null;     // ❌ null

// ─── কখন কোনটা ব্যবহার করবেন ─────────────────────────────────────────────────
// any      → শুধু migration বা প্রোটোটাইপে (দ্রুত শেষ করতে হলে)
// unknown  → যখন টাইপ জানি না কিন্তু safely handle করতে চাই
// object   → যখন জানি এটা object কিন্তু property জানি না
// Record<string, unknown> → সবচেয়ে ভালো "অজানা object"-এর জন্য
```

### 7.6 Symbol & `unique symbol`

```typescript
// ─── Regular Symbol ───────────────────────────────────────────────────────────
const sym1: symbol = Symbol("desc");
const sym2: symbol = Symbol("desc");
// sym1 === sym2 → false (প্রতিটি unique)

// ─── unique symbol ────────────────────────────────────────────────────────────
// const দিয়েই declare করতে হয়, let নয়
const UNIQUE: unique symbol = Symbol("unique");

// unique symbol শুধু নিজের সাথেই compatible
// declare const OTHER: unique symbol;
// UNIQUE === OTHER → Error! (দুটো আলাদা unique type)

// ─── Symbol as Object Key ─────────────────────────────────────────────────────
const ID: unique symbol = Symbol("id");

interface Entity {
  [ID]: string; // Symbol key!
  name: string;
}

const entity: Entity = {
  [ID]: "user-123",
  name: "John"
};
```

### 7.7 Type Branding / Nominal Typing

### 📖 বাংলা ব্যাখ্যা

TypeScript structural typing ব্যবহার করে — মানে দুটো টাইপের **shape** একই হলে TypeScript তাদের একই মনে করে। কিন্তু কখনো কখনো আমরা চাই `UserId` এবং `OrderId` আলাদা রাখতে, যদিও দুটোই `string`। এটার সমাধান হলো **Type Branding** (Nominal Typing)।

```typescript
// ─── Basic Branding ───────────────────────────────────────────────────────────
type Brand<T, B extends string> = T & { readonly __brand: B };

type UserId  = Brand<string, "UserId">;
type OrderId = Brand<string, "OrderId">;

// Constructor functions
function createUserId(id: string): UserId   { return id as UserId; }
function createOrderId(id: string): OrderId { return id as OrderId; }

const userId: UserId   = createUserId("user-123");
const orderId: OrderId = createOrderId("order-456");

// ব্যবহার
function getUser(id: UserId): User   { /* ... */ }
function getOrder(id: OrderId): Order { /* ... */ }

getUser(userId);   // ✅
// getUser(orderId); // ❌ Error! OrderId is not UserId

// ─── Validated Types ──────────────────────────────────────────────────────────
type Email         = Brand<string, "Email">;
type PositiveNumber = Brand<number, "PositiveNumber">;

function validateEmail(s: string): Email | null {
  return s.includes("@") ? (s as Email) : null;
}

function validatePositive(n: number): PositiveNumber | null {
  return n > 0 ? (n as PositiveNumber) : null;
}
```

---

## 8. Generics Mastery

### 8.1 Generic Constraints (`extends`)

```typescript
// ─── Basic Constraint ────────────────────────────────────────────────────────
// T-কে শুধুমাত্র তাদের জন্য allow করা যাদের `length` আছে
function getLength<T extends { length: number }>(item: T): number {
  return item.length;
}

getLength("hello");  // ✅ string has length
getLength([1, 2, 3]); // ✅ array has length
// getLength(42);    // ❌ number has no length

// ─── keyof Constraint ────────────────────────────────────────────────────────
// K-কে T-এর property নামের মধ্যে সীমাবদ্ধ রাখা
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user = { name: "John", age: 30 };
const name = getProperty(user, "name"); // string
const age  = getProperty(user, "age");  // number
// getProperty(user, "invalid");         // ❌ Error!

// ─── Multiple Constraints ─────────────────────────────────────────────────────
interface Serializable { serialize(): string; }
interface Identifiable { id: string; }

function saveEntity<T extends Serializable & Identifiable>(entity: T): void {
  console.log(`Saving ${entity.id}: ${entity.serialize()}`);
}
```

### 8.2 Generic Parameter Defaults

```typescript
// ─── Default Generic Type ────────────────────────────────────────────────────
interface ApiResponse<T = unknown> {
  data: T;
  status: number;
  message: string;
}

// Default ব্যবহার
const response1: ApiResponse = { data: "anything", status: 200, message: "OK" };
// Specific টাইপ
const response2: ApiResponse<User[]> = { data: [], status: 200, message: "OK" };

// ─── Dependent Defaults ──────────────────────────────────────────────────────
interface Paginated<
  T = unknown,
  Meta = { total: number; page: number; perPage: number }
> {
  items: T[];
  meta: Meta;
}
```

### 8.3 Higher-Order Generics

```typescript
// ─── Generic Function Type ────────────────────────────────────────────────────
type Transform<Input, Output> = (value: Input) => Output;
type Predicate<T> = (value: T) => boolean;

// ─── Higher-order: Function যে function নেয় এবং function return করে ─────────
function memoize<Args extends any[], Return>(
  fn: (...args: Args) => Return
): (...args: Args) => Return {
  const cache = new Map<string, Return>();
  return (...args: Args) => {
    const key = JSON.stringify(args);
    if (cache.has(key)) return cache.get(key)!;
    const result = fn(...args);
    cache.set(key, result);
    return result;
  };
}

const expensiveCalc = memoize((n: number, m: number) => n * m);
// TypeScript জানে expensiveCalc(2, 3) → number

// ─── Compose ─────────────────────────────────────────────────────────────────
function compose<A, B, C>(
  f: (b: B) => C,
  g: (a: A) => B
): (a: A) => C {
  return (a) => f(g(a));
}

const double = (n: number) => n * 2;
const toString = (n: number) => `${n}`;
const doubleToString = compose(toString, double);
// doubleToString(5) → "10"
```

### 8.4 Generic Inference in Callbacks

```typescript
// ─── Callback থেকে টাইপ Infer করা ─────────────────────────────────────────
function mapArray<T, U>(arr: T[], callback: (item: T, index: number) => U): U[] {
  return arr.map(callback);
}

const numbers = [1, 2, 3];
const strings = mapArray(numbers, (n) => n.toString());
// strings: string[]   (U = string infer হয়েছে)

// ─── Event Handler Pattern ────────────────────────────────────────────────────
type EventMap = {
  click: { x: number; y: number };
  keypress: { key: string; code: string };
  scroll: { delta: number };
};

function addEventListener<K extends keyof EventMap>(
  event: K,
  handler: (data: EventMap[K]) => void
): void { /* ... */ }

addEventListener("click", (data) => {
  console.log(data.x, data.y); // data: { x: number; y: number }
});
```

### 8.5 Variadic Generics (TS 4.0+)

```typescript
// ─── Tuple Type Inference ────────────────────────────────────────────────────
function tuple<T extends any[]>(...args: T): T {
  return args;
}

const t = tuple(1, "hello", true);
// type: [number, string, boolean]

// ─── Promisify ───────────────────────────────────────────────────────────────
type Awaited<T> = T extends Promise<infer R> ? R : T;

type PromisifyAll<T extends any[]> = {
  [K in keyof T]: Promise<T[K]>
};

type Promises = PromisifyAll<[string, number, boolean]>;
// [Promise<string>, Promise<number>, Promise<boolean>]
```

---

## 9. Decorators (Stage 3)

### 📖 বাংলা ব্যাখ্যা

Decorator হলো function বা class-এ **metadata যোগ করার** এবং **behavior modify করার** একটি উপায়। TypeScript-এ `@decoratorName` সিনট্যাক্সে ব্যবহার করা হয়।

**TS 5.0-এ নতুন Decorator standard (Stage 3 proposal) এসেছে, পুরনো experimental decorators থেকে আলাদা।**

```typescript
// tsconfig.json এ: "experimentalDecorators": true (পুরনো)
// বা নতুন Stage 3 decorators (TS 5.0+, কোনো flag ছাড়া)

// ─── Method Decorator ────────────────────────────────────────────────────────
function Log(
  target: any,
  propertyKey: string,
  descriptor: PropertyDescriptor
): PropertyDescriptor {
  const original = descriptor.value;
  
  descriptor.value = function(...args: any[]) {
    console.log(`▶ Calling ${propertyKey} with:`, args);
    const result = original.apply(this, args);
    console.log(`◀ ${propertyKey} returned:`, result);
    return result;
  };
  
  return descriptor;
}

class Calculator {
  @Log
  add(a: number, b: number): number {
    return a + b;
  }
}

const calc = new Calculator();
calc.add(2, 3);
// ▶ Calling add with: [2, 3]
// ◀ add returned: 5

// ─── Class Decorator ─────────────────────────────────────────────────────────
function Singleton<T extends { new(...args: any[]): {} }>(constructor: T) {
  let instance: T;
  return class extends constructor {
    constructor(...args: any[]) {
      if (instance) return instance;
      super(...args);
      instance = this as unknown as T;
    }
  };
}

@Singleton
class DatabaseConnection {
  connect() { console.log("Connected!"); }
}

// ─── Property Decorator ───────────────────────────────────────────────────────
function Validate(min: number, max: number) {
  return function(target: any, propertyKey: string) {
    let value: number;
    
    Object.defineProperty(target, propertyKey, {
      get: () => value,
      set: (newValue: number) => {
        if (newValue < min || newValue > max) {
          throw new RangeError(`${propertyKey} must be between ${min} and ${max}`);
        }
        value = newValue;
      }
    });
  };
}

class Product {
  @Validate(0, 1000)
  price: number = 0;
}

// ─── Decorator Factory ────────────────────────────────────────────────────────
function Retry(attempts: number, delay: number = 1000) {
  return function(target: any, key: string, descriptor: PropertyDescriptor) {
    const original = descriptor.value;
    
    descriptor.value = async function(...args: any[]) {
      for (let i = 0; i < attempts; i++) {
        try {
          return await original.apply(this, args);
        } catch (err) {
          if (i === attempts - 1) throw err;
          await new Promise(r => setTimeout(r, delay));
        }
      }
    };
    
    return descriptor;
  };
}

class ApiService {
  @Retry(3, 500)
  async fetchData(): Promise<Data> { /* ... */ }
}

// ─── Decorator Composition (নিচ থেকে উপরে execute হয়) ────────────────────────
function First()  { return function(t: any, k: string, d: PropertyDescriptor) { console.log("First");  return d; }; }
function Second() { return function(t: any, k: string, d: PropertyDescriptor) { console.log("Second"); return d; }; }

class Example {
  @First()
  @Second()  // Second আগে execute হয়, তারপর First
  method() {}
}
```

---

## 10. Module & Declaration Merging

### 📖 বাংলা ব্যাখ্যা

TypeScript-এ বিভিন্ন declaration **merge** হতে পারে। এর মাধ্যমে existing type/module-এ নতুন property যোগ করা যায়।

```typescript
// ─── Module Augmentation ─────────────────────────────────────────────────────
// Express-এর Request-এ নতুন property যোগ করা
declare module "express-serve-static-core" {
  interface Request {
    user?: { id: string; role: "admin" | "user" };
    requestId: string;
  }
}

// এখন middleware-এ:
// req.user?.id → valid!

// ─── Global Augmentation ─────────────────────────────────────────────────────
declare global {
  interface Array<T> {
    last(): T | undefined;
    first(): T | undefined;
  }
  
  interface String {
    capitalize(): string;
  }
}

// Implementation:
Array.prototype.last = function() { return this[this.length - 1]; };
Array.prototype.first = function() { return this[0]; };
String.prototype.capitalize = function() { 
  return this.charAt(0).toUpperCase() + this.slice(1); 
};

// ─── Namespace Merging ────────────────────────────────────────────────────────
class Theme {
  constructor(public name: string) {}
}

namespace Theme {
  export const DEFAULT = new Theme("light");
  export type Name = "light" | "dark" | "system";
}

const theme = new Theme("dark");      // Class ব্যবহার
const def = Theme.DEFAULT;            // Namespace member ব্যবহার
const name: Theme.Name = "light";    // Namespace type ব্যবহার

// ─── Interface Merging ────────────────────────────────────────────────────────
interface Window {
  myCustomLib: { version: string; init(): void };
}
// এখন window.myCustomLib টাইপ আছে

// ─── Ambient Module Declarations ─────────────────────────────────────────────
// .d.ts ফাইলে (যেমন: types.d.ts)
declare module "*.svg" {
  const content: React.FunctionComponent<React.SVGAttributes<SVGElement>>;
  export default content;
}

declare module "*.png" {
  const src: string;
  export default src;
}

declare module "*.css" {
  const styles: Record<string, string>;
  export default styles;
}

declare module "*.json" {
  const value: any;
  export default value;
}
```

---

## 11. Utility Types (Built-in + Custom)

### 📖 বাংলা ব্যাখ্যা

TypeScript অনেক built-in Utility Type দেয় common transformation-এর জন্য। এছাড়া নিজেও custom utility type বানানো যায়।

```typescript
// ══════════════════════════════════════════════════════
// BUILT-IN UTILITY TYPES
// ══════════════════════════════════════════════════════

interface User {
  id: number;
  name: string;
  email: string;
  age?: number;
  readonly createdAt: Date;
}

// ─── Partial<T>: সব property optional ───────────────────────────────────────
type PartialUser = Partial<User>;
// { id?: number; name?: string; email?: string; age?: number; createdAt?: Date; }

// ─── Required<T>: সব property required ──────────────────────────────────────
type RequiredUser = Required<User>;
// age optional ছিল, এখন required!

// ─── Readonly<T>: সব property readonly ──────────────────────────────────────
type ReadonlyUser = Readonly<User>;
// কোনো property পরিবর্তন করা যাবে না

// ─── Pick<T, K>: নির্দিষ্ট property নাও ──────────────────────────────────────
type UserPreview = Pick<User, "id" | "name">;
// { id: number; name: string; }

// ─── Omit<T, K>: নির্দিষ্ট property বাদ দাও ─────────────────────────────────
type UserWithoutEmail = Omit<User, "email" | "createdAt">;
// { id: number; name: string; age?: number; }

// ─── Record<K, V>: Object টাইপ তৈরি ─────────────────────────────────────────
type UserRoles = Record<"admin" | "user" | "guest", string[]>;
// { admin: string[]; user: string[]; guest: string[]; }

type PageMap = Record<string, { title: string; url: string }>;

// ─── Exclude<T, U>: Union থেকে বাদ দাও ──────────────────────────────────────
type Status = "active" | "inactive" | "pending" | "deleted";
type ActiveStatus = Exclude<Status, "deleted" | "inactive">;
// "active" | "pending"

// ─── Extract<T, U>: Union থেকে শুধু রাখো ────────────────────────────────────
type OnlyActive = Extract<Status, "active" | "pending">;
// "active" | "pending"

// ─── NonNullable<T>: null ও undefined বাদ ────────────────────────────────────
type MaybeString = string | null | undefined;
type DefinitelyString = NonNullable<MaybeString>; // string

// ─── ReturnType<T>: Function-এর return type ──────────────────────────────────
function createUser() { return { id: 1, name: "John" }; }
type CreatedUser = ReturnType<typeof createUser>;
// { id: number; name: string; }

// ─── Parameters<T>: Function-এর parameter types ──────────────────────────────
function sendEmail(to: string, subject: string, body: string): void {}
type EmailParams = Parameters<typeof sendEmail>;
// [to: string, subject: string, body: string]

// ─── InstanceType<T>: Class-এর instance type ─────────────────────────────────
class MyService { getValue(): number { return 42; } }
type ServiceInstance = InstanceType<typeof MyService>;
// MyService

// ─── Awaited<T>: Promise unwrap (TS 4.5+) ────────────────────────────────────
type AsyncResult = Awaited<Promise<Promise<string>>>;
// string  (nested Promise-ও unwrap করে!)

// ─── ThisParameterType & OmitThisParameter ────────────────────────────────────
function greetThis(this: { name: string }, greeting: string) {
  return `${greeting}, ${this.name}!`;
}
type ThisType2 = ThisParameterType<typeof greetThis>; // { name: string }
type WithoutThis = OmitThisParameter<typeof greetThis>; // (greeting: string) => string

// ══════════════════════════════════════════════════════
// CUSTOM UTILITY TYPES
// ══════════════════════════════════════════════════════

// ─── DeepReadonly ────────────────────────────────────────────────────────────
type DeepReadonly<T> = T extends (infer E)[]
  ? ReadonlyArray<DeepReadonly<E>>
  : T extends object
    ? { readonly [K in keyof T]: DeepReadonly<T[K]> }
    : T;

type DeepReadonlyUser = DeepReadonly<{ 
  name: string; 
  address: { city: string; zip: string } 
}>;
// সব level-এ readonly!

// ─── DeepPartial ─────────────────────────────────────────────────────────────
type DeepPartial<T> = T extends object
  ? { [K in keyof T]?: DeepPartial<T[K]> }
  : T;

// ─── UnionToIntersection ─────────────────────────────────────────────────────
// Union → Intersection কনভার্ট করা
type UnionToIntersection<U> = 
  (U extends any ? (k: U) => void : never) extends (k: infer I) => void 
    ? I 
    : never;

type UI = UnionToIntersection<{ a: string } | { b: number }>;
// { a: string } & { b: number }

// ─── LastOfUnion ─────────────────────────────────────────────────────────────
type LastOfUnion<T> = UnionToIntersection<
  T extends any ? (x: T) => void : never
> extends (x: infer L) => void 
  ? L 
  : never;

type Last = LastOfUnion<"a" | "b" | "c">; // "c"

// ─── Mutable (Readonly এর বিপরীত) ────────────────────────────────────────────
type Mutable<T> = { -readonly [P in keyof T]: T[P] };
type DeepMutable<T> = { -readonly [P in keyof T]: T[P] extends object ? DeepMutable<T[P]> : T[P] };

// ─── RequiredKeys ─────────────────────────────────────────────────────────────
type RequiredKeys<T> = {
  [K in keyof T]-?: {} extends Pick<T, K> ? never : K;
}[keyof T];

type OptionalKeys<T> = {
  [K in keyof T]-?: {} extends Pick<T, K> ? K : never;
}[keyof T];

type RK = RequiredKeys<User>; // "id" | "name" | "email" | "createdAt"
type OK = OptionalKeys<User>; // "age"

// ─── Prettify (nested type-কে flatten করে দেখাতে) ───────────────────────────
type Prettify<T> = { [K in keyof T]: T[K] } & {};

// ─── ValueOf ─────────────────────────────────────────────────────────────────
type ValueOf<T> = T[keyof T];

const directions = { UP: "up", DOWN: "down", LEFT: "left", RIGHT: "right" } as const;
type Direction2 = ValueOf<typeof directions>; // "up" | "down" | "left" | "right"

// ─── PickByValue ─────────────────────────────────────────────────────────────
type PickByValue<T, V> = {
  [K in keyof T as T[K] extends V ? K : never]: T[K]
};

interface Mixed2 { id: number; name: string; active: boolean; score: number }
type Numbers = PickByValue<Mixed2, number>; // { id: number; score: number }
```

---

## 12. Compiler API & AST Manipulation

### 📖 বাংলা ব্যাখ্যা

TypeScript Compiler API দিয়ে TypeScript কোডকে প্রোগ্রামেটিকভাবে parse, analyze, এবং transform করা যায়। এটা code generation, linting tool, custom transformer তৈরিতে ব্যবহার হয়।

```typescript
import ts from "typescript";

// ─── Source File Parse করা ───────────────────────────────────────────────────
const sourceCode = `
  const message: string = "Hello, TypeScript!";
  function greet(name: string): string {
    return \`Hello, \${name}\`;
  }
`;

const sourceFile = ts.createSourceFile(
  "example.ts",
  sourceCode,
  ts.ScriptTarget.ES2022,
  true // setParentNodes
);

// ─── AST Traverse করা ────────────────────────────────────────────────────────
function visitNode(node: ts.Node, depth: number = 0) {
  const indent = "  ".repeat(depth);
  console.log(`${indent}${ts.SyntaxKind[node.kind]}`);
  ts.forEachChild(node, child => visitNode(child, depth + 1));
}

visitNode(sourceFile);

// ─── Type Checker ব্যবহার ────────────────────────────────────────────────────
const program = ts.createProgram(["example.ts"], {
  target: ts.ScriptTarget.ES2022,
  strict: true
});

const checker = program.getTypeChecker();

// ─── Custom Transformer ────────────────────────────────────────────────────────
// console.log call গুলো remove করার transformer
function removeConsoleTransformer<T extends ts.Node>(
  context: ts.TransformationContext
): ts.Transformer<T> {
  return (rootNode: T) => {
    function visit(node: ts.Node): ts.Node {
      if (
        ts.isExpressionStatement(node) &&
        ts.isCallExpression(node.expression) &&
        ts.isPropertyAccessExpression(node.expression.expression) &&
        node.expression.expression.expression.getText() === "console"
      ) {
        // console.log() call বাদ দাও
        return ts.factory.createEmptyStatement();
      }
      return ts.visitEachChild(node, visit, context);
    }
    return ts.visitNode(rootNode, visit) as T;
  };
}

// ─── ts-morph (সহজ API) ──────────────────────────────────────────────────────
// npm install ts-morph
import { Project } from "ts-morph";

const project = new Project();
const file = project.addSourceFileAtPath("src/example.ts");

// সব interface খুঁজে বের করা
const interfaces = file.getInterfaces();
interfaces.forEach(i => {
  console.log(`Interface: ${i.getName()}`);
  i.getProperties().forEach(p => {
    console.log(`  ${p.getName()}: ${p.getType().getText()}`);
  });
});

// নতুন method যোগ করা
const myClass = file.getClass("MyClass");
myClass?.addMethod({
  name: "newMethod",
  returnType: "string",
  statements: [`return "hello";`]
});

await project.save();
```

---

## 13. Configuration & Project References

### 📖 বাংলা ব্যাখ্যা

`tsconfig.json` TypeScript compiler-এর সব setting ধারণ করে। Project References দিয়ে বড় monorepo-কে ছোট ছোট project-এ ভাগ করা যায়।

```jsonc
// tsconfig.json – সম্পূর্ণ annotated উদাহরণ
{
  "compilerOptions": {
    // ─── Language & Output ─────────────────────────────
    "target": "ES2022",          // কোন JS version-এ compile হবে
    "module": "ESNext",          // module system
    "lib": ["ES2022", "DOM"],    // কোন built-in types include হবে
    "outDir": "./dist",          // output directory
    "rootDir": "./src",          // input directory
    "declaration": true,         // .d.ts ফাইল generate করবে
    "declarationMap": true,      // .d.ts এর জন্য source map
    "sourceMap": true,           // debugging-এর জন্য source map
    
    // ─── Strict Mode (সব চালু রাখুন!) ─────────────────
    "strict": true,              // নিচের সব enable করে
    "noImplicitAny": true,       // implicit any নিষেধ
    "strictNullChecks": true,    // null/undefined কে seriously নেওয়া
    "strictFunctionTypes": true, // function type checking কড়া
    "noUncheckedIndexedAccess": true, // array access-এ undefined সম্ভব
    "exactOptionalPropertyTypes": true, // optional এবং undefined আলাদা
    
    // ─── Module Resolution ─────────────────────────────
    "moduleResolution": "Bundler", // বা "Node16", "NodeNext"
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"],
      "@components/*": ["./src/components/*"],
      "@utils/*": ["./src/utils/*"]
    },
    
    // ─── Interop ──────────────────────────────────────
    "esModuleInterop": true,     // CommonJS default import সহজ করে
    "allowSyntheticDefaultImports": true,
    "resolveJsonModule": true,   // JSON import করতে
    
    // ─── Performance ──────────────────────────────────
    "incremental": true,         // incremental compilation
    "tsBuildInfoFile": "./.tsbuildinfo",
    "skipLibCheck": true,        // node_modules type check skip
    
    // ─── জন্য isolatedModules (Babel/SWC এর সাথে) ────
    "isolatedModules": true,     // প্রতিটি file আলাদা module হিসেবে
    "verbatimModuleSyntax": true // import type correctly enforce করে
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist", "**/*.test.ts"]
}
```

```jsonc
// Project References – Monorepo Setup
// Root tsconfig.json:
{
  "references": [
    { "path": "./packages/core" },
    { "path": "./packages/ui" },
    { "path": "./packages/api" }
  ]
}

// packages/core/tsconfig.json:
{
  "compilerOptions": {
    "composite": true,           // Project reference-এর জন্য required
    "declaration": true,
    "declarationMap": true,
    "outDir": "./dist"
  }
}
```

```json
// package.json – exports ও typesVersions
{
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js",
      "require": "./dist/index.cjs"
    },
    "./utils": {
      "types": "./dist/utils.d.ts",
      "import": "./dist/utils.js"
    }
  },
  "typesVersions": {
    "*": {
      "utils": ["./dist/utils.d.ts"]
    }
  }
}
```

---

## 14. Performance & Scaling

### 📖 বাংলা ব্যাখ্যা

বড় TypeScript project-এ compile time অনেক বেড়ে যেতে পারে। এই section-এ কীভাবে এটা optimize করবেন তা দেখানো হয়েছে।

```typescript
// ─── Type Explosion এড়ানো ────────────────────────────────────────────────────
// ❌ খারাপ: অনেক বড় Union তৈরি করে
type BadPermission = 
  `${("read" | "write" | "delete" | "create")}_${"users" | "posts" | "comments" | "tags" | "categories" | "files"}`;
// 4 × 6 = 24টি combination → TypeScript slow হয়ে যায়

// ✅ ভালো: runtime-এ handle করা
type Permission = string;
function hasPermission(permission: Permission): boolean { /* ... */ }

// ─── Generic Constraint দিয়ে Inference সীমিত রাখা ──────────────────────────
// ❌ খারাপ
function bad<T>(arg: T extends string ? string[] : number[]): void {}

// ✅ ভালো: overload ব্যবহার করুন
function good(arg: string): string[];
function good(arg: number): number[];
function good(arg: any): any[] { return [arg]; }

// ─── isolatedModules ─────────────────────────────────────────────────────────
// Babel/SWC ব্যবহার করলে isolatedModules: true দিন
// এতে type-only export correctly handle হয়:

// ❌ isolatedModules-এ সমস্যা:
export { MyType }; // MyType যদি শুধু type হয়

// ✅ সঠিক:
export type { MyType };
```

**Performance Tips:**
- `--skipLibCheck` চালু রাখুন (সাধারণ project-এ)
- Monorepo-তে Project References ব্যবহার করুন
- বড় union type এড়িয়ে চলুন
- `as const` ব্যবহার করে literal type তৈরি করুন
- `any` এড়িয়ে `unknown` ব্যবহার করুন কারণ `unknown` দ্রুত check হয়
- Editor-এ `typescript.tsserver.maxTsServerMemory` বাড়ান

---

## 15. Advanced Design Patterns

```typescript
// ─── Typed Event Emitter ──────────────────────────────────────────────────────
type EventMap2 = {
  userCreated: { id: string; name: string };
  userDeleted: { id: string };
  orderPlaced: { orderId: string; amount: number };
};

class TypedEventEmitter<Events extends Record<string, any>> {
  private listeners: Partial<{
    [K in keyof Events]: Array<(data: Events[K]) => void>
  }> = {};

  on<K extends keyof Events>(event: K, listener: (data: Events[K]) => void): this {
    if (!this.listeners[event]) this.listeners[event] = [];
    this.listeners[event]!.push(listener);
    return this;
  }

  off<K extends keyof Events>(event: K, listener: (data: Events[K]) => void): this {
    this.listeners[event] = this.listeners[event]?.filter(l => l !== listener);
    return this;
  }

  emit<K extends keyof Events>(event: K, data: Events[K]): void {
    this.listeners[event]?.forEach(l => l(data));
  }
}

const emitter = new TypedEventEmitter<EventMap2>();
emitter.on("userCreated", ({ id, name }) => {
  console.log(`User ${name} (${id}) created`); // Fully typed!
});

// ─── Builder Pattern ─────────────────────────────────────────────────────────
class QueryBuilder<T extends Record<string, any>> {
  private query: Partial<T> = {};
  private conditions: string[] = [];
  private limitVal: number | undefined;

  where<K extends keyof T>(key: K, value: T[K]): this {
    this.conditions.push(`${String(key)} = '${value}'`);
    return this;
  }

  select<K extends keyof T>(...keys: K[]): QueryBuilder<Pick<T, K>> {
    return this as any; // simplified
  }

  limit(n: number): this {
    this.limitVal = n;
    return this;
  }

  build(): string {
    const where = this.conditions.length ? `WHERE ${this.conditions.join(" AND ")}` : "";
    const limit = this.limitVal ? `LIMIT ${this.limitVal}` : "";
    return `SELECT * FROM table ${where} ${limit}`.trim();
  }
}

// ─── Dependency Injection with Typed Tokens ───────────────────────────────────
const TOKENS = {
  UserService:  Symbol("UserService"),
  EmailService: Symbol("EmailService"),
  Logger:       Symbol("Logger"),
} as const;

type Token = typeof TOKENS[keyof typeof TOKENS];

interface ServiceMap {
  [TOKENS.UserService]:  UserService;
  [TOKENS.EmailService]: EmailService;
  [TOKENS.Logger]:       Logger;
}

class Container {
  private services = new Map<symbol, any>();

  bind<K extends Token>(token: K, service: ServiceMap[K]): void {
    this.services.set(token, service);
  }

  get<K extends Token>(token: K): ServiceMap[K] {
    return this.services.get(token);
  }
}

// ─── Type-safe Redux ──────────────────────────────────────────────────────────
type Action<Type extends string, Payload = void> = 
  Payload extends void 
    ? { type: Type } 
    : { type: Type; payload: Payload };

type UserAction =
  | Action<"user/setName", string>
  | Action<"user/setAge", number>
  | Action<"user/logout">;

function userReducer(
  state: User, 
  action: UserAction
): User {
  switch (action.type) {
    case "user/setName":  return { ...state, name: action.payload };
    case "user/setAge":   return { ...state, age: action.payload };
    case "user/logout":   return { id: 0, name: "", email: "" };
  }
}
```

---

## 16. Meta-Programming

```typescript
// ─── JSON Schema Validation টাইপ ─────────────────────────────────────────────
type SchemaToType<S> = 
  S extends { type: "string" }  ? string  :
  S extends { type: "number" }  ? number  :
  S extends { type: "boolean" } ? boolean :
  S extends { type: "object"; properties: infer P }
    ? { [K in keyof P]: SchemaToType<P[K]> }
    : S extends { type: "array"; items: infer I }
      ? SchemaToType<I>[]
      : never;

const userSchema = {
  type: "object" as const,
  properties: {
    name: { type: "string" as const },
    age:  { type: "number" as const },
  }
};

type UserFromSchema = SchemaToType<typeof userSchema>;
// { name: string; age: number; }

// ─── Type-level Arithmetic ────────────────────────────────────────────────────
type BuildTuple<L extends number, T extends any[] = []> = 
  T["length"] extends L ? T : BuildTuple<L, [...T, unknown]>;

type Add<A extends number, B extends number> = 
  [...BuildTuple<A>, ...BuildTuple<B>]["length"];

type Sum = Add<3, 4>;  // 7

type Subtract<A extends number, B extends number> = 
  BuildTuple<A> extends [...BuildTuple<B>, ...infer Rest] 
    ? Rest["length"] 
    : never;

type Diff = Subtract<7, 3>; // 4

// ─── Type-safe URL Builder ────────────────────────────────────────────────────
type ExtractParams<Path extends string> = 
  Path extends `${infer _}:${infer Param}/${infer Rest}`
    ? Param | ExtractParams<`/${Rest}`>
    : Path extends `${infer _}:${infer Param}`
      ? Param
      : never;

type BuildUrl<Path extends string> = 
  ExtractParams<Path> extends never
    ? () => string
    : (params: Record<ExtractParams<Path>, string>) => string;

function createUrl<Path extends string>(path: Path): BuildUrl<Path> {
  return ((params?: Record<string, string>) => {
    if (!params) return path;
    return Object.entries(params).reduce(
      (url, [key, val]) => url.replace(`:${key}`, val),
      path
    );
  }) as BuildUrl<Path>;
}

const userUrl = createUrl("/users/:id/posts/:postId");
userUrl({ id: "123", postId: "456" }); // "/users/123/posts/456"
```

---

## 17. Runtime & Compilation

### 📖 বাংলা ব্যাখ্যা

TypeScript কে JavaScript-এ রূপান্তর করার অনেক উপায় আছে। প্রতিটির আলাদা ব্যবহার ক্ষেত্র আছে।

```bash
# ─── tsc (official compiler) ─────────────────────────────────────────────────
npx tsc                          # compile করো
npx tsc --watch                  # watch mode
npx tsc --noEmit                 # শুধু type check, output নয়
npx tsc --declaration --allowJs  # .d.ts generate from JS

# ─── ts-node (REPL ও script run) ─────────────────────────────────────────────
npx ts-node src/index.ts
npx ts-node -e "console.log('hello')"

# ─── tsx (দ্রুত, ESM support) ────────────────────────────────────────────────
npx tsx src/index.ts
npx tsx watch src/index.ts       # watch mode

# ─── Babel (type strip করে, type check নয়) ──────────────────────────────────
# @babel/preset-typescript দিয়ে type remove করে
# isolatedModules: true দরকার

# ─── SWC (Rust-based, অনেক দ্রুত) ────────────────────────────────────────────
# @swc/core, @swc/cli

# ─── esbuild (সবচেয়ে দ্রুত) ─────────────────────────────────────────────────
npx esbuild src/index.ts --bundle --outfile=dist/bundle.js
```

```typescript
// ─── .d.ts Generate from JS Library ─────────────────────────────────────────
// jsconfig.json বা tsconfig.json:
{
  "compilerOptions": {
    "allowJs": true,
    "declaration": true,
    "emitDeclarationOnly": true,
    "outDir": "./types"
  }
}

// ─── Dynamic Import Typing ────────────────────────────────────────────────────
async function loadModule() {
  const module = await import("./heavy-module");
  // module টাইপ automatically inferred!
  return module.default;
}

// Lazy load with proper typing:
type LazyModule = typeof import("./my-module");
let cachedModule: LazyModule | null = null;

async function getModule(): Promise<LazyModule> {
  if (!cachedModule) {
    cachedModule = await import("./my-module");
  }
  return cachedModule;
}
```

---

## 18. Testing & Tooling

```typescript
// ─── tsd: টাইপ টেস্ট করা ────────────────────────────────────────────────────
// npm install -D tsd

// types.test-d.ts
import { expectType, expectError, expectAssignable } from "tsd";
import { createUserId, getUser } from "./api";

// সঠিক return type check
expectType<UserId>(createUserId("123"));

// ভুল argument দিলে error হওয়া উচিত
expectError(getUser("not-a-user-id")); // string দিলে error

// Assignability check
expectAssignable<string>(createUserId("123")); // UserId extends string

// ─── expect-type ─────────────────────────────────────────────────────────────
// npm install -D expect-type
import { expectTypeOf } from "expect-type";

expectTypeOf(42).toBeNumber();
expectTypeOf("hello").toBeString();
expectTypeOf({ name: "John" }).toHaveProperty("name").toBeString();

// ─── Type Coverage ───────────────────────────────────────────────────────────
// npm install -D type-coverage
// package.json:
// "scripts": { "type-coverage": "type-coverage --strict --at-least 95" }

// ─── Custom ESLint Rule (TypeScript-aware) ────────────────────────────────────
// npm install -D @typescript-eslint/utils

import { RuleCreator } from "@typescript-eslint/utils/eslint-utils";

const noExplicitReturnAny = RuleCreator(name => `...`)({
  name: "no-explicit-return-any",
  meta: {
    type: "problem",
    messages: { noAny: "Avoid returning `any` explicitly." },
    schema: []
  },
  defaultOptions: [],
  create(context) {
    return {
      TSTypeAnnotation(node) {
        if (node.typeAnnotation.type === "TSAnyKeyword") {
          context.report({ node, messageId: "noAny" });
        }
      }
    };
  }
});
```

---

## 19. Advanced Interop with JavaScript

```typescript
// ─── Proxy Type-safe ─────────────────────────────────────────────────────────
function createProxy<T extends object>(target: T): T {
  const handler: ProxyHandler<T> = {
    get(obj, prop: string | symbol) {
      console.log(`Getting ${String(prop)}`);
      return Reflect.get(obj, prop);
    },
    set(obj, prop: string | symbol, value) {
      console.log(`Setting ${String(prop)} = ${value}`);
      return Reflect.set(obj, prop, value);
    }
  };
  return new Proxy(target, handler);
}

const user2 = createProxy({ name: "John", age: 30 });
user2.name; // "Getting name" log হবে

// ─── Dynamic Import ───────────────────────────────────────────────────────────
// Type-safe lazy loading
async function loadChart(): Promise<typeof import("chart.js")> {
  return import("chart.js");
}

// ─── External Library .d.ts ───────────────────────────────────────────────────
// types/my-untyped-lib.d.ts
declare module "my-untyped-lib" {
  export interface Options {
    timeout?: number;
    retries?: number;
  }
  
  export function initialize(options?: Options): void;
  export function process(data: string): Promise<string>;
  
  export default class Client {
    constructor(apiKey: string);
    send(message: string): Promise<void>;
  }
}

// ─── eval & new Function safely ──────────────────────────────────────────────
// eval সম্পূর্ণ type-safe করা সম্ভব নয়, তবে wrapper দিয়ে করা যায়:
function safeEval<T>(code: string, validator: (val: unknown) => val is T): T {
  const result = eval(code) as unknown;
  if (!validator(result)) throw new TypeError("Unexpected eval result type");
  return result;
}

// new Function:
type MathFn = (x: number, y: number) => number;
const dynamicFn = new Function("x", "y", "return x + y") as MathFn;
const sum2 = dynamicFn(3, 4); // number
```

---

## 20. Latest Features (TS 5.x)

### 📖 বাংলা ব্যাখ্যা

TypeScript 5.x অনেক নতুন এবং দরকারী feature এনেছে।

```typescript
// ─── const Type Parameters (TS 5.0) ──────────────────────────────────────────
// Generic-এ const modifier → literal type inference force করে
function getValues<const T extends readonly string[]>(arr: T): T {
  return arr;
}

const values = getValues(["a", "b", "c"]);
// type: readonly ["a", "b", "c"]   (string[] নয়!)

// ─── satisfies Operator (TS 4.9) ─────────────────────────────────────────────
// টাইপ check করে কিন্তু inference হারায় না
type Palette = Record<string, string | [number, number, number]>;

const colors = {
  red:   "#ff0000",
  green: [0, 255, 0],
  blue:  "#0000ff",
} satisfies Palette;

// satisfies ছাড়া: colors.red → string | [number, number, number]
// satisfies সহ:   colors.red → string (নির্দিষ্ট টাইপ মনে আছে!)
colors.red.toUpperCase();       // ✅ string method কাজ করে
colors.green[0].toFixed();      // ✅ number method কাজ করে

// ─── using Declarations / Explicit Resource Management (TS 5.2) ───────────────
// Symbol.dispose ব্যবহার করে auto-cleanup
class DatabaseConnection2 {
  constructor() { console.log("Connection opened"); }
  
  query(sql: string) { return []; }
  
  [Symbol.dispose]() {
    console.log("Connection closed automatically");
  }
}

{
  using db = new DatabaseConnection2();
  const results = db.query("SELECT * FROM users");
  // block শেষে db[Symbol.dispose]() স্বয়ংক্রিয়ভাবে call হবে!
}

// Async version:
class AsyncConnection {
  async [Symbol.asyncDispose]() {
    await closeConnection();
  }
}

await using conn = new AsyncConnection();

// ─── verbatimModuleSyntax (TS 5.0) ───────────────────────────────────────────
// tsconfig: "verbatimModuleSyntax": true

// ❌ এ mode-এ সমস্যা (type import শুধু type):
import { User } from "./types"; // User যদি শুধু type হয়

// ✅ সঠিক:
import type { User } from "./types";

// ─── type Modifier on Import (TS 4.5+) ───────────────────────────────────────
import { type User3, createUser3 } from "./user";
// type User3 → শুধু type (emit হবে না)
// createUser3 → value (emit হবে)

// ─── Enhanced infer with extends (TS 5.5+) ────────────────────────────────────
// infer constraint:
type GetFirstIfString<T extends any[]> = 
  T extends [infer First extends string, ...any[]] 
    ? First 
    : never;

type R1 = GetFirstIfString<["hello", 1, 2]>; // "hello"
type R2 = GetFirstIfString<[42, "a"]>;        // never

// ─── moduleResolution: bundler (TS 5.0) ──────────────────────────────────────
// Vite, webpack, esbuild এর মতো bundler-এর জন্য
// package.json exports field respect করে, .js extension optional

// ─── Override keyword (TS 4.3) ────────────────────────────────────────────────
class Animal2 {
  speak(): string { return "..."; }
}

class Dog2 extends Animal2 {
  override speak(): string { return "Woof!"; } // override explicitly mark
  // যদি parent-এ method না থাকে, error দেবে!
}

// ─── NoInfer Utility Type (TS 5.4) ───────────────────────────────────────────
// Generic inference সীমিত রাখতে
function setDefault<T>(arr: T[], defaultValue: NoInfer<T>): T[] {
  return arr.length ? arr : [defaultValue];
}

// TypeScript শুধু arr থেকে T infer করবে, defaultValue থেকে নয়
```

---

## 21. Missing Topics

> এই section-এ মূল গাইডে যা ছিল না সেগুলো যোগ করা হয়েছে।

### 21.1 Covariance & Contravariance (Variance)

### 📖 বাংলা ব্যাখ্যা

TypeScript-এ টাইপের "দিক" বোঝার জন্য Variance গুরুত্বপূর্ণ। **Covariant** মানে child টাইপ parent-এর জায়গায় ব্যবহার করা যায়। **Contravariant** মানে উল্টো।

```typescript
// ─── Covariance: Return Type ──────────────────────────────────────────────────
// Return type-এ covariant: Animal return করে এমন function-এ
// Dog return করে এমন function দেওয়া যায়

class Animal3 { name: string = ""; }
class Dog3 extends Animal3 { bark() {} }

type AnimalFn = () => Animal3;
type DogFn    = () => Dog3;    // Dog3 extends Animal3

let animalFactory: AnimalFn;
let dogFactory: DogFn = () => new Dog3();

animalFactory = dogFactory; // ✅ Covariant! Dog function → Animal function ok

// ─── Contravariance: Parameter Type ─────────────────────────────────────────
// Parameter type-এ contravariant: Dog নেয় এমন function-এ
// Animal নেয় এমন function দেওয়া যায়

type HandleAnimal = (animal: Animal3) => void;
type HandleDog    = (dog: Dog3) => void;

let handleAnimal: HandleAnimal = (a) => console.log(a.name);
let handleDog: HandleDog;

handleDog = handleAnimal; // ✅ Contravariant! Animal handler → Dog handler ok
// handleAnimal = handleDog; // ❌ Dog handler may access .bark()

// ─── in/out variance markers (TS 4.7+) ───────────────────────────────────────
// explicit variance annotation
type Producer<out T> = () => T;    // Covariant
type Consumer<in T> = (x: T) => void; // Contravariant
```

### 21.2 Discriminated Unions Deep Dive

```typescript
// ─── Network Request State Machine ────────────────────────────────────────────
type NetworkState<T> =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: T }
  | { status: "error"; error: Error };

function renderUser(state: NetworkState<User>) {
  switch (state.status) {
    case "idle":    return "Click to load";
    case "loading": return "Loading...";
    case "success": return `Hello, ${state.data.name}`; // state.data: User
    case "error":   return `Error: ${state.error.message}`;
  }
}

// ─── Result Type (Rust-inspired) ─────────────────────────────────────────────
type Result<T, E = Error> = 
  | { ok: true;  value: T }
  | { ok: false; error: E };

function divide(a: number, b: number): Result<number, string> {
  if (b === 0) return { ok: false, error: "Division by zero!" };
  return { ok: true, value: a / b };
}

const result = divide(10, 2);
if (result.ok) {
  console.log(result.value); // number
} else {
  console.log(result.error); // string
}
```

### 21.3 Type Narrowing Advanced

```typescript
// ─── Control Flow Analysis ────────────────────────────────────────────────────
function process2(value: string | number | boolean | null) {
  if (value === null) {
    return; // value: null
  }
  
  if (typeof value === "boolean") {
    console.log(value ? "yes" : "no"); // value: boolean
    return;
  }
  
  // এখানে value: string | number
  if (typeof value === "string") {
    console.log(value.length); // value: string
  } else {
    console.log(value.toFixed()); // value: number
  }
}

// ─── Assertion Function Narrowing ────────────────────────────────────────────
function assert(condition: boolean, message: string): asserts condition {
  if (!condition) throw new Error(message);
}

function processUser2(maybeUser: unknown) {
  assert(typeof maybeUser === "object" && maybeUser !== null, "Expected object");
  // এখানে maybeUser: object
  assert("name" in maybeUser, "Expected name property");
  // এখানে maybeUser: object & { name: unknown }
}
```

### 21.4 Declaration Files (.d.ts) Writing

```typescript
// mylib.d.ts – সম্পূর্ণ উদাহরণ
declare module "mylib" {
  // Overloaded functions
  function format(value: string): string;
  function format(value: number, decimals?: number): string;
  function format(value: Date, locale?: string): string;
  
  // Generics
  function transform<T, U>(
    input: T,
    transformer: (value: T) => U
  ): U;
  
  // Class
  class EventBus {
    on(event: string, handler: Function): void;
    off(event: string, handler: Function): void;
    emit(event: string, ...args: any[]): void;
  }
  
  // Namespace
  namespace utils {
    function debounce<T extends Function>(fn: T, delay: number): T;
    function throttle<T extends Function>(fn: T, interval: number): T;
  }
  
  // Interfaces
  interface Config {
    timeout?: number;
    retries?: number;
    baseUrl: string;
  }
  
  // Default export
  const defaultExport: {
    version: string;
    init(config: Config): void;
  };
  
  export = defaultExport;
}
```

### 21.5 Enums vs Const Enums vs Union Types

```typescript
// ─── Regular Enum (runtime object তৈরি করে) ──────────────────────────────────
enum Direction3 {
  Up    = "UP",
  Down  = "DOWN",
  Left  = "LEFT",
  Right = "RIGHT",
}

const dir: Direction3 = Direction3.Up;
console.log(Direction3["Up"]); // "UP" – runtime-এও আছে

// ─── Const Enum (compile-time inlined, runtime নেই) ──────────────────────────
const enum Status2 {
  Active   = "ACTIVE",
  Inactive = "INACTIVE",
}

const s: Status2 = Status2.Active;
// Compiles to: const s = "ACTIVE"   (reference নেই)
// isolatedModules-এ সমস্যা হতে পারে

// ─── Union Type (সবচেয়ে ভালো বিকল্প) ───────────────────────────────────────
type Direction4 = "UP" | "DOWN" | "LEFT" | "RIGHT";
const d: Direction4 = "UP";
// Runtime overhead নেই, type safety আছে, refactor সহজ

// ─── কখন কোনটা ─────────────────────────────────────────────────────────────
// Enum       → পুরনো কোড compatibility বা numeric enum দরকার হলে
// Const Enum → performance critical, isolatedModules নেই
// Union Type → সবচেয়ে ভালো, modern TypeScript-এ prefer করুন
```

### 21.6 Structural Typing vs Nominal Typing

```typescript
// TypeScript → Structural (shape দেখে)
interface Point2D { x: number; y: number; }
interface Vector  { x: number; y: number; }

// দুটো আলাদা name কিন্তু একই shape → compatible!
function drawPoint(p: Point2D) { /* ... */ }
const v: Vector = { x: 1, y: 2 };
drawPoint(v); // ✅ কারণ shape same

// এটা কখনো কখনো সমস্যা তৈরি করে:
function processUserId(id: UserId) { /* ... */ }
function processOrderId(id: OrderId) { /* ... */ }

// Branding ছাড়া TypeScript এদের আলাদা রাখতে পারে না (দেখুন 7.7)
```

### 21.7 Error Handling Patterns

```typescript
// ─── Typed Error Classes ──────────────────────────────────────────────────────
class AppError extends Error {
  constructor(
    message: string,
    public readonly code: string,
    public readonly statusCode: number = 500
  ) {
    super(message);
    this.name = this.constructor.name;
    Object.setPrototypeOf(this, new.target.prototype); // fix prototype chain
  }
}

class NotFoundError extends AppError {
  constructor(resource: string, id: string) {
    super(`${resource} with id ${id} not found`, "NOT_FOUND", 404);
  }
}

class ValidationError extends AppError {
  constructor(
    public readonly field: string,
    message: string
  ) {
    super(message, "VALIDATION_ERROR", 400);
  }
}

// ─── Result Type pattern (no exceptions) ─────────────────────────────────────
type AsyncResult<T, E = Error> = Promise<Result<T, E>>;

async function findUser(id: string): AsyncResult<User, NotFoundError | ValidationError> {
  if (!id) return { ok: false, error: new ValidationError("id", "ID required") };
  const user = await db.findUser(id);
  if (!user) return { ok: false, error: new NotFoundError("User", id) };
  return { ok: true, value: user };
}
```

### 21.8 Type-safe Environment Variables

```typescript
// env.ts – Type-safe process.env
const requiredEnvVars = ["DATABASE_URL", "JWT_SECRET", "PORT"] as const;
type RequiredEnvVar = typeof requiredEnvVars[number];

type Env = Record<RequiredEnvVar, string>;

function validateEnv(): Env {
  const missing = requiredEnvVars.filter(v => !process.env[v]);
  if (missing.length) {
    throw new Error(`Missing environment variables: ${missing.join(", ")}`);
  }
  return process.env as unknown as Env;
}

export const env = validateEnv();
// env.DATABASE_URL → string (guaranteed!)
// env.UNKNOWN_VAR  → TypeScript error!
```

### 21.9 Conditional Type Inference Patterns

```typescript
// ─── First Parameter Type ────────────────────────────────────────────────────
type FirstParam<T extends (...args: any[]) => any> = 
  T extends (first: infer F, ...rest: any[]) => any ? F : never;

function example(name: string, age: number) {}
type FP = FirstParam<typeof example>; // string

// ─── Constructor Parameter Types ─────────────────────────────────────────────
type ConstructorParams<T> = 
  T extends new (...args: infer P) => any ? P : never;

class Service { constructor(public url: string, public timeout: number) {} }
type SP = ConstructorParams<typeof Service>; // [url: string, timeout: number]

// ─── Async Function Return Type ───────────────────────────────────────────────
type AsyncReturnType<T extends (...args: any[]) => Promise<any>> = 
  T extends (...args: any[]) => Promise<infer R> ? R : never;

async function fetchUser(): Promise<User> { /* ... */ }
type FetchedUser = AsyncReturnType<typeof fetchUser>; // User
```

---

## ✅ Complete Checklist

প্রতিটি topic শেখা হয়েছে কিনা চেক করুন:

### মূল Topics
- [ ] Conditional Types (infer, distributive, nested)
- [ ] Mapped Types (key remapping, modifiers, filter)
- [ ] Template Literal Types (parsing, pattern matching, split)
- [ ] Recursive Types (JSON, tree, flatten)
- [ ] Variadic Tuple Types (concat, zip, head/tail)
- [ ] Intrinsic String Manipulation (Upper/Lower/Capitalize)
- [ ] Type Inference (contextual, const assertion)
- [ ] Type Guards (typeof, instanceof, in, is, discriminated union)
- [ ] Assertion Functions (asserts)
- [ ] never & Exhaustive Checking
- [ ] unknown vs any vs object
- [ ] Symbol & unique symbol
- [ ] Type Branding / Nominal Typing
- [ ] Generic Constraints (extends, keyof)
- [ ] Generic Defaults & Higher-order Generics
- [ ] Variadic Generics
- [ ] Decorators (method, class, property, factory, composition)
- [ ] Module & Global Augmentation
- [ ] Declaration Merging (interface, namespace, class)
- [ ] Ambient Module Declarations

### Utility Types
- [ ] Built-in: Partial, Required, Readonly, Pick, Omit, Record
- [ ] Built-in: Exclude, Extract, NonNullable, ReturnType, Parameters
- [ ] Built-in: InstanceType, Awaited, ThisParameterType
- [ ] Custom: DeepReadonly, DeepPartial, UnionToIntersection
- [ ] Custom: LastOfUnion, Mutable, RequiredKeys, PickByValue, ValueOf

### Advanced Topics
- [ ] Compiler API & AST Manipulation (ts, ts-morph)
- [ ] tsconfig.json advanced options
- [ ] Project References (composite, monorepo)
- [ ] Module Resolution (Node, Bundler, exports)
- [ ] Performance (incremental, skipLibCheck, type explosion)
- [ ] Design Patterns (Event Emitter, Builder, DI, Redux)
- [ ] Meta-Programming (JSON schema, arithmetic, URL builder)
- [ ] Runtime tools (tsc, ts-node, tsx, Babel, SWC, esbuild)
- [ ] Testing (tsd, expect-type, type-coverage, custom ESLint)
- [ ] Advanced Interop (Proxy, dynamic import, .d.ts)

### TS 5.x Features
- [ ] const type parameters
- [ ] satisfies operator
- [ ] using declarations (Symbol.dispose)
- [ ] verbatimModuleSyntax
- [ ] import type modifier
- [ ] Enhanced infer with extends
- [ ] moduleResolution: bundler
- [ ] NoInfer utility type
- [ ] override keyword

### Missing Topics (নতুন যোগ করা)
- [ ] Variance (Covariance & Contravariance, in/out markers)
- [ ] Discriminated Unions (Result type, State Machine)
- [ ] Advanced Type Narrowing (control flow, assertion)
- [ ] Writing .d.ts files (overloads, namespaces, classes)
- [ ] Enums vs Const Enums vs Union Types
- [ ] Structural vs Nominal Typing
- [ ] Typed Error Handling (AppError, Result pattern)
- [ ] Type-safe Environment Variables
- [ ] Conditional Type Inference Patterns (FirstParam, AsyncReturnType)

---
