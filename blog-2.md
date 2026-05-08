# Keeping Code DRY with TypeScript's `Pick` and `Omit` Utility Types

## Introduction

Large TypeScript projects often focus on a central interface, a "master" type that represents a complete domain object. As the codebase expands, different features require different parts of that type. For example, a form may only need a few fields, while an API response may need to hide sensitive information. Without the right tools, developers often copy and paste interface definitions, leading to duplicates that drift apart over time. TypeScript's built-in `Pick` and `Omit` utility types address this issue, allowing you to create focused types from a single source of truth.

---

## The Problem: Duplicated Interface Definitions

Consider a `User` interface for a social platform:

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

Now think about what different parts of the app require:

- A **public profile** should never show `passwordHash` or `email`.
- A **registration form** needs only `name`, `email`, and `passwordHash`.
- A **settings page** requires `name`, `bio`, and `avatarUrl`.

The straightforward approach is to create three separate interfaces. Every time `User` gets a new field, you must remember to update all three. Forgetting one can lead to silent type mismatches—exactly the kind of bug TypeScript aims to prevent.

---

## `Pick`: Select the Fields You Need

`Pick<T, K>` creates a new type that includes only the keys `K` from type `T`.

```typescript
type PublicProfile = Pick<User, "id" | "name" | "bio" | "avatarUrl">;
```

This is the same as writing:

```typescript
// What TypeScript creates — you never write this manually
type PublicProfile = {
  id: number;
  name: string;
  bio: string;
  avatarUrl: string;
};
```

If the `User` interface changes—for example, if `bio` becomes `biography`—the compiler immediately flags every instance where `PublicProfile` is used incorrectly. You have only one place to update, and TypeScript updates the change everywhere.

```typescript
type RegistrationForm = Pick<User, "name" | "email" | "passwordHash">;

function registerUser(data: RegistrationForm): void {
  // data.id is not available — TypeScript prevents it
}
```

---

## `Omit`: Exclude the Fields You Don't Want

`Omit<T, K>` does the opposite: it creates a new type with all keys from `T` except those in `K`.

```typescript
type SafeUser = Omit<User, "passwordHash">;
```

`SafeUser` contains every `User` field except `passwordHash`. This structure is perfect for sending to a client, as it indicates what to _remove_ rather than requiring you to list what to _keep_. This approach is more resilient as the master interface expands.

```typescript
function getUserProfile(id: number): SafeUser {
  const user = fetchFromDatabase(id);
  const { passwordHash, ...safeUser } = user;
  return safeUser;
}
```

When a new field like `twoFactorSecret` gets added to `User`, you simply update one `Omit` definition (or include it in the excluded keys). Every function returning `SafeUser` is automatically updated.

---

## Combining Utility Types

`Pick` and `Omit` can work together with other utility types for greater precision:

```typescript
// A partial update payload: only allow changing name, bio, avatarUrl, and all fields optional
type UserUpdatePayload = Partial<Pick<User, "name" | "bio" | "avatarUrl">>;

// Read-only snapshot for audit logs
type UserSnapshot = Readonly<Omit<User, "passwordHash">>;
```

---

## `Pick` vs `Omit`: When to Use Which

| Scenario                                              | Preferred Utility                                     |
| ----------------------------------------------------- | ----------------------------------------------------- |
| You need a small subset of a large type               | `Pick` — clear about what's included                  |
| You need almost all of a type, minus sensitive fields | `Omit` — clear about what's excluded                  |
| The master type expands often                         | `Omit` — new fields are automatically included        |
| The subset is fixed and well-defined                  | `Pick` — new master fields won't inadvertently appear |

---

## Why This Matters for DRY Code

DRY — _Don't Repeat Yourself_ — is not just about avoiding duplicate logic. It also applies to type definitions. When your types share a single, reliable source:

- A rename or structural change automatically updates all derived types.
- The compiler ensures consistency instead of relying on developer diligence.
- Code reviews take less time because there's less to check.

`Pick` and `Omit` allow you to make your interfaces composable. Instead of managing a set of related yet diverging interfaces, you maintain one master type and derive everything else from it.

---

## Conclusion

`Pick` and `Omit` change how you approach interface design in TypeScript. Instead of creating specialized types from scratch, you describe how they relate to a single master interface. This results in a codebase where types stay in sync automatically, refactoring is safer, and the purpose of each type—what it includes and what it intentionally leaves out—is clear to any reader.
