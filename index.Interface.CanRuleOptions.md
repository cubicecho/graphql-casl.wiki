# Interface: CanRuleOptions

Defined in: [packages/graphql-casl/src/createCan.ts:284](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/createCan.ts#L284)

Options for one rule built by a [RequireCan](../wiki/index.Interface.RequireCan) builder.

## Properties

### cache?

```ts
optional cache?: 
  | CacheMode
  | CacheKey;
```

Defined in: [packages/graphql-casl/src/createCan.ts:294](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/createCan.ts#L294)

Reuses the rule's verdict within a request: a [CacheMode](../wiki/index.Variable.CacheMode), or a [CacheKey](../wiki/index.TypeAlias.CacheKey) function.

#### Default Value

`'no_cache'`

#### Remarks

A bare-subject check is already answered once per ability, so this is for the conditioned form.
`'strict'` evaluates the conditions once per parent row, whatever number of its fields are selected.
