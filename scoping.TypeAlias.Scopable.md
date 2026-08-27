# Type Alias: Scopable\<TSubjectMap\>

```ts
type Scopable<TSubjectMap> = 
  | RequireCan<TSubjectMap>
| RequireCanBare<TSubjectMap>;
```

Defined in: [packages/graphql-casl/src/scoping.ts:76](https://github.com/cubicecho/graphql-casl/blob/ac2ca872c60e4bbf7f6e70c208bc9c87ffb87f5a/packages/graphql-casl/src/scoping.ts#L76)

A `requireCan` from `createCan`, in either of its two shapes.

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>
