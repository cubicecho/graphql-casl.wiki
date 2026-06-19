# Type Alias: GraphQLRule\<TSubjectMap\>

```ts
type GraphQLRule<TSubjectMap> = RawRuleOf<GraphQLAbility<TSubjectMap>>;
```

Defined in: [graphqlAbility.ts:61](https://github.com/vantreeseba/graphql-casl/blob/732e4f05ffe619f23dbd31418bb136547fac4a8b/packages/graphql-casl/src/graphqlAbility.ts#L61)

A single serializable permission rule for a [GraphQLAbility](../wiki/TypeAlias.GraphQLAbility). This is a
plain JSON object (`action`, `subject`, optional `conditions`, `inverted`,
`fields`, `reason`), so a set of rules can be persisted in a database and
rehydrated with [buildGraphQLAbility](../wiki/Function.buildGraphQLAbility) at app start.

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.
