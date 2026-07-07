# 🖼️ Automatic JPG File Organizer
### CodeAlpha Internship – Task 3: Task Automation with Python Scripts

![Python](https://img.shields.io/badge/Python-3.7%2B-blue?logo=python)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## 📌 Project Overview

**Automatic JPG File Organizer** is a beginner-friendly Python automation script that scans a user-specified source folder, identifies all `.jpg` and `.jpeg` image files, and automatically moves them to a destination folder — creating the destination if it does not already exist.

---

## 🎯 Objectives

- Automate repetitive file-management tasks using Python
- Demonstrate real-world usage of `os`, `shutil`, `re`, `requests`, and file-handling
- Produce a clean activity log for every run
- Handle all edge cases gracefully with `try-except`

---

## 🗂️ Project Structure

```
jpg-file-organizer/
│
├── jpg_organizer.py        # ← Main Python script (single file)
├── README.md               # ← This file
└── organizer_log.txt       # ← Auto-generated after first run
```

---

## 🛠️ Modules Used

| Module     | Purpose                                                   |
|------------|-----------------------------------------------------------|
| `os`       | Path operations, folder listing, directory creation       |
| `shutil`   | Moving files across directories                           |
| `re`       | Regular-expression pattern matching for `.jpg`/`.jpeg`    |
| `requests` | Internet connectivity check + live REST API demo          |
| File I/O   | Writing the activity log with `open()` / `with` statement |
| `datetime` | Timestamping log entries and handling duplicate filenames  |

---

## ⚙️ Requirements

```
Python 3.7+
requests library
```

Install the only third-party dependency:

```bash
pip install requests
```

---

## 🚀 How to Run

```bash
python jpg_organizer.py
```

The script will interactively ask for:
1. **Source folder path** – where your `.jpg`/`.jpeg` files currently live
2. **Destination folder path** – where they should be moved

---

## 📋 Sample Input / Output

```
╔══════════════════════════════════════════════════╗
║       🖼️  Automatic JPG File Organizer  🖼️        ║
║          CodeAlpha Internship – Task 3           ║
╚══════════════════════════════════════════════════╝

📂  Please enter the folder paths below.

   Source folder path      : C:\Users\Ali\Downloads
   Destination folder path : C:\Users\Ali\Pictures\Organized

✅  Source folder found    : 'C:\Users\Ali\Downloads'
📁  Destination folder created: 'C:\Users\Ali\Pictures\Organized'

🔍  Scanning source folder for .jpg / .jpeg files …
   Found 4 file(s):

   •  vacation_beach.jpg
   •  profile_photo.JPEG
   •  IMG_20240101.jpg
   •  event_photo.jpeg

🚀  Moving files …

────────────────────────────────────────────────────
📊  OPERATION SUMMARY
────────────────────────────────────────────────────
   Source folder      : C:\Users\Ali\Downloads
   Destination folder : C:\Users\Ali\Pictures\Organized
   Files moved        : 4
   Files failed       : 0
────────────────────────────────────────────────────

✅  Successfully moved files:
     1.  vacation_beach.jpg
     2.  profile_photo.JPEG
     3.  IMG_20240101.jpg
     4.  event_photo.jpeg
────────────────────────────────────────────────────

📝  Activity log saved → 'C:\Users\Ali\Pictures\Organized\organizer_log.txt'

✨  Thank you for using Automatic JPG File Organizer!
```

---

## 🔄 Flowchart

```
START
  │
  ▼
Print Welcome Banner
  │
  ▼
Get Source Folder Path from User
  │
  ▼
Get Destination Folder Path from User
  │
  ▼
Does Source Folder Exist?
  │
  ├── NO  ──► Print Error → END
  │
  └── YES
        │
        ▼
     Does Destination Folder Exist?
        │
        ├── NO  ──► Create Destination Folder Automatically
        │
        └── YES ──► Continue
              │
              ▼
           Scan Source Folder
              │
              ▼
           Any .jpg / .jpeg Files Found?
              │
              ├── NO  ──► Print "No files found" → Write Log → END
              │
              └── YES
                    │
                    ▼
                 For Each JPG File:
                    │
                    ├── Duplicate in Destination? ──► Rename with Timestamp
                    │
                    └── Move File using shutil.move()
                          │
                          ├── Success ──► Add to moved_files list
                          │
                          └── Error   ──► Add to failed_files list
                                │
                                ▼
                             Display Results Summary
                                │
                                ▼
                             Write Activity Log to Destination
                                │
                                ▼
                             Fetch Online Metadata (requests demo)
                                │
                                ▼
                             Print Goodbye Message
                                │
                               END
```

---

## 💡 Key Features

- ✅ Case-insensitive detection (`.JPG`, `.Jpeg`, `.jpeg` all matched)
- ✅ Automatic folder creation with `os.makedirs()`
- ✅ Duplicate filename handling with timestamp renaming
- ✅ Persistent activity log (`organizer_log.txt`) appended on every run
- ✅ Internet-connectivity check + live REST API call using `requests`
- ✅ Full `try-except` error handling for every risky operation
- ✅ Clean, commented, beginner-friendly code



## 👤 Author

**sunny pandey**  
CodeAlpha Internship – Python Programming Track  
Task 3: Task Automation with Python Scripts

---

## 📄 License

This project is licensed under the MIT License.
