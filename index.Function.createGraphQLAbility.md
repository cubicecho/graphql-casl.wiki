# Function: createGraphQLAbility()

```ts
function createGraphQLAbility<TSubjectMap>(): AbilityBuilder<GraphQLAbility<TSubjectMap>>;
```

Defined in: [packages/graphql-casl/src/graphqlAbility.ts:159](https://github.com/cubicecho/graphql-casl/blob/20c235410c326cc3fc5824539e4d743630e841ea/packages/graphql-casl/src/graphqlAbility.ts#L159)

Creates a CASL `AbilityBuilder` typed against your [SubjectMap](../wiki/index.TypeAlias.SubjectMap), with
`__typename` detection applied by `build()` (the mongo conditions matcher is
built in).

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.

## Returns

`AbilityBuilder`\<[`GraphQLAbility`](../wiki/index.TypeAlias.GraphQLAbility)\<`TSubjectMap`\>\>

A typed `AbilityBuilder` whose `build()` wires the GraphQL defaults.

## Remarks

The returned builder's `can` / `cannot` type their conditions per subject (see
[GraphQLAbility](../wiki/index.TypeAlias.GraphQLAbility)). Read `builder.rules` (or `ability.rules`) to persist
the rules and later rehydrate them with [buildGraphQLAbility](../wiki/index.Function.buildGraphQLAbility).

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
