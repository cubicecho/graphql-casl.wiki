# Function: createTyped()

```ts
function createTyped<TMap>(): <K>(type, attrs) => TMap[keyof TMap];
```

Defined in: [subjects.ts:45](https://github.com/vantreeseba/graphql-casl/blob/7418b40ee50342f0237dcfeb29e3254fd423a673/src/subjects.ts#L45)

Returns a `typed(type, attrs)` helper bound to a specific subject map.

Call once at the app level to tag plain objects with `__typename` so CASL's
`detectSubjectType` (see `abilityOptions`) can resolve them at runtime.

## Type Parameters

### TMap

`TMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.

## Returns

\<`K`\>(`type`, `attrs`) => `TMap`\[keyof `TMap`\]

## Example

```ts
const typed = createTyped<AppSubjectMap>();
ability.can('update', typed('User', { id: targetId }));
```
