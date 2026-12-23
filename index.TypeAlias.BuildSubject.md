# Type Alias: BuildSubject\<TSubjectMap\>

```ts
type BuildSubject<TSubjectMap> = <K>(type, attrs) => unknown;
```

Defined in: [packages/graphql-casl/src/createCan.ts:187](https://github.com/cubicecho/graphql-casl/blob/04ac36159db98db641cbb4b212c79bf5b809e961/packages/graphql-casl/src/createCan.ts#L187)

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
