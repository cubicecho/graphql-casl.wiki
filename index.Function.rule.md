# Function: rule()

```ts
function rule(check, options?): CheckableRule;
```

Defined in: [packages/graphql-casl/src/rules.ts:461](https://github.com/cubicecho/graphql-casl/blob/04ac36159db98db641cbb4b212c79bf5b809e961/packages/graphql-casl/src/rules.ts#L461)

Wraps a [Check](../wiki/index.TypeAlias.Check) into a [CheckableRule](../wiki/index.Interface.CheckableRule) — a rule usable directly in
a `PermissionsMap` *and* as an operand of the combinators.

## Parameters

### check

[`Check`](../wiki/index.TypeAlias.Check)

The predicate. See [RuleResult](../wiki/index.TypeAlias.RuleResult) for what it may return.

### options?

[`RuleOptions`](../wiki/index.Interface.RuleOptions)

See [RuleOptions](../wiki/index.Interface.RuleOptions).

## Returns

[`CheckableRule`](../wiki/index.Interface.CheckableRule)

A checkable rule.

## Remarks

The check runs before the resolver; a denial rejects and the resolver never
runs. An error raised *inside* the check propagates unchanged rather than
being converted into a denial, so a broken check is not silently mistaken for
a legitimate `Forbidden`.

## Example

```ts
const isSelf = rule(
  (parent, args: { id: string }, ctx) =>
    args.id === ctx.userId || 'You may only read your own profile',
  { name: 'isSelf' },
);
```
