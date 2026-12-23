# Interface: RuleOptions

Defined in: [packages/graphql-casl/src/rules.ts:370](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/rules.ts#L370)

Options for [rule](../wiki/index.Function.rule).

## Properties

### cache?

```ts
optional cache?: 
  | CacheMode
  | CacheKey;
```

Defined in: [packages/graphql-casl/src/rules.ts:382](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/rules.ts#L382)

Reuses the check's answer within a request: a [CacheMode](../wiki/index.Variable.CacheMode), or a [CacheKey](../wiki/index.TypeAlias.CacheKey) function.

#### Default Value

`'no_cache'`

***

### name?

```ts
optional name?: string;
```

Defined in: [packages/graphql-casl/src/rules.ts:376](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/rules.ts#L376)

Labels the rule in combinator error messages.

#### Default Value

the check's own `name`
