# Function: isAction()

```ts
function isAction(value): value is Action;
```

Defined in: [packages/graphql-casl/src/ability.ts:30](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/ability.ts#L30)

Whether a value is one of the [Action](../wiki/index.TypeAlias.Action) verbs. Use it to narrow an
action read from outside the type system: a stored rule, a directive argument.

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is Action`

`true` when `value` is a member of [Actions](../wiki/index.Variable.Actions).
