# AYcad

**English** · [한국어](README.ko.md)

Free 3D CAD for Windows: parts, assemblies, drawings, piping and wire harness. You can connect your own Claude, ChatGPT or Gemini and design by talking to it.

> A tool that is free, so people without money can try it too,<br>
> that cuts work with AI, so you can spend more time with your family,<br>
> and that lets you design even if your body makes it hard.

<img src="docs/images/vision_en.png" width="560" alt="Six stairs: AI link, voice design (now), real-size AR, gaze editing (mockup in design), virtual assembly, spatial design (dream)">

[![Watch the 1-minute video](docs/images/video_en.png)](https://www.youtube.com/watch?v=ZjRtle8j6WU)

**▶ [Watch the 1-minute video](https://www.youtube.com/watch?v=ZjRtle8j6WU)** (YouTube, with sound)

![A coolant unit designed in AYcad](docs/images/overview.png)

**Free to use, also at work. The source code is not public.** This repository holds the downloads and the reports.

> **Beta.** Expect errors, keep a backup of important files, and check dimensions before you make or order anything.

[Download](../../releases) · [Install](#install) · [Problems and wishes](#problems-and-wishes)

**What it does**

1. [Design by talking](#1-design-by-talking)
2. [2D drawings](#2-2d-drawings)
3. [Piping and wire harness](#3-piping-and-wire-harness)
4. [You decide what the AI may touch](#4-you-decide-what-the-ai-may-touch)
5. [Parts list (BOM)](#5-parts-list-bom)
6. [Tutorial and questions](#6-tutorial-and-questions)

## 1. Design by talking

Choose your AI under **File > Connect AI**, press **Connect**, follow the window, and say what you need.

| AI | App on your PC |
|---|---|
| Claude | Claude desktop app |
| ChatGPT | ChatGPT desktop app |
| Gemini | Google Antigravity app |

One AI is connected at a time, and you can change it whenever you like. The AI works through MCP, a standard way for an AI to use a program. Every step appears in the AYcad window as it is made. The pictures below show Claude.

**A part, from an empty file to its weight**

![Claude models a pump step by step](docs/images/part_en.gif)

**An assembly, with a check for overlapping parts**

![Claude places the parts and checks them for overlaps](docs/images/asm_en.gif)

**Top-down: set the main sizes once, and the parts follow**

![A skeleton drives the base, case and lid of a box](docs/images/topdown_en.gif)

Put the main sizes and outlines into a skeleton and build the parts on it. When you change and save the skeleton, the parts linked to it update, so they keep fitting together. This works by hand too, under **Model > Skeleton**.

**You and Claude at the same time**

![You sketch on one part while Claude edits another](docs/images/together_en.gif)

You work on one part while Claude works on another, each in its own window. On the same part you take turns: while Claude edits it, you can still turn and zoom the view, and while you edit it, Claude has to wait. While one of you edits a skeleton, the parts built on it wait as well.

**Good to know**

- The result is a normal AYcad model with sketches, features and dimensions. You can go on by hand at any point.
- Press **Release** to stop the AI and take the part over, and **Undo** to take steps back.
- An AI is optional. Parts, assemblies and drawings can all be made with the mouse and the ribbon. An AI needs your own account with its maker and an internet connection.
- The AI you connect gets the design data it reads and sends it to its maker under your account.

<sub>Recorded in AYcad 1.182.0, with the waiting time cut out. The lines beside "You" are examples of what to ask. The lines beside "Claude" are the commands that were run, some of them shortened.</sub>

## 2. 2D drawings

![Part drawing with a section view and a detail view](docs/images/drawing_part.png)

- Front, projection, isometric, section, detail and exploded views
- Dimensions, tolerances, key dimension marks, notes and leaders
- Balloons and a parts list, taken from the assembly
- PDF and DXF export, A4 to A0

When the model changes, the drawing views follow it.

![Exploded view with balloons and parts list](docs/images/drawing_assembly.png)

## 3. Piping and wire harness

Mark the connections on the parts, then run tubes and wires between them.

![Tubes and wires are routed between the parts](docs/images/routes_en.gif)

- **Piping:** tube routes with bends, lengths and a bending table, plus valves, sensors and fittings on the line. A check finds places that are too close to other parts.
- **Wire harness:** wires with gauge, colour and signal. AYcad works out the bundle thickness and the cut length of each wire.

![Wire list with computed lengths](docs/images/wire_list.png)

The harness can also be drawn flat with its lengths and wire table, ready for the workbench.

![Flat harness drawing](docs/images/harness_drawing.png)

Routes are made by asking the AI or by typing commands in the input line at the bottom of the window.

## 4. You decide what the AI may touch

Right-click a part in the assembly tree and choose **AI access**.

![AI access menu in the assembly tree](docs/images/ai_access_menu.png)

| Setting | What the AI can do |
|---|---|
| **Allowed** | Open and change the part. This is the default. |
| **Read only** | Open, measure and export the part, but not change it. |
| **Banned** | See its name and position only. Opening, measuring and exporting are refused, also for an assembly that contains the part. |

Only you can change this setting. You can add a reason, and the AI is shown it when it is refused. In this example Claude tried to change a read-only pump:

> Pump is protected from AI changes (read_only). Ask the user.

![The status bar reports the refused attempt](docs/images/ai_refused.png)

**Good to know:** this protects your files inside AYcad. It does not lock the file for other programs, and ChatGPT and Antigravity can open files on your PC by themselves. Keep confidential files outside any folder that you share with an AI.

## 5. Parts list (BOM)

**Assembly > BOM** lists every part with its number, name, material, make or buy, quantity and mass.

![BOM window](docs/images/bom_window.png)

- **Save CSV...** opens in Excel.
- The same list goes onto the drawing with matching balloons.
- With piping and harness, the `bom` command also adds up tube length, fittings, wire length and connectors.

## 6. Tutorial and questions

**File > Design tutorial...** has three short lessons: make a part, put parts together, make a drawing. The button to press is lit up, and your own files are not touched. English and Korean.

![A tutorial step with the next button lit up](docs/images/tutorial_step.png)

**Press F1 and ask.** The search box finds buttons and answers "How to..." questions. It also knows the words of other CAD programs, so `fillet` leads you to **Round**.

![Search box answering "fillet"](docs/images/search_en.png)

## Install

1. Download `AYcad_<version>_setup.zip` from [Releases](../../releases) and unpack the whole zip.
2. Start `AYcad_Setup.exe` and press **Install**.
3. First steps: **File > Design tutorial...** Help: **F1**.

Needs Windows 10 or 11 (64-bit) and about 1.5 GB of free space. No administrator, no account, no internet. The program has no paid signature, so Windows can show a warning: **More info > Run anyway**.

## Problems and wishes

Press **Report on GitHub** at the bottom of the AYcad window, or open an [issue](../../issues). Issues are public: do not attach files that are not yours to share.

## Support AYcad

If AYcad helps you, you can [buy me a coffee](https://buymeacoffee.com/aycad). Support is optional: you can use AYcad in full without it.

## Terms and licences

[Terms of use](TERMS_en.txt). AYcad uses open-source parts, among them Open CASCADE Technology (LGPL-2.1 with exception) and Python; the list and all licence texts are in the install folder under `runtime\<id>\licenses`.
