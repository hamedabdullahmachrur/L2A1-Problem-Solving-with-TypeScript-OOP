# How `Pick` and `Omit` Keep Your TypeScript Code DRY

## Introduction

One of the most common mistakes in TypeScript is duplicating interface definitions. You have a `User` interface, and then you create a `UserPreview` interface by copy-pasting and removing a few fields. Then a `UserFormData` interface. Then a `PublicUser` interface. Before long, you have four nearly identical interfaces — and when the original changes, you must update all four manually. This is the opposite of **DRY (Don't Repeat Yourself)**.

TypeScript's built-in **utility types** `Pick` and `Omit` solve this elegantly. They let you create **specialized "slices"** of a master interface without duplication.

---

## The Problem: Interface Duplication

Imagine this common scenario:

```typescript
// The master interface
interface User {
  id: number;
  name: string;
  email: string;
  password: string;
  createdAt: Date;
  role: "admin" | "user";
}

// ❌ Copy-pasted and fragile — these break if User changes
interface UserPreview {
  id: number;
  name: string;
}

interface UserFormData {
  name: string;
  email: string;
  password: string;
}

interface PublicUser {
  id: number;
  name: string;
  email: string;
  role: "admin" | "user";
}
```

If you rename `email` to `emailAddress` in `User`, you must hunt down and update every duplicated interface manually. This is a maintenance nightmare.

---

## `Pick`: Select Only What You Need

`Pick<Type, Keys>` creates a new type by **selecting a subset of properties** from an existing type. You specify exactly which keys you want to keep.

```typescript
interface User {
  id: number;
  name: string;
  email: string;
  password: string;
  createdAt: Date;
  role: "admin" | "user";
}

// ✅ Pick only the fields you need
type UserPreview = Pick<User, "id" | "name">;
type PublicUser = Pick<User, "id" | "name" | "email" | "role">;
```

Now `UserPreview` is automatically derived from `User`. If `User` changes, `UserPreview` updates along with it.

### Practical Use Case

```typescript
function renderUserCard(user: UserPreview): string {
  return `<div>${user.id}: ${user.name}</div>`;
}

const preview: UserPreview = { id: 1, name: "Alice" }; // ✅ Only id and name allowed
renderUserCard(preview);
```

---

## `Omit`: Exclude What You Don't Need

`Omit<Type, Keys>` is the **inverse of Pick** — it creates a new type by **removing specific properties** and keeping everything else.

```typescript
interface User {
  id: number;
  name: string;
  email: string;
  password: string;
  createdAt: Date;
  role: "admin" | "user";
}

// ✅ Omit the sensitive fields
type SafeUser = Omit<User, "password">;
type UserFormData = Omit<User, "id" | "createdAt" | "role">;
```

`SafeUser` now contains everything except `password` — perfect for sending user data to the frontend without exposing credentials.

### Practical Use Case

```typescript
function sendToClient(user: SafeUser): void {
  // This function can NEVER accidentally include a password
  // TypeScript enforces it at compile time
  console.log(user);
}

// user.password doesn't exist on SafeUser — TypeScript catches the mistake
```

---

## `Pick` vs `Omit` — When to Use Which

The choice is simple:

| Scenario | Use |
|---|---|
| You want **a few specific fields** from a large interface | `Pick` |
| You want **almost everything** except a few fields | `Omit` |

If your master interface has 10 fields and you want 2, use `Pick`. If you want 8, use `Omit`.

---

## Combining with Other Utility Types

`Pick` and `Omit` become even more powerful when combined with other utility types:

```typescript
interface User {
  id: number;
  name: string;
  email: string;
  password: string;
  createdAt: Date;
}

// A form for updating a user — all fields optional, no id or createdAt
type UpdateUserForm = Partial<Omit<User, "id" | "createdAt">>;

// Result is equivalent to:
// { name?: string; email?: string; password?: string; }
```

```typescript
// A readonly snapshot of a user's public info
type UserSnapshot = Readonly<Pick<User, "id" | "name" | "email">>;

const snapshot: UserSnapshot = { id: 1, name: "Bob", email: "bob@example.com" };
snapshot.name = "Alice"; // ❌ TypeScript Error: Cannot assign to 'name' because it is read-only
```

---

## Real-World Example: A REST API

```typescript
interface Product {
  id: number;
  name: string;
  description: string;
  price: number;
  stockCount: number;
  supplierSecret: string;
}

// What the API receives when creating a product (no id yet, no secrets)
type CreateProductDTO = Omit<Product, "id" | "supplierSecret">;

// What the API sends back to the client (no secrets, no stock info)
type PublicProduct = Omit<Product, "supplierSecret" | "stockCount">;

// What the admin search results show
type ProductSummary = Pick<Product, "id" | "name" | "price">;

function createProduct(data: CreateProductDTO): PublicProduct {
  const newProduct: Product = {
    ...data,
    id: Math.random(),
    supplierSecret: "hidden",
  };
  const { supplierSecret, stockCount, ...publicData } = newProduct;
  return publicData;
}
```

---

## Conclusion

`Pick` and `Omit` are essential tools for writing maintainable TypeScript. Instead of duplicating interfaces and creating fragile parallel definitions, you define your data shape **once** in a master interface and derive all variations from it. When your master changes, all derived types update automatically — no hunting, no manual edits, no bugs from forgotten duplicates. This is the DRY principle in its purest form: **one source of truth, endless specializations**.
