# Function: not()

```ts
function not(operand, error?): CheckableRule;
```

Defined in: [packages/graphql-casl/src/combinators.ts:173](https://github.com/cubicecho/graphql-casl/blob/eb06d54bb68d8b04075dbba546da61d364b28b48/packages/graphql-casl/src/combinators.ts#L173)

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
