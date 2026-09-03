# Function: isCheckableRule()

```ts
function isCheckableRule(value): value is CheckableRule;
```

Defined in: [packages/graphql-casl/src/rules.ts:260](https://github.com/cubicecho/graphql-casl/blob/212c3f55da85fc84a791eaf163b9bd1de34ff4a0/packages/graphql-casl/src/rules.ts#L260)

Narrows a [Rule](../wiki/index.TypeAlias.Rule) to a [CheckableRule](../wiki/index.Interface.CheckableRule). The combinators use this to
reject an un-combinable operand at construction time rather than at request
time.

## Parameters

### value

`unknown`

## Returns

`value is CheckableRule`
