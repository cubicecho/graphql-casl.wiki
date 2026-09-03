# Function: and()

```ts
function and(...rules): CheckableRule;
```

Defined in: [packages/graphql-casl/src/combinators.ts:104](https://github.com/cubicecho/graphql-casl/blob/212c3f55da85fc84a791eaf163b9bd1de34ff4a0/packages/graphql-casl/src/combinators.ts#L104)

Passes when **every** operand passes. Operands are evaluated **in parallel**;
on failure the **first** failing operand's error is thrown.

Use [chain](../wiki/index.Function.chain) when the operands must run in order, or when a later one is
expensive and should be skipped once an earlier one has already failed.

## Parameters

### rules

...[`Rule`](../wiki/index.TypeAlias.Rule)[]

## Returns

[`CheckableRule`](../wiki/index.Interface.CheckableRule)

## Example

```ts
Mutation: { publish: and(isAuthor, isNotBanned) }
```
