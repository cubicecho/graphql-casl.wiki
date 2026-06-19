# Type Alias: AbilityLike

```ts
type AbilityLike = {
  can: boolean;
};
```

Defined in: [ability.ts:34](https://github.com/vantreeseba/graphql-casl/blob/732e4f05ffe619f23dbd31418bb136547fac4a8b/packages/graphql-casl/src/ability.ts#L34)

Minimal structural type for anything with a CASL-style `can` method — what the
rule layer needs to check an action against a subject. A typed
[GraphQLAbility](../wiki/TypeAlias.GraphQLAbility) satisfies it; the method shape keeps type-checking for
consumers who annotate their ability with this type, unlike a `(...args: any[])`
shim.

## Methods

### can()

```ts
can(action, subject): boolean;
```

Defined in: [ability.ts:36](https://github.com/vantreeseba/graphql-casl/blob/732e4f05ffe619f23dbd31418bb136547fac4a8b/packages/graphql-casl/src/ability.ts#L36)

#### Parameters

##### action

[`Action`](../wiki/TypeAlias.Action)

##### subject

`any`

#### Returns

`boolean`
