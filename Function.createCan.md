# Function: createCan()

## Call Signature

```ts
function createCan<TContext, TSubjectMap>(
   getAbility, 
   isAuthenticated, 
buildSubject): RequireCan<TSubjectMap>;
```

Defined in: [createCan.ts:98](https://github.com/vantreeseba/graphql-casl/blob/732e4f05ffe619f23dbd31418bb136547fac4a8b/packages/graphql-casl/src/createCan.ts#L98)

Factory that returns a `requireCan(action, subject, getSubjectData?)` rule
builder bound to a specific ability resolver and subject map.

This decouples the auth/ability logic from the permissions map so projects can
swap in any ability-building strategy. The returned builder produces a
[Rule](../wiki/TypeAlias.Rule) that:

1. throws `Not authenticated` when `isAuthenticated` returns `false`;
2. builds the request's ability via `getAbility`;
3. throws `Forbidden` when the ability denies the action;
4. otherwise calls the wrapped resolver.

When `getSubjectData` and `buildSubject` are both supplied, the checked subject
is `buildSubject(subject, getSubjectData(args))` (e.g. a `typed()` instance);
with only `getSubjectData` it is the raw data object; with neither it is the
bare subject-name string.

### Type Parameters

#### TContext

`TContext`

Your resolver context type.

#### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.

### Parameters

#### getAbility

(`context`) => `Promise`\<[`AbilityLike`](../wiki/TypeAlias.AbilityLike)\>

Builds the ability for a request's context.

#### isAuthenticated

(`context`) => `boolean`

Returns whether the context represents a logged-in caller.

#### buildSubject

[`BuildSubject`](../wiki/TypeAlias.BuildSubject)\<`TSubjectMap`\>

Optional subject constructor, typically `createTyped`'s `typed`.

### Returns

[`RequireCan`](../wiki/TypeAlias.RequireCan)\<`TSubjectMap`\>

A `requireCan(action, subject, getSubjectData?)` builder.

### Example

```ts
const canUser = createCan<Context, AppSubjectMap>(
  async (ctx) => defineAbilitiesFor(ctx.userId),
  (ctx) => ctx.userId != null,
  typed,
);

// bare subject:
const readUser = canUser(Actions.read, Subject.User);
// subject instance built from args (annotate `args` to type the extraction):
const updateNote = canUser(Actions.update, Subject.Note, (args: MutationUpdateNoteArgs) => ({
  userId: args.userId,
}));
```

## Call Signature

```ts
function createCan<TContext, TSubjectMap>(getAbility, isAuthenticated): RequireCanBare<TSubjectMap>;
```

Defined in: [createCan.ts:103](https://github.com/vantreeseba/graphql-casl/blob/732e4f05ffe619f23dbd31418bb136547fac4a8b/packages/graphql-casl/src/createCan.ts#L103)

Factory that returns a `requireCan(action, subject, getSubjectData?)` rule
builder bound to a specific ability resolver and subject map.

This decouples the auth/ability logic from the permissions map so projects can
swap in any ability-building strategy. The returned builder produces a
[Rule](../wiki/TypeAlias.Rule) that:

1. throws `Not authenticated` when `isAuthenticated` returns `false`;
2. builds the request's ability via `getAbility`;
3. throws `Forbidden` when the ability denies the action;
4. otherwise calls the wrapped resolver.

When `getSubjectData` and `buildSubject` are both supplied, the checked subject
is `buildSubject(subject, getSubjectData(args))` (e.g. a `typed()` instance);
with only `getSubjectData` it is the raw data object; with neither it is the
bare subject-name string.

### Type Parameters

#### TContext

`TContext`

Your resolver context type.

#### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.

### Parameters

#### getAbility

(`context`) => `Promise`\<[`AbilityLike`](../wiki/TypeAlias.AbilityLike)\>

Builds the ability for a request's context.

#### isAuthenticated

(`context`) => `boolean`

Returns whether the context represents a logged-in caller.

### Returns

[`RequireCanBare`](../wiki/TypeAlias.RequireCanBare)\<`TSubjectMap`\>

A `requireCan(action, subject, getSubjectData?)` builder.

### Example

```ts
const canUser = createCan<Context, AppSubjectMap>(
  async (ctx) => defineAbilitiesFor(ctx.userId),
  (ctx) => ctx.userId != null,
  typed,
);

// bare subject:
const readUser = canUser(Actions.read, Subject.User);
// subject instance built from args (annotate `args` to type the extraction):
const updateNote = canUser(Actions.update, Subject.Note, (args: MutationUpdateNoteArgs) => ({
  userId: args.userId,
}));
```
