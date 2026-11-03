# Functional Programming — No Classes

**Write functional code. Never define a class or use `this`, in any project or language that allows the alternative.**

## The Rule

- **No classes**: no `class` declarations or expressions, including `Error` subclasses and "service" classes.
- **No `this`**: close over values instead.
- **State and dependencies**: a factory function takes its dependencies and returns an object of closures.
- **Errors are values**: a plain `Error` carrying a tag (e.g. `tagged('LockUnavailable', message, data, { cause })`), checked with a tag guard (`isTagged(error, 'LockUnavailable')`) — not `instanceof` on a custom class.
- **Tests** assert on the tag (`toMatchObject({ tag: 'X' })`), not `toBeInstanceOf(XError)`.

## Examples

```typescript
// WRONG
export class RuleScorer {
  constructor(private readonly rules: Rule[]) {}
  score(email: Email) { return this.rules.filter(...) }
}

// RIGHT
export type RuleScorer = { score: (email: Email) => RuleScore };
export const createRuleScorer = (rules: Rule[]): RuleScorer => ({
  score: (email) => rules.filter(...),
});
```

```typescript
// WRONG
export class ClientExistsError extends Error { ... }
if (error instanceof ClientExistsError) ...

// RIGHT
export const clientExistsError = (name: string) => tagged('ClientExists', `a client named ${name} already exists`);
if (isTagged(error, 'ClientExists')) ...
```

## Allowed

- Instantiating classes a library or the platform defines (`new Date()`, `new Map()`, `new pg.Pool()`, `new Gauge()`, LangGraph `new Command()`).
- Passing a callback a library calls with `this` only when the library offers no closure alternative — prefer binding the instance to a `const` and closing over it.

## Don't police it with tooling

This is an instruction to follow, not something to enforce with ESLint rules, shared selector constants or other tooling. Just don't write classes.

## Why

The user prefers functional programming: closures over shared mutable instance state, errors as data, no `this`-binding bugs when methods are passed around.
