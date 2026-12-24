# Type Alias: FilterAdapter\<TFilter\>

```ts
type FilterAdapter<TFilter> = 
  | SkeletonAdapter<TFilter>
| LeafAdapter<TFilter>;
```

Defined in: [packages/graphql-casl/src/conditions.ts:112](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/conditions.ts#L112)

Builds the filter dialect `accessibleBy` and argument scoping produce: either
a [SkeletonAdapter](../wiki/index.Interface.SkeletonAdapter) or a [LeafAdapter](../wiki/index.Interface.LeafAdapter).

## Type Parameters

### TFilter

`TFilter`

The filter type this dialect produces.
