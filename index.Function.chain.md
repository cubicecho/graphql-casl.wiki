# Function: chain()

```ts
function chain(...rules): CheckableRule;
```

Defined in: [packages/graphql-casl/src/combinators.ts:277](https://github.com/cubicecho/graphql-casl/blob/20c235410c326cc3fc5824539e4d743630e841ea/packages/graphql-casl/src/combinators.ts#L277)

Sequential [and](../wiki/index.Function.and): evaluates operands in order and stops at the first
failure, throwing its error.

## Parameters

### rules

...[`Rule`](../wiki/index.TypeAlias.Rule)[]

The operands, in evaluation order.

## Returns

[`CheckableRule`](../wiki/index.Interface.CheckableRule)

A checkable rule.

## Remarks

Later operands are not evaluated at all.

Prefer this over `and` when an operand is expensive — a database lookup, a
call to an external policy decision point — and should be reached only after
the cheap checks have passed.

## Example

```ts
Query: { document: chain(isAuthenticated, isInOrg, askOpenFga) }
```
