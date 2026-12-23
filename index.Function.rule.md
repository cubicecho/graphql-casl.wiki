# Function: rule()

```ts
function rule(check, options?): CheckableRule;
```

Defined in: [packages/graphql-casl/src/rules.ts:415](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/rules.ts#L415)

Wraps a [Check](../wiki/index.TypeAlias.Check) into a [CheckableRule](../wiki/index.Interface.CheckableRule), usable in a `PermissionsMap` and as an operand of
the combinators.

## Parameters

### check

[`Check`](../wiki/index.TypeAlias.Check)

The predicate. See [RuleResult](../wiki/index.TypeAlias.RuleResult) for what it may return.

### options?

[`RuleOptions`](../wiki/index.Interface.RuleOptions)

The [RuleOptions](../wiki/index.Interface.RuleOptions).

## Returns

[`CheckableRule`](../wiki/index.Interface.CheckableRule)

A checkable rule.

## Remarks

The check runs before the resolver, which never runs on a denial. An error raised *inside* the check
propagates unchanged and is not a denial.

## Example

```ts
const isSelf = rule(
  (parent, args: { id: string }, ctx) =>
    args.id === ctx.userId || 'You may only read your own profile',
  { name: 'isSelf' },
);
```
