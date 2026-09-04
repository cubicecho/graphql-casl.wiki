# Function: createTyped()

```ts
function createTyped<TMap>(): <K>(type, attrs) => TMap[K] & {
  __typename: K;
};
```

Defined in: [packages/graphql-casl/src/subjects.ts:99](https://github.com/cubicecho/graphql-casl/blob/ed82a9046fc4ac9d5742d2e46083d2efdcb3c35f/packages/graphql-casl/src/subjects.ts#L99)

Returns a `typed(type, attrs)` helper bound to a specific subject map.

Call once at the app level to tag plain objects with a required `__typename`
so CASL can classify them — both at runtime (`detectSubjectType`) and at the
type level, where the narrowed `__typename` makes the object satisfy a typed
`GraphQLAbility`'s `can`/`cannot` subject parameter.

## Type Parameters

### TMap

`TMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.

## Returns

\<`K`\>(`type`, `attrs`) => `TMap`\[`K`\] & \{
  `__typename`: `K`;
\}

## Example

```ts
const typed = createTyped<AppSubjectMap>();
ability.can('update', typed('User', { id: targetId }));
```
