# AND5_Toolbar_Runner

Full description: [docs/README_FULL.md](docs/README_FULL.md).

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

**Status: working.** Built with MSVC, `/W4`, 0 warnings. Open items: single instance, and XML reload without restart.

## 📥 Download

You can download the latest stable version of the program on the releases page:

[![Download Latest Release](https://img.shields.io/github/v/release/AndreyNaralchuk/AND5_Toolbar_Runner?style=for-the-badge&label=Download&logo=github)](https://github.com/AndreyNaralchuk/AND5_Toolbar_Runner/releases/latest)

| Platform | File | Size | Note |
| :--- | :--- | ---: | :--- |
| **Windows** | [`AND5_Toolbar_Runner.exe`](https://github.com/AndreyNaralchuk/AND5_Toolbar_Runner/releases/latest/download/AND5_Toolbar_Runner.exe) | 145 KB | Windows 10 and later, x64, one file, no installer |

## UI example

Left or right click on the tray icon. The menu comes from `AND5_toolbar.xml`.

![UI example: tray menu of AND5_Toolbar_Runner](docs/UI_Example.png)

> [!WARNING]
> This program is made mainly for developers, for their own admin workstation or server.
> **Every** item with `<command>` starts as administrator (`runas`). The UAC prompt always shows only "Windows PowerShell" from Microsoft, not the script that will run. Any program of the same user that can change the XML file or a script gets administrator rights with your next "Yes". Where UAC does not ask (UAC off, or the built-in Administrator account), it gets them without a question.
> Keep the XML file and the scripts in a folder that only administrators can change, and do not put programs that do not need administrator rights into the menu.

## Install with PowerShell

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

## Features

- Tray icon (`Shell_NotifyIconW`), tooltip `Andreys TOOLBAR`.
- Left and right click open the same menu.
- Menu and submenu (one level) come from XML. Items have `.ico` icons.
- `Separator` gives a divider. `About` shows the About window. `Exit` closes the program.
- An item with `<command>` starts `powershell.exe` as administrator (`runas`).
- The icon comes back after an Explorer restart (`TaskbarCreated`).

## Build

Needs Visual Studio 2022 with the C++ desktop workload. Run in Developer PowerShell, in the repository folder:

```powershell
cmake -S . -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
```

Result: `bin\AND5_Toolbar_Runner.exe`. One file, no installer.

```powershell
.\bin\AND5_Toolbar_Runner.exe                 # XML from %AND5_SCRIPTS_HOME%
.\bin\AND5_Toolbar_Runner.exe D:\path\my.xml  # custom XML
```

| Variable | Purpose |
|---|---|
| `AND5_SCRIPTS_ROOT` | Scripts root. Icons and commands are relative to it. |
| `AND5_SCRIPTS_HOME` | Folder with `AND5_toolbar.xml`. |

## XML in short

```xml
<toolbar>
	<menu>
		<name>Task Manager</name>                <!-- Separator, About, Exit are special names -->
		<icon>AND5_com\daily_scripts\Task_Manager.ico</icon>
		<command>AND5_SCRIPTS_ROOT#AND5_com\daily_scripts\Task_Manager.bat</command>
		<submenu>                               <!-- one level only -->
			<name>About</name>
		</submenu>
	</menu>
	<menu>
		<name>Exit</name>
	</menu>
</toolbar>
```

- `<command>`: `VARIABLE#relative\path`. Without `VARIABLE#` the path is relative to `%AND5_SCRIPTS_ROOT%`.
- `<icon>`: relative to `%AND5_SCRIPTS_ROOT%`. Can be empty.
- Broken or missing XML: fallback menu with `About` and `Exit` only. `<!DOCTYPE>` is not allowed.

Full example: [`AND5_SCRIPTS_HOME\AND5_toolbar.xml`](AND5_SCRIPTS_HOME/AND5_toolbar.xml).

Minimum file rules: [docs/README_FULL.md](docs/README_FULL.md#minimum-for-a-working-file).

## Third-party programs

The example menu [`AND5_SCRIPTS_HOME\AND5_toolbar.xml`](AND5_SCRIPTS_HOME/AND5_toolbar.xml) starts Sysinternals tools from `AND5_SCRIPTS_HOME\BIN` (`Autoruns64.exe`, `procexp64.exe`, `tcpview64.exe`, `Bginfo64.exe`). These programs are **not in this repository**: their license does not allow to give them to others. Download them from Microsoft and put them into `AND5_SCRIPTS_HOME\BIN`:

```powershell
$bin = Join-Path $env:AND5_SCRIPTS_HOME 'BIN'
New-Item -ItemType Directory -Force -Path $bin | Out-Null
foreach ($name in 'Autoruns64.exe', 'procexp64.exe', 'tcpview64.exe', 'Bginfo64.exe') {
    Invoke-WebRequest -Uri "https://live.sysinternals.com/$name" -OutFile (Join-Path $bin $name)
}
```

Without a file, the menu item shows "Executable file is not found".

## Tech stack

- C17, no C++, no runtime.
- Win32 API, XmlLite (DTD prohibited), `ShellExecuteExW`.
- CMake + MSVC (Visual Studio 2022), x64, `/MT`, Unicode, `/W4`.

## Program structure

Diagrams of the modules, data model, life cycle, menu click and menu build: [docs/README_FULL.md](docs/README_FULL.md#diagrams).

## License

MIT License. Copyright (c) 2026 Andrey Naralchuk. See [LICENSE](LICENSE).

The MIT License covers the source code of this project. Third-party programs that the example menu starts (Sysinternals tools such as Autoruns, Process Explorer, TCPView, BgInfo) belong to Microsoft and have their own license terms. They are not part of this repository (see [Third-party programs](#third-party-programs)).
