# Type Alias: AppAbility

```ts
type AppAbility = MongoAbility<[Action, any]>;
```

Defined in: [ability.ts:34](https://github.com/vantreeseba/graphql-casl/blob/8589d9f7c9abc8e610c9309ad100609e5f694951/src/ability.ts#L34)

The ability shape used throughout the middleware.

Uses `MongoAbility<[Action, any]>` because `__typename`-based runtime subject
detection cannot provide static condition typing without CASL's `ForcedSubject`.
