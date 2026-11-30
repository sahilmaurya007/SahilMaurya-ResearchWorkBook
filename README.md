# 🔗 Sahil Maurya — Research WorkBook

**Important Links · Research Scholar · SCEE**

A password-protected link library / resource workbook website, ready to host on **GitHub Pages**.
Everything lives in **one file**: `index.html`. No CDN, no fonts, no libraries, no backend — it even works offline.

> **Note:** The site password is not written in this README. Keep it private with you.

---

## 📌 What this website does

| Feature | Details |
|---|---|
| 🔒 **Site lock** | The site does not open without the password. The password is stored only as a hash inside the file, never as plain text. |
| ➕ **Add New** | Save a name, an official link, documents and a website — all in one place. |
| 📄 **Multiple documents** | PDF / README / DOC / DOCX / TXT / MD / XLS / PPT / ZIP — **one file or three at the same time**; everything you upload stays saved. |
| 🌐 **Website / index.html** | Box 4 accepts a website link, or you can attach an `index.html` file directly (it opens in a new tab). |
| 🔑 **Entry password (optional)** | Lock any single entry with its own password — a **Yes / No** choice plus a password box. |
| 🔍 **Search** | Filter instantly by name, link or file name. |
| ✏️ **Edit / 🗑 Delete** | Every card has edit and delete buttons. |
| 💾 **Backup / Import** | Export all data (with files) as a `.json` file and import it on any device. |
| 📱 **Responsive** | Works on mobile, tablet and laptop. |

---

## 🚀 How to use

1. Open `index.html` in any browser (double-click is enough).
2. Enter your site password.
3. Click **Add New** and fill the form.

---

## 📝 The boxes in Add New

| Box | What to fill | Required? |
|---|---|---|
| **1. Name / Title** | Name of the entry | ✅ Yes |
| **2. Official Link** | Any official link — `https://` is added automatically | Optional |
| **3. Documents** | PDF / README / DOC / DOCX / TXT / MD … (one or several together) | Optional |
| **4. Website** | A website link **or** attach an `index.html` file | Optional |
| **5. Password protection** | `No` = everyone can view · `Yes` = set a password + hint | Optional |
| **Note** | A short description | Optional |

### How the entry password works (Box 5)
- Choose **Yes** and a password box opens, plus an optional hint box.
- That entry's **official link, all documents and the index.html website** get locked.
- In the grid the entry becomes a **🔒 PASSWORD PROTECTED** card: the name is visible, the rest is hidden.
- Type the password in the card and press **Unlock** (or Enter). Wrong password shows *"Galat password."*; the correct one opens it.
- The unlock lasts **for that session only** — closing the tab locks it again. **Lock now** locks it instantly.
- The password is stored only as a **hash** (never as plain text, not even in a backup file).
- **Forgot it?** It cannot be recovered, but you can open **Edit** and set a new password (editing needs the site password, which is the master key).

---

## 🌐 Hosting on GitHub Pages

1. Create a new **public** repository on GitHub, for example `SahilMaurya-ResearchWorkBook`.
2. Upload `index.html` (and `README.md` if you want) to the **root** of the repo.
3. Go to **Settings → Pages**
   - *Source*: **Deploy from a branch**
   - *Branch*: **main** · folder **/ (root)**
   - Click **Save**
4. After 1–2 minutes the site is live:
   `https://<username>.github.io/SahilMaurya-ResearchWorkBook/`

> If the repository is named `<username>.github.io`, the site opens directly at `https://<username>.github.io/`.

### Adding your own page
Upload your other page (for example the FPGA validation page) to the same repo as `profile.html`, then put its link in **Box 4** of an entry:
`https://<username>.github.io/SahilMaurya-ResearchWorkBook/profile.html`

---

## 🔑 Changing the site password

In `index.html`, inside the `script`, you will find:

```js
var PASS_HASH = "<your_new_hash_here>";   // hash of the current password
```

To create a new hash, open the browser console and run:

```js
function hash(s){var x=2166136261;for(var i=0;i<s.length;i++){x^=s.charCodeAt(i);x=Math.imul(x,16777619);}return (x>>>0).toString(16);}
hash("SM::YOUR_NEW_PASSWORD::links")
```

Paste the output into `PASS_HASH`. The password itself is never written anywhere — keep it out of the README, the repo and commit messages.

---

## 💾 Where the data is saved — please read

- Entries and uploaded files (PDF, DOC, etc.) are saved in **your browser's IndexedDB** — on that device, in that browser.
- GitHub Pages is **static hosting**: there is no server, so uploaded files are **never sent to GitHub**. (That is also why they stay private.)
- This means:
  - On another device or another browser, entries will not appear.
  - Clearing the browser's site data will delete them.
- **Solution:** click **Backup** (top right) → a `.json` file downloads with all files and password protection included.
  On the new device, open the site → **Import** → choose that file → everything is back.

> Want a file permanently in the repo? Upload it to the repo normally and link it in Box 2 or Box 4.

---

## ⚠️ Honest security note

- This is a **static site**, so the password is a "soft gate". Anyone can view the HTML source. However:
  - your entries and files never reach a server (they stay only in your browser), so the content is not exposed;
  - passwords are stored only as hashes.
- True bank-level privacy needs a backend with a login, which GitHub Pages cannot provide.

---

## 🧪 Test checklist (all passing)

- [x] Wrong site password shows an error, correct one unlocks
- [x] Add New: name + link + 2–3 files + index.html
- [x] Files download · official link and website open
- [x] Entry password: Yes/No toggle, error on wrong password, unlock on correct one
- [x] Lock now / re-locks in a new session
- [x] Edit / Delete / Search
- [x] Backup (.json) and Import (with protection kept)
- [x] Data stays after reload
- [x] Responsive on mobile / tablet

---

## 📁 Files

| File | Purpose |
|---|---|
| `index.html` | The whole website — design, site password, Add New, entry password, storage, backup |
| `README.md` | This guide |

---

## ❓ Troubleshooting

| Problem | Solution |
|---|---|
| Site opens but entries are missing | You are on another browser/device, or browser data was cleared — use a **Backup** file and **Import** it. |
| An uploaded file was not saved | Private/incognito mode or blocked storage — try a normal window. |
| Forgot an entry password | Open **Edit** and set a new one (the site password is required). |
| 404 on GitHub Pages | The file must be named exactly `index.html` in the root folder; Pages must use branch `main`, folder `/ (root)`. |
| Old version still showing after an update | Press `Ctrl + Shift + R` (hard refresh) or wait 1–2 minutes. |

---

**Sahil Maurya — Research WorkBook** · Important Links · Research Scholar · SCEE
