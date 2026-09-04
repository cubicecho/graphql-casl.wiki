# Function: reportDenials()

```ts
function reportDenials<TResult>(context, result): TResult;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:582](https://github.com/cubicecho/graphql-casl/blob/7292fe429cf850d0e6b2c279543329971bcc01b5/packages/graphql-casl/src/applyPermissions.ts#L582)

Merges the denials `onDeny: 'filter'` recorded for a request into its
execution result — the ones the response could not carry through the denied
field itself (see [ApplyPermissionsOptions.onDeny](../wiki/index.Interface.ApplyPermissionsOptions#ondeny)).

The `/envelop` entry point calls this for you. Under `applyPermissions` no
hook sees the finished response, so call it from your server's own — Apollo
Server's `willSendResponse`, or straight after `execute`:

```ts
const result = reportDenials(contextValue, await execute({ schema, document, contextValue }));
```

Under `report: 'errors'` the denials are appended to `result.errors`; under
`report: 'extensions'` they are formatted into
`result.extensions.authorizationErrors`. The record is drained, so a context
is reported once, and a context with nothing recorded returns the result
untouched. Nothing is recorded under `'reject'` or `'mask'`.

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
