# Type Alias: Result\<Output\>

```ts
type Result<Output> = 
  | SuccessResult<Output>
  | FailureResult;
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:44](https://github.com/cubicecho/graphql-casl/blob/7292fe429cf850d0e6b2c279543329971bcc01b5/packages/graphql-casl/src/validateArgs.ts#L44)

The result interface of the validate function.

## Type Parameters

### Output

`Output`
