# Type Alias: GraphQLAbilityOptions\<TSubjectMap\>

```ts
type GraphQLAbilityOptions<TSubjectMap> = Partial<AbilityOptionsOf<GraphQLAbility<TSubjectMap>>>;
```

Defined in: [packages/graphql-casl/src/graphqlAbility.ts:66](https://github.com/cubicecho/graphql-casl/blob/212c3f55da85fc84a791eaf163b9bd1de34ff4a0/packages/graphql-casl/src/graphqlAbility.ts#L66)

Options accepted by [buildGraphQLAbility](../wiki/index.Function.buildGraphQLAbility) / the builder's `build()`.

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>
