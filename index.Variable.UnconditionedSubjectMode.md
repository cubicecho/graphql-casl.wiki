# Variable: UnconditionedSubjectMode

```ts
const UnconditionedSubjectMode: {
  Allow: "allow";
  Throw: "throw";
  Warn: "warn";
};
```

Defined in: [packages/graphql-casl/src/createCan.ts:39](https://github.com/cubicecho/graphql-casl/blob/a6216e1842c40c2642bf4f5a20cdbeb46aa8655e/packages/graphql-casl/src/createCan.ts#L39)

What [createCan](../wiki/index.Function.createCan) does when a bare-subject check is made against a subject
whose only matching rules carry conditions.

## Type Declaration

### Allow

```ts
readonly Allow: "allow" = 'allow';
```

### Throw

```ts
readonly Throw: "throw" = 'throw';
```

### Warn

```ts
readonly Warn: "warn" = 'warn';
```

## Remarks

`ability.can('update', 'Note')` asks CASL *"is updating a Note possible at
all?"*, not *"may I update this Note?"* — a rule of
`can('update', 'Note', { userId })` makes the bare check return `true` for every
caller. Omitting `getSubjectData` there silently discards the conditions, with
no type error to catch it.

- `'warn'` (default) — allow the check, but log once per rule. Non-breaking.
- `'throw'` — deny with an explanatory error. Recommended for new projects.
- `'allow'` — say nothing. For deliberate "is this possible at all" gates, e.g.
  guarding a list field whose rows are filtered inside the resolver.

The object names each mode: `onUnconditionedSubject: UnconditionedSubjectMode.Throw`.
