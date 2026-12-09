# Local Storage on Windows

Where things live on your computer, and where code should go.

## Where code goes

```
C:\Users\<you>\                ← your user folder: %USERPROFILE% in Windows, ~ in Git Bash
├── Desktop\                   ← temporary items only
├── Documents\
├── Downloads\                 ← an inbox: sort or delete regularly
└── code\                      ← all repos live here
    ├── code-training\         ← this program
    ├── school\                ← class work (never in public repos)
    ├── personal\
    ├── forks\                 ← other people's repos you contribute to
    └── scratch\               ← throwaway tests
```

**Rules**
1. Keep code **out of cloud-synced folders** (OneDrive, iCloud, Dropbox). Sync tools and Git fight over files. On Windows, OneDrive often syncs `Desktop` and `Documents`. Check by clicking the address bar in File Explorer: a path containing `\OneDrive\` means the folder is synced.
2. **Category folders are plain folders; only project folders are repos.** Never put a repo inside another repo.
3. **Names:** lowercase with hyphens and no spaces, matching the GitHub repo name.
4. `git clone` creates the project folder for you. Run it from inside the category folder.
5. Pin `code` to **Quick access** for one-click access.

## The rest of the C: drive

| Folder | What it holds | Touch it? |
|---|---|---|
| `C:\Windows` | The operating system | Never |
| `C:\Program Files`, `C:\Program Files (x86)` | Installed apps | Installers manage these |
| `C:\ProgramData` *(hidden)* | Shared app data | Rarely |
| `C:\Users\<you>\AppData` *(hidden)* | Per-user app settings and installs | Look, don't edit casually |

Inside `AppData`:
- **`Roaming`**: app settings that follow your account (for example, VS Code's settings).
- **`Local`**: settings and caches for this computer only. Python usually installs to `AppData\Local\Programs\Python`.
- **`Local\Temp`** (open it with `%TEMP%`): scratch space that's safe to clear.

## Paths in different tools

| Where | Format |
|---|---|
| File Explorer / PowerShell | `C:\Users\you\code` |
| Git Bash | `/c/Users/you/code` or `~/code` |
| Python | `C:/Users/you/code` works too |

## Habits

- Turn on **View → Show → Hidden items** and **File name extensions** in File Explorer.
- Never edit or delete anything inside a `.git` folder.
- Git is a backup **only once you push**. Use File History for everything else.
- Reorganize gradually: new things go in the right place, and old things move when you next touch them.
