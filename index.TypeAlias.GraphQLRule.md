# Type Alias: GraphQLRule\<TSubjectMap\>

```ts
type GraphQLRule<TSubjectMap> = RawRuleOf<GraphQLAbility<TSubjectMap>>;
```

Defined in: [packages/graphql-casl/src/graphqlAbility.ts:61](https://github.com/cubicecho/graphql-casl/blob/eb06d54bb68d8b04075dbba546da61d364b28b48/packages/graphql-casl/src/graphqlAbility.ts#L61)

A single serializable permission rule for a [GraphQLAbility](../wiki/index.TypeAlias.GraphQLAbility). This is a
plain JSON object (`action`, `subject`, optional `conditions`, `inverted`,
`fields`, `reason`), so a set of rules can be persisted in a database and
rehydrated with [buildGraphQLAbility](../wiki/index.Function.buildGraphQLAbility) at app start.

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.
