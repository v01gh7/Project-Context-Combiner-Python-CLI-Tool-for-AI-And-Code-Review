# 📦 Project Context Combiner — Python CLI Tool for AI & Code Review

---

## 📌 Description

**Project Context Combiner** is a **lightweight Python utility** that recursively scans your project folder and merges all relevant source files into a **single structured text file**, ready to paste into an AI chat or share with a collaborator.

It automatically:

- Skips **media files** (images, audio, video)
- Skips **large files** (> 1 MB) and **large folders** (> 3 MB)
- Preserves **file paths** above each code block for context
- Copies the **entire combined content to your clipboard**
- Deletes the temporary output file automatically

✅ **Perfect for AI code assistance** — provides full project context in one paste  
✅ **Clean & lightweight** — no heavy dependencies (only `pyperclip`)  
✅ **Structure-preserving** — easy for AI or humans to understand code location  
✅ **No manual zipping** — one command and you're done  

---

## 🚨 The Problem

| ❌ Without this | 💥 Issue |
|----------------|---------|
| Sending single files to AI | Loses project-wide context |
| Manual zipping & explaining structure | Time-consuming |
| Including large/binary files | Bloats the output & wastes tokens |
| No clipboard integration | Requires manual copy-paste |

---

## 🛠 How This Works

| ✅ Feature | 🚀 Benefit |
|------------|-----------|
| Recursively scans the project folder | Captures all relevant code |
| Skips media, config, lock files | Keeps output clean |
| File path comments above each block | Maintains structure |
| Size filters for files & folders | Avoids bloat |
| Auto-copy to clipboard | Ready for AI chat instantly |
| Auto-delete temporary file | No leftover junk |

---

## ⚙️ Installation & Usage

### **Install dependencies**
```bash
pip install pyperclip
````

### **Run the script**

```bash
python combine_files.py <directory_path> <output_filename>
```

Example:

```bash
python combine_files.py ./myproject combined_code
```

After running:

* The combined code will be **copied to your clipboard**
* The temporary `.txt` file will be deleted automatically

---

## 📂 Example Output

```
# /path/to/project/app/main.py
print("Hello world")

# /path/to/project/utils/helpers.py
def add(a, b):
    return a + b
```

This structure helps AI or reviewers instantly know **where each piece of code lives**.

---

## 📌 Tech Overview

| Component     | Details                               |
| ------------- | ------------------------------------- |
| Language      | Python 3+                             |
| Dependencies  | pyperclip                             |
| Usage Scope   | Any text/code-based project           |
| Output Format | Single `.txt` (clipboard + temp file) |

---

## 💻 Tech Stack

![Python](https://img.shields.io/badge/python-3.x-blue.svg?style=for-the-badge&logo=python)
![Automation](https://img.shields.io/badge/automation-%2300C4CC.svg?style=for-the-badge&logo=python&logoColor=white)
![No Dependencies](https://img.shields.io/badge/lightweight%20tool-%23FFD43B.svg?style=for-the-badge&logo=python&logoColor=white)
![CLI Tool](https://img.shields.io/badge/command%20line%20tool-%23000000.svg?style=for-the-badge&logo=gnometerminal&logoColor=white)
![Cross-platform](https://img.shields.io/badge/cross--platform-%2343853D.svg?style=for-the-badge&logo=linux&logoColor=white)
![Clipboard Integration](https://img.shields.io/badge/clipboard%20ready-%23FFB900.svg?style=for-the-badge&logo=windows&logoColor=white)
![Open Source](https://img.shields.io/badge/open--source-%23339933.svg?style=for-the-badge&logo=opensourceinitiative&logoColor=white)

---

## 📦 License

MIT — free to use, modify, and integrate.

---

⭐ If this tool saved you time — star it on GitHub and share it with fellow developers!
