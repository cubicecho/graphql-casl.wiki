# Type Alias: GraphQLAbilityOptions\<TSubjectMap\>

```ts
type GraphQLAbilityOptions<TSubjectMap> = Partial<AbilityOptionsOf<GraphQLAbility<TSubjectMap>>>;
```

Defined in: [packages/graphql-casl/src/graphqlAbility.ts:66](https://github.com/cubicecho/graphql-casl/blob/7292fe429cf850d0e6b2c279543329971bcc01b5/packages/graphql-casl/src/graphqlAbility.ts#L66)

Options accepted by [buildGraphQLAbility](../wiki/index.Function.buildGraphQLAbility) / the builder's `build()`.

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>
