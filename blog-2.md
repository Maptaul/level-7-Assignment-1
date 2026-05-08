# How `Pick` and `Omit` Help You Stop Copy-Pasting Interfaces

## Introduction

At some point in every TypeScript project, you end up with a big interface — a `User`, a `Product`, an `Order` — that describes everything about a domain object. Then different parts of the app need slightly different versions of that type. A public API response shouldn't include a password hash. A form only needs a handful of fields. An audit log needs everything but read-only.

The tempting move is to just write a new interface for each case. But that creates a maintenance headache: every time the master interface changes, you have to remember to update all the copies. Miss one, and you've got a silent mismatch that TypeScript can't help you catch — because you opted out by duplicating instead of deriving.

`Pick` and `Omit` are TypeScript's built-in solution to this.

---

## The Setup: A Master Interface

Let's use a `User` type as the running example:

```typescript
interface User {
  id: number;
  name: string;
  email: string;
  passwordHash: string;
  createdAt: Date;
  bio: string;
  avatarUrl: string;
}
```

Three different parts of the app need three different shapes:

- A **public profile** page — show `id`, `name`, `bio`, `avatarUrl`, nothing sensitive
- A **registration form** — only needs `name`, `email`, `passwordHash`
- A **client-facing API response** — everything except `passwordHash`

---

## `Pick` — Choose Exactly What You Need

`Pick<T, K>` creates a new type with only the keys you specify from `T`.

```typescript
type PublicProfile = Pick<User, "id" | "name" | "bio" | "avatarUrl">;
```

TypeScript expands this to:

```typescript
type PublicProfile = {
  id: number;
  name: string;
  bio: string;
  avatarUrl: string;
};
```

You never wrote that expanded version — TypeScript derived it. If `User` changes, say `bio` gets renamed to `biography`, the compiler immediately flags every use of `PublicProfile.bio`. One change to fix, not three.

```typescript
type RegistrationForm = Pick<User, "name" | "email" | "passwordHash">;

function register(data: RegistrationForm) {
  // data.id doesn't exist here — TypeScript blocks it
}
```

`Pick` works well when you need a **small, specific subset** of a larger type.

---

## `Omit` — Remove What You Don't Want

`Omit<T, K>` does the opposite: it gives you everything from `T` except the keys in `K`.

```typescript
type SafeUser = Omit<User, "passwordHash">;
```

`SafeUser` has every field from `User` except `passwordHash`. This is the right shape to return from an API endpoint — and it's more future-proof than `Pick` in this case, because if you add a new field to `User` later (say `lastLoginAt`), it automatically shows up in `SafeUser` without you having to touch anything.

```typescript
function getUserById(id: number): SafeUser {
  const user = db.find(id);
  const { passwordHash, ...safeUser } = user;
  return safeUser;
}
```

---

## Combining with Other Utility Types

`Pick` and `Omit` get even more useful when you combine them with `Partial`, `Readonly`, and others:

```typescript
// Update payload — only these fields, all optional
type UserUpdatePayload = Partial<Pick<User, "name" | "bio" | "avatarUrl">>;

// Immutable snapshot for audit logging
type UserSnapshot = Readonly<Omit<User, "passwordHash">>;
```

You're building up exactly the type you need from one source, not maintaining separate interfaces that slowly drift apart.

---

## `Pick` vs `Omit` — Which One to Reach For

| Situation | Better choice |
| --- | --- |
| You need a small handful of fields | `Pick` — explicit about what's included |
| You need almost everything, minus one or two sensitive fields | `Omit` — explicit about what's excluded |
| The master type will keep growing | `Omit` — new fields are included automatically |
| The subset needs to stay fixed even as the master grows | `Pick` — new fields won't accidentally appear |

A good rule of thumb: if you're keeping more fields than you're dropping, use `Omit`. If you're keeping fewer, use `Pick`.

---

## Why This Matters

The DRY principle — Don't Repeat Yourself — isn't just about avoiding duplicate logic. It applies to type definitions too. Every copy of a type is a liability: another thing to update, another place to forget.

When you derive types from a single master interface, TypeScript does the bookkeeping for you. Rename a field in one place, and the compiler tells you everywhere it broke. That's the whole point — let the type system do the work so you don't have to remember to do it manually.

---

## Conclusion

`Pick` and `Omit` are small features with a big impact on how maintainable your TypeScript code is. Instead of writing and maintaining multiple similar interfaces, you write one authoritative type and derive the rest. Your code stays in sync automatically, refactoring becomes less scary, and the intent behind each type — what it includes and what it deliberately leaves out — is immediately clear.
