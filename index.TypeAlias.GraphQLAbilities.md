# Type Alias: GraphQLAbilities\<TSubjectMap\>

```ts
type GraphQLAbilities<TSubjectMap> = 
  | { [K in keyof TSubjectMap & string]: [Action, Tagged<K, TSubjectMap[K]> | K] }[keyof TSubjectMap & string]
  | [Action, "all"];
```

Defined in: [packages/graphql-casl/src/graphqlAbility.ts:35](https://github.com/cubicecho/graphql-casl/blob/de41722187f9305f10bc7dd79c22f0365a379ad0/packages/graphql-casl/src/graphqlAbility.ts#L35)

The CASL ability-tuple union derived from a [SubjectMap](../wiki/index.TypeAlias.SubjectMap): each subject
name `K` is paired with both its `__typename`-tagged object type and the bare
string literal, plus a `[Action, 'all']` member for `manage`/`all`-style rules.

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.
