# Type Alias: RuleResult

```ts
type RuleResult = boolean | string | Error;
```

Defined in: [packages/graphql-casl/src/rules.ts:42](https://github.com/cubicecho/graphql-casl/blob/71d46b3bf6df6700a13fdf2cbef296b182c73e6a/packages/graphql-casl/src/rules.ts#L42)

What a [Check](../wiki/index.TypeAlias.Check) may return.

`true` allows the field. `false` denies it with the default `Forbidden`
error, a `string` denies it with that message, and an `Error` is thrown as-is
— so a check can supply its own `GraphQLError` with extensions and a code.
