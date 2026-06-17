# Type Alias: AbilityLike

```ts
type AbilityLike = {
  can: boolean;
};
```

Defined in: [ability.ts:37](https://github.com/vantreeseba/graphql-casl/blob/8589d9f7c9abc8e610c9309ad100609e5f694951/src/ability.ts#L37)

Minimal structural type for anything with a CASL-style `can` method.

## Methods

### can()

```ts
can(action, subject): boolean;
```

Defined in: [ability.ts:38](https://github.com/vantreeseba/graphql-casl/blob/8589d9f7c9abc8e610c9309ad100609e5f694951/src/ability.ts#L38)

#### Parameters

##### action

`string`

##### subject

`unknown`

#### Returns

`boolean`
