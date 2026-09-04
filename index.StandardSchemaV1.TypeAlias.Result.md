# Type Alias: Result\<Output\>

```ts
type Result<Output> = 
  | SuccessResult<Output>
  | FailureResult;
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:44](https://github.com/cubicecho/graphql-casl/blob/ed82a9046fc4ac9d5742d2e46083d2efdcb3c35f/packages/graphql-casl/src/validateArgs.ts#L44)

The result interface of the validate function.

## Type Parameters

### Output

`Output`
