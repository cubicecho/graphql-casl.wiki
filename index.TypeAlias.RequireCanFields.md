# Type Alias: RequireCanFields\<TSubjectMap\>

```ts
type RequireCanFields<TSubjectMap> = <K, TParent, TArgs>(action, subject, getSubjectData?) => CheckableRule;
```

Defined in: [packages/graphql-casl/src/createCan.ts:229](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/createCan.ts#L229)

Builds one rule that guards **every field of a type**, deciding each from CASL's field-level
permissions.

## Type Parameters

### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.

## Type Parameters

### K

`K` *extends* keyof `TSubjectMap` & `string`

### TParent

`TParent` = `unknown`

### TArgs

`TArgs` *extends* `Record`\<`string`, `unknown`\> = `Record`\<`string`, `unknown`\>

## Parameters

### action

[`Action`](../wiki/index.TypeAlias.Action)

### subject

`K`

### getSubjectData?

(`parent`, `args`) => `Partial`\<`TSubjectMap`\[`K`\]\>

## Returns

[`CheckableRule`](../wiki/index.Interface.CheckableRule)

## Remarks

The subject is the resolver's `parent`, or what `getSubjectData` makes of it. On a root field, which has
no parent object, the check falls back to the bare subject name. A field no ability rule covers is
denied.

## Example

```ts
// abilities
can(Actions.read, Subject.User, ['id', 'name']);
can(Actions.read, Subject.User, ['email'], { id: userId }); // only your own

// permissions map
User: canUser.fields(Actions.read, Subject.User),
```
