# Why `any` Breaks TypeScript and Why You Should Use `unknown` Instead

## Introduction

When I first started learning TypeScript, I thought `any` was a useful escape hatch. Whenever the compiler complained, I'd slap `any` on it and move on. It worked — but not in a good way. Over time I realized that using `any` doesn't fix type problems, it just hides them until they blow up at runtime.

This post explains why `any` is risky, why `unknown` is a much better choice, and how **type narrowing** lets you work safely with values whose types you don't know upfront.

---

## The Problem with `any`

When you type something as `any`, TypeScript essentially stops paying attention to it. You can access any property, call any method, assign it anywhere — the compiler won't say a word.

```typescript
function processInput(input: any) {
  console.log(input.toUpperCase());
}

processInput(42); // Crashes at runtime: input.toUpperCase is not a function
```

At compile time, no error. At runtime, it breaks. This is what people mean when they say `any` is a "type safety hole" — it's a gap where bugs can walk right through without being caught.

The more `any` you have in a codebase, the less TypeScript is actually helping you. At some point you're basically writing JavaScript with extra steps.

---

## `unknown` — The Honest Alternative

`unknown` is TypeScript's way of saying "this could be anything, but I'm not letting you touch it until you prove what it is."

```typescript
function processInput(input: unknown) {
  console.log(input.toUpperCase()); // Compile error: Object is of type 'unknown'
}
```

That error is a good thing. TypeScript is telling you: *you haven't checked what this is yet*. Unlike `any`, `unknown` forces you to verify before you use it. That's exactly the kind of guardrail TypeScript is supposed to provide.

---

## Type Narrowing — How You "Unlock" an `unknown`

Type narrowing is just a fancy term for doing a runtime check that proves the type to TypeScript. Once you check, TypeScript refines the type inside that block and lets you use it safely.

### Using `typeof`

The simplest case — primitives like strings and numbers:

```typescript
function formatValue(value: unknown): string {
  if (typeof value === "string") {
    return value.toUpperCase(); // TypeScript knows it's a string here
  }
  if (typeof value === "number") {
    return value.toFixed(2); // TypeScript knows it's a number here
  }
  return String(value);
}
```

### Using `instanceof`

For class instances — the most common use case is error handling:

```typescript
function handleError(error: unknown): string {
  if (error instanceof Error) {
    return error.message; // Safe — TypeScript knows it's an Error object
  }
  return "Something went wrong";
}
```

This is actually the recommended pattern for `catch` blocks. Before `unknown` became the default catch type in TypeScript 4.0, people were writing `catch (e: any)` which was hiding real bugs.

### Writing Your Own Type Guard

When you're dealing with objects from an API or JSON, `typeof` isn't enough. You need to check the shape. For that you can write a custom type guard function:

```typescript
interface ApiResponse {
  status: number;
  data: string;
}

function isApiResponse(value: unknown): value is ApiResponse {
  return (
    typeof value === "object" &&
    value !== null &&
    "status" in value &&
    "data" in value
  );
}

function handleResponse(response: unknown): string {
  if (isApiResponse(response)) {
    return `Status ${response.status}: ${response.data}`;
  }
  return "Unexpected response format";
}
```

The `value is ApiResponse` return type is called a **type predicate**. It tells TypeScript: if this function returns `true`, treat the value as `ApiResponse` from this point on.

---

## Quick Comparison

| | `any` | `unknown` |
| --- | --- | --- |
| Can hold any value | ✅ | ✅ |
| Usable without a check | ✅ | ❌ |
| TypeScript catches misuse | ❌ | ✅ |
| Needs narrowing before use | ❌ | ✅ |

---

## When Should You Actually Use `any`?

Honestly, almost never in new code. The only cases where I reach for it:

- Migrating old JavaScript files where adding proper types would take too long
- Third-party libraries with no type definitions at all

Even then, it's better to cast to `unknown` at the boundary and narrow from there, so the `any` doesn't spread into the rest of your code.

---

## Conclusion

`any` feels convenient but it quietly breaks the main reason you're using TypeScript in the first place. `unknown` keeps that safety intact by making you prove what a value is before using it. And with type narrowing — `typeof`, `instanceof`, or custom type guards — handling dynamic data with `unknown` isn't much harder than using `any`. It just catches your mistakes before they reach production.
