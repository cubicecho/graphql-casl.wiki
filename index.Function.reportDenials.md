# Function: reportDenials()

```ts
function reportDenials<TResult>(context, result): TResult;
```

Defined in: [packages/graphql-casl/src/denials.ts:147](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/denials.ts#L147)

Merges the denials `onDeny: 'filter'` held for a request into its execution result.

## Type Parameters

### TResult

`TResult` *extends* `ExecutionResult`\<`ObjMap`\<`unknown`\>, `ObjMap`\<`unknown`\>\>

## Parameters

### context

`unknown`

The request's context value: the one the resolvers saw.

### result

`TResult`

The execution result to report into.

## Returns

`TResult`

The result with the denials merged in, or `result` itself if there were none.

## Remarks

Under `applyPermissions`, call it from your server's response hook or straight after `execute`; the
`/envelop` and `/apollo` plugins call it for you. The denials land in `errors`, or in
`extensions.authorizationErrors` under `report: 'extensions'`. Each context is reported once.

## Example

```ts
const result = reportDenials(contextValue, await execute({ schema, document, contextValue }));
```
