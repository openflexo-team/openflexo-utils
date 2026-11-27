# openflexo-utils — Known defects

Bugs of openflexo-utils that are known. Each entry says what is verified, how to reproduce it, and how to work around it. Features and evolutions go to `BACKLOG.md`, not here.

Identifiers are stable and never reused: `UTILS-D-<n>`. Reference them from commits and from other entries.

Status legend: `TODO` · `IN PROGRESS` · `BLOCKED` · `DONE` · `DEFERRED`.

Fixed defects are moved to [`FIXED_DEFECTS.md`](./FIXED_DEFECTS.md) once their status is `DONE`.

---

## Toolbox

### UTILS-D-2 — Setting a null metadata value leaves the former entry of the file, or removes the directory's one  ·  `IN PROGRESS`

**GitHub:** [openflexo-team/openflexo-utils#4](https://github.com/openflexo-team/openflexo-utils/issues/4)

**Symptom.** Setting a metadata value to `null` for a file (`FileSystemMetaDataManager.setProperty(key, null, file, save)`) does not remove that file's entry: the former value stays in the `.metadata` of the directory. If the directory has an entry with the same key, that entry is removed instead. For a FML unit, a value that becomes empty (the last import removed, `@URI` removed, no concept left) keeps its old value in the cache, and the next start reads it.

**Verified.** 2026-11-27, `TestFileSystemMetaDataManager.testRemoveProperty` (new) fails on the former code: after `setProperty("key4", null, file2, true)`, `file2.key4` is still in `dir1/.metadata` and the directory's `key4` is gone.

**How to reproduce.** Set `key4` on a directory and on a file of it, then set the file's `key4` to `null`: read the `.metadata`.

**Cause.** The entry of a file is stored under `<file name>.<key>`, but a `null` value called `remove(key)` with the bare key, and did not save.

**Fix.** A `null` value removes the entry under the key it is stored with (the bare key for the directory, `<file name>.<key>` for a file), and saves when asked to.
