---
alwaysApply: false
applyTo: "**/*.ts,**/*.ts.*,**/*.tsx,**/*.tsx.*,**/*.js,**/*.js.*,**/*.jsx,**/*.jsx.*,**/*.mjs,**/*.mjs.*"
description: TypeScript / JavaScript conventions
globs: ["**/*.ts", "**/*.ts.*", "**/*.tsx", "**/*.tsx.*", "**/*.js", "**/*.js.*", "**/*.jsx", "**/*.jsx.*", "**/*.mjs", "**/*.mjs.*"]
paths: ["**/*.ts", "**/*.ts.*", "**/*.tsx", "**/*.tsx.*", "**/*.js", "**/*.js.*", "**/*.jsx", "**/*.jsx.*", "**/*.mjs", "**/*.mjs.*"]
trigger: glob
---

# TypeScript / JavaScript

Follow the [**Google** TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html) alongside these rules, which override it on any conflict.

## Functions and exports

- Export functions as arrows: `export const fn = (...) => { }`.
- Use named exports only.
- Name files `kebab-case`, unless the framework's convention says otherwise ([**React**](https://react.dev) and [**Next.js**](https://nextjs.org) components).

## Types

- Write enum values as SCREAMING_SNAKE_CASE strings.
- Type an unknown value as `unknown` and narrow it, rather than `any`.

## Async

- Await, return or deliberately `void` every promise.

## Style

- Write no semicolons ([**ESLint**](https://eslint.org)/[**Prettier**](https://prettier.io) `semi: false`).
- Brace every `if`, `else`, `for` and `while` body, a single statement included.
- Write plain control flow, with no labeled statement, labeled `break`/`continue` or goto-style jump.
- Sort imports alphabetically within each group (**ESLint** `sort-imports`).

## Comments

- Write [**JSDoc**](https://jsdoc.app) on every exported function (params, return type, thrown errors).

### Example

```typescript
/**
 * functionName does something with the given input.
 *
 * @param param1 description of param1.
 * @param param2 description of param2.
 *
 * @returns the computed result.
 *
 * @throws an error if something goes wrong.
 */
export const functionName = (param1: string, param2: number): string => { ... }
```

## Tests

- Match the project's framework ([**Bun**](https://bun.sh) test, [**Jest**](https://jestjs.io), [**Vitest**](https://vitest.dev)).
- Name test files `*.test.ts`, structured with `describe` and `test`.
- Mock with `spyOn`, and put the framework's teardown in `afterEach` (*e.g.* `mock.restore()` **Bun**, `jest.restoreAllMocks()` **Jest**, `vi.restoreAllMocks()` **Vitest**).

### Example

Synchronous code:

```typescript
describe("myFunction", () => {
  afterEach(() => restoreMocks()) // framework-specific teardown

  test("should return processed value", () => {
    // Arrange
    spyOn(dep, "read").mockReturnValue("raw")

    // Act
    const result = myFunction("input")

    // Assert
    expect(result).toEqual("processed")
  })
})
```

Asynchronous code, awaited in an `async` test:

```typescript
describe("myFunction", () => {
  afterEach(() => restoreMocks()) // framework-specific teardown

  test("should return processed value", async () => {
    // Arrange
    spyOn(dep, "fetch").mockResolvedValue({ ok: true, data: "raw" })

    // Act
    const result = await myFunction("input")

    // Assert
    expect(result).toEqual("processed")
  })
})
```
