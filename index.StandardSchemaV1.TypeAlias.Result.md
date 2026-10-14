# Type Alias: Result\<Output\>

```ts
type Result<Output> = 
  | SuccessResult<Output>
  | FailureResult;
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:46](https://github.com/cubicecho/graphql-casl/blob/a6216e1842c40c2642bf4f5a20cdbeb46aa8655e/packages/graphql-casl/src/validateArgs.ts#L46)

The result interface of the validate function.

## Type Parameters

### Output

`Output`
