# Type Alias: Scopable\<TSubjectMap\>

```ts
type Scopable<TSubjectMap> = 
  | RequireCan<TSubjectMap>
| RequireCanBare<TSubjectMap>;
```

Defined in: [packages/graphql-casl/src/scoping.ts:96](https://github.com/cubicecho/graphql-casl/blob/04ac36159db98db641cbb4b212c79bf5b809e961/packages/graphql-casl/src/scoping.ts#L96)

A `requireCan` from `createCan`, in either of its two shapes.

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>
