# 🔍 Using the Scan Feature

The scan feature identifies files that exist at the same relative path across multiple disks (array or pools).

---

## 🛠 Steps

1. Open the web UI at `http://<your-unraid-ip>:5000`
2. Select **Scan**
3. Choose your **source drives** (e.g., all array disks or a mix of array + pool)
4. Choose your **Keep Strategy**:
   - Newest
   - Largest
   - Least Space
   - First Found
5. Click **Start Scan**

---

## 💾 Output

Once the scan finishes:
- A CSV file will be saved in `output/scan_results/`
- The dashboard will show a new row with summary info and actions
