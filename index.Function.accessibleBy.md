# Function: accessibleBy()

## Call Signature

```ts
function accessibleBy<TSubjectMap, K>(
   ability, 
   action, 
   subject): 
  | AccessibleFilter<TSubjectMap[K]>
  | null;
```

Defined in: [packages/graphql-casl/src/accessibleBy.ts:149](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/accessibleBy.ts#L149)

The filter matching every row of `subject` the ability permits `action` on, or `null` when it
permits none.

### Type Parameters

#### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.

#### K

`K` *extends* `string`

### Parameters

#### ability

[`GraphQLAbility`](../wiki/index.TypeAlias.GraphQLAbility)\<`TSubjectMap`\>

The caller's ability.

#### action

[`Action`](../wiki/index.TypeAlias.Action)

The action to filter for, e.g. `Actions.read`.

#### subject

`K`

The subject name to filter, e.g. `'Note'`.

### Returns

  \| [`AccessibleFilter`](../wiki/index.TypeAlias.AccessibleFilter)\<`TSubjectMap`\[`K`\]\>
  \| `null`

The filter, or `null` if no row is accessible.

### Remarks

`null` means *deny all*: return an empty list without querying. `{}` means "no restriction" and is a
filter like any other. Field-level rules are ignored, since this answers which *rows* are reachable.

### Example

```ts
const filter = accessibleBy(ability, Actions.read, 'Note');
if (filter === null) return [];
return db.notes.find(filter);
```

## Call Signature

```ts
function accessibleBy<TSubjectMap, K, TFilter>(
   ability, 
   action, 
   subject, 
   adapter): TFilter | null;
```

Defined in: [packages/graphql-casl/src/accessibleBy.ts:178](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/accessibleBy.ts#L178)

The filter matching every row of `subject` the ability permits `action` on,
in the dialect `adapter` describes, or `null` when it permits none.

### Type Parameters

#### TSubjectMap

`TSubjectMap` *extends* `Record`\<`string`, `object`\>

The subject map, e.g. `SubjectMap<Resolvers, ResolversTypes>`.

#### K

`K` *extends* `string`

#### TFilter

`TFilter`

The dialect's filter type.

### Parameters

#### ability

[`GraphQLAbility`](../wiki/index.TypeAlias.GraphQLAbility)\<`TSubjectMap`\>

The caller's ability.

#### action

[`Action`](../wiki/index.TypeAlias.Action)

The action to filter for, e.g. `Actions.read`.

#### subject

`K`

The subject name to filter, e.g. `'Note'`.

#### adapter

[`FilterAdapter`](../wiki/index.TypeAlias.FilterAdapter)\<`TFilter`\>

The filter dialect: a `SkeletonAdapter` or a `LeafAdapter`.

### Returns

`TFilter` \| `null`

The filter, or `null` if no row is accessible.

### Example

```ts
const prismaFilter: FilterAdapter<object> = {
  rule: (conditions, inverted) => (inverted ? { NOT: conditions } : conditions),
  and: (filters) => ({ AND: filters }),
  or: (filters) => ({ OR: filters }),
  everything: () => ({}),
};
const where = accessibleBy(ability, Actions.read, 'Note', prismaFilter);
return where === null ? [] : prisma.note.findMany({ where });
```
