# 📱 Notes App (SD Card Storage)

## 🚀 Overview

This Android Notes App allows users to create, edit, delete, and search notes efficiently. It uses modern Android architecture (MVVM) and provides a clean and responsive UI for managing notes.

---

## ✨ Features

* 📝 Create and edit notes
* 🗑 Delete notes with Undo option
* 🔍 Search notes in real-time
* 📋 Display notes using RecyclerView
* 💾 Persistent storage (local database)
* 📭 Empty state UI when no notes are present

---

## 🛠 Tech Stack

* Java
* XML
* Android Studio
* MVVM Architecture
* RecyclerView
* ViewModel & LiveData
* Material Design Components

---

## 📸 Screenshots

(Add screenshots inside `/screenshots` folder)

![App Screenshot](screenshots/app_preview.png)

---

## 📂 Project Structure

```
NotesApp/
│
├── java/
│   └── MainActivity.java
│   └── AddEditNoteActivity.java
│   └── adapter/
│       └── NoteAdapter.java
│   └── db/
│       └── NoteEntity.java
│   └── viewmodel/
│       └── NoteViewModel.java
│
├── res/
│   └── layout/
│       └── activity_main.xml
│
├── screenshots/
│   └── app_preview.png
│
└── README.md
```

---

## ⚙️ How It Works

1. User can add a new note using FAB
2. Notes are displayed in a list (RecyclerView)
3. Clicking a note allows editing
4. Notes can be deleted with undo option
5. Search bar filters notes in real-time

---

## ⚙️ How to Run

1. Clone the repository
2. Open in Android Studio
3. Sync Gradle
4. Run on Emulator or Device

---

## 🎯 Future Improvements

* Add cloud sync (Firebase)
* Add categories/tags for notes
* Add dark mode
* Backup notes to SD card or file

---

## 👨‍💻 Author

**Ishwar Singh Shekhawat**
