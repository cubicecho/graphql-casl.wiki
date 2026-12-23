# Function: createCan()

## Call Signature

```ts
function createCan<TContext, TSubjectMap>(
   getAbility, 
   isAuthenticated, 
   buildSubject, 
options?): RequireCan<TSubjectMap>;
```

Defined in: [packages/graphql-casl/src/createCan.ts:328](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/createCan.ts#L328)

Binds your ability builder and authentication check into a `requireCan(action, subject)` rule builder.

### Type Parameters

#### TContext

`TContext`

Your resolver context type.

#### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.

### Parameters

#### getAbility

(`context`) => `Promise`\<[`AbilityLike`](../wiki/index.TypeAlias.AbilityLike)\>

Builds the ability for a request's context.

#### isAuthenticated

(`context`) => `boolean`

Returns whether the context represents a logged-in caller.

#### buildSubject

[`BuildSubject`](../wiki/index.TypeAlias.BuildSubject)\<`TSubjectMap`\>

Tags a subject, typically `createTyped`'s `typed`.

#### options?

[`CreateCanOptions`](../wiki/index.Interface.CreateCanOptions)

The [CreateCanOptions](../wiki/index.Interface.CreateCanOptions).

### Returns

[`RequireCan`](../wiki/index.Interface.RequireCan)\<`TSubjectMap`\>

The rule builder.

### Remarks

A rule denies with `Not authenticated` when `isAuthenticated` is not true, and with `Forbidden` or the
CASL reason when the ability denies the action. `getAbility` runs once per context object, and a
rejected build is not kept. A condition on a field that the parent resolver did not select fails,
so select every field your rules condition on.

### Example

```ts
const canUser = createCan<Context, AppSubjectMap>(
  async (ctx) => defineAbilitiesFor(ctx.userId),
  (ctx) => ctx.userId != null,
  typed,
);

const readUser = canUser(Actions.read, Subject.User); // the bare subject
const updateNote = canUser(Actions.update, Subject.Note, (args: MutationUpdateNoteArgs) => ({
  userId: args.userId,
}));
```

## Call Signature

```ts
function createCan<TContext, TSubjectMap>(
   getAbility, 
   isAuthenticated, 
options?): RequireCanBare<TSubjectMap>;
```

Defined in: [packages/graphql-casl/src/createCan.ts:344](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/createCan.ts#L344)

Binds your ability builder and authentication check into a builder of bare-subject rules.

### Type Parameters

#### TContext

`TContext`

Your resolver context type.

#### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.

### Parameters

#### getAbility

(`context`) => `Promise`\<[`AbilityLike`](../wiki/index.TypeAlias.AbilityLike)\>

Builds the ability for a request's context.

#### isAuthenticated

(`context`) => `boolean`

Returns whether the context represents a logged-in caller.

#### options?

[`CreateCanOptions`](../wiki/index.Interface.CreateCanOptions)

The [CreateCanOptions](../wiki/index.Interface.CreateCanOptions).

### Returns

[`RequireCanBare`](../wiki/index.TypeAlias.RequireCanBare)\<`TSubjectMap`\>

The rule builder, without `getSubjectData`.
