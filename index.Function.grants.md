# Function: grants()

```ts
function grants(inner, scope): Rule;
```

Defined in: [packages/graphql-casl/src/grants.ts:104](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/grants.ts#L104)

Wraps a rule so that what its field returns is **granted** `scope` for the rest of the request.

## Parameters

### inner

[`Rule`](../wiki/index.TypeAlias.Rule)

The rule that authorizes the field. Its verdict is unchanged.

### scope

`string` \| readonly `string`[]

The scope name, or a list of names, to grant.

## Returns

[`Rule`](../wiki/index.TypeAlias.Rule)

A rule with `inner`'s verdict that also tags what the field returned; not checkable.

## Throws

If `inner` is not a rule, or `scope` names no scope.

## Remarks

A field guarded by [granted](../wiki/index.Function.granted) then passes on those objects without a check of its own. A denial
or a resolver error grants nothing, and neither does a request whose context is not an object. Any rule
can be wrapped, but the result decides by running the resolver, so the combinators reject it.

## Example

```ts
Query: { posts: grants(canUser(Actions.read, Subject.Post), 'post') },
Post: race(granted('post'), canUser.fields(Actions.read, Subject.Post)),
```
