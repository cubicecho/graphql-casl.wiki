# Type Alias: GraphQLAbilityOptions\<TSubjectMap\>

```ts
type GraphQLAbilityOptions<TSubjectMap> = Partial<AbilityOptionsOf<GraphQLAbility<TSubjectMap>>>;
```

Defined in: [packages/graphql-casl/src/graphqlAbility.ts:66](https://github.com/cubicecho/graphql-casl/blob/e519d3b47f5e488543d34fbf7b89daf35414fe80/packages/graphql-casl/src/graphqlAbility.ts#L66)

Options accepted by [buildGraphQLAbility](../wiki/index.Function.buildGraphQLAbility) / the builder's `build()`.

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>
