# Type Alias: AbilityLike

```ts
type AbilityLike = {
  can: boolean;
};
```

Defined in: [ability.ts:37](https://github.com/vantreeseba/graphql-casl/blob/7418b40ee50342f0237dcfeb29e3254fd423a673/src/ability.ts#L37)

Minimal structural type for anything with a CASL-style `can` method.

## Methods

### can()

```ts
can(action, subject): boolean;
```

Defined in: [ability.ts:38](https://github.com/vantreeseba/graphql-casl/blob/7418b40ee50342f0237dcfeb29e3254fd423a673/src/ability.ts#L38)

#### Parameters

##### action

`string`

##### subject

`unknown`

#### Returns

`boolean`
