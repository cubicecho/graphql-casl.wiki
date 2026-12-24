# Variable: CacheMode

```ts
const CacheMode: {
  Contextual: "contextual";
  NoCache: "no_cache";
  Strict: "strict";
};
```

Defined in: [packages/graphql-casl/src/rules.ts:168](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/rules.ts#L168)

How long one rule may reuse a check's answer.

## Type Declaration

### Contextual

```ts
readonly Contextual: "contextual" = 'contextual';
```

### NoCache

```ts
readonly NoCache: "no_cache" = 'no_cache';
```

### Strict

```ts
readonly Strict: "strict" = 'strict';
```

## Remarks

`'no_cache'` evaluates it every time. `'contextual'` evaluates it once per request, for an answer that
depends only on the context. `'strict'` evaluates it once per request for each parent and set of
arguments; the field name is not part of that key.
