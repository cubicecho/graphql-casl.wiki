# Type Alias: GraphQLAbility\<TSubjectMap\>

```ts
type GraphQLAbility<TSubjectMap> = MongoAbility<GraphQLAbilities<TSubjectMap>>;
```

Defined in: [packages/graphql-casl/src/graphqlAbility.ts:49](https://github.com/cubicecho/graphql-casl/blob/1b0e9fc68748305667a8151ab347d30f737eae72/packages/graphql-casl/src/graphqlAbility.ts#L49)

A CASL [MongoAbility](https://casl.js.org) whose conditions are
statically typed against your schema. `can('update', 'Note', { userId })` only
accepts fields that exist on `Note`, and conditions use the standard CASL
mongo-query operators (`$eq`/`$ne`/`$in`/`$nin`/`$gt`/`$gte`/`$lt`/`$lte`/…).

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.
