## 2024-08-20 - Path Traversal in Restore Snapshot API
**Vulnerability:** The `restore_snapshot` API endpoint in `server/routers/snapshots.py` took a `snapshot_id` directly from the user and concatenated it with the `.sync_snapshots` directory path to form the `snap_path`. This was vulnerable to path traversal (e.g. using `snapshot_id = "../../../../tmp/malicious.zip"`) allowing attackers to read and restore arbitrary ZIP files on the filesystem.
**Learning:** `Path / snapshot_id` does not sanitize the input path. If `snapshot_id` contains `..` or an absolute path, it can escape the intended directory.
**Prevention:** Always validate and sanitize user input that forms a file path. Use a robust sanitization function to check that the resolved path is within the expected base directory, or strictly validate the `snapshot_id` format (e.g., matching `^[a-zA-Z0-9_-]+\.zip$`).
## 2024-05-18 - Timing Attack Vulnerability in Sensitive Comparisons
**Vulnerability:** Found string comparison operators (`==` and `!=`) being used for sensitive information like passwords and CSRF tokens in `server/main.py`.
**Learning:** Standard string comparisons in Python return early as soon as a character mismatch is found. This creates observable timing discrepancies, allowing an attacker to deduce the contents of the secret character by character by measuring the exact time the comparison takes.
**Prevention:** Always use `secrets.compare_digest()` for comparing sensitive strings, as it operates in constant time regardless of where the difference occurs, thereby preventing timing attacks.
