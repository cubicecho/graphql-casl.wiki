# Type Alias: FilterAdapter\<TFilter\>

```ts
type FilterAdapter<TFilter> = 
  | SkeletonAdapter<TFilter>
| LeafAdapter<TFilter>;
```

Defined in: [packages/graphql-casl/src/conditions.ts:126](https://github.com/cubicecho/graphql-casl/blob/1b0e9fc68748305667a8151ab347d30f737eae72/packages/graphql-casl/src/conditions.ts#L126)

Builds the filter dialect `accessibleBy` and argument scoping produce: either
a [SkeletonAdapter](../wiki/index.Interface.SkeletonAdapter) or a [LeafAdapter](../wiki/index.Interface.LeafAdapter).

## Type Parameters

### TFilter

`TFilter`

The filter type this dialect produces.
