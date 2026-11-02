# Connectors

A connector signs OpenNote in to another service so a feature can use it. Everything is off until you connect it, and you can disconnect at any time.

![The Connectors page in Settings, with a card for each service saying Needs setup](https://raw.githubusercontent.com/XrxcGH/OpenNote/beta/docs/screens/settings-connectors-dark.png)

*Light theme: [settings-connectors-light.png](https://raw.githubusercontent.com/XrxcGH/OpenNote/beta/docs/screens/settings-connectors-light.png)*

## Connect a service

Open Settings, then Connectors. Each service has a card.

| Services | How you connect |
|---|---|
| Microsoft, Google, Slack, Dropbox, Box, and Vimeo | Choose Connect. The service's own sign-in page opens in your browser, never inside OpenNote. |
| Readwise, Canvas, and Moodle | Choose Connect and paste a personal token from your account. |

When a card says Connected, it shows the account name. Choose Disconnect to remove the connection. OpenNote then forgets the token.

## Where your tokens live

OpenNote keeps each token in the system's credential store: Windows Credential Manager, the Keychain on a Mac, or the system keyring (GNOME Keyring or KWallet) on Linux. It never writes one to a file, the log, or the feedback file. Work offline blocks connecting.

## Why a card says Needs setup

The six sign-in services need a client ID. A client ID says which app is asking for access. A copy of OpenNote that was built without them shows Needs setup on those cards. If you have a client ID, choose Add a client ID on the card, paste it, and save. The card then says Not connected and offers Connect. The [connectors guide](https://github.com/XrxcGH/OpenNote/blob/beta/docs/CONNECTORS.md) tells the maintainer where to register and where else the IDs can go. Readwise, Canvas, and Moodle need no setup.

## What connectors do

Each feature below needs its account connected first. If it is not, you get a message and a way to Settings.

### Sync Readwise

Connect Readwise with your token, then press Ctrl+K and choose Sync Readwise. OpenNote makes a notebook named Readwise with a section for each kind of reading, such as Books and Articles, and a page for each book. Each highlight is one block on the page, with your note, its place in the book, and its tags.

The first sync reads everything. Later syncs read only what changed since the last one. A highlight you edit at Readwise is updated on its page, and one you delete there is removed. Blocks you write yourself on a page are never changed. If Readwise asks OpenNote to slow down, what was synced so far stays, and you can sync again in a minute.

### New meeting note

Press Ctrl+K and choose New meeting note. Pick where the meeting is: your Outlook calendar, your Google calendar, or a calendar file (.ics) from your computer. OpenNote reads the last day and the next seven, and shows them in a list. Choose one with the arrow keys and Enter.

The note goes in a section named Meetings in the notebook you have open. It holds the time, the place, who is invited, the join link, and the agenda from the invitation, with an empty Notes heading to type under. Choose the same meeting again and OpenNote opens the note you already have.

The note remembers which meeting it came from. A recording you start on that page remembers it too, so the two always name the same meeting.

### Share a page to Slack or Teams

Open a page, press Ctrl+K, and choose Share page to Teams or Share page to Slack. Pick the channel (in Teams, the team and then the channel), then pick what to post: a PDF of the page, a picture of the page or of the lasso selection, or a link.

The post is made as you, and nothing is sent until you press Post. A link opens the page in OpenNote, so it works only for people who have OpenNote and the same notebook. In Teams a picture shows in the message, and a PDF is put in the channel's Files folder with a link to it in the message.

### Pen settings on all your devices

Connect Google or Microsoft, then press Ctrl+K and choose Sync pen settings across my devices. Your pens (their tools, colors, and widths), the order of the pens, and the drawing bar's choices (the ruler, the grid, the zoom box, the hand you write with, and the formatting bar) are kept in a small file. It sits in a hidden folder of your account that only OpenNote can see. On a second device, choose the same command with the same account, and the pens come over.

After that, OpenNote keeps the devices in step quietly, about every half hour while it is open. Each pen is its own item, so a pen you add on one device and a different pen you add on another both stay. If you change the same pen on two devices, the newer change is kept. A device that has never synced takes the account's settings the first time, so a new tablet doesn't undo your set. The settings of each physical pen (its buttons and pressure curve) stay on the device they belong to. To stop, choose Stop syncing pen settings on this device.

### Tasks with Microsoft To Do and Google Tasks

Connect Microsoft or Google, then press Ctrl+K and choose Sync tasks with Microsoft To Do or Sync tasks with Google Tasks. The tasks you keep in Upcoming (the ones you add and check off yourself) and the tasks in the service's main list are matched. The checkbox, the title, and the due date are copied both ways. With To Do, the time of day on a task is its reminder: set a time in Upcoming and To Do reminds you then, and a reminder set in To Do shows in Upcoming as the time. Google Tasks keeps dates only.

After you have synced once, OpenNote keeps the lists in step while it is open, quietly, about every quarter of an hour. If the same task was changed in both places between two syncs, the newer change is kept and the other is written to the sync log (Ctrl+K, then Show task sync changes made in both places). A task you delete in one place is deleted in the other only if it has not changed there. Otherwise it comes back. Tasks that come from a page, a course, or a calendar file are not synced.

### Courses and assignments

Connect Canvas or Moodle with your personal token, or Google for Classroom. Then press Ctrl+K and choose Bring in course assignments. Pick a course, or all of them. Each course becomes a section in the notebook you have open, with a page for each assignment. The top of the page holds the due date, a link to the assignment, and its instructions. Assignments with a due date also appear in Upcoming, and the ones you have already handed in are checked off.

Bring them in again at any time. OpenNote updates what your school changed and never touches the lines you wrote on a page.

To hand in work, open the page, press Ctrl+K, and choose Submit page as PDF. Pick the course and the assignment, and OpenNote turns the page into a PDF and hands it in. Canvas and Moodle take the file directly. Google Classroom does not accept a file from another app, so OpenNote saves the PDF in your Google Drive and copies its link. In Classroom you attach it from Drive and turn it in yourself.

## The web clipper and mail add-ins

The OpenNote Web Clipper saves a web page into your notes from Edge, Chrome, or Firefox. The Outlook add-in and a Gmail button in the clipper do the same for an email. They talk only to OpenNote on this PC, through the local API, and can do no more than you allow in **Settings, then App permissions**.

### Pair the clipper

1. In OpenNote, open **Settings, then App permissions** and turn on **Let apps on this PC connect**.
2. Choose **Pair a browser extension**, pick what it may do, and read the code OpenNote shows.
3. Open the clipper in your browser, type the port and the code OpenNote shows, and choose **Pair**. A code works once and expires after five minutes.

OpenNote must be open while you clip. To stop a pairing, choose **Revoke** next to it in App permissions, or **Forget this pairing** in the clipper.

### Clip a page

Open the clipper from the toolbar and pick one of three ways to clip:

- **Full page** saves the page. Text you selected is quoted first.
- **Clean article** leaves out menus, sidebars, and comments, and keeps the text and pictures. The clipper finds the article with Mozilla Readability, which comes with it, so nothing is sent anywhere to do this.
- **Region screenshot** lets you drag over part of the page and saves it as a picture.

Pick a title and the section the page goes into, then choose **Clip**. The new page keeps the source address as a link. If OpenNote isn't open, the clipper offers to open it with an `opennote://clip` link instead. OpenNote then asks whether to add a page with the title and the address to Quick notes, and adds it only when you choose **Add**.

### Save an email

In Outlook, open the OpenNote task pane on a message and choose a section. In Gmail, open the clipper on a message and choose **This email**. The page holds the message text and its attachments, with a link back to the message.

Store listings for the extension and the add-ins are the owner's step. Until they are published, load them from the `extensions` folder in developer mode.

## Photos from your phone

Send photos from your phone straight onto the page you have open, with no app to install and no account. It's handy for a whiteboard, a page of a book, or a receipt.

### Send photos

1. Open the page the photos should go on.
2. Choose **Insert**, then **From phone**. OpenNote shows a QR code.
3. Point your phone's camera at the code and open the link it finds.
4. On your phone, choose **Take a photo** or **Choose photos**. Each photo lands on the page as soon as it arrives.
5. Choose **Done** on your PC when you have what you need.

Your phone and your PC need to be on the same Wi-Fi network. A phone using mobile data can't reach the PC.

### What OpenNote does to keep this private

- OpenNote listens on your home or work network only while the **From phone** window is open, and for 10 minutes at most. Closing the window stops it at once.
- The code works once. The phone that opens it is the only one that can send photos, until the window closes.
- After 10 wrong codes, OpenNote stops listening. Choose **Show a new code** to go on.
- Only JPEG and PNG photos come in, each up to 20 MB, and up to 30 for each code. OpenNote reads each photo with size limits, turns it the right way up, and saves a fresh copy. That copy leaves out what the camera stored about the photo, such as where you took it.
- The connection is encrypted with a certificate made for this one session. Your phone's browser may warn that it doesn't know the certificate, because no company signed it. If you want to check it, compare the fingerprint in the browser's certificate details with the one OpenNote shows under the code.

### Tidy up a photo

Scan cleanup straightens a photo of a page and evens out its lighting. When you send one photo, OpenNote opens Clean up scan for it once it is on the page. When you send several, select one on the page, then choose Clean up scan from the command palette. See [Import and export](Import-and-Export).

From phone is on in Beta builds.
