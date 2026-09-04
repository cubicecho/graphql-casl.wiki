# Interface: RuleOptions

Defined in: [packages/graphql-casl/src/rules.ts:326](https://github.com/cubicecho/graphql-casl/blob/efc87ca7b1604b6a6bec65adaf1c86b41095fdd8/packages/graphql-casl/src/rules.ts#L326)

Options for [rule](../wiki/index.Function.rule).

## Properties

### cache?

```ts
optional cache?: 
  | CacheMode
  | CacheKey;
```

Defined in: [packages/graphql-casl/src/rules.ts:333](https://github.com/cubicecho/graphql-casl/blob/efc87ca7b1604b6a6bec65adaf1c86b41095fdd8/packages/graphql-casl/src/rules.ts#L333)

Reuses the check's answer within a request: a [CacheMode](../wiki/index.TypeAlias.CacheMode), or a
[CacheKey](../wiki/index.TypeAlias.CacheKey) function for a key of your own. Default `'no_cache'`.

***

### name?

```ts
optional name?: string;
```

Defined in: [packages/graphql-casl/src/rules.ts:328](https://github.com/cubicecho/graphql-casl/blob/efc87ca7b1604b6a6bec65adaf1c86b41095fdd8/packages/graphql-casl/src/rules.ts#L328)

Labels the rule in combinator error messages. Defaults to the check's name.
