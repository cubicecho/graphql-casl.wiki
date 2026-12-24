# Type Alias: GraphQLRule\<TSubjectMap\>

```ts
type GraphQLRule<TSubjectMap> = RawRuleOf<GraphQLAbility<TSubjectMap>>;
```

Defined in: [packages/graphql-casl/src/graphqlAbility.ts:57](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/graphqlAbility.ts#L57)

One serializable permission rule for a [GraphQLAbility](../wiki/index.TypeAlias.GraphQLAbility).

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.

## Remarks

It is a plain JSON object, so rules can be stored in a database and rebuilt with
[buildGraphQLAbility](../wiki/index.Function.buildGraphQLAbility).
