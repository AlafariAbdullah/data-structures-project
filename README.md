# Data Structures Project: NEOM Task Manager

A Java console program that manages construction tasks by sector. It uses a self-balancing AVL tree, a queue, a stack and linked lists.

Built for CS210: Data Structures at Prince Sultan University, semester 2026 1.

**The source code is in [`src/main/java`](src/main/java).** Start with [`Solution.java`](src/main/java/Solution.java).

## Run
Requires Java 17. From the project folder:

```bash
javac -d out src/main/java/*.java
java -cp out Solution
```

## Commands
| Command | Action |
|---|---|
| `1 tasks_morning.txt` | Load tasks from a file |
| `2` | Process the next task |
| `3` | Undo the last added task |
| `4` | Show all sectors |
| `5` | Show deployment history |
| `6 101` | Search for a sector |
