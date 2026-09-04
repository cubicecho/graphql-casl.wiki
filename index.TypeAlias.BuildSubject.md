# Type Alias: BuildSubject\<TSubjectMap\>

```ts
type BuildSubject<TSubjectMap> = <K>(type, attrs) => unknown;
```

Defined in: [packages/graphql-casl/src/createCan.ts:145](https://github.com/cubicecho/graphql-casl/blob/e3183f787462e8b331fd86d208bc57e6309c9e48/packages/graphql-casl/src/createCan.ts#L145)

A subject tagger, typically `createTyped`'s `typed`: turns a subject name plus
field values into a `__typename`-tagged instance CASL can classify.

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.

## Type Parameters

### K

`K` *extends* keyof `TSubjectMap` & `string`

## Parameters

### type

`K`

### attrs

`Partial`\<`TSubjectMap`\[`K`\]\>

## Returns

`unknown`
