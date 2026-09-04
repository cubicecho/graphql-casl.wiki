# Function: isCheckableRule()

```ts
function isCheckableRule(value): value is CheckableRule;
```

Defined in: [packages/graphql-casl/src/rules.ts:402](https://github.com/cubicecho/graphql-casl/blob/ed82a9046fc4ac9d5742d2e46083d2efdcb3c35f/packages/graphql-casl/src/rules.ts#L402)

Narrows a [Rule](../wiki/index.TypeAlias.Rule) to a [CheckableRule](../wiki/index.Interface.CheckableRule). The combinators use this to
reject an un-combinable operand at construction time rather than at request
time.

## Parameters

### value

`unknown`

## Returns

`value is CheckableRule`
