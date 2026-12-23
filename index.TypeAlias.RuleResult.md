# Type Alias: RuleResult

```ts
type RuleResult = boolean | string | Error;
```

Defined in: [packages/graphql-casl/src/rules.ts:56](https://github.com/cubicecho/graphql-casl/blob/04ac36159db98db641cbb4b212c79bf5b809e961/packages/graphql-casl/src/rules.ts#L56)

What a [Check](../wiki/index.TypeAlias.Check) may return.

## Remarks

`true` allows the field. `false` denies it with the default `Forbidden`
error, a `string` denies it with that message, and an `Error` is thrown as-is
— so a check can supply its own `GraphQLError` with extensions and a code.

A [Check](../wiki/index.TypeAlias.Check)'s `context` is `any`, so a value outside this union can still
reach here — `ctx.auth?.root` is `any`, and `undefined` at runtime. Any such
value is read for its truthiness, which makes `undefined` and `null` deny with
the default `Forbidden` rather than crash. Return a `boolean` to stay on
contract; the coercion is a safety net, not a second supported form.
