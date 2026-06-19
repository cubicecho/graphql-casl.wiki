# Type Alias: BuildSubject\<TSubjectMap\>

```ts
type BuildSubject<TSubjectMap> = <K>(type, attrs) => unknown;
```

Defined in: [createCan.ts:15](https://github.com/vantreeseba/graphql-casl/blob/732e4f05ffe619f23dbd31418bb136547fac4a8b/packages/graphql-casl/src/createCan.ts#L15)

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
