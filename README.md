<p align="center">
  <img src="docs/banner.svg" alt="Project Manager · New project, ready to work" width="100%">
</p>

<p align="center">
  <b>English</b> · <a href="README.es.md">Español</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.3.0-C7A15B?style=flat-square&labelColor=121214" alt="Version 1.3.0">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-C7A15B?style=flat-square&labelColor=121214" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/Python-3.10%2B-C7A15B?style=flat-square&labelColor=121214" alt="Python 3.10 or later">
  <img src="https://img.shields.io/badge/license-GPL--3.0-C7A15B?style=flat-square&labelColor=121214" alt="GPL-3.0 license">
</p>

<p align="center">
  <b>Creates the folder for a new project in one click, ready to work with AI.</b><br>
  Type the name, choose type, colour and destination, and press <b>Crear proyecto</b> (create project).<br>
  The folder comes out tidy, with rules, prompts and AI agents (Claude and, if you want, ChatGPT with Codex).
</p>

<p align="center">
  <img src="docs/captura.png" alt="Project Manager window" width="520">
</p>

> [!NOTE]
> The program and the files it creates are in Spanish. This page gives the meaning of each button.

---

## Contents

- [Why it exists](#why-it-exists)
- [What it does](#what-it-does)
- [The three project types](#the-three-project-types)
- [Requirements](#requirements)
- [Installation](#installation)
- [How to use it](#how-to-use-it)
- [Changing the template](#changing-the-template)
- [Project structure](#project-structure)
- [Technologies](#technologies)
- [Design](#design)
- [Roadmap](#roadmap)
- [Author](#author)
- [License](#license)

---

## Why it exists

Every time you start a project with an AI you have to explain the same things again: how folders are named, how to write, where finished work is kept, what has been done and what is left.

Project Manager leaves that written down from the first minute. Each new project comes with its rules, its status and a starting prompt with the path already filled in. A new chat reads those files and carries on where the last one stopped, without relying on the memory of the conversation.

## What it does

| | |
|---|---|
| **Three types** | **Documento** (document), **Proyecto** (project) and **General**, from the most complete to the simplest. Each one brings only what it needs. |
| **Starting prompt** | `00_INICIO_CHAT.md` holds only the first message for Claude, with the project path already written: copy it or attach it to a new chat and the AI knows what to do. The **Prompt · IA** button copies it. |
| **Rules for the AI** | `AGENTS.md` with the working rules, the **naming rules** for folders and files and the **writing rules** (based on Wikipedia's guide to the signs of AI-written text). |
| **Memory in files** | `AGENT_AI/ESTADO.md` says where the work stopped and what comes next. The Documento and Proyecto types add a plan and a log. |
| **Main colour** | Only in Documento. Choose a colour with the built-in picker (saturation and brightness square, hue bar and code), press **↻** for a random one or use **Predeterminado** (default). The palette it produces is shown live below. With Proyecto and General it is greyed out. |
| **Manual with images** | The **★** button (green = on) swaps the Documento manual for the "general + images" version: the same manual plus the style for images and infographics, with its prompts and a kit of SVG pieces. |
| **Palette from one colour** | From a single colour it works out 13 tones (background, text, accent, boxes, borders…) with the contrast checked, so the final document reads well. |
| **Optional ChatGPT** | The **ChatGPT** switch (green = on) adds the rules and the log for Codex. Claude is always included. |
| **Update path** | If you move or rename a project folder, the **Actualizar ruta** (update path) button writes the new path in the starting prompt, the `README.md` and the project sheet, all at once. |
| **No half-made folders** | The project is first created in a temporary folder and gets its name only at the end. If something fails, nothing is left half done and the window says what happened. |
| **Activity** | The *Ver actividad* (see activity) button shows what the program is doing, with an icon to copy it. If there is an error, it opens by itself. |

## The three project types

| Type | What for | What it adds |
|---|---|---|
| **Documento** | Books, manuals, research and documentation. | A sheet with the palette, a plan, a log for Claude, `01_MATERIALS/` (your material), `02_WORK/` (drafts), `03_EXPORT/` (finished work) and the **style manual** with its PDF generator (general or, with ★, general + images). |
| **Proyecto** | Software, apps, websites and development. | What Git and GitHub need: `README.md`, `CHANGELOG.md`, `.gitignore`, `LICENSE` (GPL-3.0), `CLAUDE.md`, a prompt guide, `docs/`, `tests/` and a full `AGENT_AI/`, with a separate adviser (desktop app) and executor (Claude Code). |
| **General** | Any other work. | The minimum to start: rules, status and the `01_WORK/` folder. |

All of them include `README.md`, `00_INICIO_CHAT.md` (the starting prompt), `AGENTS.md`, `00_CONFIG/` (writing and naming rules) and `AGENT_AI/ESTADO.md`.

## Requirements

- **Windows 10 or 11**
- **[Python 3.10 or later](https://www.python.org/downloads/)** (tick *Add Python to PATH* when installing). It already includes Tkinter: nothing else is needed.
- *(Optional)* `reportlab`, only to generate the style manual PDF again: `pip install reportlab`

## Installation

1. Download the project: green **Code → Download ZIP** button, or the latest version in **[Releases](../../releases)**.
2. Unzip it wherever you like.
3. Open **`01_CREAR_PROYECTO.cmd`** and the window opens.
4. *(Optional)* Open **`02_CREAR_ACCESO_DIRECTO.cmd`** to have Project Manager on the desktop with its icon.

## How to use it

1. **01 · Nombre del proyecto** (project name): for example "Mi proyecto". The folder will be called `MI_PROYECTO` (capitals, no accents and `_` instead of spaces).
2. **02 · Tipo** (type): Documento, Proyecto or General.
3. **03 · Color principal** (main colour, only Documento): press the square to choose it, type the code (`#RRGGBB`) or press **↻** for a random one. **Predeterminado** uses the system palette. Turn the **★** green if you want the manual with images.
4. **04 · Asistentes** (assistants): Claude is always included. Turn on **ChatGPT** if you work with it too.
5. **05 · Carpeta de destino** (destination folder): where the project will be created. It is remembered for next time.
6. Press **Crear proyecto**. The new folder opens.
7. Press **Prompt · IA** and paste the prompt as the first message in a new Claude chat. You can also attach `00_INICIO_CHAT.md` as it is. The `README.md` of each project (in Proyecto, `AGENT_AI/LEEME.md`) explains how to start without access to the folder.

**If you move a project:** press **Actualizar ruta** (top right, next to "01 · Nombre del proyecto") and choose the project folder in its new place.

It also works from the console:

```bat
python APP\creador.py --nombre "Mi proyecto" --tipo DOCUMENTO --destino "C:\ruta" --color "#2E7D6B" --imagenes
python APP\creador.py --nombre "Mi app" --tipo PROYECTO --destino "C:\ruta" --codex
python APP\creador.py --actualizar-ruta "C:\nueva\ruta\MI_APP"
```

> [!TIP]
> To have your name and GitHub user in the projects, open `APP\projectmanager_ajustes.json` (it is created with your first project) and fill in the `"autor"` and `"github"` fields.

## Changing the template

Everything copied to each project is in `PLANTILLA\`. The texts carry tags that are filled in when the project is created:

| Tag | Replaced by |
|---|---|
| `[PROYECTO]` | The name, just as you typed it |
| `[CARPETA]` · `[RUTA]` | The folder name and its full path |
| `[TIPO]` · `[COLOR]` | The project type and the main colour |
| `[FECHA]` · `[FECHA_ISO]` | Today's date (`07/11/2026` and `2026-11-07`) |
| `[AUTOR]` · `[GITHUB]` | Your name and your GitHub user |

The `[[SI DOCUMENTO]] … [[FIN]]` blocks appear only in that type (also `PROYECTO`, `GENERAL`, `CODEX` and `IMAGENES`, and several at once: `[[SI DOCUMENTO|GENERAL]]`). `[[NO CODEX]] … [[FIN]]` appears only when ChatGPT is off.

## Project structure

```
PROJECT_MANAGER
├── 00_LEEME.txt                  Quick instructions
├── 01_CREAR_PROYECTO.cmd         Opens the window
├── 02_CREAR_ACCESO_DIRECTO.cmd   Desktop shortcut
├── APP\
│   ├── interfaz.py               Window (Tkinter)
│   ├── creador.py                Logic: copies the template and fills in the tags (console mode too)
│   ├── crear_acceso_directo.ps1  Creates the shortcut
│   └── projectmanager.ico        Icon
├── PLANTILLA\                    What is copied to each project
│   ├── 00_MODULOS\               What the types share
│   │   ├── ESCRITURA\            Naming and writing rules
│   │   ├── MANUAL\               Style manual, its PDF, prompts and generator
│   │   └── MANUAL_IMAGENES\      What changes in the "general + images" version
│   ├── 01_GENERAL\
│   ├── 02_DOCUMENTO\
│   └── 03_PROYECTO\              Includes the GPL-3.0 license
├── tests\                        Automatic tests of the creator
├── docs\                         Images for the README
├── README.md / README.es.md     This document (English / Spanish)
├── CHANGELOG.md                  In Spanish
└── LICENSE
```

Automatic tests:

```bat
python -m unittest discover tests
```

## Technologies

| | |
|---|---|
| **Python 3** | Language of the program, with no external packages |
| **Tkinter** | Desktop window, with its own design |
| **unittest** | Automatic tests of the creator (the three types, with and without ChatGPT, and both manuals) |
| **ReportLab** *(optional)* | Generates the style manual PDF |

## Design

Plain graphite background and a single signal colour, gold. It is the same system as my other programs, [VideoFetch](https://github.com/juangalisteo/videofetch) and [StreamFetch](https://github.com/juangalisteo/streamfetch).

| Colour | Use |
|---|---|
| ![#0B0B0C](https://img.shields.io/badge/%20-0B0B0C-0B0B0C?style=flat-square) `#0B0B0C` | Background |
| ![#121214](https://img.shields.io/badge/%20-121214-121214?style=flat-square) `#121214` | Cards |
| ![#F4F4F5](https://img.shields.io/badge/%20-F4F4F5-F4F4F5?style=flat-square) `#F4F4F5` | Text |
| ![#A1A1AA](https://img.shields.io/badge/%20-A1A1AA-A1A1AA?style=flat-square) `#A1A1AA` | Secondary text |
| ![#C7A15B](https://img.shields.io/badge/%20-C7A15B-C7A15B?style=flat-square) `#C7A15B` | Accent: *Crear proyecto* button and selected options |

## Roadmap

- [x] Three project types: Documento, Proyecto and General (v1.0.0)
- [x] Built-in colour picker and live palette (v1.0.0)
- [x] Automatic tests of the creator (v1.0.0)
- [x] Single-message starting prompt, ready to copy or attach (v1.1.0)
- [x] "Actualizar ruta" button for a project that has moved (v1.2.0)
- [x] "General + images" manual and ★ button; main colour only in Documento (v1.3.0)
- [ ] GIF of the app at work
- [ ] `.exe` version that does not need Python installed

## Author

| | Role | GitHub |
|---|---|---|
| **Juan Bautista Galisteo Marqués** | Author and project lead | [@juangalisteo](https://github.com/juangalisteo) |

## License

Released under the **GNU General Public License v3.0** (GPL-3.0-or-later). See the [LICENSE](LICENSE) file.

You may use, study, share and modify Project Manager. If you distribute a modified version, it must also be released under the GPL and with its source code.

The Inter fonts in the style manual are distributed under their own license, the SIL Open Font License (`PLANTILLA/00_MODULOS/MANUAL/03_SOURCE/03_FONTS/OFL.txt`). The FreeSerif Bold font in the manual with images is from GNU FreeFont, under the GPL with the font exception.

Copyright © 2026 Juan Bautista Galisteo Marqués.

<p align="center"><sub>Project Manager v1.3.0 · Juan Bautista Galisteo Marqués</sub></p>
