# Function: isAction()

```ts
function isAction(value): value is Action;
```

Defined in: [packages/graphql-casl/src/ability.ts:38](https://github.com/cubicecho/graphql-casl/blob/04ac36159db98db641cbb4b212c79bf5b809e961/packages/graphql-casl/src/ability.ts#L38)

Whether a value is one of the [Action](../wiki/index.TypeAlias.Action) verbs. Use it to narrow an
action read from outside the type system: a stored rule, a directive argument.

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is Action`

`true` when `value` is a member of [Actions](../wiki/index.Variable.Actions).
