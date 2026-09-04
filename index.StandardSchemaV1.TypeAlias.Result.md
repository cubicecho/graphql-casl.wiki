# Type Alias: Result\<Output\>

```ts
type Result<Output> = 
  | SuccessResult<Output>
  | FailureResult;
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:44](https://github.com/cubicecho/graphql-casl/blob/efc87ca7b1604b6a6bec65adaf1c86b41095fdd8/packages/graphql-casl/src/validateArgs.ts#L44)

The result interface of the validate function.

## Type Parameters

### Output

`Output`
