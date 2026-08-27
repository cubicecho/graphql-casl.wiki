# Function: isCheckableRule()

```ts
function isCheckableRule(value): value is CheckableRule;
```

Defined in: [packages/graphql-casl/src/rules.ts:165](https://github.com/cubicecho/graphql-casl/blob/27e2d9187e122d9b1b9349051c45e89f3650b994/packages/graphql-casl/src/rules.ts#L165)

Narrows a [Rule](../wiki/index.TypeAlias.Rule) to a [CheckableRule](../wiki/index.Interface.CheckableRule). The combinators use this to
reject an un-combinable operand at construction time rather than at request
time.

## Parameters

### value

`unknown`

## Returns

`value is CheckableRule`
