# Type Alias: AbilityLike

```ts
type AbilityLike = {
  can: boolean;
};
```

Defined in: [packages/graphql-casl/src/ability.ts:41](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/ability.ts#L41)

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

Defined in: [packages/graphql-casl/src/ability.ts:43](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/ability.ts#L43)

#### Parameters

##### action

[`Action`](../wiki/index.TypeAlias.Action)

##### subject

`any`

##### field?

`string`

#### Returns

`boolean`
