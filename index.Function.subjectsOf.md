# Function: subjectsOf()

```ts
function subjectsOf<TMap>(): Subjects<TMap>;
```

Defined in: [packages/graphql-casl/src/subjects.ts:30](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/subjects.ts#L30)

Returns a [Subjects](../wiki/index.TypeAlias.Subjects) namespace for `TMap`: autocompleted, typo-proof subject names.

## Type Parameters

### TMap

`TMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.

## Returns

[`Subjects`](../wiki/index.TypeAlias.Subjects)\<`TMap`\>

A namespace mapping each subject name to itself.

## Remarks

Every API that takes a subject name also accepts the bare string literal and checks it as strictly. The
object is a `Proxy` that answers every property with its own name, so it cannot be enumerated, spread or
serialized.

## Example

```ts
const Subject = subjectsOf<AppSubjectMap>();

ability.can('read', Subject.User); // typed literal 'User', not plain string
Subject.Uesr;                      // compile error: no such property
```
