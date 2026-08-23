## 2024-08-20 - Unnecessary String Splitting in Hot Paths
**Learning:** Found a performance bottleneck in the Obsidian plugin's `shouldSyncPath` function, which was splitting strings and filtering `this.settings.allowedExtensions` and `this.settings.selectiveSyncPaths` on every single file check (thousands of times). Also found `isBinaryFile` recreating a text extensions array on every call.
**Action:** Next time, look for string manipulation or array allocation in functions that are called repeatedly (like loops or callbacks), and cache them either at the class level or via memoization variables.

## 2023-10-25 - [Directory Traversal Performance]
**Learning:** `Path.rglob("*")` followed by filtering hidden directories in Python is extremely slow because it traverses all hidden directories (like `.git`, `.sync_versions`) before filtering them out. Additionally, calling `Path.resolve()` on every file adds significant I/O overhead.
**Action:** Use `os.walk` with in-place directory list modification (`dirs[:] = ...`) to prune directories before traversal. This yields an order-of-magnitude speedup for large directory trees.
## 2024-10-24 - Stop using Path.rglob() for backend traversals
**Learning:** `Path.rglob()` is slow in Python, and worse, it traverses the entire directory tree (including all hidden directories) *before* filtering its output. This causes severe bottlenecks on startup and syncing when directories like `.git` or `.sync_versions` become large.
**Action:** Use `os.walk()` instead and prune directories in-place (e.g., `dirs[:] = [d for d in dirs if not (d.startswith('.') and d != '.obsidian')]`) to explicitly prevent scanning of hidden directories while preserving essential ones like `.obsidian`.
## 2026-08-23 - Path.rglob() performance in version_control.py
**Learning:** Discovered that `Path.rglob()` was still being used in `server/version_control.py` for `cleanup_trash` and `list_trash` methods. This causes unnecessary traversal of the entire directory tree, significantly slowing down operations especially for large file hierarchies. It does not prune directories effectively compared to `os.walk`.
**Action:** Replaced `Path.rglob()` with `os.walk` to allow traversing directories more efficiently. Always favor `os.walk` over `Path.rglob()` when performance matters, even in utility scripts.

## 2026-08-23 - Path.rglob() O(N) penalty without pruning
**Learning:** In `server/version_control.py` inside `cleanup_trash` and `list_trash`, using `Path.rglob()` causes the backend to scan the entire contents of a trashed folder (e.g. a large `.git` or `node_modules` that was deleted). This is an O(N) performance cliff.
**Action:** Use `os.walk` and prune the traversal in-place (`dirs[:] = ...`) when a directory is identified as a trashed item, preventing `os.walk` from scanning its descendants. Reverted to `sum(f.stat().st_size for f in p.rglob('*') if f.is_file())` ONLY for the size calculation of the trashed folder itself to maintain readability, but stopped using `rglob` for the top-level traversal.
