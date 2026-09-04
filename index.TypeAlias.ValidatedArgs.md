# Type Alias: ValidatedArgs\<TSchema\>

```ts
type ValidatedArgs<TSchema> = InferOutput<TSchema>;
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:131](https://github.com/cubicecho/graphql-casl/blob/efca9980b496e9517fb92bc53971c9eddec2eb5b/packages/graphql-casl/src/validateArgs.ts#L131)

The arguments type a resolver behind `validateArgs(schema)` receives: the
schema's *output* type. Where the resolver's own signature is generated (a
`typescript-resolvers` `Resolvers` type) it is already typed from the SDL, and
this is the type to assert the parsed arguments to inside it.

## Type Parameters

### TSchema

`TSchema` *extends* [`StandardSchemaV1`](../wiki/index.Interface.StandardSchemaV1)

## Example

```ts
const CreateNoteArgs = z.object({ input: z.object({ title: z.string().trim().min(1) }) });
type Args = ValidatedArgs<typeof CreateNoteArgs>; // { input: { title: string } }
```
