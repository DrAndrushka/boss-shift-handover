# 🏥 Boss Shift Handover

> Keyboard-first inpatient shift handover board. Single HTML file, Latvian report generation, mouse-free workflow.

**Shift's chaos. Handover's clean. Hands stay on the keyboard.** 🫡⌨️

You ran the board all shift. Gloves off, scrub top sweaty, mouse nowhere near you — doesn't matter. Tab through the grid, type, toggle, discharge, generate the report. One flow and you're ready to hand it over to your boss.

No EMR wrestling. No 47-tab spreadsheet. No trackpad acrobatics. One HTML file. Done.

Zero backend. Zero install. Open browser. Survive shift. Drop the report. Leave. 🚪

---

## ⚡ Quick start — 10 seconds to live

**🅰️ Just open it**

```bash
open shiftboard.html
```

**🅱️ Local server** *(if clipboard acts up on* `file://`*)*

```bash
python -m http.server 8000
```

→ [http://localhost:8000/shiftboard.html](http://localhost:8000/shiftboard.html)

That's it. No pip. No Docker. No IT ticket. 🙌

Tab to `+ Patient`. Start typing. Never touch the mouse again if you don't want to. 🖱️🚫

---

## 🩺 What this thing does


| Feature                     | Why you care                                                                                                            |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| ⌨️ **Mouse-free by design** | Full board navigable via `Tab` — add patients, edit cells, toggle belly map, flip status, delete rows, finish the shift |
| 📋 **Patient board**        | Name, dept, dx, comorbidities, todos, belly map, symptoms, notes — all editable inline                                  |
| 🔵 / 🟢 **Status toggle**   | `Tab` to status → `Space` or `Enter`. Active up top. Discharged sinks. Out of sight.                                    |
| 📋 **COMPLETE THE SHIFT**   | `Tab` to the button → `Enter` → structured Latvian handover for every active patient                                    |
| 🤝 **Handover ready**       | `Tab` to **Kopēt** → `Enter`. Boss gets the full picture. You gone.                                                     |
| 💾 **Auto-save**            | `localStorage` — crash the tab, data's still there                                                                      |


Your shift lives in the browser until you clear it. Same machine, same browser. Don't expect it on the ward iPad you borrowed. 📵

---

## ⌨️ Mouse-free workflow — the whole shift without a trackpad

**This is the point.** Built for standing at a ward computer, typing between pages, not precision-clicking tiny squares.

### 🔄 Tab ring — your highway through the board

`Tab` / `Shift+Tab` cycles a continuous focus ring:

```
+ Patient  →  COMPLETE THE SHIFT  →  every cell in the grid  →  wraps back
```

Inside each patient row, in order:


| Stop                                | What you do there                                  |
| ----------------------------------- | -------------------------------------------------- |
| Patient / Dept / Dx / Comorbidities | Type. Auto-saves on every keystroke.               |
| To-do emoji                         | `Space` cycles ❓ → ⌛ → ✅                           |
| To-do text                          | Type the task                                      |
| New to-do line                      | Type → `Enter` adds it, cursor jumps to next       |
| Abdomen squares (3×3)               | `Space` or `Enter` toggles pain region             |
| Abdomen free text                   | Type `vēders mīksts` etc.                          |
| Other symptoms                      | Type                                               |
| Notes                               | Type                                               |
| Status                              | `Space` or `Enter` flips 🔵 active ↔ 🟢 discharged |
| 🗑 Delete                           | `Space` or `Enter` — gone, no confirm dialog       |


Last cell in the grid → `Tab` → back to `+ Patient`. Loop it. Never leave the keyboard. 🏃‍♂️💨

### ⚡ Power shortcuts — from anywhere on the board


| Shortcut           | Action                                                          |
| ------------------ | --------------------------------------------------------------- |
| `⌘/Ctrl+Enter`     | ➕ New patient — instant, focus lands on name field              |
| `⌘/Ctrl+Backspace` | 🗑 Delete the patient row you're in — instant, no mercy         |
| `Esc`              | ✖ Close handover modal, focus returns to **COMPLETE THE SHIFT** |


Works even when you're mid-cell. No menu. No dialog. No "are you sure?" — you're sure. 😤

### 📋 End-of-shift — still no mouse

1. `Tab` → **COMPLETE THE SHIFT** → `Enter`
2. Review the report in the modal *(editable before you hand it over)*
3. `Tab` → **Kopēt** → `Enter` *(copies to clipboard)*
4. `Esc` → back to the board

Four keys. Boss briefed. Mouse untouched. Legend. 🫡

---

## 📤 Handover output — how the report reads

Per **active** patient. Latvian. Clinical. No fluff.

1. 👤 **Who** — `Vārds - nodaļa - diagnoze (blakusdiagnozes: …)`
2. 🫃 **Vēders** — 3×3 pain map → `sāp [reģioni]` or `vēders nesāpīgs` + free text
3. 🤢 **Citi simptomi** — only if you wrote something
4. ✅ **Izdarīts** — done todos
5. ⌛ **Gaida** — pending todos *(❓ unanswered? omitted. boss doesn't need your homework list.)*
6. 📝 **Notes** — closing line, only if present

---

## 🫃 Abdomen grid — patient's POV, not yours

You're facing the patient. **Your left = their right.** Don't flip it or you'll sound like you never examined anyone.

```
labā paribe     | epigastrijs  | kreisā paribe
labais sāns     | ap nabu      | kreisis sāns
labais iegurnis | hipogastrijs | kreisais iegurnis
```

`Tab` to a square → `Space` toggles it. `Tab` to the text field below → type. Handover writes itself. 🎯

---

## 🔒 Data & privacy

Patient data stays in the **browser only** — `localStorage` key `shiftboard.current`. Not written into `shiftboard.html`, not sent to any server, and **not included in `git push`** unless someone manually commits a backup file.

- **Unencrypted** plain text in that browser profile
- **No cloud backup or sync** — clearing browser data removes the board
- `**file://` and `localhost` are separate** — each stores its own copy
- **Shared or clinical workstations** — use a private browser profile; delete rows after handover when possible

This is a local scratchpad, not a certified medical record system. 🔒

---

## ⚠️ Limitations — know what you're working with

- **Demo patient on first open** — `Smirnovs-53M` loads if storage is empty. Delete if you don't want it. 🗑
- **Delete = instant** — no undo, no confirm dialog. `⌘/Ctrl+Backspace` means gone. 😤
- **Discharged ≠ deleted** — 🟢 rows sink to the bottom but stay until you remove them.
- `**file://` vs `localhost**` — opening the file directly vs via `python -m http.server` = **separate** saved boards.
- **No export / import** — no JSON backup yet. Browser storage is the only copy.
- **No multi-user / no sync** — one board per browser profile on one machine.
- **Clipboard** — copy may fail on `file://`; use the local server if **Kopēt** acts up.
- **Scale** — 40 patients? Fine. Hundreds of old rows never deleted? Board gets sluggish. Clean up discharged patients.

---

## 📁 Files


| File               | What                                                    |
| ------------------ | ------------------------------------------------------- |
| `shiftboard.html`  | 🧠 The whole app. HTML + CSS + JS. One file army.       |
| `requirements.txt` | 📭 Empty. Nothing to install. You're welcome.           |
| `.github/about.md` | 🏷 Copy-paste text for GitHub repo description & topics |


---

## 📜 License

MIT — see [LICENSE](LICENSE). Use it. Fork it. Hand your shift off in style. 🤝

---

*Built for the doc who'd rather be in bed than still typing at 22:47 — and definitely not still clicking.* 🌙⌨️