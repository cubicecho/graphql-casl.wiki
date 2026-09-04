# Function: or()

```ts
function or(...rules): CheckableRule;
```

Defined in: [packages/graphql-casl/src/combinators.ts:185](https://github.com/cubicecho/graphql-casl/blob/efc87ca7b1604b6a6bec65adaf1c86b41095fdd8/packages/graphql-casl/src/combinators.ts#L185)

Passes when **any** operand passes. Operands are evaluated **in parallel**;
when all of them fail the **last** operand's error is thrown, on the reasoning
that the last branch is the most specific fallback and so the most useful
thing to tell the caller.

An operand that **throws** counts as a failed operand rather than failing the
whole rule, so a passing branch still carries the field. This matters for the
common shape `or(isRoot, hasRole('ADMIN'))`, where `hasRole` reads `ctx.user`
and throws for a caller that has none: the broken branch loses, `isRoot` wins.
If *no* operand passes and one of them threw, that error is rethrown unchanged
in preference to any denial — a rule that broke is an outage to report, not an
access decision. [and](../wiki/index.Function.and), [chain](../wiki/index.Function.chain) and [not](../wiki/index.Function.not) stay strict, where
a throw fails the rule immediately.

Use [race](../wiki/index.Function.race) to stop at the first operand that passes instead of always
evaluating all of them.

## Parameters

### rules

...[`Rule`](../wiki/index.TypeAlias.Rule)[]

## Returns

[`CheckableRule`](../wiki/index.Interface.CheckableRule)

## Example

```ts
Query: { invoice: or(isOwner, isAccountant) }
```
