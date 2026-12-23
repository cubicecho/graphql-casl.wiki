# Type Alias: Result\<Output\>

```ts
type Result<Output> = 
  | SuccessResult<Output>
  | FailureResult;
```

Defined in: [packages/graphql-casl/src/validateArgs.ts:42](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/validateArgs.ts#L42)

The result interface of the validate function.

## Type Parameters

### Output

`Output`
