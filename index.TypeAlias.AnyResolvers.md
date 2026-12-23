# Type Alias: AnyResolvers

```ts
type AnyResolvers = Record<string, Record<string, unknown>>;
```

Defined in: [packages/graphql-casl/src/rules.ts:507](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/rules.ts#L507)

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
