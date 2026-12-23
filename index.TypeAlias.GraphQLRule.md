# Type Alias: GraphQLRule\<TSubjectMap\>

```ts
type GraphQLRule<TSubjectMap> = RawRuleOf<GraphQLAbility<TSubjectMap>>;
```

Defined in: [packages/graphql-casl/src/graphqlAbility.ts:57](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/graphqlAbility.ts#L57)

One serializable permission rule for a [GraphQLAbility](../wiki/index.TypeAlias.GraphQLAbility).

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.

## Remarks

It is a plain JSON object, so rules can be stored in a database and rebuilt with
[buildGraphQLAbility](../wiki/index.Function.buildGraphQLAbility).
