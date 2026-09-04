# Type Alias: Scopable\<TSubjectMap\>

```ts
type Scopable<TSubjectMap> = 
  | RequireCan<TSubjectMap>
| RequireCanBare<TSubjectMap>;
```

Defined in: [packages/graphql-casl/src/scoping.ts:84](https://github.com/cubicecho/graphql-casl/blob/eff66202c6c35f55140c7d5a92246029907d9437/packages/graphql-casl/src/scoping.ts#L84)

A `requireCan` from `createCan`, in either of its two shapes.

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>
