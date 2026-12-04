---
date: 2026-12-04 11:02:00
title: Region to Share- Reference Guide
category: screenshare
tags: screenshare teams
---


Video guide:
<a href="https://www.youtube.com/embed/4WVY-mFPFNI" rel="nofollow"><img src="https://camo.githubusercontent.com/e5372c9e27a2c5fc7db3d20060b711f90db975ac3e77184a5a974f8723411dee/68747470733a2f2f696d672e796f75747562652e636f6d2f76692f345756592d6d4650464e492f687164656661756c742e6a7067" alt="Watch the tutorial" data-canonical-src="https://img.youtube.com/vi/4WVY-mFPFNI/hqdefault.jpg" style="max-width: 100%;"></a>

Github : [Source link](https://github.com/tom-englert/RegionToShare)

Region to Share is a specialized Windows utility designed to solve a common limitation in video conferencing software. When meeting platforms such as Microsoft Teams or WebEx restrict presentation options to either entire monitor displays or single application windows, Region to Share creates a flexible bridge. It functions by continuously mirroring any selected region of your screen into a dedicated hidden window. Presenters then share this hidden window through their meeting software, ensuring meeting attendees see only the exact portion of the screen enclosed within the selection frame. Because the application operates independently of video conferencing tools, window management remains under full control of the presenter while meeting platforms simply ingest the window feed.

1. Prerequisites and Installation Methods

Deploying Region to Share requires an environment running Windows 10 or Windows 11. Presenters can choose from three primary installation channels depending on their system environment and administrative permissions.

```cmd
winget install TomEnglert.RegionToShare
```


* Windows Store Installation: Search for and download the application directly from the Microsoft Store.
* WinGet Package Manager: Execute the terminal command shown above in Windows Terminal or Command Prompt for automated installation.
* Direct Binary Release: Download the latest executable binaries directly from the official GitHub Release Page.
* Video Tutorial: A video walkthrough produced by James Montemagno is available for presenters seeking a visual demonstration of application setup and operation.

2. Core Operational Workflow: Step-by-Step Quick Start

Broadcasting a specific portion of your display involves a straightforward five-step operational sequence. Following this workflow prevents accidental display of confidential background applications during meeting window selection.

1. Launch Application: Open the RegionToShare application on your host computer.
2. Position Region Frame: Drag and position the application window over the exact area of your screen you wish to broadcast.
3. Initiate Meeting Window Share: In your video conferencing software (such as Microsoft Teams or WebEx), open the share menu and select the window titled Region to Share.
4. Activate Region Mirroring: Click directly inside the Region to Share window. The window automatically transforms into an active region selection frame, broadcasting everything contained within its borders to meeting participants.
5. Terminate Broadcast: Close the region frame when finished. This stops screen region capture immediately while keeping window sharing active in your meeting software until explicitly stopped.

3. Frame Sizing, Aspect Ratios, and Window Fitting

Maintaining proper visual scaling during presentations requires configuring frame dimensions and lock settings. Region to Share provides both manual drag handles and preset geometry controls accessible via the top toolbar or frame dropdown menu (▾).

Presenters can manually adjust the frame boundary by dragging any edge or corner of the region frame. The current pixel dimensions are displayed in real time within the toolbar, and the list of selectable predefined sizes can be customized in application settings.

Aspect Ratio Options

When specific presentation standards are required, locking the aspect ratio ensures the frame resizes predictably while preserving proportions. While an aspect ratio is selected, resizing retains the locked ratio by keeping the current width fixed and adjusting the height accordingly:

* Standard Formats: Select 4:3 or 5:4 for legacy display matching.
* Widescreen Formats: Select 16:9 or 16:10 for standard modern presentation displays.
* Freeform Resizing: Select Free to disable aspect ratio locking and adjust width and height independently.
* Customization: The list of available aspect ratios in the toolbar menu can be modified within the settings panel.

Instant Window Fitting Shortcut

To align an application window perfectly with your active selection frame, bring the target application window to the foreground and press Win+Ctrl+W. This keyboard shortcut automatically repositions and resizes the active window so it fills the shared region frame completely. The hotkey assignment can be customized in the settings menu.

4. Quick Reference Matrix

The following reference table summarizes key shortcuts, controls, and configuration parameters available across the Region to Share utility.

| Feature / Control      | Command or Access Method | Default Behavior & Functionality                                                                                  |
| ---------------------- | ------------------------ | ----------------------------------------------------------------------------------------------------------------- |
| Fit Active Window      | `Win+Ctrl+W`             | Automatically moves and resizes the active window to fill the shared region frame. Hotkey is customizable.        |
| Aspect Ratio Selection | Toolbar / Frame Menu (▾) | Locks frame proportions to 4:3, 5:4, 16:9, 16:10, or Freeform. Height adjusts automatically based on fixed width. |
| Frame Resizing         | Drag Edges or Corners    | Adjusts frame boundaries manually; displays exact dimensions in toolbar. Preset sizes editable in settings.       |
| Settings Panel         | Gear Icon / Frame Menu   | Opens configuration menu for instant parameter adjustments without restarting the application.                    |
| Mouse Highlighter      | Settings Toggle          | Displays a dual-ring indicator around the cursor with custom left/right click colors and sound triggers.          |
| Stop Region Capture    | Close Region Frame       | Ends region mirroring without ending meeting window share in your conferencing software.                          |

5. Mouse Highlighter Configuration

To improve visual clarity during presentations, Region to Share includes an integrated cursor highlighting system. The highlighter is disabled by default but can be activated through the application settings menu.

Once enabled, the mouse highlighter remains active continuously across your operating system, extending beyond active screen sharing sessions.

* Visual Indicator Structure: Renders a distinctive double ring around the mouse cursor. The inner ring features higher transparency than the outer ring, maintaining visibility without obscuring underlying text.
* Interactive Click Feedback: Performing left or right mouse clicks briefly alters the color of the cursor rings and plays an audible feedback sound.
* Customization Options: Presenters can adjust ring colors, opacity, overall size, distinct left/right click colors, sound effects, and audio volume inside the settings panel.
* Display Scope: The highlighter can be configured to display exclusively on your local monitor, inside the shared presentation region, or across both displays simultaneously.

6. Application Settings & Language Localization

Customizing Region to Share behavior is managed through a central settings interface, accessible via the gear icon on the main toolbar or the dropdown menu button (▾) located on the region selection frame.

All adjustments made in the settings menu take effect immediately without requiring an application restart. Key configurable options include:

* Hotkey Rebinding: The default Win+Ctrl+W window fitting shortcut can be reassigned to alternative key combinations.
* Preset Size Management: Presenters can modify the list of selectable predefined frame sizes available in the toolbar menu.
* Aspect Ratio Presets: The list of available aspect ratios can be customized to match specific presenter workflows.
* Language Preferences: The interface fully supports both English and German. By default, Region to Share automatically matches the active Windows display language.
