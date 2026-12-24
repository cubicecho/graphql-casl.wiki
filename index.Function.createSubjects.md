# ~~Function: createSubjects()~~

```ts
function createSubjects<TMap>(): <T>(map) => T;
```

Defined in: [packages/graphql-casl/src/subjects.ts:57](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/subjects.ts#L57)

Returns a helper that checks a subject-name const object against the keys of `TMap`.

## Type Parameters

### TMap

`TMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.

## Returns

A function that returns the object it is given.

\<`T`\>(`map`) => `T`

## Deprecated

Use [subjectsOf](../wiki/index.Function.subjectsOf), which needs no object to keep in step with the schema.

## Remarks

The object's keys must cover the derived type names exactly, interfaces and unions included. It is not
scheduled for removal.

## Example

```ts
const Subject = createSubjects<AppSubjectMap>()({
  User: 'User', Note: 'Note', Org: 'Org', OrgMember: 'OrgMember',
} as const);

ability.can('read', Subject.User); // typed literal 'User', not plain string
```
