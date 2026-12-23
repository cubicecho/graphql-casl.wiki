# Function: and()

```ts
function and(...rules): CheckableRule;
```

Defined in: [packages/graphql-casl/src/combinators.ts:176](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/combinators.ts#L176)

Passes when **every** operand passes.

## Parameters

### rules

...[`Rule`](../wiki/index.TypeAlias.Rule)[]

The operands; each must be checkable.

## Returns

[`CheckableRule`](../wiki/index.Interface.CheckableRule)

A checkable rule.

## Throws

If there are no operands, or one is not checkable.

## Remarks

Operands are evaluated **in parallel**, and the **first** failing operand's error is thrown. Use
[chain](../wiki/index.Function.chain) when an expensive operand should be skipped once an earlier one has failed.

## Example

```ts
Mutation: { publish: and(isAuthor, isNotBanned) }
```
