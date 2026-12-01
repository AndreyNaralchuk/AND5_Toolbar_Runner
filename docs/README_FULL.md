# AND5_Toolbar_Runner - full description

Short version: [README.md](../README.md).

![C](https://img.shields.io/badge/c-%2300599C.svg?style=for-the-badge&logo=c&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-%23008FBA.svg?style=for-the-badge&logo=cmake&logoColor=white)
![Visual Studio](https://img.shields.io/badge/Visual%20Studio%202022-%235C2D91.svg?style=for-the-badge&logo=visualstudio&logoColor=white)
![Windows](https://img.shields.io/badge/Win32%20API-%230078D6.svg?style=for-the-badge&logo=windows&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-%235391FE.svg?style=for-the-badge&logo=powershell&logoColor=white)
![XML](https://img.shields.io/badge/XML%20%28XmlLite%29-%23005FAD.svg?style=for-the-badge&logo=xml&logoColor=white)
![Markdown](https://img.shields.io/badge/markdown-%23000000.svg?style=for-the-badge&logo=markdown&logoColor=white)
![Mermaid](https://img.shields.io/badge/Mermaid-%23FF3670.svg?style=for-the-badge&logo=mermaid&logoColor=white)

<hr>

A Windows system tray toolbar. The tray icon opens a menu. The menu is built from `AND5_toolbar.xml`. A menu item runs a script or program as administrator.

**Status: working.** The program builds, reads `AND5_toolbar.xml`, shows the menu with icons and runs the commands (see [Status](#status)). Open items: single instance, and XML reload without restart.

The folder `AND5_SCRIPTS_HOME` in the repository is a working sample of the scripts root: it has `AND5_toolbar.xml`, scripts (`AND5_com`, `AND5_de`), programs (`BIN`) and icons.

---

## Contents

1. [What the program does](#what-the-program-does)
2. [UI example](#ui-example)
3. [Tech stack](#tech-stack)
4. [AND5_toolbar.xml format](#and5_toolbarxml-format)
5. [Environment variables and paths](#environment-variables-and-paths)
6. [Repository layout](#repository-layout)
7. [Diagrams](#diagrams)
8. [Build](#build)
9. [Run](#run)
10. [Status](#status)

---

## What the program does

- Adds an icon to the tray (`Shell_NotifyIcon`), tooltip `Andreys TOOLBAR`.
- Left and right click open the same menu.
- The menu and the submenus are built from XML. Items have `.ico` icons.
- `Separator` in the XML gives a divider.
- `About` without a command shows the About window. `Exit` without a command closes the program.
- An item with a command starts `powershell.exe` as administrator (`runas`). If the file is missing: warning `Executable file is not found.`
- After an Explorer restart the icon comes back to the tray (`TaskbarCreated`).

---

## UI example

The toolbar menu of the running program:

![UI example: tray menu of AND5_Toolbar_Runner](UI_Example.png)

---

## Tech stack

| Layer | Solution |
|---|---|
| Language | C17, no C++, no runtimes |
| UI | Win32 API: hidden window, `Shell_NotifyIconW`, `CreatePopupMenu`, `TrackPopupMenuEx` |
| Menu icons | `LoadImageW` → 32-bit PARGB `HBITMAP` → `MENUITEMINFO.hbmpItem` (as `PhIconToBitmap` in System Informer) |
| XML | XmlLite (part of Windows), DTD prohibited |
| Paths | `GetEnvironmentVariableW`, `PathCchCombine` |
| Start | `ShellExecuteExW`, verb `runas` |
| Build | CMake + MSVC (Visual Studio 2022), `/MT`, Unicode, `/W4`, SubSystem Windows |

---

## AND5_toolbar.xml format

File: `AND5_SCRIPTS_HOME\AND5_toolbar.xml`. Example: [`AND5_SCRIPTS_HOME\AND5_toolbar.xml`](../AND5_SCRIPTS_HOME/AND5_toolbar.xml). The icons are next to the scripts: `AND5_SCRIPTS_HOME\AND5_com\toolbar\*.ico`, `AND5_SCRIPTS_HOME\AND5_com\daily_scripts\*.ico`, `AND5_SCRIPTS_HOME\AND5_de\service_scripts\...`.

| Tag | Where | Purpose |
|---|---|---|
| `<toolbar>` | root | One per file |
| `<menu>` | in `<toolbar>` | Top-level item |
| `<submenu>` | in `<menu>` | Submenu item (one level of nesting) |
| `<name>` | in `<menu>`, `<submenu>` | Item text. `Separator`, `About`, `Exit` are special names |
| `<icon>` | in `<menu>`, `<submenu>` | Path to an `.ico`, relative to `%AND5_SCRIPTS_ROOT%`. Can be empty |
| `<command>` | in `<menu>`, `<submenu>` | `VARIABLE#relative\path`. Optional |

```xml
<toolbar>
	<menu>
		<name>TC_DATA</name>
		<icon>AND5_com\toolbar\folder.ico</icon>
		<command>AND5_SCRIPTS_ROOT#AND5_com\daily_scripts\TC_DATA.bat</command>
		<submenu>
			<name>model.xml</name>
			<icon>AND5_com\toolbar\xml.ico</icon>
			<command>AND5_SCRIPTS_ROOT#AND5_com\toolbar\201_open_model_xml.bat</command>
		</submenu>
	</menu>
	<menu>
		<name>Separator</name>
		<icon />
	</menu>
</toolbar>
```

How the item type (`AND5_TB_KIND`) is found:

| Condition (in this order) | Type |
|---|---|
| `name` = `Separator` | `AND5_TbSeparator` |
| has `command` | `AND5_TbCommand` |
| `name` = `About` | `AND5_TbAbout` |
| `name` = `Exit` | `AND5_TbExit` |
| else | `AND5_TbNone` (submenu group only) |

A `<menu>` with a `<command>` and a `<submenu>`: the command is the first line of the submenu (Win32 limit). Items are found by `Id`, so equal names do not conflict. The command is `powershell.exe -Command "& '<path>'"`, so paths with spaces work.

### Minimum for a working file

- Needed: one `<menu>` with `<name>`. The root tag name is not checked.
- Not needed: `<icon>`, `<command>`, `<submenu>`.
- Not allowed: `<!DOCTYPE>` (DTD is prohibited).
- `<name>Exit</name>` without `<command>` closes the program. `<name>About</name>` without `<command>` shows the About window.
- An item with a name but no `<command>` (and not About or Exit) is shown, but a click does nothing.
- If the XML is broken, missing, or has no `<menu>`, the program shows a fallback menu with `About` and `Exit` only.

Smallest useful file:

```xml
<toolbar>
	<menu>
		<name>Task Manager</name>
		<command>AND5_com\daily_scripts\Task_Manager.bat</command>
	</menu>
	<menu>
		<name>Exit</name>
	</menu>
</toolbar>
```

---

## Environment variables and paths

| Variable | Purpose |
|---|---|
| `AND5_SCRIPTS_ROOT` | Scripts root. `<icon>` and the tray icon `AND5_com\toolbar\AND5_ok.ico` are relative to it |
| `AND5_SCRIPTS_HOME` | Folder with `AND5_toolbar.xml` |

- XML path: the first command-line argument, else `%AND5_SCRIPTS_HOME%\AND5_toolbar.xml`.
- Command `AND5_SCRIPTS_ROOT#BIN\tcpview64.exe` → `%AND5_SCRIPTS_ROOT%\BIN\tcpview64.exe`.
- If there is no tray icon, the built-in icon from the resources is used (`src\AND5_ok.ico`, put into the exe at build time by `src\AND5_app.rc`).
- If `AND5_SCRIPTS_ROOT` is not set, the root is `AND5_SCRIPTS_HOME` (or the XML folder, if the XML is given as an argument). The program also sets `AND5_SCRIPTS_ROOT` for itself, so that `AND5_SCRIPTS_ROOT#...` commands and the scripts find it. Without this the menu shows no icons.
- In the repository both variables point to one folder: `AND5_SCRIPTS_HOME` in the repository folder. The XML is directly in the scripts root.

To test on this copy (in the repository folder):

```powershell
$env:AND5_SCRIPTS_ROOT = (Resolve-Path .\AND5_SCRIPTS_HOME).Path
$env:AND5_SCRIPTS_HOME = $env:AND5_SCRIPTS_ROOT
.\bin\AND5_Toolbar_Runner.exe
```

---

## Repository layout

```
AND5_Toolbar_Runner\
├── CMakeLists.txt
├── README.md                        short description
├── SysTool_Design_Summary.md        design summary: goal, modules, layers
├── Mermaid_for_VSCode.md            supported Mermaid types
├── docs\
│   ├── README_FULL.md               full description (this file)
│   └── UI_Example.png               screenshot of the menu
├── bin\
│   └── AND5_Toolbar_Runner.exe      build result
├── example\
│   └── Procmon64.exe                Sysinternals sample
├── AND5_SCRIPTS_HOME\               working sample of the scripts root. Only AND5_toolbar.xml is in git
│   ├── AND5_toolbar.xml             menu description, the example menu
│   ├── AND5_com\                    common scripts and icons (not in git)
│   │   └── toolbar\                 toolbar scripts and icons
│   ├── AND5_de\                     development scripts (BMIDE, Eclipse, JD-GUI, SQL) (not in git)
│   └── BIN\                         programs (Autoruns, TCP View, Bginfo): not in git, their license
│                                    does not allow it. Download them from Microsoft (see README.md)
└── src\
    ├── AND5_app.h          common types, constants, prototypes
    ├── AND5_main.c         wWinMain, hidden window, message loop
    ├── AND5_config.c       environment variables, paths
    ├── AND5_xml.c          AND5_toolbar.xml → AND5_TB_ITEM tree
    ├── AND5_icon.c         .ico → PARGB HBITMAP
    ├── AND5_menu.c         AND5_TB_ITEM tree → HMENU, find by ID
    ├── AND5_tray.c         tray icon
    ├── AND5_exec.c         About, Exit, run a command
    ├── AND5_resource.h
    ├── AND5_app.rc         program icon
    ├── AND5_ok.ico         program icon file (in git, so a clean clone builds)
    └── AND5_app.manifest   Common Controls v6, PerMonitorV2, asInvoker
```

---

## Diagrams

### 1. Modules

```mermaid
flowchart LR
    XML[(AND5_toolbar.xml)]
    ENV[/Environment variables/]
    PS[[powershell.exe runas]]

    subgraph EXE [AND5_Toolbar_Runner.exe]
        direction LR
        MAIN[AND5_main.c<br>window and message loop]
        CFG[AND5_config.c<br>paths]
        X[AND5_xml.c<br>parser]
        M[AND5_menu.c<br>HMENU]
        T[AND5_tray.c<br>tray icon]
        E[AND5_exec.c<br>actions]
    end

    ENV --> CFG
    XML --> X
    MAIN --> CFG
    MAIN --> X
    MAIN --> M
    MAIN --> T
    MAIN --> E
    X --> M
    E --> CFG
    E --> PS

    classDef core fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef data fill:#FEF3C7,stroke:#D97706,color:#422006
    classDef ui fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef ext fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D
    class MAIN,CFG core
    class X,XML,ENV data
    class M,T ui
    class E,PS ext
    style EXE fill:#F8FAFC,stroke:#64748B
```

### 2. Data structures

```mermaid
classDiagram
    class AND5_TB_ITEM {
        AND5_TB_KIND Kind
        WCHAR Name
        WCHAR Icon
        WCHAR Command
        UINT Id
        HBITMAP Bitmap
        PAND5_TB_ITEM Items
        ULONG Count
    }
    class AND5_TB_KIND {
        <<enumeration>>
        AND5_TbNone
        AND5_TbCommand
        AND5_TbSeparator
        AND5_TbAbout
        AND5_TbExit
    }
    class AND5_CONFIG {
        WCHAR Root
        WCHAR Home
        WCHAR XmlFile
    }
    AND5_TB_ITEM --> AND5_TB_KIND
    AND5_TB_ITEM o-- AND5_TB_ITEM : Items

    style AND5_TB_ITEM fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#172554
    style AND5_TB_KIND fill:#FEF3C7,stroke:#D97706,stroke-width:2px,color:#422006
    style AND5_CONFIG fill:#DCFCE7,stroke:#16A34A,stroke-width:2px,color:#14532D
```

- One structure `AND5_TB_ITEM` for the whole tree: root → `menu` → `submenu`.
- `Name` is 128 characters, `Icon` and `Command` are `MAX_PATH`.
- `Id` is set by `AND5_menu.c`: from `AND5_ID_FIRST` = 40000, in order.
- Memory: `HeapAlloc` / `HeapReAlloc`, released by `AND5_XmlFree`.

### 3. XML model

```mermaid
erDiagram
    TOOLBAR:::blue ||--o{ MENU : contains
    MENU:::green ||--o{ SUBMENU : contains
    MENU {
        string name
        string icon
        string command "optional"
    }
    SUBMENU:::yellow {
        string name
        string icon
        string command "optional"
    }

    classDef blue fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef green fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef yellow fill:#FEF3C7,stroke:#D97706,color:#422006
```

### 4. Life cycle

```mermaid
stateDiagram-v2
    [*] --> Config : wWinMain
    Config --> LoadXml : AND5_CfgInit
    LoadXml --> BuildMenu : AND5_XmlLoad
    BuildMenu --> Idle : AND5_MenuBuild + AND5_TrayAdd
    Idle --> MenuOpen : click on the icon
    MenuOpen --> Idle : menu closed
    MenuOpen --> Execute : WM_COMMAND
    Execute --> Idle : About or command
    Execute --> Shutdown : Exit
    Idle --> Idle : TaskbarCreated / AND5_TrayAdd
    Shutdown --> [*] : AND5_TrayRemove + AND5_XmlFree

    classDef start fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef work fill:#FEF3C7,stroke:#D97706,color:#422006
    classDef idle fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef stop fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D

    class Config,LoadXml,BuildMenu start
    class MenuOpen,Execute work
    class Idle idle
    class Shutdown stop
```

### 5. Click on a menu item

```mermaid
%%{init: {'theme':'base','themeVariables': {'actorBkg':'rgb(219,234,254)','actorBorder':'rgb(37,99,235)','actorTextColor':'rgb(23,37,84)','actorLineColor':'rgb(37,99,235)','signalColor':'rgb(23,37,84)','signalTextColor':'rgb(23,37,84)','noteBkgColor':'rgb(254,243,199)','noteBorderColor':'rgb(217,119,6)','noteTextColor':'rgb(66,32,6)','activationBkgColor':'rgb(220,252,231)','activationBorderColor':'rgb(22,163,74)'}}}%%
sequenceDiagram
    actor User
    box rgb(219, 234, 254) AND5_Toolbar_Runner.exe
        participant Tray as AND5_tray.c
        participant Main as AND5_main.c
        participant Menu as AND5_menu.c
        participant Exec as AND5_exec.c
        participant Cfg as AND5_config.c
    end
    box rgb(254, 226, 226) Windows
        participant PS as powershell.exe
    end

    User->>Tray: click on the icon
    Tray->>Main: AND5_WM_TRAY
    Main->>+Menu: AND5_MenuShow
    User->>Menu: choose an item
    Menu-->>-Main: WM_COMMAND id
    Main->>Menu: AND5_MenuFind id
    Main->>+Exec: AND5_ExecItem
    Exec->>Cfg: AND5_CfgResolveCommand
    Cfg-->>Exec: full path
    alt file found
        Exec->>PS: ShellExecuteEx runas
    else file missing
        Exec->>User: Executable file is not found
    end
    deactivate Exec
```

### 6. Menu build

In Win32 a group item cannot be clicked. Thus the command of the `menu` itself (for example `TC_DATA`) is the first line of its submenu, followed by a divider.

```mermaid
flowchart TD
    A[AND5_TB_ITEM] --> B{Kind = Separator}
    B -->|yes| S[MF_SEPARATOR]
    B -->|no| C{has Items}
    C -->|no| L[AND5_MenuAddLeaf<br>item with ID]
    C -->|yes| D{Kind = Command}
    D -->|yes| F[in the submenu: own item<br>and divider]
    D -->|no| G[empty submenu]
    F --> H[AND5_MenuAdd for each Items]
    G --> H
    H --> P[MIIM_SUBMENU]

    style A fill:#DBEAFE,stroke:#2563EB,color:#172554
    style B fill:#FEF3C7,stroke:#D97706,color:#422006
    style C fill:#FEF3C7,stroke:#D97706,color:#422006
    style D fill:#FEF3C7,stroke:#D97706,color:#422006
    style S fill:#F3E8FF,stroke:#9333EA,color:#3B0764
    style L fill:#DCFCE7,stroke:#16A34A,color:#14532D
    style F fill:#DCFCE7,stroke:#16A34A,color:#14532D
    style G fill:#DCFCE7,stroke:#16A34A,color:#14532D
    style H fill:#DCFCE7,stroke:#16A34A,color:#14532D
    style P fill:#DCFCE7,stroke:#16A34A,color:#14532D
```

---

## Build

Needed: Visual Studio 2022 with the workload "Desktop development with C++" (it includes CMake).

From Developer PowerShell for VS 2022, in the repository folder:

```powershell
cmake -S . -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
```

Result: `bin\AND5_Toolbar_Runner.exe`. One file, no installer. The folder `build` has only intermediate files.

Or: Visual Studio → "Open Folder" → the repository folder `AND5_Toolbar_Runner`.

---

## Run

```powershell
AND5_Toolbar_Runner.exe                     # XML from %AND5_SCRIPTS_HOME%
AND5_Toolbar_Runner.exe D:\path\my.xml      # custom XML
```

For autostart at logon: a shortcut in `shell:startup` or a task in Task Scheduler.

### Install with PowerShell

Run in a normal PowerShell window. The script downloads the program to `%LOCALAPPDATA%\AND5_Toolbar_Runner`, adds a shortcut to autostart and starts the program.

```powershell
$dir = Join-Path $env:LOCALAPPDATA 'AND5_Toolbar_Runner'
$exe = Join-Path $dir 'AND5_Toolbar_Runner.exe'
New-Item -ItemType Directory -Force -Path $dir | Out-Null

# Download the latest release
Invoke-WebRequest -Uri 'https://github.com/AndreyNaralchuk/AND5_Toolbar_Runner/releases/latest/download/AND5_Toolbar_Runner.exe' -OutFile $exe

# Autostart shortcut
$lnk = Join-Path ([Environment]::GetFolderPath('Startup')) 'AND5_Toolbar_Runner.lnk'
$sc = (New-Object -ComObject WScript.Shell).CreateShortcut($lnk)
$sc.TargetPath = $exe
$sc.WorkingDirectory = $dir
$sc.Save()

# Start now
Start-Process $exe
```

The program needs the variable `AND5_SCRIPTS_HOME` (folder with `AND5_toolbar.xml`), or a path to the XML file as the first argument. Set the variable once:

```powershell
[Environment]::SetEnvironmentVariable('AND5_SCRIPTS_HOME', 'D:\path\AND5_SCRIPTS_HOME', 'User')
```

To remove the program: delete the folder `%LOCALAPPDATA%\AND5_Toolbar_Runner` and the shortcut `AND5_Toolbar_Runner.lnk` in `shell:startup`.

---

## Status

| Module | State |
|---|---|
| `AND5_main.c` | Done: window, message loop, `TaskbarCreated` |
| `AND5_tray.c` | Done |
| `AND5_config.c` | Done |
| `AND5_exec.c` | Done: About, Exit, `runas powershell.exe` |
| `AND5_icon.c` | Done: port of `PhIconToBitmap` (Buffered Paint, alpha from the mask) |
| `AND5_menu.c` | Done, with icons from `AND5_icon.c` |
| `AND5_xml.c` | Done: `AND5_XmlLoad` with XmlLite, DTD prohibited. If the file is bad, it gives the menu About / Exit and returns `FALSE` |

Tested: Release x64 build without warnings at `/W4`; the exe starts with `AND5_SCRIPTS_HOME\AND5_toolbar.xml`; the menu and the submenus show icons with transparency (screenshots).

### Changes 2026-12-01

- The Sysinternals programs and `7za.exe` in `AND5_SCRIPTS_HOME\BIN` are no longer in git (their license does not allow to give them to others). `README.md` tells how to download them from Microsoft.
- `README.md` has a warning: every command starts as administrator, the UAC prompt does not show the script.
- The exe icon is `src\AND5_ok.ico`, so a clean clone builds.
- No change in the C code.

Tests (MSVC 14.37, `/W4`, 0 warnings). A menu click is a `WM_COMMAND` with the item id to the hidden window:

| Test | Result |
|---|---|
| Start with a test XML (item, `Separator`, missing file, group with its own command, `About`, `Exit`, empty `<icon />`) | runs, no message, hidden window |
| `.ps1` item | runs as administrator, `AND5_SCRIPTS_ROOT` is the XML folder |
| `.bat` item with `AND5_SCRIPTS_ROOT#`, the own command of a group | runs as administrator |
| Item with a missing file | message "Executable file is not found" |
| `About`, `Exit` | About window; exit code 0 |
| Broken XML, XML with `<!DOCTYPE>` | message "XML file is not loaded", fallback menu About / Exit works |
| No XML argument and no `AND5_SCRIPTS_HOME` | message "XML file is not found", fallback Exit works |
| Example `AND5_SCRIPTS_HOME\AND5_toolbar.xml`, item "Task Manager" | Task Manager starts |

Not tested by the script: the look of the menu and the icons, the real UAC prompt (the test process was already elevated).

Next steps:

- [x] `AND5_XmlLoad` with XmlLite (`CreateXmlReader`, `XmlReaderProperty_DtdProcessing = DtdProcessing_Prohibit`).
- [x] `MenuLoadIcon`: `.ico` → 32-bit PARGB `HBITMAP` (`AND5_icon.c`).
- [ ] Single instance (named mutex).
- [ ] Reload XML without restart (menu item or file watch).
