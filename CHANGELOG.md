# Changelog

All notable changes to Pure.Authorization.OpenFGA.Model.HashCodes are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [0.1.0-preview.1.0.0] — 2026-12-21

### Changed
- **Breaking:** updated `Pure.HashCodes` to `3.0.0`, which hashes strings as UTF-16
  code units and adds a type prefix to aggregated hashes. Every hash value of this
  package changes, so persisted hashes must be recomputed.

---

## [0.1.0-preview.0.2.0] — 2026-11-11

### Added
- Support for .NET 11 (`net11.0` target framework); all existing target
  frameworks are kept.

### Changed
- Updated `Pure.Authorization.OpenFGA.Model.Abstractions` to
  `0.1.0-preview.0.2.0` and `Pure.HashCodes` to `2.2.0`, the .NET 11 releases.

---

## [0.1.0-preview.0.1.0] — 2026-10-23

### Added
- **One deterministic hash per abstraction interface**, each a `sealed record`
  implementing `IDeterminedHash` with its own 16-byte type prefix:
  `AuthorizationModelHash`, `TypeDefinitionHash`, `RelationDefinitionHash`,
  `DirectHash`, `ComputedRelationHash`, `RelationFromHash`, `UnionHash`,
  `IntersectionHash`, `DifferenceHash`, `TypeFormHash`, `SubjectSetFormHash`,
  `WildcardFormHash`, `ConditionalFormHash`, `ConditionHash`,
  `ConditionParameterHash`, `ConditionParameterTypeHash`, `ObjectHash`,
  `SubjectSetHash`, `TypedWildcardHash`, `RelationshipConditionHash` and
  `ConditionalTupleHash`.
- **Dispatching hashes** `RewriteHash`, `SubjectFormHash` and `SubjectHash`,
  which yield exactly the bytes of the concrete variant's hash and throw
  `ArgumentException` for an unknown variant.
- **`TupleHash`**: an `IConditionalTuple` hashes as `ConditionalTupleHash`, and
  a plain `ITuple` hashes without a condition.
- Order-insensitive hashing of set-like collections (model types and
  conditions, type relations, direct forms, union and intersection children,
  condition parameters). Difference operands and generic type arguments stay
  ordered.
- Canonical JSON hashing of `IRelationshipCondition.Context`: keys are sorted
  by ordinal, arrays keep their order, and a `null` value differs from an
  absent property.
