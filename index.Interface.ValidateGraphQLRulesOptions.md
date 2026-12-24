# Interface: ValidateGraphQLRulesOptions

Defined in: [packages/graphql-casl/src/validateGraphQLRules.ts:26](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/validateGraphQLRules.ts#L26)

Options for [validateGraphQLRules](../wiki/index.Function.validateGraphQLRules).

## Properties

### conditionFields?

```ts
readonly optional conditionFields?: "schema" | "none";
```

Defined in: [packages/graphql-casl/src/validateGraphQLRules.ts:37](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/validateGraphQLRules.ts#L37)

Whether a condition's field names are checked against the subject type.

#### Default Value

`'schema'`

#### Remarks

`'schema'` requires every path in `conditions` to name a field, along the whole dotted path. `'none'`
checks only the operators and lets any field name through, for subjects that are database models with
columns the schema does not expose. Subjects and `fields` are always checked.

***

### operators?

```ts
readonly optional operators?: "leaf" | "matcher";
```

Defined in: [packages/graphql-casl/src/validateGraphQLRules.ts:50](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/validateGraphQLRules.ts#L50)

Which condition operators a rule may use.

#### Default Value

`'matcher'`

#### Remarks

`'matcher'` accepts every operator CASL's matcher knows. `'leaf'` accepts only those a leaf filter
adapter is handed, so it also reports `$not`, `$mod` and `$options`; use it when `accessibleBy` or
`scopeArgs` folds the rules with a leaf adapter. Conditions under an `$elemMatch` are not held to the
shorter list.
