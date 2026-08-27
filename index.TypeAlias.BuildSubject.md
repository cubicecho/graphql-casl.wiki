# Type Alias: BuildSubject\<TSubjectMap\>

```ts
type BuildSubject<TSubjectMap> = <K>(type, attrs) => unknown;
```

Defined in: [packages/graphql-casl/src/createCan.ts:123](https://github.com/cubicecho/graphql-casl/blob/eae739a1e708528fea7126208cd89f272d7d417d/packages/graphql-casl/src/createCan.ts#L123)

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
