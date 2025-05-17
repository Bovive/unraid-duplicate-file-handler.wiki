# 🧰 Installation Guide

You can install this container using a prebuilt Unraid Docker template.

---

## 🔧 Manual Installation Steps

1. Download the template:
   [unraid-duplicate-file-handler.xml](https://raw.githubusercontent.com/Bovive/unraid-duplicate-file-handler/main/unraid-template/unraid-duplicate-file-handler.xml)

2. Copy the file to your Unraid server:
`/boot/config/plugins/dockerMan/templates-user/`


3. Go to **Docker → Add Container** and select the template from the dropdown.

4. Fill in:
- A random 32-character `SECRET_KEY`
- Optional: Adjust ports or output path if needed

5. Click **Apply** to deploy the container.

---

## ⚠️ Required Volume Mappings

| Host Path                                     | Container Path          | Mode | Purpose                             |
|----------------------------------------------|--------------------------|------|-------------------------------------|
| `/mnt`                                        | `/mnt`                   | rw   | Access to Unraid array and pools    |
| `/mnt/user/appdata/unraid-duplicate-file-handler` | `/app/static/output` | rw   | Store scan and cleanup reports      |

---

## ✅ After Installation

Once the container is running, open the app:
`http://<your-unraid-ip>:5000`