# Interface: ValidateGraphQLRulesOptions

Defined in: [packages/graphql-casl/src/validateGraphQLRules.ts:30](https://github.com/cubicecho/graphql-casl/blob/7292fe429cf850d0e6b2c279543329971bcc01b5/packages/graphql-casl/src/validateGraphQLRules.ts#L30)

Options for [validateGraphQLRules](../wiki/index.Function.validateGraphQLRules).

## Properties

### conditionFields?

```ts
readonly optional conditionFields?: "schema" | "none";
```

Defined in: [packages/graphql-casl/src/validateGraphQLRules.ts:44](https://github.com/cubicecho/graphql-casl/blob/7292fe429cf850d0e6b2c279543329971bcc01b5/packages/graphql-casl/src/validateGraphQLRules.ts#L44)

Whether a condition's field names are checked against the subject type.

`'schema'` (the default) requires every path in `conditions` to name a
field of the subject — and, for a dotted path, a field of each type along
the way. `'none'` checks only the shape of the conditions (the operators,
`$and`/`$or`/`$nor` groups) and lets any field name through.

Use `'none'` when subjects are database models rather than GraphQL types —
codegen `mappers`, say — and a rule legitimately conditions on a column the
schema does not expose. Subject and `fields` names are always checked;
those *are* schema names.
