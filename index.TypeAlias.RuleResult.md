# Type Alias: RuleResult

```ts
type RuleResult = boolean | string | Error;
```

Defined in: [packages/graphql-casl/src/rules.ts:43](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/rules.ts#L43)

What a [Check](../wiki/index.TypeAlias.Check) may return.

## Remarks

`true` allows the field. `false` denies it with `Forbidden`, a `string` denies it with that message, and
an `Error` is thrown as it is. Any other value that slips past the types is read for its truthiness, so
`undefined` and `null` deny.
