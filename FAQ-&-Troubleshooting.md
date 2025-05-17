# ❓ FAQ & Troubleshooting

This page addresses common issues and questions related to the Duplicate File Handler.

---

### ❓ Q: Can I leave the page during a scan or cleanup?

Yes, but progress bars will not resume if you return later. The job **continues in the background**, and the final results will be available from the main dashboard once the task finishes.

---

### ❓ Q: Does this scan all files on the server?

No — it only looks for **duplicate files that share the same relative path** across drives (e.g., `/mnt/disk1/Media/Movie.mkv` and `/mnt/disk3/Media/Movie.mkv`).

---

### ❓ Q: Is it safe to delete files?

We recommend starting with **Move** actions before using **Delete**. Always review the “Keep” selections, and consider backing up before cleanup.

---

### ❓ Q: Does this support Unraid pools?

Yes — it works with array disks, pool devices (e.g., `cache`, `ssd`, etc.), or both.

---

### ❓ Q: I see “Could not determine relative path” errors

This means a file did not match the expected `/mnt/diskX/...` pattern. It may be outside your scanned disk set, or the format might be invalid.

---

### ❓ Q: Where are logs and output stored?

All CSV and JSON summaries are written to:
`/mnt/user/appdata/unraid-duplicate-file-handler/output/`

---

### ❓ Q: Can I run multiple scans or cleanups at once?

No. Only one operation should be active at a time. Starting a new scan while one is running may lead to unexpected behavior.
