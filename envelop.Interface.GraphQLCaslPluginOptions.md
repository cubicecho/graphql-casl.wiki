# Interface: GraphQLCaslPluginOptions\<TResolvers\>

Defined in: [packages/graphql-casl/src/envelop.ts:48](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/envelop.ts#L48)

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

Defined in: [packages/graphql-casl/src/applyPermissions.ts:95](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/applyPermissions.ts#L95)

Whether an error thrown by the *resolver* of a permitted field reaches the client unchanged.

#### Default Value

`true`, or `false` under [strict](../wiki/index.Interface.ApplyPermissionsOptions#strict)

#### Remarks

`false` replaces those errors with `fallbackError`, so an internal failure cannot leak through a
guarded field. It has no effect without a `fallbackError`.

#### Inherited from

[`ApplyPermissionsOptions`](../wiki/index.Interface.ApplyPermissionsOptions).[`allowExternalErrors`](../wiki/index.Interface.ApplyPermissionsOptions#allowexternalerrors)

***

### debug?

```ts
optional debug?: boolean;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:106](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/applyPermissions.ts#L106)

Whether an error raised *inside a rule* is rethrown untouched.

#### Default Value

`false`

#### Remarks

A rule that breaks is not a denial, but `fallbackError` replaces its error all the same. `debug: true`
lets the original through; the field is still denied.

#### Inherited from

[`ApplyPermissionsOptions`](../wiki/index.Interface.ApplyPermissionsOptions).[`debug`](../wiki/index.Interface.ApplyPermissionsOptions#debug)

***

### disabled?

```ts
optional disabled?: boolean;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:168](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/applyPermissions.ts#L168)

Switches enforcement off while keeping validation on, for tests that need the unguarded schema.

#### Default Value

`false`

#### Remarks

A stale map still throws [PermissionsError](../wiki/index.Class.PermissionsError), and the schema comes back as you passed it, with or
without `inPlace`. Never wire it to an environment variable: a misconfigured deploy would ship with
every rule off.

#### Inherited from

[`ApplyPermissionsOptions`](../wiki/index.Interface.ApplyPermissionsOptions).[`disabled`](../wiki/index.Interface.ApplyPermissionsOptions#disabled)

***

### fallbackError?

```ts
optional fallbackError?: FallbackError;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:84](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/applyPermissions.ts#L84)

Replaces the error thrown by a denial that did not name its own.

#### Remarks

Pass a `GraphQLError` with `extensions.code`, a message, or a mapper that builds an error from the
field being guarded. A check that returned a string or an `Error`, and a CASL
`cannot(...).because(...)` reason, are kept.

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

Defined in: [packages/graphql-casl/src/applyPermissions.ts:66](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/applyPermissions.ts#L66)

Rule for every field no map entry covers, wildcards included.

#### Remarks

Without it, a type or field the map does not name is unguarded, so a field added later ships
unprotected. `fallbackRule: deny` guards every field the map leaves out. Introspection is never
guarded.

#### Inherited from

[`ApplyPermissionsOptions`](../wiki/index.Interface.ApplyPermissionsOptions).[`fallbackRule`](../wiki/index.Interface.ApplyPermissionsOptions#fallbackrule)

***

### maskDenials?

```ts
optional maskDenials?: boolean;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:134](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/applyPermissions.ts#L134)

Shorthand for `onDeny: 'mask'`. Setting the two to different things is rejected.

#### Inherited from

[`ApplyPermissionsOptions`](../wiki/index.Interface.ApplyPermissionsOptions).[`maskDenials`](../wiki/index.Interface.ApplyPermissionsOptions#maskdenials)

***

### onDeny?

```ts
optional onDeny?: DenialMode;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:119](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/applyPermissions.ts#L119)

What a denied field does.

#### Default Value

`'reject'`, or `'filter'` under [strict](../wiki/index.Interface.ApplyPermissionsOptions#strict)

#### Remarks

`'reject'` throws, and `'filter'` resolves the field to `null`, or `[]` for a non-null list, and reports
the denial under [UNAUTHORIZED\_FIELD\_OR\_TYPE](../wiki/index.Variable.UNAUTHORIZED_FIELD_OR_TYPE), for which `applyPermissions` needs you to call
[reportDenials](../wiki/index.Function.reportDenials). `'mask'` does the same without reporting it. Any other non-null field still
throws, and errors that are not denials always surface.

#### Inherited from

[`ApplyPermissionsOptions`](../wiki/index.Interface.ApplyPermissionsOptions).[`onDeny`](../wiki/index.Interface.ApplyPermissionsOptions#ondeny)

***

### permissions

```ts
permissions: PermissionsMap<TResolvers>;
```

Defined in: [packages/graphql-casl/src/envelop.ts:52](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/envelop.ts#L52)

The map to enforce. Validated against the schema when the schema arrives.

***

### report?

```ts
optional report?: DenialReport;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:131](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/applyPermissions.ts#L131)

Where a filtered denial is reported.

#### Default Value

`'errors'`

#### Remarks

`'errors'` puts it in the response's `errors`. `'extensions'` lists every denial under
`extensions.authorizationErrors`, all through [reportDenials](../wiki/index.Function.reportDenials). It is rejected alongside any
[onDeny](../wiki/index.Interface.ApplyPermissionsOptions#ondeny) other than `'filter'`.

#### Inherited from

[`ApplyPermissionsOptions`](../wiki/index.Interface.ApplyPermissionsOptions).[`report`](../wiki/index.Interface.ApplyPermissionsOptions#report)

***

### strict?

```ts
optional strict?: boolean;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:156](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/applyPermissions.ts#L156)

Whether to use the defaults of 2.0: `onDeny: 'filter'` and `allowExternalErrors: false`.

#### Default Value

`false`

#### Remarks

It changes defaults only: a key you pass still wins, and so does `maskDenials: true`.

#### Inherited from

[`ApplyPermissionsOptions`](../wiki/index.Interface.ApplyPermissionsOptions).[`strict`](../wiki/index.Interface.ApplyPermissionsOptions#strict)
