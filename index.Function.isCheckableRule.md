# Function: isCheckableRule()

```ts
function isCheckableRule(value): value is CheckableRule;
```

Defined in: [packages/graphql-casl/src/rules.ts:504](https://github.com/cubicecho/graphql-casl/blob/a6216e1842c40c2642bf4f5a20cdbeb46aa8655e/packages/graphql-casl/src/rules.ts#L504)

Narrows a [Rule](../wiki/index.TypeAlias.Rule) to a [CheckableRule](../wiki/index.Interface.CheckableRule). The combinators use this to
reject an un-combinable operand at construction time rather than at request
time.

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is CheckableRule`

`true` when it was built by `rule()` or a combinator.
