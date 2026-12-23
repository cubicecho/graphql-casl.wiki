# Function: validateArgs()

```ts
function validateArgs<TSchema>(schema, options?): Rule;
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:159](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/validateArgs.ts#L159)

A rule that validates a field's arguments, and on success calls the resolver with the parsed output as
its `args`.

## Type Parameters

### TSchema

`TSchema` *extends* [`StandardSchemaV1`](../wiki/index.Interface.StandardSchemaV1)\<`unknown`, `unknown`\>

The Standard Schema; [ValidatedArgs](../wiki/index.TypeAlias.ValidatedArgs) names its output type.

## Parameters

### schema

`TSchema`

Any object with a `~standard` property, such as a zod, valibot, arktype or yup schema.

### options?

[`ValidateArgsOptions`](../wiki/index.Interface.ValidateArgsOptions)

The [ValidateArgsOptions](../wiki/index.Interface.ValidateArgsOptions).

## Returns

[`Rule`](../wiki/index.TypeAlias.Rule)

A rule; not checkable.

## Throws

If `schema` is not a Standard Schema.

## Remarks

A failure rejects with a `GraphQLError` that lists the issues under [BAD\_USER\_INPUT](../wiki/index.Variable.BAD_USER_INPUT). It is not a
permission denial, so `fallbackError` never rewords it. Compose the rule with `wrap`, the authorization
rule first, since the combinators reject it.

## Example

```ts
const CreateNoteArgs = z.object({
  input: z.object({ title: z.string().trim().min(1, 'A note needs a title') }),
});

const permissions = {
  Mutation: {
    createNote: wrap(canUser(Actions.create, Subject.Note), validateArgs(CreateNoteArgs)),
  },
} satisfies PermissionsMap<Resolvers>;
```
