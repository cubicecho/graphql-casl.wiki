# Type Alias: UnconditionedSubjectMode

```ts
type UnconditionedSubjectMode = "warn" | "throw" | "allow";
```

Defined in: [packages/graphql-casl/src/createCan.ts:26](https://github.com/cubicecho/graphql-casl/blob/efd55fbff7d7bbfc2f39708c54a4b8b6ff132aa2/packages/graphql-casl/src/createCan.ts#L26)

What [createCan](../wiki/index.Function.createCan) does when a bare-subject check is made against a subject
whose only matching rules carry conditions.

`ability.can('update', 'Note')` asks CASL *"is updating a Note possible at
all?"*, not *"may I update this Note?"* — a rule of
`can('update', 'Note', { userId })` makes the bare check return `true` for every
caller. Omitting `getSubjectData` there silently discards the conditions, with
no type error to catch it.

- `'warn'` (default) — allow the check, but log once per rule. Non-breaking.
- `'throw'` — deny with an explanatory error. Recommended for new projects.
- `'allow'` — say nothing. For deliberate "is this possible at all" gates, e.g.
  guarding a list field whose rows are filtered inside the resolver.
