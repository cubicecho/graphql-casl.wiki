# Type Alias: AnyResolvers

```ts
type AnyResolvers = Record<string, Record<string, unknown>>;
```

Defined in: [packages/graphql-casl/src/rules.ts:507](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/rules.ts#L507)

The loose stand-in for a generated `Resolvers` type.

## Remarks

`PermissionsMap<AnyResolvers>` accepts any type and field name, so the map compiles without codegen.
`applyPermissions` still checks every key against the schema at startup. Swap in your generated
`Resolvers` to check the same map at compile time.

## Example

```ts
const permissions: PermissionsMap<AnyResolvers> = {
  Query: { notes: canUser(Actions.read, Subject.Note) },
};
```
