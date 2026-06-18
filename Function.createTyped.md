# Function: createTyped()

```ts
function createTyped<TMap>(): <K>(type, attrs) => TMap[K];
```

Defined in: [subjects.ts:45](https://github.com/vantreeseba/graphql-casl/blob/9516676a12fa4b5e9757f518dc6a2965e4a09585/src/subjects.ts#L45)

Returns a `typed(type, attrs)` helper bound to a specific subject map.

Call once at the app level to tag plain objects with `__typename` so CASL's
`detectSubjectType` (see `abilityOptions`) can resolve them at runtime.

## Type Parameters

### TMap

`TMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.

## Returns

\<`K`\>(`type`, `attrs`) => `TMap`\[`K`\]

## Example

```ts
const typed = createTyped<AppSubjectMap>();
ability.can('update', typed('User', { id: targetId }));
```
