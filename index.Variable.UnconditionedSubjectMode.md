# Variable: UnconditionedSubjectMode

```ts
const UnconditionedSubjectMode: {
  Allow: "allow";
  Throw: "throw";
  Warn: "warn";
};
```

Defined in: [packages/graphql-casl/src/createCan.ts:31](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/createCan.ts#L31)

What [createCan](../wiki/index.Function.createCan) does when a bare-subject check meets a subject whose only matching rules carry
conditions.

## Type Declaration

### Allow

```ts
readonly Allow: "allow" = 'allow';
```

### Throw

```ts
readonly Throw: "throw" = 'throw';
```

### Warn

```ts
readonly Warn: "warn" = 'warn';
```

## Remarks

A bare check asks whether the action is possible at all, so CASL ignores the conditions and passes every
caller. `'warn'` allows it and logs once per rule; `'throw'` denies with an explanatory error. `'allow'`
says nothing, for a field whose rows the resolver filters.
