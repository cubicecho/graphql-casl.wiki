# Function: not()

```ts
function not(operand, error?): CheckableRule;
```

Defined in: [packages/graphql-casl/src/combinators.ts:371](https://github.com/cubicecho/graphql-casl/blob/f6665d8f5e454cede9e8cd297a750f07a6baddd7/packages/graphql-casl/src/combinators.ts#L371)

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

## Remarks

The operand's error is discarded — it explains why the operand failed, which
is the *reason this rule passed*. Supply `error` to say why the inverted rule
denied; without one it denies with `Forbidden`.

## Example

```ts
Mutation: { deleteAccount: not(isImpersonating, 'Not while impersonating') }
```
