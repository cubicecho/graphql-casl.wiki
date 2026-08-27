# Type Alias: Scopable\<TSubjectMap\>

```ts
type Scopable<TSubjectMap> = 
  | RequireCan<TSubjectMap>
| RequireCanBare<TSubjectMap>;
```

Defined in: [packages/graphql-casl/src/scoping.ts:76](https://github.com/cubicecho/graphql-casl/blob/1b0e9fc68748305667a8151ab347d30f737eae72/packages/graphql-casl/src/scoping.ts#L76)

A `requireCan` from `createCan`, in either of its two shapes.

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>
