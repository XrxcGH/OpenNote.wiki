# Code cells

Write a short Python or JavaScript program on a page and run it there. Use it to check a worked problem, try Newton's method, or print a table of values. Code cells are in Beta.

![A Python code cell that has run, with its output below the code](https://raw.githubusercontent.com/XrxcGH/OpenNote/beta/docs/screens/code-cell-dark.png)

*Light theme: [code-cell-light.png](https://raw.githubusercontent.com/XrxcGH/OpenNote/beta/docs/screens/code-cell-light.png)*

## Add a code cell

- Open Insert, then Code cell. Or type `/code cell` in text, or press Ctrl+Alt+Shift+K. The command palette (Ctrl+K) finds it too.
- Choose Python or JavaScript from Language. The cell starts with an example you can change or delete.
- Write your code in the Code box. Tab indents and Shift+Tab outdents. To move on with the keyboard, press Escape, then Tab.

## Run it

- Press Run, or Ctrl+Enter in the code. What the program prints appears under it, and errors show in red.
- In JavaScript, use `console.log` or `print`. The value of the last line is shown after an arrow.
- In Python, use `print`. Python cells use MicroPython, which has most of the language and modules such as `math`, `random`, `json`, and `re`. It has no NumPy, and no `asyncio.run` or `input`.
- Press Stop, or Escape in the code, to end a run. Clear output removes what was printed.
- Code runs only when you press Run. Opening a page, or a page someone shared with you, never runs it.

## What a cell can and cannot do

Each run starts in a sandbox of its own, on this device, and works offline.

- It has no network, so it cannot download or send anything.
- It cannot open your files or your notes, and cannot change the page or the app. A Python cell's `open` works only on a short-lived, empty in-memory disk.
- It stops after 10 seconds and when it uses more than 64 MB. The first 100,000 characters of output are kept, and the cell says when the rest was cut.
- A function that calls itself without end stops with a stack overflow error.
- Nothing is kept from one run to the next. The page saves the code, not the output.

## Code studio runtimes

The code studio has runtimes for more than one engine. Each one runs in the same sandbox as a cell.

- **Quick Python** is MicroPython, as above.
- **Full Python** is CPython 3.14 (Pyodide), with the standard library. It loads from the app's own pack, not from the internet. Its code cannot reach JavaScript or the app. Imports and project files work inside the project folder only.
- **JavaScript and TypeScript** run in QuickJS. TypeScript types are removed before the run. A project can mix `.js` and `.ts` files and import between them. Modules come from the project folder only, and bare package names are not available.
- **Tests.** JavaScript and TypeScript runs can use a Jest-style `describe`, `it`, and `expect`. Each test shows as pass, fail, or error, with the line of the failing check.
- **Random numbers** can take a seed, so a run gives the same numbers each time.

## Editor help

The code editor checks your code as you type, and offers help without a model.

- **Errors and warnings.** Brackets that do not match, and a Python header with no colon, are marked at once. Python, JavaScript, TypeScript, C, C++, Lua, and other languages get checks for names that are not defined, unused names, and some common mistakes.
- **Completion.** Type a few letters, or press Alt+\ to ask for the list. The list has names from the scope you are in, members after a dot, keywords, snippets, and words in the file. Recent picks rank higher.
- **Ghost text.** A gray line shows the likely next line, for example a repeated pattern, a counted loop, or a `__main__` guard. Press Ctrl+Tab to accept it. Keep typing to ignore it.

## In exports and other apps

A code cell exports as a code block with its language, in Markdown, PDF, and web page exports. Search finds the code.

Code studio runtimes and editor help are built and have been checked by automated tests. Full Python and the JavaScript runtimes have not yet been tried by hand in the built app.

## C and C++

C and C++ run through a compiler pack in the app. Each program is compiled to WebAssembly and runs in the same sandbox as the other cells.

- C uses the C17 standard. C++ uses C++20 with the standard library.
- Compile steps show in the console, followed by the program output.
- Compile errors show as marks on the matching line.
- C++ is built without exceptions. A `throw` or `try` gives a compile error.
- A program reads only its project folder. It cannot reach other files on your computer or the network.

## Code studio window

The code studio is a tool window with a full project editor. Open it from the Tools menu, or with the Code studio command in Ctrl+K.

- Toolbar: pick a project, a language, and a runtime. Run, Stop, Restart, and Run tests are here. Snippets and examples start a new project.
- Files: a file tree, or a tab strip when the window is narrow. Changed files show a dirty mark.
- Bottom panel: Console, Problems, Tests, and Files. The console takes input and shows colors from the program. Click a file and line to open it.
- Problems are grouped by file, with counts. The status bar shows the line, the column, the runtime, and the completion engine.
- Pop out: a studio in its own window edits the same project as the main window.
- Settings: indents per language, suggestions, the time and memory limits, and compiler flags for C and C++.

## Quick fixes and explanations

When a line has a problem, the problems list offers quick fixes. Press Ctrl+. on the line to open them, or Alt+Enter in the Docs key set. Quick fixes cover typos with a "did you mean" hint, missing imports, unclosed brackets, indent, a missing colon or semicolon, `=` used for `==`, and "fix all" for the file.

The Explain action gives a short plain-language note for a line. It covers Python, JavaScript, C, SQLite, and Lua errors.

## Tests panel

The Tests panel finds the tests in your code and lists them by class or describe block. Run all, Run one, or Run failed. Each result shows a text status with its icon, plus the file and line of a failed check.

- Python runs `unittest` tests and `test_*.py` files in the full runtime.
- JavaScript and TypeScript use the test API of the runtime.
- C and C++ read failed `assert` calls.
- Add or edit a case with the case editor. A case can compare exact text, trimmed text, tokens, numbers within a tolerance, unordered lines, or a pattern.

## Open a code cell in the code studio

When the code studio is on, a code cell has an Open in code studio button. The command is "Open code block in Code studio". It asks first, then moves the cell into a project file with the same text and language, and opens the studio on it.

## Recent fixes

- Code studio offers completions for console members.
- A pack-missing run shows Download and Cancel in the console.
- A failed run past the time limit is reported as failed.

- Changing the language renames the main file to the new extension.
- Scripts can use `setTimeout`, `setInterval`, and `console.table`. Timers run in virtual time and count toward the time limit.
- A run uses the time limit set in Settings, and a missing pack shows a clear message.

## Recent changes

- The code studio offers completions.
- A failed run after the time limit shows as failed.
