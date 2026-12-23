# Function: createGraphQLAbility()

```ts
function createGraphQLAbility<TSubjectMap>(): AbilityBuilder<GraphQLAbility<TSubjectMap>>;
```

Defined in: [packages/graphql-casl/src/graphqlAbility.ts:143](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/graphqlAbility.ts#L143)

Creates a CASL `AbilityBuilder` typed against your [SubjectMap](../wiki/index.TypeAlias.SubjectMap).

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.

## Returns

`AbilityBuilder`\<[`GraphQLAbility`](../wiki/index.TypeAlias.GraphQLAbility)\<`TSubjectMap`\>\>

A typed `AbilityBuilder` whose `build()` adds `__typename` detection.

## Remarks

Store `builder.rules` or `ability.rules` to rebuild the ability later with [buildGraphQLAbility](../wiki/index.Function.buildGraphQLAbility).

## Example

```ts
function defineAbilitiesFor(userId: string | undefined) {
  const { can, build } = createGraphQLAbility<AppSubjectMap>();
  if (!userId) return build(); // no rules: everything denied
  can('read', 'Note');
  can('update', 'Note', { userId });                  // equality
  can('read', 'Note', { status: { $in: ['live'] } }); // operators
  return build();
}
```
