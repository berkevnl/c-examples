# 🏥 Hospital Data Management System

A console-based patient record management system written in C. After an authenticated login, staff can add, delete, update, search and sort patient records held in memory, export them to and import them from CSV and JSON files, and every significant action is recorded in a timestamped log.

![Language](https://img.shields.io/badge/language-C-00599C?logo=c&logoColor=white)
![Interface](https://img.shields.io/badge/interface-console-lightgrey)

---

## ✨ Features

- **Authenticated login** – the username and password are compared against stored hash values (a polynomial string hash) instead of plain-text credentials; access is blocked after three failed attempts.
- **Patient management** – add patients (ID, name, health score), delete by ID and list all records in a formatted table.
- **Updates** – change a patient's health score by ID.
- **Search & sort** – find a patient by name; sort all patients by health score in descending order.
- **CSV import/export** – semicolon-separated `hastalar.csv` with a header row.
- **JSON import/export** – `hastalar.json` with a `patients` array.
- **Auto-save** – CSV and JSON files are refreshed automatically when a patient is deleted.
- **Activity logging** – logins, record changes and file operations are appended to `log.txt` with `YYYY-MM-DD HH:MM:SS` timestamps.

---

## 🧱 Data Model

```c
typedef struct {
    int  id;
    char name[25];
    int  health_score;
} Patient;

typedef struct {
    Patient *data[200];   // dynamically allocated records
    int size;             // current number of patients
    int cap;              // capacity (200)
} PatientStore;
```

Each patient is allocated on the heap with `malloc` and freed on deletion; the store keeps records contiguous by shifting elements after a removal.

---

## 🛠️ Build & Run

Requires a C compiler such as GCC or MinGW.

```bash
gcc main.c -o hospital
./hospital     # Windows: hospital.exe
```

> **Compiler note:** the source uses `gets()` and calls some functions before they are declared. Older toolchains (e.g. Dev-C++/MinGW) accept this with warnings; on GCC 14 or newer, compile with `-std=gnu89`.

> **Note:** The console interface is in Turkish.

---

## 🧭 Menu

| Option | Action                                  |
|:------:|-----------------------------------------|
| 1      | Add patient                             |
| 2      | Delete patient by ID                    |
| 3      | List patients                           |
| 4      | Update health score                     |
| 5      | Search patient by name                  |
| 6      | Sort patients by health score           |
| 7      | Export patients to CSV                  |
| 8      | Import patients from CSV                |
| 9      | Export patients to JSON                 |
| 10     | Import patients from JSON               |
| 0      | Exit                                    |

---

## 📂 File Formats

**`hastalar.csv`**
```csv
ID;Isim;SaglikPuani
1;Ahmet;85
2;Ayse;92
```

**`hastalar.json`**
```json
{
  "patients": [
    { "id": 1, "name": "Ahmet", "health_score": 85 },
    { "id": 2, "name": "Ayse", "health_score": 92 }
  ]
}
```

**`log.txt`**
```
[2025-01-15 14:32:10] Program baslatildi.
[2025-01-15 14:32:18] Giris yapildi.
[2025-01-15 14:33:02] Hasta eklendi.
```

---

## 📁 Project Structure

| File            | Description                              |
|-----------------|------------------------------------------|
| `main.c`        | Full application source                  |
| `hastalar.csv`  | Patient data in CSV (generated)          |
| `hastalar.json` | Patient data in JSON (generated)         |
| `log.txt`       | Timestamped activity log (generated)     |

---

## ⚠️ Limitations

This is an educational project: data lives in memory between saves, capacity is fixed at 200 patients, patient names are single words, and the JSON reader is a lightweight line-based parser rather than a full JSON library.
