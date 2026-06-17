# Function: createCan()

```ts
function createCan<TContext, TAbility>(
   getAbility, 
   isAuthenticated, 
   buildSubject?): <TArgs>(action, subject, getSubjectData?) => Rule;
```

Defined in: [createCan.ts:51](https://github.com/vantreeseba/graphql-casl/blob/ad3092198c1a38d0afdeda0658a49f92579fa812/src/createCan.ts#L51)

Factory that returns a `requireCan(action, subject, getSubjectData?)` rule
builder bound to a specific ability resolver.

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

## Type Parameters

### TContext

`TContext`

Your resolver context type.

### TAbility

`TAbility` *extends* [`AbilityLike`](../wiki/TypeAlias.AbilityLike)

The ability type returned by `getAbility`.

## Parameters

### getAbility

(`context`) => `Promise`\<`TAbility`\>

Builds the CASL ability for a request's context.

### isAuthenticated

(`context`) => `boolean`

Returns whether the context represents a logged-in caller.

### buildSubject?

(`type`, `attrs`) => `unknown`

Optional subject constructor, typically `createTyped`'s `typed`.

## Returns

A `requireCan(action, subject, getSubjectData?)` builder.

\<`TArgs`\>(`action`, `subject`, `getSubjectData?`) => [`Rule`](../wiki/TypeAlias.Rule)

## Example

```ts
const canUser = createCan<Context, AppAbility>(
  async (ctx) => defineAbilitiesFor(ctx.userId),
  (ctx) => ctx.userId != null,
  typed as (type: string, attrs: Record<string, unknown>) => any,
);

// bare subject:
const readUser = canUser(Actions.read, Subject.User);
// condition derived from args:
const updateNote = canUser<MutationUpdateNotesArgs>(
  Actions.update,
  Subject.Note,
  (args) => ({ userId: args.where?.userId?.eq }),
);
```
