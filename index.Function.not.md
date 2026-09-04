# Function: not()

```ts
function not(operand, error?): CheckableRule;
```

Defined in: [packages/graphql-casl/src/combinators.ts:290](https://github.com/cubicecho/graphql-casl/blob/eff66202c6c35f55140c7d5a92246029907d9437/packages/graphql-casl/src/combinators.ts#L290)

Inverts a rule: passes when the operand denies, denies when it passes.

The operand's error is discarded — it explains why the operand failed, which
is the *reason this rule passed*. Supply `error` to say why the inverted rule
denied; without one it denies with `Forbidden`.

## Parameters

### operand

[`Rule`](../wiki/index.TypeAlias.Rule)

The rule to invert.

### error?

`string` \| `Error`

The denial message or error to use when `operand` passes.

## Returns

[`CheckableRule`](../wiki/index.Interface.CheckableRule)

## Example

```ts
Mutation: { deleteAccount: not(isImpersonating, 'Not while impersonating') }
```
