# Type Alias: FilterAdapter\<TFilter\>

```ts
type FilterAdapter<TFilter> = 
  | SkeletonAdapter<TFilter>
| LeafAdapter<TFilter>;
```

Defined in: [packages/graphql-casl/src/conditions.ts:126](https://github.com/cubicecho/graphql-casl/blob/efd55fbff7d7bbfc2f39708c54a4b8b6ff132aa2/packages/graphql-casl/src/conditions.ts#L126)

Builds the filter dialect `accessibleBy` and argument scoping produce: either
a [SkeletonAdapter](../wiki/index.Interface.SkeletonAdapter) or a [LeafAdapter](../wiki/index.Interface.LeafAdapter).

## Type Parameters

### TFilter

`TFilter`

The filter type this dialect produces.
