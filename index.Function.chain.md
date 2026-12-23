# Function: chain()

```ts
function chain(...rules): CheckableRule;
```

Defined in: [packages/graphql-casl/src/combinators.ts:239](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/combinators.ts#L239)

Sequential [and](../wiki/index.Function.and): evaluates operands in order and stops at the first failure, throwing its
error.

## Parameters

### rules

...[`Rule`](../wiki/index.TypeAlias.Rule)[]

The operands, in evaluation order.

## Returns

[`CheckableRule`](../wiki/index.Interface.CheckableRule)

A checkable rule.

## Throws

If there are no operands, or one is not checkable.

## Example

```ts
Query: { document: chain(isAuthenticated, isInOrg, askOpenFga) }
```
