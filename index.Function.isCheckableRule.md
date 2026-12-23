# Function: isCheckableRule()

```ts
function isCheckableRule(value): value is CheckableRule;
```

Defined in: [packages/graphql-casl/src/rules.ts:453](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/rules.ts#L453)

Whether a value is a [CheckableRule](../wiki/index.Interface.CheckableRule), so the combinators accept it as an operand.

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is CheckableRule`

`true` when it was built by `rule()` or a combinator.
