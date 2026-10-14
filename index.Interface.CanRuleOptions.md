# Interface: CanRuleOptions

Defined in: [packages/graphql-casl/src/createCan.ts:353](https://github.com/cubicecho/graphql-casl/blob/a6216e1842c40c2642bf4f5a20cdbeb46aa8655e/packages/graphql-casl/src/createCan.ts#L353)

Options for one rule built by a [RequireCan](../wiki/index.Interface.RequireCan) builder.

## Properties

### cache?

```ts
optional cache?: 
  | CacheMode
  | CacheKey;
```

Defined in: [packages/graphql-casl/src/createCan.ts:368](https://github.com/cubicecho/graphql-casl/blob/a6216e1842c40c2642bf4f5a20cdbeb46aa8655e/packages/graphql-casl/src/createCan.ts#L368)

Reuses the rule's verdict within a request — a [CacheMode](../wiki/index.Variable.CacheMode), or a
[CacheKey](../wiki/index.TypeAlias.CacheKey) function.

#### Remarks

Default `'no_cache'`.

A bare-subject check is already answered once per ability, so this is for
the conditioned form: `'strict'` evaluates the CASL conditions once per
parent row rather than once per selected field of it, which on a list of
100 rows with 5 guarded fields is 100 condition matches instead of 500.
Reach for it when `getSubjectData` reads only `parent` and `args`, which
is what `'strict'` keys on.
