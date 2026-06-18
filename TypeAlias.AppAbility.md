# Type Alias: AppAbility

```ts
type AppAbility = MongoAbility<[Action, any]>;
```

Defined in: [ability.ts:34](https://github.com/vantreeseba/graphql-casl/blob/260d2dd6fa3985c005c9e399a2a25f3998dd8f83/src/ability.ts#L34)

The ability shape used throughout the middleware.

Uses `MongoAbility<[Action, any]>` because `__typename`-based runtime subject
detection cannot provide static condition typing without CASL's `ForcedSubject`.
