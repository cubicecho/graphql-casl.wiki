# Function: wrap()

```ts
function wrap(...rules): Rule;
```

Defined in: [packages/graphql-casl/src/combinators.ts:357](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/combinators.ts#L357)

Composes rules as nested middleware: each one receives the next as its `resolve`, and the last
receives the field's real resolver.

## Parameters

### rules

...[`Rule`](../wiki/index.TypeAlias.Rule)[]

The rules to nest, outermost first.

## Returns

[`Rule`](../wiki/index.TypeAlias.Rule)

A rule; never checkable, so not an operand of the combinators.

## Throws

If there are no rules, or one is not a function.

## Remarks

It accepts any rule, including those that decide by running the resolver: `onResult`, `scopeArgs`,
`validateArgs` and `grants`. A rule that never calls its `resolve` stops the nesting there. When every
rule is checkable, [chain](../wiki/index.Function.chain) does the same and stays combinable.

## Example

```ts
Query: {
  notes: wrap(isNotBanned, scopeArgs(canUser, Actions.read, 'Note', { adapter })),
}
```
