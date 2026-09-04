# Function: chain()

```ts
function chain(...rules): CheckableRule;
```

Defined in: [packages/graphql-casl/src/combinators.ts:212](https://github.com/cubicecho/graphql-casl/blob/efc87ca7b1604b6a6bec65adaf1c86b41095fdd8/packages/graphql-casl/src/combinators.ts#L212)

Sequential [and](../wiki/index.Function.and): evaluates operands in order and stops at the first
failure, throwing its error. Later operands are not evaluated at all.

Prefer this over `and` when an operand is expensive — a database lookup, a
call to an external policy decision point — and should be reached only after
the cheap checks have passed.

## Parameters

### rules

...[`Rule`](../wiki/index.TypeAlias.Rule)[]

## Returns

[`CheckableRule`](../wiki/index.Interface.CheckableRule)

## Example

```ts
Query: { document: chain(isAuthenticated, isInOrg, askOpenFga) }
```
