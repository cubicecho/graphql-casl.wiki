# Interface: CanRuleOptions

Defined in: [packages/graphql-casl/src/createCan.ts:284](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/createCan.ts#L284)

Options for one rule built by a [RequireCan](../wiki/index.Interface.RequireCan) builder.

## Properties

### cache?

```ts
optional cache?: 
  | CacheMode
  | CacheKey;
```

Defined in: [packages/graphql-casl/src/createCan.ts:294](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/createCan.ts#L294)

Reuses the rule's verdict within a request: a [CacheMode](../wiki/index.Variable.CacheMode), or a [CacheKey](../wiki/index.TypeAlias.CacheKey) function.

#### Default Value

`'no_cache'`

#### Remarks

A bare-subject check is already answered once per ability, so this is for the conditioned form.
`'strict'` evaluates the conditions once per parent row, whatever number of its fields are selected.
