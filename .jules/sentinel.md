## 2024-08-20 - Path Traversal in Restore Snapshot API
**Vulnerability:** The `restore_snapshot` API endpoint in `server/routers/snapshots.py` took a `snapshot_id` directly from the user and concatenated it with the `.sync_snapshots` directory path to form the `snap_path`. This was vulnerable to path traversal (e.g. using `snapshot_id = "../../../../tmp/malicious.zip"`) allowing attackers to read and restore arbitrary ZIP files on the filesystem.
**Learning:** `Path / snapshot_id` does not sanitize the input path. If `snapshot_id` contains `..` or an absolute path, it can escape the intended directory.
**Prevention:** Always validate and sanitize user input that forms a file path. Use a robust sanitization function to check that the resolved path is within the expected base directory, or strictly validate the `snapshot_id` format (e.g., matching `^[a-zA-Z0-9_-]+\.zip$`).
## 2025-02-18 - [Fix Observable Timing Discrepancy]
**Vulnerability:** Used standard string equality operators (`==`, `!=`) for comparing sensitive strings like CSRF tokens and admin passwords, which is susceptible to timing attacks.
**Learning:** Found string comparisons using `==` and `!=` in the backend for security-critical contexts like password and token checks. Python provides `secrets.compare_digest()` to perform constant-time comparisons specifically for this reason, protecting against timing-based extraction of sensitive material.
**Prevention:** Always use `secrets.compare_digest()` for sensitive string comparisons, especially for authentication and tokens.
