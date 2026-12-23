# Function: reportDenials()

```ts
function reportDenials<TResult>(context, result): TResult;
```

Defined in: [packages/graphql-casl/src/denials.ts:147](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/denials.ts#L147)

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
