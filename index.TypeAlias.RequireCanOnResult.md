# Type Alias: RequireCanOnResult\<TSubjectMap\>

```ts
type RequireCanOnResult<TSubjectMap> = <K, TResult, TParent>(action, subject, getSubjectData?) => Rule;
```

Defined in: [packages/graphql-casl/src/createCan.ts:324](https://github.com/cubicecho/graphql-casl/blob/f6665d8f5e454cede9e8cd297a750f07a6baddd7/packages/graphql-casl/src/createCan.ts#L324)

Builds a rule that runs the resolver first and authorizes what it returned.

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.

## Type Parameters

### K

`K` *extends* keyof `TSubjectMap` & `string`

### TResult

`TResult` = `unknown`

### TParent

`TParent` = `unknown`

## Parameters

### action

[`Action`](../wiki/index.TypeAlias.Action)

### subject

`K`

### getSubjectData?

(`result`, `parent`) => `Partial`\<`TSubjectMap`\[`K`\]\>

## Returns

[`Rule`](../wiki/index.TypeAlias.Rule)

## Remarks

The pre-execution form checks what the **client asserted** — a condition built
from `args.userId` says nothing about the record the resolver actually loads,
which is how a caller passes their own `userId` alongside someone else's `id`.
This form has the real record in hand, so `can('read', typed('Note', note))`
evaluates the ability's conditions against the row that is about to be
returned. That is what CASL conditions are for.

When the field resolves to a list, every element must pass or the whole field
is denied. Filtering a list down to the permitted rows is a different
operation, and is not what a gate does. A `null` result is returned as-is —
there is no subject to authorize.

Without `getSubjectData` the resolved value *is* the subject data, which is the
common case. Supply one to pull the subject out of a wrapper, or to authorize
a projection of the record. It receives each candidate individually, so a list
calls it once per element, plus the resolver's `parent` as a second argument.

A rule built this way is **not** a [CheckableRule](../wiki/index.Interface.CheckableRule): its verdict requires
the resolved value, so it cannot be evaluated speculatively and the
combinators reject it as an operand.

**The resolver runs before the check.** That is inherent — the check needs the
result. It makes this form unsuitable for anything with side effects, so a rule
built here refuses to guard a root mutation field, before the resolver runs
rather than after. For those, check the args up front with the pre-execution
form, or write a [Rule](../wiki/index.TypeAlias.Rule) by hand.

## Example

```ts
Query: {
  // authorizes the Note the resolver actually loaded, not `args.id`
  note: canUser.onResult(Actions.read, Subject.Note),
},
```
