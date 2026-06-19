# Type Alias: RequireCan\<TSubjectMap\>

```ts
type RequireCan<TSubjectMap> = <K, TArgs>(action, subject, getSubjectData?) => Rule;
```

Defined in: [createCan.ts:33](https://github.com/vantreeseba/graphql-casl/blob/732e4f05ffe619f23dbd31418bb136547fac4a8b/packages/graphql-casl/src/createCan.ts#L33)

The rule builder returned by [createCan](../wiki/Function.createCan) when a `buildSubject` tagger is
provided. Supports both bare-subject checks and condition checks where the
subject instance is built from resolver args via `getSubjectData`.

The subject name `K` narrows `getSubjectData`'s return to that subject's fields
(`Partial<TSubjectMap[K]>`); annotate `getSubjectData`'s `args` parameter with
your generated `*Args` type to type the extraction end to end.

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.

## Type Parameters

### K

`K` *extends* keyof `TSubjectMap` & `string`

### TArgs

`TArgs` *extends* `Record`\<`string`, `unknown`\> = `Record`\<`string`, `unknown`\>

## Parameters

### action

[`Action`](../wiki/TypeAlias.Action)

### subject

`K`

### getSubjectData?

(`args`) => `Partial`\<`TSubjectMap`\[`K`\]\>

## Returns

[`Rule`](../wiki/TypeAlias.Rule)
