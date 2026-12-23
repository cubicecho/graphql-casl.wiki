# Function: and()

```ts
function and(...rules): CheckableRule;
```

Defined in: [packages/graphql-casl/src/combinators.ts:197](https://github.com/cubicecho/graphql-casl/blob/f6665d8f5e454cede9e8cd297a750f07a6baddd7/packages/graphql-casl/src/combinators.ts#L197)

Passes when **every** operand passes.

## Parameters

### rules

...[`Rule`](../wiki/index.TypeAlias.Rule)[]

The operands; each must be checkable.

## Returns

[`CheckableRule`](../wiki/index.Interface.CheckableRule)

A checkable rule.

## Remarks

Operands are evaluated **in parallel**; on failure the **first** failing
operand's error is thrown.

Use [chain](../wiki/index.Function.chain) when the operands must run in order, or when a later one is
expensive and should be skipped once an earlier one has already failed.

## Example

```ts
Mutation: { publish: and(isAuthor, isNotBanned) }
```
