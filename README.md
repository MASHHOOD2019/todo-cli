# To-Do CLI

Author: Mashhood Ali

A small command line app to add tasks, list them, mark them
done, delete them, and save them to a file so they are still
there next time you run it.

## Screenshots

Both screenshots below are real terminal output, captured
11 Dec 2026 by running the program on this Linux VM. None is
a mockup.

![To-Do CLI session](screenshots/todo-session.png)
The full menu session: add "Buy groceries", add "Finish QA
report", list, mark task 1 done, list, delete task 2, list,
exit. Built clean with `g++ TodoCLI.cpp -o todo`, no warnings.

![To-Do CLI reload](screenshots/todo-reload.png)
A second run listing the tasks: "Buy groceries" is still
there as done, proving tasks reload from `tasks.txt`. After
the first session the file held one line:
`Buy groceries|done`.

The program is a text menu: options 1 to 5, typed at the
"Enter choice:" prompt, in a loop until you pick 5 to exit.

## What is real, and what is not

Real: one C++ file, `TodoCLI.cpp`, with a simple `Task` class
and file handling. It adds tasks, lists them with their status
(`pending` or `done`), marks a task done, deletes a task, and
saves tasks to `tasks.txt` in the same folder, so they load
again on the next run. That reload was verified by running:
a second run listed the task added in the first run, still
marked done. It uses only the standard library
(`iostream`, `string`, `fstream`). There are no other
dependencies and no config file.

Not real: there is no due date, priority, search, edit, or
undo, and no way to add a task without running the menu. Tasks
are plain text, not a database. The 100-task limit below is in
the code as a fixed array; it was not tested by adding 100
tasks. No speed or size numbers are claimed here, because none
were measured.

## Commands

| Choice | What it does |
|---|---|
| 1. Add task | Asks "Enter task:", saves the new task as `pending`, writes the file |
| 2. List tasks | Prints every task as `number. [status] title`, or "No tasks yet." |
| 3. Mark task done | Lists the tasks, asks for a task number, sets it to `done`, writes the file |
| 4. Delete task | Lists the tasks, asks for a task number, removes it, writes the file |
| 5. Exit | Prints "Goodbye!" and closes |

Typing a number outside 1 to 5 prints "Wrong choice, try
again." Typing a task number outside the list for mark-done
or delete prints "Wrong number." and changes nothing.

## How it works

`TodoCLI.cpp` is a single file. The `Task` class holds two
private strings, `title` and `status`, with `setValues`,
`getTitle`, `getStatus`, `markDone` (which sets the status to
`"done"`), and `show`, which prints one task as
`number. [status] title`.

Tasks live in a fixed array, `Task tasks[100]`, with an `int
count` for how many are in use. There is no check in the code
against adding past the 100th task, so the honest limit is:
the array holds 100 tasks, and the code does not guard the
101st add.

Persistence is a plain text file, `tasks.txt`, in the folder
you run the program from. `saveToFile` writes one line per
task, `title|status`, and is called after every add, mark-done,
and delete, but not after listing. `loadFromFile` runs once at
startup in `main`, reads each line, splits it at the first `|`,
and rebuilds the tasks in the same order. That also means a
title containing `|` will not load back as written, because the
file format uses `|` as the separator.

`main` loops until the choice is 5. It reads the menu choice
with `cin >> choice`, then `cin.ignore()` before reading a
task title with `getline`, so a title can contain spaces.
Deleting a task shifts every later task one place down in the
array and reduces the count by one.

`tasks.txt` and the built program are in `.gitignore`, so
neither is committed.

## How to run

These steps were run on this Linux VM on 11 Dec 2026 and
work as written (see Screenshots above).

```bash
g++ TodoCLI.cpp -o todo
./todo
```

Then pick a number from the menu: 1 to add, 2 to list, 3 to
mark done, 4 to delete, 5 to exit. Tasks are saved to
`tasks.txt` next to the program, and loaded again the next
time you run it.

## Requirements

- A C++ compiler: `g++` (no extra libraries)
- No third-party packages, no config file
- A folder you can write to, for `tasks.txt`
