## 2024-08-20 - Path Traversal in Restore Snapshot API
**Vulnerability:** The `restore_snapshot` API endpoint in `server/routers/snapshots.py` took a `snapshot_id` directly from the user and concatenated it with the `.sync_snapshots` directory path to form the `snap_path`. This was vulnerable to path traversal (e.g. using `snapshot_id = "../../../../tmp/malicious.zip"`) allowing attackers to read and restore arbitrary ZIP files on the filesystem.
**Learning:** `Path / snapshot_id` does not sanitize the input path. If `snapshot_id` contains `..` or an absolute path, it can escape the intended directory.
**Prevention:** Always validate and sanitize user input that forms a file path. Use a robust sanitization function to check that the resolved path is within the expected base directory, or strictly validate the `snapshot_id` format (e.g., matching `^[a-zA-Z0-9_-]+\.zip$`).
## 2024-05-24 - Timing Attacks in Python Comparisons
**Vulnerability:** String comparison of sensitive tokens (CSRF tokens and passwords) using standard equality operators (`==` or `!=`).
**Learning:** Standard string comparisons in Python return immediately upon the first character mismatch, which theoretically allows attackers to use observable timing discrepancies to deduce the token or password character by character. Short-circuiting evaluation ensures that comparing null/None values is still handled safely prior to the  function.
**Prevention:** Always use `secrets.compare_digest()` from Python's standard `secrets` module to compare sensitive strings, ensuring the comparison is performed in constant time.

## 2024-05-24 - Timing Attacks in Python Comparisons
**Vulnerability:** String comparison of sensitive tokens (CSRF tokens and passwords) using standard equality operators (`==` or `!=`).
**Learning:** Standard string comparisons in Python return immediately upon the first character mismatch, which theoretically allows attackers to use observable timing discrepancies to deduce the token or password character by character. Short-circuiting evaluation ensures that comparing null/None values is still handled safely prior to the compare_digest function.
**Prevention:** Always use `secrets.compare_digest()` from Python's standard `secrets` module to compare sensitive strings, ensuring the comparison is performed in constant time.
