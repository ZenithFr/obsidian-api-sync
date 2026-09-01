## 2024-08-20 - Path Traversal in Restore Snapshot API
**Vulnerability:** The `restore_snapshot` API endpoint in `server/routers/snapshots.py` took a `snapshot_id` directly from the user and concatenated it with the `.sync_snapshots` directory path to form the `snap_path`. This was vulnerable to path traversal (e.g. using `snapshot_id = "../../../../tmp/malicious.zip"`) allowing attackers to read and restore arbitrary ZIP files on the filesystem.
**Learning:** `Path / snapshot_id` does not sanitize the input path. If `snapshot_id` contains `..` or an absolute path, it can escape the intended directory.
**Prevention:** Always validate and sanitize user input that forms a file path. Use a robust sanitization function to check that the resolved path is within the expected base directory, or strictly validate the `snapshot_id` format (e.g., matching `^[a-zA-Z0-9_-]+\.zip$`).
## 2026-09-01 - Prevent Timing Attacks in Sensitive Comparisons
**Vulnerability:** Timing attack risk when comparing passwords and CSRF tokens using standard equality operators (`==` or `!=`).
**Learning:** Python's string equality operators compare character by character and return early if a mismatch is found. This allows an attacker to deduce a sensitive string (like a password or token) by measuring the response time (Observable Timing Discrepancy).
**Prevention:** Always use `secrets.compare_digest()` from the built-in `secrets` module when comparing sensitive strings like passwords, API keys, or CSRF tokens. This function guarantees constant-time comparison, preventing timing-based inference attacks.
