# 🧠 Understanding Keep Strategies

When scanning for duplicates, you must select how the tool determines which duplicate to **keep**. The remaining files will be flagged for deletion or movement.

You can define up to **three levels of preference**:

- ✅ Primary Strategy
- ➕ Secondary (Tiebreaker 1)
- ➕ Tertiary (Tiebreaker 2)

These are applied in order. If two or more files match on the primary strategy, the next one is used to break the tie, and so on.

---

## 📋 Available Strategies

| Strategy         | Description                                                                 |
|------------------|-----------------------------------------------------------------------------|
| `newest`         | Keeps the file with the most recent modification time                       |
| `oldest`         | Keeps the file with the oldest modification time                            |
| `largest`        | Keeps the file with the largest size                                        |
| `smallest`       | Keeps the file with the smallest size                                       |
| `most_space`     | Keeps the file on the drive with the **most** free space                    |
| `least_space`    | Keeps the file on the drive with the **least** free space                   |

These options are available for each of the three dropdowns in the scan interface.

---

## 🛡️ Best Practices

- Use **`newest`** if you're concerned about modified content
- Use **`largest`** to keep full, uncompressed, or untrimmed files
- Use **`most_space`** to consolidate to drives with the most room
- Use **`smallest`** or **`least_space`** if you're doing archival cleanup
- Always review scan results before deleting

You can override any automatic “Keep: yes” selection before running the cleanup.
