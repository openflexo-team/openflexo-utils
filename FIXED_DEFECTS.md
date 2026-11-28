# openflexo-utils — Fixed defects

Defects of openflexo-utils that are fixed: entries moved from [`KNOWN_DEFECTS.md`](./KNOWN_DEFECTS.md) once their status is `DONE`,
with what was verified, the cause and the fix. Identifiers are those of `KNOWN_DEFECTS.md`, never reused.

---

## Toolbox

### UTILS-D-1 — `FlexoProperties` no longer stores its entries sorted on Java 9 and later  ·  `DONE`

**GitHub:** [openflexo-team/openflexo-utils#3](https://github.com/openflexo-team/openflexo-utils/issues/3)

**Symptom.** A dictionary of the localization (`*.dict`) saved by the application is written in the order of a hash table: adding four entries to `DianaLocalization/English.dict` changed more than 500 lines.

**Verified.** `FlexoProperties` sorted by overriding `keys()`, which `Properties.store` used up to Java 8. Since Java 9 it writes the elements of `entrySet()`.

**Done.** `FlexoProperties.entrySet()` gives the entries sorted by key while the properties are being stored; `TestFlexoProperties` fails on the former code. A file saved by an older version is rewritten sorted the first time it is saved.

### UTILS-D-2 — Setting a null metadata value leaves the former entry of the file, or removes the directory's one  ·  `DONE`

**GitHub:** [openflexo-team/openflexo-utils#4](https://github.com/openflexo-team/openflexo-utils/issues/4)

**Symptom.** Setting a metadata value to `null` for a file (`FileSystemMetaDataManager.setProperty(key, null, file, save)`) does not remove that file's entry: the former value stays in the `.metadata` of the directory. If the directory has an entry with the same key, that entry is removed instead. For a FML unit, a value that becomes empty (the last import removed, `@URI` removed, no concept left) keeps its old value in the cache, and the next start reads it.

**Verified.** 2026-11-27, `TestFileSystemMetaDataManager.testRemoveProperty` (new) fails on the former code: after `setProperty("key4", null, file2, true)`, `file2.key4` is still in `dir1/.metadata` and the directory's `key4` is gone.

**How to reproduce.** Set `key4` on a directory and on a file of it, then set the file's `key4` to `null`: read the `.metadata`.

**Cause.** The entry of a file is stored under `<file name>.<key>`, but a `null` value called `remove(key)` with the bare key, and did not save.

**Fix.** A `null` value removes the entry under the key it is stored with (the bare key for the directory, `<file name>.<key>` for a file), and saves when asked to.
