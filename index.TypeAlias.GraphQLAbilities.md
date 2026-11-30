# Type Alias: GraphQLAbilities\<TSubjectMap\>

```ts
type GraphQLAbilities<TSubjectMap> = 
  | { [K in keyof TSubjectMap & string]: [Action, Tagged<K, TSubjectMap[K]> | K] }[keyof TSubjectMap & string]
  | [Action, "all"];
```

Defined in: [packages/graphql-casl/src/graphqlAbility.ts:38](https://github.com/cubicecho/graphql-casl/blob/20c235410c326cc3fc5824539e4d743630e841ea/packages/graphql-casl/src/graphqlAbility.ts#L38)

The CASL ability-tuple union derived from a [SubjectMap](../wiki/index.TypeAlias.SubjectMap): each subject
name `K` is paired with both its `__typename`-tagged object type and the bare
string literal, plus a `[Action, 'all']` member for `manage`/`all`-style rules.

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.
