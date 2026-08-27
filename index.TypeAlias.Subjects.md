# Type Alias: Subjects\<TMap\>

```ts
type Subjects<TMap> = { readonly [K in string & keyof TMap]: K };
```

Defined in: [packages/graphql-casl/src/subjects.ts:14](https://github.com/cubicecho/graphql-casl/blob/eb06d54bb68d8b04075dbba546da61d364b28b48/packages/graphql-casl/src/subjects.ts#L14)

A subject-name namespace: every key of `TMap` mapped to its own name as a
string literal. `Subject.User` has type `'User'`, not `string`.

## Type Parameters

### TMap

`TMap`

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.
