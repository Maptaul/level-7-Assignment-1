## File Structure

```
├── solutions.ts   — All 7 coding solutions
├── blog-1.md      — Blog: any vs unknown and type narrowing
├── blog-2.md      — Blog: Pick and Omit utility types
└── README.md      — This file
```

## Problems Solved

| # | Function | Concept |
|---|---|---|
| 1 | `filterEvenNumbers` | Array filtering |
| 2 | `reverseString` | String manipulation |
| 3 | `checkType` | Union types and type guards |
| 4 | `getProperty` | Generics with key constraints |
| 5 | `toggleReadStatus` | Interfaces and object spreading |
| 6 | `Person` / `Student` | Classes and inheritance |
| 7 | `getIntersection` | Set-based array intersection |

## Blog Posts

- **blog-1.md** — Why `any` is a type safety hole, how `unknown` is safer, and how type narrowing works.
- **blog-2.md** — How `Pick` and `Omit` utility types keep interface definitions DRY.

## How to Run

```bash
npx ts-node solutions.ts
```

Or compile with:

```bash
tsc solutions.ts && node solutions.js
```
