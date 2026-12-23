# Function: race()

```ts
function race(...rules): CheckableRule;
```

Defined in: [packages/graphql-casl/src/combinators.ts:279](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/combinators.ts#L279)

Sequential [or](../wiki/index.Function.or): evaluates operands in order and stops at the first one that passes.

## Parameters

### rules

...[`Rule`](../wiki/index.TypeAlias.Rule)[]

The operands, in evaluation order.

## Returns

[`CheckableRule`](../wiki/index.Interface.CheckableRule)

A checkable rule.

## Throws

If there are no operands, or one is not checkable.

## Remarks

When all of them fail, the last operand's error is thrown. One that **throws** counts as failed and
the next still runs; its error is rethrown only if no operand passes.

## Example

```ts
Query: { report: race(isCachedAsAllowed, askOpenFga) }
```
