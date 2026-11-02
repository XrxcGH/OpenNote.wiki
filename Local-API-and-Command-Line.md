# The local API and app permissions

Programs on your PC can work with your notes through OpenNote's local API, but only as far as you allow. The `opennote` command, an AI assistant, the web clipper, the mail add-ins, and your own scripts all use it. Nothing on the network can reach it.

![App permissions: the local API and the apps allowed to use it](https://raw.githubusercontent.com/XrxcGH/OpenNote/beta/docs/screens/settings-app-permissions-dark.png)

*Light theme: [settings-app-permissions-light.png](https://raw.githubusercontent.com/XrxcGH/OpenNote/beta/docs/screens/settings-app-permissions-light.png)*

## Turn it on or off

Open Settings, then **App permissions**. Settings, then **Privacy**, has a button that opens it too. **Let apps on this PC connect** turns the API on or off. When it is off, OpenNote doesn't listen at all, and every app stops at once. In beta builds it starts on, with no apps connected.

## When an app asks to connect

The first time a program asks to connect, OpenNote asks you: **Let "name" connect to OpenNote?** The name is the one the program gave itself, so allow it only if you started it. **Don't allow** has the focus, and Escape also means no. If nobody answers in two minutes, the answer is no.

If you allow it, you choose:

- **What it can do.** **Read notes** is the default. **Read and add to notes** lets it add pages and add to pages.
- **Notebooks.** The notebook you have open is picked for you. You can pick others, or **Every notebook**.

Locked sections are never shared with any app, whatever you pick. An app sees a locked section's name, and nothing inside it.

## When an app wants to change notes

Before an app adds a page, adds to a page, or starts a backup, OpenNote asks: **Allow this change?** Choose **Allow once**, **Always allow for this app**, or **Don't allow**. You can turn the question back on in App permissions with **Ask me before each change**.

Each change an app makes is a step in page history, named "Added via" or "Changed via" and the app's name, so you can see it and restore the page from before it.

## See and change what each app may do

App permissions lists each connected app with when it connected and when it was last used. Change **What it can do** or **Notebooks** at any time. **Revoke** removes the app's access at once; your notes stay as they are.

## The access log

The **Access log** lists every time an app read, added, or was refused, with the page or section by title. It never holds note text or keys, and it stays on your PC, in `api-access.log` in OpenNote's log folder, up to about 3 MB. **Clear the log** empties it; the apps keep their access.

## Pair the web clipper or a mail add-in

A browser extension or a mail add-in pairs with a code instead of a question. In App permissions, choose **Make a pairing code**, then type the code into the extension or add-in. A code works once, for 5 minutes. Five wrong tries from the same extension, add-in, or web page end it there. A paired clipper or add-in can see notebook and section names, so you can pick where to save, and can add new pages. It can't read your notes.

## Connect an AI assistant (MCP)

`opennote mcp` runs a Model Context Protocol server on standard input and output. Its tools are `list_commands`, `list_notebooks`, `list_pages`, `read_page`, `search`, `create_page`, `append_to_page`, and `append_to_daily_note`, plus two that let the assistant check its own work: `inspect_page` (a page's parts, headings, word count, and latest history) and `render_page` (the page's handwriting and drawings as a picture; text isn't drawn). In App permissions, type an optional **Name in page history** (such as "Claude (copyedit)"; it becomes `--author`), choose **Copy MCP config**, and paste it into the assistant's settings. Each assistant gets its own access, read-only to start. Adding or changing a page asks in OpenNote first, and every call is in the access log. Locked sections are never offered to an assistant.

Add `--author "Claude (copyedit)"` to the command in the config to say who makes the changes. Page history then shows, for example, "Changed via Claude Desktop (Claude (copyedit))". The first name is the one you approved; the part in brackets is what the assistant says about itself.

## Outgoing webhooks

A webhook tells another service, such as Zapier or Power Automate, when a page is created or changed, or a tag is added. In App permissions, add the web address (it must start with `https://`), pick the notebooks it covers, and copy its signing secret. Each delivery carries a signature of its body (HMAC-SHA256), so the receiver can check it came from OpenNote. A delivery that fails is tried again a few times, waiting longer each time. Deliveries are in the access log, and the payload names the page but holds no note text.

## How it keeps your notes safe

- OpenNote listens only on `127.0.0.1` (this PC) and on a named pipe that only your own Windows account can open.
- A web page can't use the API. A request from a web page, or one addressed to any name but this PC, is refused.
- Each app has its own key. OpenNote keeps only a fingerprint of it, in Windows Credential Manager, so the key can't be read back from OpenNote.
- Before the `opennote` command sends its key, it checks that the program answering is really OpenNote. That check uses a new 256-bit key each time the API starts, kept in Credential Manager, and in `api-instance.key` in OpenNote's local data folder, which only your account can read. The file is removed when the API stops.
- A request must arrive within 30 seconds and be at most 25 MB, and at most 16 run at once, so a stuck or hostile program can't tie OpenNote up.

## For script writers

OpenNote writes where it listens to `api-endpoint.json` in its local data folder (`%LOCALAPPDATA%\OpenNote`). Send each request to `http://127.0.0.1:<port>/v1/...` with the header `Authorization: Bearer <your key>`. The `opennote` command does all of this for you; see [the command-line tool](Local-API-and-Command-Line).

| Request | What it does | Needs |
|---|---|---|
| `POST /v1/pair` with `{"name": "...", "kind": "app"}` | Asks you, then returns the app's key once | Your approval |
| `GET /v1/notebooks` | The notebooks the app may use | Any access |
| `GET /v1/notebooks/{id}/sections` | Their sections, with locked ones marked | Any access |
| `GET /v1/sections/{id}/pages` | The pages in a section | Read |
| `GET /v1/pages/{id}` (add `?format=md` for Markdown only) | A page as Markdown | Read |
| `GET /v1/search?q=words` | Search, without locked sections | Read |
| `GET /v1/sections/{id}/export` | Every page of a section as Markdown | Read |
| `POST /v1/sections/{id}/pages` with `{"title": "...", "markdown": "..."}` | Adds a page | Add pages |
| `POST /v1/pages/{id}/append` with `{"markdown": "..."}` | Adds to the end of a page | Read and add |
| `POST /v1/daily` with `{"markdown": "..."}` | Adds to today's daily note | Read and add |
| `POST /v1/backup` | Runs a backup now | Read and add, every notebook |
| `GET /v1/commands` | Every command, its parameters, and whether this app's access lets it run | Any access |
| `GET /v1/pages/{id}/inspect` | A page's parts, headings, word count, and latest page history | Read |
| `GET /v1/pages/{id}/render` | The page's strokes as a PNG, in base64 | Read |

The add and change requests also take `"author": "..."` (one line, up to 60 characters), which page history shows after the app's name.

A refused request gets a short reason, such as `locked`, `notInGrant`, or `declined`.

## The opennote command

`opennote` adds to and searches your notes from a terminal or a script. It works only through OpenNote's local API, so it can do no more than you allow in **Settings, then App permissions**.

### Set it up

1. In OpenNote, open **Settings, then App permissions** and turn on **Let apps on this PC connect**.
2. Install the command. OpenNote puts `opennote.exe` in the folder it was installed to. On a Mac or Linux it puts `opennote` in `~/.local/bin` each time it starts. First-time setup asks whether to add it to PATH when it adds OpenNote to the Start menu. You can change that later in App permissions with **Add the opennote command to PATH**, so you can type `opennote` from any folder.
3. Run any command. The first one asks for access in the OpenNote window. The tool starts read-only on the notebooks you pick there. To let it add or change notes, choose **Read and add to notes** for it in App permissions.

OpenNote must be open while you use the command.

### Commands

| Command | What it does |
| --- | --- |
| `opennote notebooks` | Lists the notebooks and sections the tool may use. |
| `opennote pages SECTION` | Lists the pages in a section. |
| `opennote read PAGE` | Prints a page as Markdown. |
| `opennote search WORDS` | Searches pages. Locked sections are never searched. |
| `opennote new SECTION TITLE [TEXT]` | Adds a page. The text comes from `TEXT`, `--file FILE`, or standard input. |
| `opennote append PAGE [TEXT]` | Adds text to the end of a page. |
| `opennote daily [TEXT]` | Adds text to today's daily note. |
| `opennote inspect PAGE` | Shows a page's parts, headings, word count, and latest page history, to check a change. |
| `opennote render PAGE [--out FILE]` | Saves the page's handwriting and drawings as a PNG (text isn't drawn). |
| `opennote export SECTION [--out FOLDER]` | Saves each page of a section as a Markdown file. |
| `opennote commands` | Lists every command and whether the tool's access lets it run. |
| `opennote backup` | Backs up every notebook to the backup folder set in OpenNote. |
| `opennote connect` | Asks OpenNote for access now. |
| `opennote disconnect` | Forgets this tool's key. Revoke it in App permissions to end its access. |
| `opennote mcp` | Runs the assistant connection described in [the local API help](Local-API-and-Command-Line). |

Add `--json` to print OpenNote's answers as JSON. Section and page IDs come from `notebooks` and `pages`. Add `--author "TEXT"` to `new`, `append`, or `daily` to say who made the change; page history shows it after the tool's name.

### Which folders it uses

The command reads a `--file` only from the current folder, and writes `export` and `render` files only into the current folder, unless you name other folders with `--read-root FOLDER` and `--write-root FOLDER` (each can be given more than once). Links and shortcuts are followed before the check. Network folders (`\\server\share`), device paths, names Windows keeps for devices (such as `CON` or `NUL.txt`), and data streams (`file.md:hidden`) are always refused. The message says which folder to allow. This is new in beta 5: a script that read or wrote files outside the current folder before now needs `--read-root` or `--write-root`.

### Exit codes

0 done, 1 failed, 2 wrong arguments, 3 OpenNote isn't reachable, 4 no access.

### Locked sections

A locked section is never read, searched, exported, or backed up in the clear through this command, however it is asked.
