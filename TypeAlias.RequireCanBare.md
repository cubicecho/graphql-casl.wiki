# Type Alias: RequireCanBare\<TSubjectMap\>

```ts
type RequireCanBare<TSubjectMap> = <K>(action, subject) => Rule;
```

Defined in: [createCan.ts:51](https://github.com/vantreeseba/graphql-casl/blob/732e4f05ffe619f23dbd31418bb136547fac4a8b/packages/graphql-casl/src/createCan.ts#L51)

The rule builder returned by [createCan](../wiki/Function.createCan) when no `buildSubject` tagger is
provided. Only bare-subject checks are possible: `getSubjectData` is omitted
because, without a tagger, the built subject would carry no `__typename`, so
CASL could not classify it and every conditioned check would silently fail.
Pass a `buildSubject` to `createCan` to unlock condition checks.

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.

## Type Parameters

### K

`K` *extends* keyof `TSubjectMap` & `string`

## Parameters

### action

[`Action`](../wiki/TypeAlias.Action)

### subject

`K`

## Returns

[`Rule`](../wiki/TypeAlias.Rule)
