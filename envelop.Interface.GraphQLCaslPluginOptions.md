# Interface: GraphQLCaslPluginOptions\<TResolvers\>

Defined in: [packages/graphql-casl/src/envelop.ts:54](https://github.com/cubicecho/graphql-casl/blob/ed82a9046fc4ac9d5742d2e46083d2efdcb3c35f/packages/graphql-casl/src/envelop.ts#L54)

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

Defined in: [packages/graphql-casl/src/applyPermissions.ts:1122](https://github.com/cubicecho/graphql-casl/blob/ed82a9046fc4ac9d5742d2e46083d2efdcb3c35f/packages/graphql-casl/src/applyPermissions.ts#L1122)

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

Defined in: [packages/graphql-casl/src/applyPermissions.ts:1136](https://github.com/cubicecho/graphql-casl/blob/ed82a9046fc4ac9d5742d2e46083d2efdcb3c35f/packages/graphql-casl/src/applyPermissions.ts#L1136)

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

Defined in: [packages/graphql-casl/src/applyPermissions.ts:1106](https://github.com/cubicecho/graphql-casl/blob/ed82a9046fc4ac9d5742d2e46083d2efdcb3c35f/packages/graphql-casl/src/applyPermissions.ts#L1106)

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

Defined in: [packages/graphql-casl/src/applyPermissions.ts:1085](https://github.com/cubicecho/graphql-casl/blob/ed82a9046fc4ac9d5742d2e46083d2efdcb3c35f/packages/graphql-casl/src/applyPermissions.ts#L1085)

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

Defined in: [packages/graphql-casl/src/applyPermissions.ts:1201](https://github.com/cubicecho/graphql-casl/blob/ed82a9046fc4ac9d5742d2e46083d2efdcb3c35f/packages/graphql-casl/src/applyPermissions.ts#L1201)

Shorthand for `onDeny: 'mask'`, from before [onDeny](../wiki/index.Interface.ApplyPermissionsOptions#ondeny) existed. Setting
the two to different things is rejected.

#### Inherited from

[`ApplyPermissionsOptions`](../wiki/index.Interface.ApplyPermissionsOptions).[`maskDenials`](../wiki/index.Interface.ApplyPermissionsOptions#maskdenials)

***

### onDeny?

```ts
optional onDeny?: DenialMode;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:1179](https://github.com/cubicecho/graphql-casl/blob/ed82a9046fc4ac9d5742d2e46083d2efdcb3c35f/packages/graphql-casl/src/applyPermissions.ts#L1179)

What a denied field does. Defaults to `'reject'`.

- `'reject'` throws the denial. GraphQL null propagation then applies: deny
  one field of `todos: [Todo!]!` and the *entire* `data` payload becomes
  `null`, so an unauthorized corner of a query destroys the authorized rest
  of it.
- `'filter'` resolves the denied field to `null`, or to `[]` where it is a
  non-null list, keeps executing, and reports the denial under the standard
  code [UNAUTHORIZED\_FIELD\_OR\_TYPE](../wiki/index.Variable.UNAUTHORIZED_FIELD_OR_TYPE) with the field's path — the
  partial-response contract Apollo Router's authorization directives set,
  so clients that handle those handle this. Where it lands is
  [report](../wiki/index.Interface.ApplyPermissionsOptions#report). `fallbackError` still rewords a generic denial first, and
  a denial that names its own code keeps it.
- `'mask'` resolves the field the same way and says nothing, so "you may
  not read this" and "this does not exist" become the same response. That
  is the point when the existence of a record is itself privileged, and a
  support burden otherwise.

Two limits bound both `'filter'` and `'mask'`:

- A non-null field that is not a list — `id: ID!` — has no value that
  satisfies it, so it still rejects (under the standard code with
  `'filter'`) and propagates to the nearest nullable ancestor, exactly as
  the router's do. Filtering is bounded by the schema.
- Only *denials* are filtered or masked. A rule that threw a bug of its
  own, or a resolver that failed, still surfaces its error; silently
  nulling those would hide outages as permission decisions.

Under `'filter'`, a denial the field cannot carry itself — a non-null list
resolved to `[]`, and everything under `report: 'extensions'` — is held per
request until [reportDenials](../wiki/index.Function.reportDenials) merges it into the result. The
`/envelop` entry point does that for you; under `applyPermissions`, call it
from your server's response hook. Without that call those denials are
silently masked, which is the one way `'filter'` degrades. The record keys
on the context value, so it must be an object; with any other context the
denial rejects instead.

The default stays `'reject'` for compatibility. `'filter'` is the better
choice for new code and is planned to become the default in 2.0.

#### Inherited from

[`ApplyPermissionsOptions`](../wiki/index.Interface.ApplyPermissionsOptions).[`onDeny`](../wiki/index.Interface.ApplyPermissionsOptions#ondeny)

***

### permissions

```ts
permissions: PermissionsMap<TResolvers>;
```

Defined in: [packages/graphql-casl/src/envelop.ts:59](https://github.com/cubicecho/graphql-casl/blob/ed82a9046fc4ac9d5742d2e46083d2efdcb3c35f/packages/graphql-casl/src/envelop.ts#L59)

The map to enforce. Validated against the schema when the schema arrives.

***

### report?

```ts
optional report?: DenialReport;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:1195](https://github.com/cubicecho/graphql-casl/blob/ed82a9046fc4ac9d5742d2e46083d2efdcb3c35f/packages/graphql-casl/src/applyPermissions.ts#L1195)

Where a filtered denial is reported. Defaults to `'errors'`. Only applies
under `onDeny: 'filter'`, and is rejected alongside any other mode.

- `'errors'` puts it in the response's `errors` array, as Apollo Router
  does by default. A nullable field carries it by rejecting — `null` plus
  an error at that path, no hook needed — and a non-null list's `[]` goes
  through [reportDenials](../wiki/index.Function.reportDenials).
- `'extensions'` keeps `errors` clean and lists them under
  `extensions.authorizationErrors` instead — the router's key — for clients
  that treat any entry in `errors` as a failed request but still want to
  know which parts of the query were filtered. Every denial goes through
  [reportDenials](../wiki/index.Function.reportDenials) in this mode.

#### Inherited from

[`ApplyPermissionsOptions`](../wiki/index.Interface.ApplyPermissionsOptions).[`report`](../wiki/index.Interface.ApplyPermissionsOptions#report)
