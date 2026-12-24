# Type Alias: AbilityLike

```ts
type AbilityLike = {
  can: boolean;
};
```

Defined in: [packages/graphql-casl/src/ability.ts:41](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/ability.ts#L41)

Anything with a CASL-style `can` method, which is all the rule layer needs to check an action.

## Remarks

A typed [GraphQLAbility](../wiki/index.TypeAlias.GraphQLAbility) satisfies it. The optional third argument is CASL's field-level check,
which `createCan(...).fields` uses.

## Methods

### can()

```ts
can(
   action, 
   subject, 
   field?): boolean;
```

Defined in: [packages/graphql-casl/src/ability.ts:43](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/ability.ts#L43)

#### Parameters

##### action

[`Action`](../wiki/index.TypeAlias.Action)

##### subject

`any`

##### field?

`string`

#### Returns

`boolean`
