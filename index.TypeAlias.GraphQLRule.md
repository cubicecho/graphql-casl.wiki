# Type Alias: GraphQLRule\<TSubjectMap\>

```ts
type GraphQLRule<TSubjectMap> = RawRuleOf<GraphQLAbility<TSubjectMap>>;
```

Defined in: [packages/graphql-casl/src/graphqlAbility.ts:61](https://github.com/cubicecho/graphql-casl/blob/d005822ac764564437f453e4fffa5375d40a30f6/packages/graphql-casl/src/graphqlAbility.ts#L61)

A single serializable permission rule for a [GraphQLAbility](../wiki/index.TypeAlias.GraphQLAbility). This is a
plain JSON object (`action`, `subject`, optional `conditions`, `inverted`,
`fields`, `reason`), so a set of rules can be persisted in a database and
rehydrated with [buildGraphQLAbility](../wiki/index.Function.buildGraphQLAbility) at app start.

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.
