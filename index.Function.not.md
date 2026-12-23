# Function: not()

```ts
function not(operand, error?): CheckableRule;
```

Defined in: [packages/graphql-casl/src/combinators.ts:326](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/combinators.ts#L326)

Inverts a rule: passes when the operand denies, denies when it passes.

## Parameters

### operand

[`Rule`](../wiki/index.TypeAlias.Rule)

The rule to invert.

### error?

`string` \| `Error`

The denial message or error to use when `operand` passes.

## Returns

[`CheckableRule`](../wiki/index.Interface.CheckableRule)

A checkable rule.

## Throws

If the operand is not checkable.

## Remarks

The operand's own error is discarded. Without `error`, the rule denies with `Forbidden`.

## Example

```ts
Mutation: { deleteAccount: not(isImpersonating, 'Not while impersonating') }
```
