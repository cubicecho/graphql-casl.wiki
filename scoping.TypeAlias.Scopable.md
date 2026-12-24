# Type Alias: Scopable\<TSubjectMap\>

```ts
type Scopable<TSubjectMap> = 
  | RequireCan<TSubjectMap>
| RequireCanBare<TSubjectMap>;
```

Defined in: [packages/graphql-casl/src/scoping.ts:65](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/scoping.ts#L65)

A `requireCan` from `createCan`, in either of its two shapes.

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>
