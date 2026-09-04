# Type Alias: Subjects\<TMap\>

```ts
type Subjects<TMap> = { readonly [K in string & keyof TMap]: K };
```

Defined in: [packages/graphql-casl/src/subjects.ts:14](https://github.com/cubicecho/graphql-casl/blob/ed82a9046fc4ac9d5742d2e46083d2efdcb3c35f/packages/graphql-casl/src/subjects.ts#L14)

A subject-name namespace: every key of `TMap` mapped to its own name as a
string literal. `Subject.User` has type `'User'`, not `string`.

## Type Parameters

### TMap

`TMap`

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.
