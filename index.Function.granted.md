# Function: granted()

```ts
function granted(scope): CheckableRule;
```

Defined in: [packages/graphql-casl/src/grants.ts:153](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/grants.ts#L153)

A rule that passes when the field's `parent` was [granted](../wiki/index.Function.grants) `scope` earlier in this
request, and denies with `Forbidden` otherwise.

## Parameters

### scope

`string`

The scope name to look for.

## Returns

[`CheckableRule`](../wiki/index.Interface.CheckableRule)

A checkable, synchronous rule.

## Throws

If `scope` is not a non-empty string.

## Remarks

Put it first in a `race`, so the check behind it runs only for objects that arrived another way. On its
own it denies every object that no granting field returned. It needs no `cache`.

## Example

```ts
Post: race(granted('post'), canUser.fields(Actions.read, Subject.Post)),
```
