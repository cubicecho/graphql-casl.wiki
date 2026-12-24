# Interface: ApplyPermissionsOptions

Defined in: [packages/graphql-casl/src/applyPermissions.ts:57](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/applyPermissions.ts#L57)

Options for [applyPermissions](../wiki/index.Function.applyPermissions).

## Properties

### allowExternalErrors?

```ts
optional allowExternalErrors?: boolean;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:95](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/applyPermissions.ts#L95)

Whether an error thrown by the *resolver* of a permitted field reaches the client unchanged.

#### Default Value

`true`, or `false` under [strict](../wiki/#strict)

#### Remarks

`false` replaces those errors with `fallbackError`, so an internal failure cannot leak through a
guarded field. It has no effect without a `fallbackError`.

***

### debug?

```ts
optional debug?: boolean;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:106](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/applyPermissions.ts#L106)

Whether an error raised *inside a rule* is rethrown untouched.

#### Default Value

`false`

#### Remarks

A rule that breaks is not a denial, but `fallbackError` replaces its error all the same. `debug: true`
lets the original through; the field is still denied.

***

### disabled?

```ts
optional disabled?: boolean;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:168](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/applyPermissions.ts#L168)

Switches enforcement off while keeping validation on, for tests that need the unguarded schema.

#### Default Value

`false`

#### Remarks

A stale map still throws [PermissionsError](../wiki/index.Class.PermissionsError), and the schema comes back as you passed it, with or
without `inPlace`. Never wire it to an environment variable: a misconfigured deploy would ship with
every rule off.

***

### fallbackError?

```ts
optional fallbackError?: FallbackError;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:84](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/applyPermissions.ts#L84)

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

***

### fallbackRule?

```ts
optional fallbackRule?: Rule;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:66](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/applyPermissions.ts#L66)

Rule for every field no map entry covers, wildcards included.

#### Remarks

Without it, a type or field the map does not name is unguarded, so a field added later ships
unprotected. `fallbackRule: deny` guards every field the map leaves out. Introspection is never
guarded.

***

### inPlace?

```ts
optional inPlace?: boolean;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:146](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/applyPermissions.ts#L146)

Whether to guard the schema you passed in, instead of a guarded copy.

#### Default Value

`false`

#### Remarks

It skips the schema rebuild, which is the whole cost of applying; enforcement and per-request cost are
the same. The schema is **mutated** and returned, and guarding one that is already guarded in place
throws. `resolvePermissions` and the envelop plugin apply nothing, so they ignore it.

***

### maskDenials?

```ts
optional maskDenials?: boolean;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:134](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/applyPermissions.ts#L134)

Shorthand for `onDeny: 'mask'`. Setting the two to different things is rejected.

***

### onDeny?

```ts
optional onDeny?: DenialMode;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:119](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/applyPermissions.ts#L119)

What a denied field does.

#### Default Value

`'reject'`, or `'filter'` under [strict](../wiki/#strict)

#### Remarks

`'reject'` throws, and `'filter'` resolves the field to `null`, or `[]` for a non-null list, and reports
the denial under [UNAUTHORIZED\_FIELD\_OR\_TYPE](../wiki/index.Variable.UNAUTHORIZED_FIELD_OR_TYPE), for which `applyPermissions` needs you to call
[reportDenials](../wiki/index.Function.reportDenials). `'mask'` does the same without reporting it. Any other non-null field still
throws, and errors that are not denials always surface.

***

### report?

```ts
optional report?: DenialReport;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:131](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/applyPermissions.ts#L131)

Where a filtered denial is reported.

#### Default Value

`'errors'`

#### Remarks

`'errors'` puts it in the response's `errors`. `'extensions'` lists every denial under
`extensions.authorizationErrors`, all through [reportDenials](../wiki/index.Function.reportDenials). It is rejected alongside any
[onDeny](../wiki/#ondeny) other than `'filter'`.

***

### strict?

```ts
optional strict?: boolean;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:156](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/applyPermissions.ts#L156)

Whether to use the defaults of 2.0: `onDeny: 'filter'` and `allowExternalErrors: false`.

#### Default Value

`false`

#### Remarks

It changes defaults only: a key you pass still wins, and so does `maskDenials: true`.
