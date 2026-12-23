# Variable: CacheMode

```ts
const CacheMode: {
  Contextual: "contextual";
  NoCache: "no_cache";
  Strict: "strict";
};
```

Defined in: [packages/graphql-casl/src/rules.ts:168](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/rules.ts#L168)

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
