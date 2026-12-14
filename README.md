# Krustt_DB 🍩

A colorful C++17 console application that manages a database of **The Simpsons** characters using a custom **MapReduce** engine. It is built entirely for the terminal, with ANSI colors, ASCII art and animated screen transitions.

## Technologies Used

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,linux,bash,vscode,git,github&perline=6" />
</p>

## ✨ Features

- **400+ built-in characters**, grouped by family, school, work, town figures and more
- **Add, delete and search** characters by name
- **MapReduce analytics**: count characters by age group, average age, oldest and youngest
- **Generic MapReduce engine**: a reusable C++ template (`mapReduce<T, K, V>`)
- **Terminal visuals**: ANSI colors, ASCII art (Homer, a donut, a MapReduce diagram), boxed menus, and animated transitions (wipe, sweep, fade, spinner, dissolve)
- **Single file**: one `.cpp` file that uses only the standard library

> Data is kept in memory. Characters you add or delete reset when the program exits.

## 🧠 MapReduce Architecture

```text
[Characters] --> [MAP] --> [SHUFFLE] --> [REDUCE] --> [Result]
```

1. **Map**: turns each character into a `(key, value)` pair, for example `("Child (5-12)", 1)`
2. **Shuffle**: groups all values that share the same key
3. **Reduce**: combines each group into one result, for example a sum, an average, or a min/max

## 🚀 Getting Started

### Requirements

- Linux, macOS, or Windows with WSL (Windows Subsystem for Linux)
- `g++` with C++17 support
- A terminal that supports ANSI colors

### Compile & Run

```bash
cd Krustt_DB
g++ -std=c++17 -O2 -o krustt_db krustt_db.cpp
./krustt_db
```

## 📋 Menu Options

```text
  1. [LIST]  View all characters
  2. [ +  ]  Add a character
  3. [ X  ]  Delete a character
  4. [FIND]  Search by name
  ── MapReduce Analytics ──
  5. [BAR ]  Count by age group
  6. [AVG ]  Average age
  7. [TOP ]  Oldest & Youngest
  0. [EXIT]  Exit
```

Age groups used by option 5:

| Group | Ages |
|---|---|
| Baby | 0–4 |
| Child | 5–12 |
| Teen | 13–17 |
| Adult | 18–39 |
| Middle | 40–64 |
| Senior | 65+ |

## 🗂️ Project Structure

```text
Krustt_DB/
├── README.md            # This file
└── Krustt_DB/
    └── krustt_db.cpp    # Single-file C++ source
```

## ⚠️ Disclaimer

This is a fan project for learning purposes and is not affiliated with Fox or Gracie Films.
The Simpsons and all related characters © 20th Television.
