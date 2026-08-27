# Function: createGraphQLAbility()

```ts
function createGraphQLAbility<TSubjectMap>(): AbilityBuilder<GraphQLAbility<TSubjectMap>>;
```

Defined in: [packages/graphql-casl/src/graphqlAbility.ts:149](https://github.com/cubicecho/graphql-casl/blob/71d46b3bf6df6700a13fdf2cbef296b182c73e6a/packages/graphql-casl/src/graphqlAbility.ts#L149)

Creates a CASL `AbilityBuilder` typed against your [SubjectMap](../wiki/index.TypeAlias.SubjectMap), with
`__typename` detection applied by `build()` (the mongo conditions matcher is
built in).

The returned builder's `can` / `cannot` type their conditions per subject (see
[GraphQLAbility](../wiki/index.TypeAlias.GraphQLAbility)). Read `builder.rules` (or `ability.rules`) to persist
the rules and later rehydrate them with [buildGraphQLAbility](../wiki/index.Function.buildGraphQLAbility).

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.

## Returns

`AbilityBuilder`\<[`GraphQLAbility`](../wiki/index.TypeAlias.GraphQLAbility)\<`TSubjectMap`\>\>

A typed `AbilityBuilder` whose `build()` wires the GraphQL defaults.

## Example

```ts
type AppSubjectMap = SubjectMap<Resolvers, ResolversTypes>;

function defineAbilitiesFor(userId: string | undefined) {
  const { can, cannot, build } = createGraphQLAbility<AppSubjectMap>();
  if (!userId) return build(); // no rules ⇒ everything denied
  can('read', 'Note');
  can('update', 'Note', { userId });                  // equality
  can('read', 'Note', { status: { $in: ['live'] } }); // operators
  return build();
}
```
