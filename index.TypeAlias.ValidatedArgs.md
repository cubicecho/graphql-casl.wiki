# Type Alias: ValidatedArgs\<TSchema\>

```ts
type ValidatedArgs<TSchema> = InferOutput<TSchema>;
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:116](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/validateArgs.ts#L116)

The arguments type a resolver behind `validateArgs(schema)` receives: the schema's *output* type.

## Type Parameters

### TSchema

`TSchema` *extends* [`StandardSchemaV1`](../wiki/index.Interface.StandardSchemaV1)

The Standard Schema.

## Example

```ts
const CreateNoteArgs = z.object({ input: z.object({ title: z.string().trim().min(1) }) });
type Args = ValidatedArgs<typeof CreateNoteArgs>; // { input: { title: string } }
```
