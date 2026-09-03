# Function: rule()

```ts
function rule(check, options?): CheckableRule;
```

Defined in: [packages/graphql-casl/src/rules.ts:239](https://github.com/cubicecho/graphql-casl/blob/3d20ddc89b2beef35d047a183813e20ddff73580/packages/graphql-casl/src/rules.ts#L239)

Wraps a [Check](../wiki/index.TypeAlias.Check) into a [CheckableRule](../wiki/index.Interface.CheckableRule) — a rule usable directly in
a `PermissionsMap` *and* as an operand of the combinators.

The check runs before the resolver; a denial throws and the resolver never
runs. An error raised *inside* the check propagates unchanged rather than
being converted into a denial, so a broken check is not silently mistaken for
a legitimate `Forbidden`.

## Parameters

### check

[`Check`](../wiki/index.TypeAlias.Check)

The predicate. See [RuleResult](../wiki/index.TypeAlias.RuleResult) for what it may return.

### options?

`name` labels the rule in combinator error messages;
`cache` reuses the check's answer within a request, see [CacheMode](../wiki/index.TypeAlias.CacheMode).

#### cache?

[`CacheMode`](../wiki/index.TypeAlias.CacheMode)

#### name?

`string`

## Returns

[`CheckableRule`](../wiki/index.Interface.CheckableRule)

## Example

```ts
const isSelf = rule(
  (parent, args: { id: string }, ctx) =>
    args.id === ctx.userId || 'You may only read your own profile',
  { name: 'isSelf' },
);
```
