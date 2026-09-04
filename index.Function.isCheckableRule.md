# Function: isCheckableRule()

```ts
function isCheckableRule(value): value is CheckableRule;
```

Defined in: [packages/graphql-casl/src/rules.ts:402](https://github.com/cubicecho/graphql-casl/blob/62fcb3236f2b2f0821ba46839b9eb29f75694021/packages/graphql-casl/src/rules.ts#L402)

Narrows a [Rule](../wiki/index.TypeAlias.Rule) to a [CheckableRule](../wiki/index.Interface.CheckableRule). The combinators use this to
reject an un-combinable operand at construction time rather than at request
time.

## Parameters

### value

`unknown`

## Returns

`value is CheckableRule`
