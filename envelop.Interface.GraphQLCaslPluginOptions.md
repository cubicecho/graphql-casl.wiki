# Interface: GraphQLCaslPluginOptions\<TResolvers\>

Defined in: [packages/graphql-casl/src/envelop.ts:51](https://github.com/cubicecho/graphql-casl/blob/eff66202c6c35f55140c7d5a92246029907d9437/packages/graphql-casl/src/envelop.ts#L51)

Options for [useGraphQLCasl](../wiki/envelop.Function.useGraphQLCasl): the permissions map, plus every option
[\`applyPermissions\`](../wiki/index.Interface.ApplyPermissionsOptions) accepts.

## Extends

- `Omit`\<[`ApplyPermissionsOptions`](../wiki/index.Interface.ApplyPermissionsOptions), `"inPlace"`\>

## Type Parameters

### TResolvers

`TResolvers`

Your generated `Resolvers` type.

## Properties

### allowExternalErrors?

```ts
optional allowExternalErrors?: boolean;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:772](https://github.com/cubicecho/graphql-casl/blob/eff66202c6c35f55140c7d5a92246029907d9437/packages/graphql-casl/src/applyPermissions.ts#L772)

Whether an error thrown by the *resolver* of a permitted field reaches the
client unchanged. Defaults to `true`.

Setting it to `false` replaces those errors with `fallbackError`, so an
internal failure — a database message, a stack-revealing library error —
cannot leak through a guarded field. It has no effect without a
`fallbackError` to replace them with.

**This default is the opposite of `graphql-shield`'s**, which masks by
default. Masking is the safer behaviour, but it is not what this library has
done since 1.0, and silently swallowing resolver errors on upgrade would be
worse than leaving the choice explicit. Set it to `false` deliberately.

#### Inherited from

[`ApplyPermissionsOptions`](../wiki/index.Interface.ApplyPermissionsOptions).[`allowExternalErrors`](../wiki/index.Interface.ApplyPermissionsOptions#allowexternalerrors)

***

### debug?

```ts
optional debug?: boolean;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:786](https://github.com/cubicecho/graphql-casl/blob/eff66202c6c35f55140c7d5a92246029907d9437/packages/graphql-casl/src/applyPermissions.ts#L786)

Whether an error raised *inside a rule* is rethrown untouched. Defaults to
`false`.

A rule that breaks — a `getAbility` that throws, a check with a bug — is not
a denial, but it arrives as a thrown error just like one, so in production it
is treated as a failure to authorize. That makes it indistinguishable from a
legitimate `Forbidden` while debugging. `debug: true` lets it through with
its original message and stack.

Note this only bypasses `fallbackError`; the rule still denied the field.

#### Inherited from

[`ApplyPermissionsOptions`](../wiki/index.Interface.ApplyPermissionsOptions).[`debug`](../wiki/index.Interface.ApplyPermissionsOptions#debug)

***

### fallbackError?

```ts
optional fallbackError?: FallbackError;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:756](https://github.com/cubicecho/graphql-casl/blob/eff66202c6c35f55140c7d5a92246029907d9437/packages/graphql-casl/src/applyPermissions.ts#L756)

Replaces the error thrown by a denial that did not name its own.

`Error('Forbidden')` says nothing a client can act on and carries no code.
Supply a `GraphQLError` with `extensions.code`, a message, or a mapper that
builds one from the field being guarded.

A denial that *did* name its error — a check that returned a string or an
`Error`, or a CASL `cannot(...).because(...)` reason — is left alone. The
rule author was specific on purpose.

#### Example

```ts
fallbackError: (_err, _parent, _args, _ctx, info) =>
  new GraphQLError(`Not authorized to read ${info.parentType.name}.${info.fieldName}`, {
    extensions: { code: 'FORBIDDEN' },
  }),
```

#### Inherited from

[`ApplyPermissionsOptions`](../wiki/index.Interface.ApplyPermissionsOptions).[`fallbackError`](../wiki/index.Interface.ApplyPermissionsOptions#fallbackerror)

***

### fallbackRule?

```ts
optional fallbackRule?: Rule;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:735](https://github.com/cubicecho/graphql-casl/blob/eff66202c6c35f55140c7d5a92246029907d9437/packages/graphql-casl/src/applyPermissions.ts#L735)

Rule for every field no map entry covers — the deny-by-default switch.

Without it the map is a whitelist of what to guard, so a type or field it
does not name is left completely unguarded, and a field added to the schema
later ships unprotected. `fallbackRule: deny` inverts that: every field is
guarded unless the map says otherwise. Introspection is unaffected either
way.

This is the lowest-precedence entry — every map entry, wildcards included,
overrides it.

#### Inherited from

[`ApplyPermissionsOptions`](../wiki/index.Interface.ApplyPermissionsOptions).[`fallbackRule`](../wiki/index.Interface.ApplyPermissionsOptions#fallbackrule)

***

### maskDenials?

```ts
optional maskDenials?: boolean;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:812](https://github.com/cubicecho/graphql-casl/blob/eff66202c6c35f55140c7d5a92246029907d9437/packages/graphql-casl/src/applyPermissions.ts#L812)

Whether a denied field resolves to an empty value instead of raising an
error. Defaults to `false`.

A thrown denial propagates up the non-null chain: deny one field of
`todos: [Todo!]!` and the *entire* `data` payload becomes `null`, so an
unauthorized corner of a query destroys the authorized rest of it. Masking
makes partial responses usable — the denied field comes back as `null`, or
as `[]` where the field is a non-null list, and the rest of the response
survives.

The trade-off is that the client is no longer told *why* something is
missing: "you may not read this" and "this does not exist" become the same
response. That is a feature when the existence of the record is itself
privileged, and a support burden otherwise.

Two limits worth knowing:

- A non-null field that is not a list — `id: ID!` — has no value that
  satisfies it, so it still throws. Masking is bounded by the schema.
- Only *denials* are masked. A rule that threw a bug of its own, or a
  resolver that failed, still surfaces its error; silently nulling those
  would hide outages as permission decisions.

#### Inherited from

[`ApplyPermissionsOptions`](../wiki/index.Interface.ApplyPermissionsOptions).[`maskDenials`](../wiki/index.Interface.ApplyPermissionsOptions#maskdenials)

***

### permissions

```ts
permissions: PermissionsMap<TResolvers>;
```

Defined in: [packages/graphql-casl/src/envelop.ts:56](https://github.com/cubicecho/graphql-casl/blob/eff66202c6c35f55140c7d5a92246029907d9437/packages/graphql-casl/src/envelop.ts#L56)

The map to enforce. Validated against the schema when the schema arrives.
