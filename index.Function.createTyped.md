# Function: createTyped()

```ts
function createTyped<TMap>(): <K>(type, attrs) => TMap[K] & {
  __typename: K;
};
```

Defined in: [packages/graphql-casl/src/subjects.ts:79](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/subjects.ts#L79)

Returns a `typed(type, attrs)` helper bound to a specific subject map.

## Type Parameters

### TMap

`TMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.

## Returns

The `typed` helper.

\<`K`\>(`type`, `attrs`) => `TMap`\[`K`\] & \{
  `__typename`: `K`;
\}

## Remarks

It tags a plain object with the `__typename` CASL classifies it by, at runtime and in the types. Call it
once at the app level.

## Example

```ts
const typed = createTyped<AppSubjectMap>();
ability.can('update', typed('User', { id: targetId }));
```
