# Function: createSubjects()

```ts
function createSubjects<TMap>(): <T>(map) => T;
```

Defined in: [subjects.ts:26](https://github.com/vantreeseba/graphql-casl/blob/8589d9f7c9abc8e610c9309ad100609e5f694951/src/subjects.ts#L26)

Returns a helper that validates a subject-name const object against the keys
of `TMap`.

The object's keys must exactly cover the derived domain type names — TypeScript
errors if any are missing or misspelled. Values equal keys so each entry can be
used directly in CASL calls.

## Type Parameters

### TMap

`TMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.

## Returns

\<`T`\>(`map`) => `T`

## Example

```ts
const Subject = createSubjects<AppSubjectMap>()({
  User: 'User', Note: 'Note', Org: 'Org', OrgMember: 'OrgMember',
} as const);

ability.can('read', Subject.User); // typed literal 'User', not plain string
```
