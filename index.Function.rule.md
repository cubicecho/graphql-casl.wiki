# Function: rule()

```ts
function rule(check, options?): CheckableRule;
```

Defined in: [packages/graphql-casl/src/rules.ts:364](https://github.com/cubicecho/graphql-casl/blob/efc87ca7b1604b6a6bec65adaf1c86b41095fdd8/packages/graphql-casl/src/rules.ts#L364)

Wraps a [Check](../wiki/index.TypeAlias.Check) into a [CheckableRule](../wiki/index.Interface.CheckableRule) — a rule usable directly in
a `PermissionsMap` *and* as an operand of the combinators.

The check runs before the resolver; a denial rejects and the resolver never
runs. An error raised *inside* the check propagates unchanged rather than
being converted into a denial, so a broken check is not silently mistaken for
a legitimate `Forbidden`.

## Parameters

### check

[`Check`](../wiki/index.TypeAlias.Check)

The predicate. See [RuleResult](../wiki/index.TypeAlias.RuleResult) for what it may return.

### options?

[`RuleOptions`](../wiki/index.Interface.RuleOptions)

See [RuleOptions](../wiki/index.Interface.RuleOptions).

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
