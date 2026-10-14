# Interface: RuleOptions

Defined in: [packages/graphql-casl/src/rules.ts:420](https://github.com/cubicecho/graphql-casl/blob/a6216e1842c40c2642bf4f5a20cdbeb46aa8655e/packages/graphql-casl/src/rules.ts#L420)

Options for [rule](../wiki/index.Function.rule).

## Properties

### cache?

```ts
optional cache?: 
  | CacheMode
  | CacheKey;
```

Defined in: [packages/graphql-casl/src/rules.ts:427](https://github.com/cubicecho/graphql-casl/blob/a6216e1842c40c2642bf4f5a20cdbeb46aa8655e/packages/graphql-casl/src/rules.ts#L427)

Reuses the check's answer within a request: a [CacheMode](../wiki/index.Variable.CacheMode), or a
[CacheKey](../wiki/index.TypeAlias.CacheKey) function for a key of your own. Default `'no_cache'`.

***

### name?

```ts
optional name?: string;
```

Defined in: [packages/graphql-casl/src/rules.ts:422](https://github.com/cubicecho/graphql-casl/blob/a6216e1842c40c2642bf4f5a20cdbeb46aa8655e/packages/graphql-casl/src/rules.ts#L422)

Labels the rule in combinator error messages. Defaults to the check's name.
