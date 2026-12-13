# FlectByte — Windhawk Mods Code Library

Source code and screenshots for Windhawk mods featured by **FlectByte**.

## Mod Index
| Mod 1–5 | Mod 6–10 | Mod 11–15 | Mod 16–20 |
|---|---|---|---|
| 1. [Alt+Tab Flip 3D](#alttab-flip-3d) | 2. [Charging Animation](#charging-animation) | 3. [Classic Context Menu on Windows 11](#classic-context-menu-on-windows-11) | 4. [GPU-Accelerated Explorer.exe List and Grid Views](#gpu-accelerated-explorerexe-list-and-grid-views) |
| 5. [Lock Screen Clock Styler](#lock-screen-clock-styler) | 6. [Native Windows Screen Recorder](#native-windows-screen-recorder) | 7. [Ookla Speed Test for Network Menu](#ookla-speed-test-for-network-menu) | 8. [Siri Plus Launchpad](#siri-plus-launchpad) |
| 9. [Start Button Replacer](#start-button-replacer) | 10. [Taskbar Auto-Hide Instant Show](#taskbar-auto-hide-instant-show) | 11. [Taskbar Auto-Hide Speed](#taskbar-auto-hide-speed) | 12. [Taskbar Auto-Hide When Maximized](#taskbar-auto-hide-when-maximized) |
| 13. [Taskbar Dock Animation](#taskbar-dock-animation) | 14. [Taskbar Height and Icon Size](#taskbar-height-and-icon-size) | 15. [Taskbar Tray Auto-Hide](#taskbar-tray-auto-hide) | 16. [Taskbar Tray System Icon Tweaks](#taskbar-tray-system-icon-tweaks) |
| 17. [Taskbar Volume Control](#taskbar-volume-control) | 18. [Win32 Modernizer](#win32-modernizer) | 19. [Windows 11 Control Center Buttons](#windows-11-control-center-buttons) | 20. [Windows 11 Taskbar Styler](#windows-11-taskbar-styler) |
---

## 1. [Alt+Tab Flip 3D](https://windhawk.net/mods/alt-tab-flip-3d)
![Alt+Tab Flip 3D screenshot](screenshots/alt-tab-flip-3d.webp)

<details>
<summary>View source code</summary>

```yaml
style: radial
monitor: cursor
currentMonitorOnly: 0
allMonitorsKey: leftOf1
shortcut: altTab
winTabStyle: same
stickyShortcut: 1
extraShortcuts:
  - shortcut: none
    style: same
animationDuration: 420
flipSpeed: 100
showDelay: 90
showOnSecondTab: 0
tiltAngle: 30
stackSpacing: 100
windowSize: 100
depth: 100
maxWindows: 20
background: blur
blurAmount: 20
dimOpacity: 25
showTitle: 1
titlePosition: bottom
shadows: 1
includeMinimized: 1
minimizedContent: 1
virtualDesktops: windows
managerHiddenWindows: 0
liveContent: all
frameRate: screen
customFrameRate: 144
hdr: 1
middleClickClose: 1
closeButton: 1
hideBars: 1
excludedApps:
  - ''
```

</details>

---

## 2. [Charging Animation](https://windhawk.net/mods/charging-animation)
![Charging Animation screenshot](screenshots/charging-animation.webp)

<details>
<summary>View source code</summary>

```yaml
BackgroundEffect:
  WhenPluggedIn: 1
  WhenUnplugged: 0
  Animation: ripple
  PluggedInColor: accent
  PluggedInCustomColor: '#4285F4'
  UnpluggedColor: accent
  UnpluggedCustomColor: '#EA4335'
  UnplugDirection: reverse
  Origin: bottomright
  Strength: 16
  Duration: 1650
  Motion: smooth
  Opacity: 100
  Dim: 0
Sounds:
  WhenPluggedIn: ''
  WhenUnplugged: ''
StatsPanel:
  WhenPluggedIn: 1
  WhenUnplugged: 1
  Style: fluent
  Position: ripple
  AccentColor: ripple
  CustomAccentColor: '#4285F4'
  Details: 1
  Duration: 4000
  Opacity: 100
  FontSize: 20
QuietMode: 1
```

</details>

---

## 3. [Classic Context Menu on Windows 11](https://windhawk.net/mods/explorer-context-menu-classic)
_No code changes for this mod._

---

## 4. [GPU-Accelerated Explorer.exe List and Grid Views](https://windhawk.net/mods/gpu-accelerated-explorer-view)
![GPU-Accelerated Explorer.exe List and Grid Views showcase](screenshots/gpu-accelerated-explorer-list-grid.gif)

<details>
<summary>View source code</summary>

```yaml
Appearance:
  rowHeight: 32
  fontSizePercent: 44
  gridFontSizePercent: 42
  fontFamily: ''
  textAntialiasing: system
  secondaryTextOpacity: 45
  dimDotFiles: 1
  middleEllipsis: gridOnly
  listThumbnails: 0
  zebraStripes: 1
  zebraOpacity: 4
  showEmptyRows: 0
  edgeMargin: 10
Selection:
  filenameOnlySelection: gridOnly
  selectionColor: '#7E74E6'
  selectionOpacity: 60
  selectionRadius: 8
  gridSelectionRadius: 16
  marqueeOpacity: 30
Hover:
  detailedTooltips: 1
  animateHover: 1
  hoverOpacity: 50
  hoverSelectedOpacity: 100
Navigation:
  showNativeViewToggleButton: 1
  smoothScrolling: 1
  touchpadDirectManipulation: 1
  touchpadSwipeNavigation: 0
  showScrollbar: 1
  instantScrollbarScrub: 0
Gestures:
  doubleClickUp: 1
  middleClickNewTab: 1
  twoFingerContextMenu: 1
Columns:
  folderPlacement: explorerDefault
  autoRefitColumns: 1
theme: ''
enableLogging: 0
```

</details>
---

## 5. [Lock Screen Clock Styler](https://windhawk.net/mods/lock-screen-clock-styler)
![Lock Screen Clock Styler screenshot](screenshots/lock-screen-clock-styler.webp)

<!-- Screenshot not supplied yet. Add it under screenshots/ when provided. -->

<details>
<summary>View source code</summary>

```yaml
clockStyle: macosRails
timeFormat: 12h
showSeconds: auto
clockFontSize: 0
clockAlignment: auto
verticalOffset: 0
showDateCapsule: 1
hideDefaultWidgets: 1
showBatteryStatus: 0
pixelSettings:
  dotShape: circle
  ledColor: default
  showBackplate: 1
  backplateOpacity: 32
minimalistSettings:
  fontWeight: default
  textColor: default
  fontFamily: default
  showShadow: 1
  liquidGlass: -1
  verticalStretch: 175
verticalSettings:
  variant: bahnschrift
  rowSpacing: 0
  minuteOpacity: 0
  textColor: default
  fontFamily: default
  showShadow: 1
  liquidGlass: 0
ansiSettings:
  colorPreset: amber
  showPromptBar: 1
  showGlow: 1
  cardOpacity: 165
flipSettings:
  glassOpacity: 45
  cornerRadius: -1
  showSplitSeam: 1
  digitColor: default
cyberpunkSettings:
  colorPreset: default
  showHeaderBar: 1
  chassisOpacity: 170
```

</details>

---

## 6. [Native Windows Screen Recorder](https://windhawk.net/mods/native-screen-recorder)
![Native Windows Screen Recorder screenshot](screenshots/native-windows-screen-recorder.webp)

_No code changes for this mod._

---

## 7. [Ookla Speed Test for Network Menu](https://windhawk.net/mods/system-tray-network-speedtest)
![Ookla Speed Test for Network Menu screenshot](screenshots/ookla-speed-test-network-menu.webp)

_No code changes for this mod._

---

## 8. [Siri Plus Launchpad](https://windhawk.net/mods/siri-plus-launchpad)
![Siri Plus Launchpad screenshot](screenshots/siri-plus-launchpad.webp)

<details>
<summary>View source code</summary>

```yaml
displayMode: siriOriginal
floatingOpen: hover
theme: siri
language: auto
calculator: 1
ignoreAccents: 1
chat: 1
chatHistory: 1
chatAnonymous: 0
chatModel: ''
weather: 1
weatherCity: ''
actionStatus: 1
voiceAnimation: orb
voiceEngine: ai
voiceShortcut: ''
heySiri: 0
heySiriSensitivity: normal
timerShow: notification
voiceReply: none
voiceReplyVoice: auto
voiceReplyEngine: windows
voiceReplyAiVoice: ''
voiceReplyAiModel: ''
voiceAiProvider: groq
voiceAiKey: ''
voiceAiModel: ''
voiceAiUrl: ''
voiceSearch: 1
performance: normal
frameRate: auto
renderer: gpu
appearance:
  transparency: 80
  cornerRadius: 26
  blur: 60
  menuTextColor: auto
  menuBlur: 100
  menuSelection: glass
  menuSelectionColor: '#447FEF'
  menuSelectionColor2: '#B44BFF'
  refraction: 70
  tintLevel: 100
  tintReach: 29
  tintColor: '#050505'
  glassEffect: 1
  glassButtons: 1
  backlight: 0
  backlightIntensity: 70
  backlightColors: 3
  backlightColor: '#2F6BFF'
  backlightColor2: '#B44BFF'
  backlightColor3: '#FF4B8B'
  backlightColor4: '#FFB020'
  backlightColor5: '#20D3A0'
  chromeRing: 1
  chromeBorder: 0
  liveGlass: 0
settingsWindow:
  background: theme
  tone: dark
  blur: 60
  transparency: 40
window:
  width: 80
  height: 75
  searchStyle: bar
  showPowerButton: 1
  powerButtonPosition: left
  openAnimation: zoom
  closeAnimation: zoom
  animationSpeed: 100
  folderBlur: 40
siri:
  pillWidth: 560
  pillHeight: 96
  panelWidth: 680
  panelRows: 3
  filesWidth: 0
  filesRows: 3
  actionsRows: 3
  clipboardWidth: 0
  clipboardRows: 3
  orbStyle: wave
  circleZoom: 25
  bounce: 50
  panelBounce: 30
  introMs: 520
  outroMs: 420
  animationSpeed: 100
  generalSearch: 1
  powerPill: 1
  powerButton: 0
  powerButtonSide: right
  firstRow: recent
  shortcutApps: Ctrl+1
  shortcutFiles: Ctrl+2
  shortcutActions: Ctrl+3
  shortcutClipboard: Ctrl+4
  shortcutPhone: Ctrl+5
  shortcutsAnywhere: 0
  actionsWidth: 680
open:
  winKey: 1
  startButton: 1
grid:
  iconSize: 64
  textSize: 100
  columns: 0
  pageMode: vertical
  jiggle: 1
  dragToPin: 1
  iconsFolder: ''
files:
  enabled: 1
  preview: 1
  history: 1
  view: list
  indexer: auto
  maxResults: 50
clipboard:
  enabled: 1
  size: 30
  keep: always
  drop: 0
  dropPreview: inside
  dropTrigger: top
  dropStyle: pill
  dropTheme: follow
  dropKeepColor: '#34C759'
  dropDeleteColor: '#FF453A'
phone:
  enabled: 0
  notifications: 10
```

</details>

---

## 9. [Start Button Replacer](https://windhawk.net/mods/start-button-replacer)
![Start Button Replacer preview](screenshots/start-button-replacer.gif)


**Included WinLogo pack:** The repository also includes the PNG assets in `assets/win-logo-pack/`:

- `w.png` — normal image
- `b.png` — hover image
- `r.png` — pressed and activated image
- `12.png`
- `12g.png`

The configuration paths above are the original paths supplied with the mod. Copy the pack's PNG files to the configured `WinLogo` folder (or update the paths to match your own location).

<details>
<summary>View source code</summary>

```yaml
images:
  imageSource: C:\Users\user\Pictures\WinLogo\w.png
  hoverImageSource: C:\Users\user\Pictures\WinLogo\b.png
  pressedImageSource: C:\Users\user\Pictures\WinLogo\r.png
  activatedImageSource: C:\Users\user\Pictures\WinLogo\r.png
  iconSize: 40
darkModeImages:
  imageSource: ''
  hoverImageSource: ''
  pressedImageSource: ''
  activatedImageSource: ''
imageAnimation:
  gifPlayback: hover
  respectGifLoopCount: 0
  hoverFadeDuration: 120
  pressedFadeDuration: 80
hoverEffects:
  hoverScale: 100
  hoverRotation: 122
  hoverOpacity: 100
  hoverDuration: 120
pressedEffects:
  pressedScale: 100
  pressedRotation: -122
  pressedOpacity: 100
  pressedDuration: 80
animationBehavior:
  releaseDuration: 140
  respectSystemAnimations: 1
showImageLoadFailureWarnings: 1
```

</details>

---

## 10. [Taskbar Auto-Hide Instant Show](https://windhawk.net/mods/taskbar-autohide-instant-show)
![Taskbar Auto-Hide Instant Show preview](screenshots/taskbar-auto-hide-instant-show.gif)

<details>
<summary>View source code</summary>

```yaml
animationType: slideFade
showSpeedup: 400
hideSpeedup: 400
showDuration: 100
hideDuration: 100
frameRate: 120
unhideDelay: 1
hideDelay: 1
oldTaskbarOnWin11: 0
edgeDetection: 0
```

</details>

---

## 11. [Taskbar Auto-Hide Speed](https://windhawk.net/mods/taskbar-auto-hide-speed)
![Taskbar Auto-Hide Speed preview](screenshots/taskbar-auto-hide-speed.gif)

<details>
<summary>View source code</summary>

```yaml
showSpeedup: 250
hideSpeedup: 250
showEasing: linear
hideEasing: sameAsShow
vsync: 1
frameRate: 144
oldTaskbarOnWin11: 0
```

</details>

> **Frame-rate note:** Set `frameRate` to match your monitor's refresh rate (for example, use `144` for a 144 Hz monitor).

---

## 12. [Taskbar Auto-Hide When Maximized](https://windhawk.net/mods/taskbar-auto-hide-when-maximized)
![Taskbar Auto-Hide When Maximized preview](screenshots/taskbar-auto-hide-when-maximized.gif)

_No code changes for this mod._

---

## 13. [Taskbar Dock Animation](https://windhawk.net/mods/taskbar-dock-animation)
![Taskbar Dock Animation preview](screenshots/taskbar-dock-animation.gif)

<details>
<summary>View source code</summary>

```yaml
AnimationType: 0
MaxScale: 115
EffectRadius: 100
SpacingFactor: 50
BounceDelay: 500
FocusDuration: 150
MirrorForTopTaskbar: 0
DisableVerticalBounce: 0
TaskbarLabelsMode: 0
ExcludeSystemButtonsMode: 0
LerpSpeed: 60
DisableBounce: 0
```

</details>

---

## 14. [Taskbar Height and Icon Size](https://windhawk.net/mods/taskbar-icon-size)
![Taskbar Height and Icon Size comparison](screenshots/taskbar-height-icon-size.webp)

<details>
<summary>View source code</summary>

```yaml
TaskbarHeight: 60
IconSize: 32
TaskbarButtonWidth: 47
IconSizeSmall: 30
TaskbarButtonWidthSmall: 45
```

</details>

> **Compatibility:** This mod supports Windows 11 only.

---

## 15. [Taskbar Tray Auto-Hide](https://windhawk.net/mods/taskbar-tray-show-on-hover)
![Taskbar Tray Auto-Hide preview](screenshots/taskbar-tray-auto-hide.gif)

_No code changes for this mod._

---

## 16. [Taskbar Tray System Icon Tweaks](https://windhawk.net/mods/taskbar-tray-system-icon-tweaks)
![Taskbar Tray System Icon Tweaks preview](screenshots/taskbar-tray-system-icon-tweaks.gif)

<details>
<summary>View source code</summary>

```yaml
hideVolumeIcon: 0
hideNetworkIcon: 0
hideBatteryIcon: 0
grayscaleBatteryIcon: 0
hideMicrophoneIcon: 0
hideGeolocationIcon: 1
hideStudioEffectsIcon: 0
hideRecallIcon: 0
hideLanguageBar: 1
hideLanguageSupplementaryIcons: 0
hideBellIcon: always
showDesktopButtonWidth: 12
```

</details>

---

## 17. [Taskbar Volume Control](https://windhawk.net/mods/taskbar-volume-control)
![Taskbar Volume Control preview](screenshots/taskbar-volume-control.gif)

_No code changes for this mod._

---

## 18. [Win32 Modernizer](https://windhawk.net/mods/win32-ui-modernizer)
### File Explorer

| Light mode | Dark mode |
|---|---|
| ![File Explorer light mode](screenshots/win32-modernizer-explorer-light.webp) | ![File Explorer dark mode](screenshots/win32-modernizer-explorer-dark.webp) |

### File picker

| Light mode | Dark mode |
|---|---|
| ![File picker light mode](screenshots/win32-modernizer-file-picker-light.webp) | ![File picker dark mode](screenshots/win32-modernizer-file-picker-dark.webp) |

### Other interface elements

![Control Panel](screenshots/win32-modernizer-control-panel.webp)

![Alt+F4 dialog](screenshots/win32-modernizer-alt-f4.webp)

![Navigation pane and pill glyphs](screenshots/win32-modernizer-navigation-pane.gif)

![Properties window and single-row tabs](screenshots/win32-modernizer-properties-tabs.gif)

![Winver](screenshots/win32-modernizer-winver.gif)

<details>
<summary>View source code</summary>

```yaml
GeneralSection:
  Enabled: 1
  EnableDarkMode: 1
  CustomAccentColor: ''
  AccentGradients: 0
  RoundedButtons: 1
  ModernSeparators: 1
  ModernFocusRect: modern
  ModernScrollbars: 1
  ProgressBars: 1
  ModernTooltips: 1
  ModernContextMenus: winui
  MenuCornerStyle: round
  MenuHoverRadius: 4
  RoundedTabPane: winui
  NormalizeDragDrop: 1
  ModernInsertMark: 1
  InsertMarkColor: accent
ExplorerSection:
  Enabled: 1
  ExplorerMicaBackdrop: 'off'
  StatusBarWidth: 'off'
  EmptyFolderState: 0
  ShellTextDirectWrite: 1
  DialogTextDirectWrite: 1
  AccentColorize: all
  NeutralSelection: 0
  NavPaneWinUIMetrics: 0
  NavDivider: default
  NavPaneHoverFade: 0
  NavPanePill: winui_top
  NavPillNoClip: 0
  NavPaneExpandAnimation: 0
  GlyphIcons: static
  GlyphColor: ''
  ColorNavIcons: animated
  FluentPinIcon: filled
  PinIconColor: normal
  PinMarginRight: 0
  ModernizeShellIcons: 1
  ModernShortcutOverlay: 1
  DiskChartAccentColor: 1
  LegacyRebarControls: 'on'
WinverSection:
  Enabled: 1
  Background: solid
DarkModeExcludeList:
  - target: ''
```

</details>

---

## 19. [Windows 11 Control Center Buttons](https://windhawk.net/mods/windows-11-control-center-buttons)
### Before

![Windows 11 Control Center before](screenshots/windows-11-control-center-before.webp)

### After

![Windows 11 Control Center after](screenshots/windows-11-control-center-after.webp)

_No code changes for this mod._

---

## 20. [Windows 11 Taskbar Styler](https://windhawk.net/mods/windows-11-taskbar-styler)
![Windows 11 Taskbar Styler preview](screenshots/windows-11-taskbar-styler-preview.gif)

[Open the full video recording](videos/windows-11-taskbar-styler.mp4)

<details>
<summary>View source code</summary>

```yaml
theme: ''
styleConstants:
  - Background=<WindhawkBlur BlurAmount="20" TintColor="{ThemeResource SystemChromeDarkColor}" TintOpacity="0.15" />
  - BorderBrush2=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource SystemChromeHighColor}" Offset="0.0" /><GradientStop Color="{ThemeResource SystemChromeLowColor}" Offset="0.25" /><GradientStop Color="{ThemeResource SystemChromeHighColor}" Offset="1" /></LinearGradientBrush>
  - BorderThickness=1
  - CornerRadius=20
  - BorderBrush=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#50808080" Offset="0.0" /><GradientStop Color="#50404040" Offset="0.25" /><GradientStop Color="#50808080" Offset="1" /></LinearGradientBrush>
  - Background2=<AcrylicBrush TintColor="{ThemeResource SystemChromeAltHighColor}" TintOpacity="0.3" FallbackColor="{ThemeResource SystemChromeAltHighColor}" />
  - TrayPadding=2,4,2,4
  - ElementBG=<SolidColorBrush Color="{ThemeResource SystemChromeAltHighColor}" Opacity="0.3" />
  - ElementBorderThickness=1
  - ElementBorderBrush=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#50808080" Offset="1" /><GradientStop Color="#50606060" Offset="0.15" /></LinearGradientBrush>
  - ElementCornerRadius=10
  - Background3=Transparent
  - BorderBrush3=Transparent
  - // Builds where the tray is an item of the taskbar frame, with a horizontal taskbar. The frame stays at the taskbar's left edge and the repeater at the frame's top left corner there, since Explorer places the tray, its flyouts and the jump lists as if the repeater started there.
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - // Where TrayInFrame is set, the dock's width and its distance from the screen's left edge.
  - DockWidth=(FrostyRepeaterWidth-TrayInFrameWidth+5.5)
  - DockOffset=max((containerGridWidth-$DockWidth)/2,0)
controlStyles:
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Margin=0,0,0,4
      - BorderThickness={{$TrayInFrame?0:$BorderThickness}}
      - BorderBrush:={{$TrayInFrame?skip():`$BorderBrush`}}
      - CornerRadius={{$TrayInFrame?0:$CornerRadius}}
      - Background:={{$TrayInFrame?skip():`$Background`}}
      - Padding={{$TrayInFrame?0:`2,0,1.5,0`}}
  - target: Taskbar.AugmentedEntryPointButton#AugmentedEntryPointButton > Taskbar.TaskListButtonPanel#ExperienceToggleButtonRootPanel
    styles:
      - Margin=3.5
      - Background:=$Background
      - CornerRadius=$CornerRadius
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Margin=12,0,12,4
      - Background:=$Background
      - BorderThickness=$BorderThickness
      - BorderBrush:=$BorderBrush
      - CornerRadius=$CornerRadius
      - Padding=-1,0,-1,0
  - target: SystemTray.ChevronIconView
    styles:
      - Padding=4.5,4,2,4
      - CornerRadius=7
  - target: SystemTray.NotifyIconView#NotifyItemIcon
    styles:
      - Padding=$TrayPadding
      - CornerRadius=7
  - target: SystemTray.OmniButton#ControlCenterButton
    styles:
      - Padding=$TrayPadding
      - CornerRadius=7
  - target: SystemTray.OmniButton#NotificationCenterButton
    styles:
      - Padding=2,4,4.5,4
      - CornerRadius=7
  - target: SystemTray.OmniButton#NotificationCenterButton > Grid > ContentPresenter > ItemsPresenter > StackPanel > ContentPresenter > SystemTray.IconView#SystemTrayIcon > Grid
    styles:
      - Padding=2,2,5,4
      - CornerRadius=7
      - HorizontalAlignment=Center
  - target: SystemTray.IconView#SystemTrayIcon > Grid#ContainerGrid > ContentPresenter#ContentPresenter > Grid#ContentGrid > SystemTray.TextIconContent > Grid#ContainerGrid
    styles:
      - Padding=$TrayPadding
      - CornerRadius=7
  - target: SystemTray.StackListView#IconStack > ItemsPresenter > StackPanel > ContentPresenter > SystemTray.IconView#SystemTrayIcon
    styles:
      - Padding=$TrayPadding
      - CornerRadius=7
  - target: SystemTray.Stack#ShowDesktopStack
    styles:
      - Visibility=1
  - target: Taskbar.Gripper#GripperControl
    styles:
      - Width=Auto
  - target: SystemTray.SystemTrayFrame
    styles:
      - HorizontalAlignment=Right
      - CornerRadius=$CornerRadius
      - Width=Auto
  - target: Windows.UI.Xaml.Controls.Grid#AugmentedEntryPointContentGrid
    styles:
      - Margin=4,0,0,0
      - HorizontalAlignment=Center
  - target: TextBlock#TimeInnerTextBlock
    styles:
      - FontSize=13
      - FontFamily=Segoe UI VF
      - Margin=0
      - Padding=0
      - RenderTransform:=<TranslateTransform X="5" Y="2" />
      - Width=Auto
  - target: TextBlock#DateInnerTextBlock
    styles:
      - Visibility=1
      - RenderTransform:=<TranslateTransform X="4" Y="0" />
      - FontSize=11
      - FontFamily=Segoe UI VF
  - target: TextBlock#InnerTextBlock[Text=], TextBlock#InnerTextBlock[Text=]
    styles:
      - Text=
  - target: Windows.UI.Xaml.Controls.Grid#ConfirmatorMainGrid
    styles:
      - BorderThickness=$BorderThickness
      - BorderBrush:=$BorderBrush
      - Background:=$Background
      - CornerRadius=10
  - target: TextBlock#SearchBoxTextBlock
    styles:
      - Text=Search
      - FontSize=10
      - FontFamily=vivo Sans EN VF
  - target: SystemTray.OmniButton#NotificationCenterButton > Grid > ContentPresenter > ItemsPresenter > StackPanel > ContentPresenter > SystemTray.IconView#SystemTrayIcon > Grid > Grid > SystemTray.TextIconContent
    styles:
      - Visibility=1
  - target: Windows.UI.Xaml.Controls.Button
    styles:
      - BorderThickness=1
      - CornerRadius=7
  - target: Windows.UI.Xaml.Controls.Border#OverflowFlyoutBackgroundBorder
    styles:
      - BorderThickness=$BorderThickness
      - BorderBrush:=$BorderBrush
      - Background:=$Background
      - CornerRadius:=$CornerRadius
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.VirtualDesktopBarElement#VirtualDesktopBar
    styles:
      - //RenderTransform:=<TranslateTransform X="0" Y="60" />
      - CornerRadius=$CornerRadius
      - Background:=$Background
  - target: Windows.UI.Xaml.Controls.Border#BackgroundDimmingLayer
    styles:
      - Background:=$Background
      - CornerRadius=$CornerRadius
  - target: Windows.UI.Xaml.Controls.Border#SnapBarBorder
    styles:
      - Background:=$Background
      - BorderBrush:=$BorderBrush
      - BorderThickness=$BorderThickness
      - RenderTransform:=<TranslateTransform X="0" Y="10" />
      - Margin=0,0,0,-10
      - CornerRadius=$CornerRadius
  - target: Windows.UI.Xaml.Controls.Border#SnapPickerBorder
    styles:
      - Background:=$Background
      - BorderBrush:=$BorderBrush
      - BorderThickness=$BorderThickness
      - CornerRadius=$CornerRadius
  - target: Windows.UI.Xaml.Controls.Border#SearchPillBackgroundElement
    styles:
      - BorderBrush:=$ElementBorderBrush
      - CornerRadius=$ElementCornerRadius
      - BorderThickness=$ElementBorderThickness
      - Margin=0
  - target: Taskbar.TaskListButtonPanel#ExperienceToggleButtonRootPanel
    styles:
      - RenderTransform:=<TranslateTransform X="0" Y="0" />
      - Padding=1.5,4,1.5,4
  - target: Windows.UI.Xaml.Controls.ToolTip > Windows.UI.Xaml.Controls.ContentPresenter#LayoutRoot
    styles:
      - Background:=$Background
      - BorderBrush:=$BorderBrush
      - BorderThickness:=$BorderThickness
      - CornerRadius:=$CornerRadius
  - target: SearchUx.SearchUI.SearchButtonControl
    styles:
      - Width=Auto
      - Margin=-1,0,-1,0
      - Padding=$TrayPadding
      - CornerRadius=7
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.VirtualDesktopBarElement > Windows.UI.Xaml.Controls.Grid#GridElement > Windows.UI.Xaml.Controls.Border#VirtualDesktopSwitcherBackground
    styles:
      - BorderBrush:=$BorderBrush
      - BorderThickness=$BorderThickness
      - Background:=$Background
      - CornerRadius=$CornerRadius
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.SwitchItemListViewItem > Grid > Border
    styles:
      - Background:=$Background
      - CornerRadius=$CornerRadius
      - BorderThickness:=$BorderThickness
      - BorderBrush:=$BorderBrush
  - target: Border#VirtualDesktopBarBackground
    styles:
      - Background:=$Background
      - BorderBrush:=$BorderBrush
      - BorderThickness=$BorderThickness
      - CornerRadius=$CornerRadius
      - Margin=0,0,0,-3
  - target: Border#HoverFlyoutBackground
    styles:
      - BorderBrush:=$BorderBrush
      - CornerRadius=$CornerRadius
      - BorderThickness=$BorderThickness
      - Background:=$Background
  - target: Taskbar.TaskbarBackground#HoverFlyoutBackgroundControl > Grid > Rectangle#BackgroundFill
    styles:
      - Fill:=Transparent
  - target: WindowsInternal.ComposableShell.Experiences.TextInput.Common.InputSwitcher > ContentControl > ContentPresenter > Grid
    styles:
      - BorderBrush:=$BorderBrush
      - CornerRadius=$CornerRadius
      - BorderThickness=$BorderThickness
      - Background:=$Background
  - target: Taskbar.TaskListButton#TaskListButton
    styles:
      - CornerRadius=7
      - Padding=$TrayPadding
      - Visibility=0
  - target: Taskbar.TaskListButtonPanel#ExperienceToggleButtonRootPanel > Windows.UI.Xaml.Controls.Grid > Windows.UI.Xaml.Controls.Border#BackgroundElement, Taskbar.TaskListButtonPanel#ExperienceToggleButtonRootPanel > Windows.UI.Xaml.Controls.Border#BackgroundElement
    styles:
      - CornerRadius=7
      - Padding=$TrayPadding
      - Visibility=0
  - target: Taskbar.TaskbarFrame > Grid#RootGrid@DockingStates
    styles:
      - Tag=horizontal
      - Tag@DockedLeft=vertical
      - Tag@DockedRight=vertical
      - Tag=>taskbarDock
  - target: Taskbar.TaskbarFrame
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:`Center`}}
      - Width={{taskbarDock==`vertical`?skip():`Auto`}}
      - Padding={{$TrayInFrame?0:`1,0,1,0`}}
      - MinWidth={{$TrayInFrame?$DockOffset+$DockWidth:skip()}}
      - // Makes room for the dock background, since the item offset below isn't part of the repeater's width.
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Visibility=0
  - target: Grid#IconPanel > Border#BackgroundElement, Taskbar.TaskListLabeledButtonPanel > Border#BackgroundElement
    styles:
      - Visibility=0
  - target: Taskbar.ExperienceToggleButton#LaunchListButton[AutomationProperties.AutomationId=StartButton]
    styles:
      - Visibility=0
  - target: WindowsInternal.ComposableShell.Experiences.TextInput.Common.InputSwitcher > ContentControl > ContentPresenter > Grid > Grid
    styles:
      - Background:=Transparent
      - BorderBrush:=Transparent
  - target: Taskbar.TaskItemThumbnailView > Grid@CommonStates > Border#BackgroundBorder
    styles:
      - CornerRadius:=$CornerRadius
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.VirtualDesktopElementThemed > Windows.UI.Xaml.Controls.Grid#MainGrid > Windows.UI.Xaml.Controls.Border#MainBorder
    styles:
      - CornerRadius:=$CornerRadius
      - BorderBrush:=$BorderBrush
      - BorderThickness:=$BorderThickness
      - Background:=$Background
      - Margin=0,0,0,0
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.VirtualDesktopElementThemed > Windows.UI.Xaml.Controls.Grid#MainGrid > Windows.UI.Xaml.Controls.Border#BorderHighlight
    styles:
      - CornerRadius:=$CornerRadius
      - Visibility=1
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.VirtualDesktopElementThemed > Windows.UI.Xaml.Controls.Grid#MainGrid > Windows.UI.Xaml.Controls.Border#ActiveDesktopPill
    styles:
      - CornerRadius:=$CornerRadius
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.NewVirtualDesktopElementThemed#NewVirtualDesktopButtonThemed > Windows.UI.Xaml.Controls.Grid#MainGrid > Windows.UI.Xaml.Controls.Border#MainBorder
    styles:
      - CornerRadius:=$CornerRadius
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.NewVirtualDesktopElementThemed#NewVirtualDesktopButtonThemed > Windows.UI.Xaml.Controls.Grid#MainGrid > Windows.UI.Xaml.Controls.Border#BorderHighlight
    styles:
      - CornerRadius:=$CornerRadius
      - Visibility=1
  - target: Windows.UI.Xaml.Controls.MenuFlyoutPresenter > Windows.UI.Xaml.Controls.Border
    styles:
      - Background:=$Background
      - CornerRadius:=$CornerRadius
      - BorderBrush:=$BorderBrush
      - BorderThickness:=$BorderThickness
  - target: Taskbar.TaskbarBackground#BackgroundControl > Windows.UI.Xaml.Controls.Grid > Windows.UI.Xaml.Shapes.Rectangle#BackgroundFill
    styles:
      - Visibility=Collapsed
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.AltTab > Windows.UI.Xaml.Controls.Grid#ModalRootGrid > Windows.UI.Xaml.Controls.Border#BackgroundElement
    styles:
      - Background=Transparent
      - BorderThickness=0
      - CornerRadius:=$CornerRadius
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.AltTab > Windows.UI.Xaml.Controls.Grid#ModalRootGrid > Windows.UI.Xaml.Controls.Border#BackgroundElement > WindowsInternal.ComposableShell.Experiences.Switcher.SwitchItemList
    styles:
      - Background:=$Background
      - BorderThickness:=$BorderThickness
      - BorderBrush:=$BorderBrush
      - CornerRadius:=$CornerRadius
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`$Background`:skip()}}
      - BorderBrush:={{$TrayInFrame?`$BorderBrush`:skip()}}
      - BorderThickness={{$TrayInFrame?$BorderThickness:skip()}}
      - CornerRadius={{$TrayInFrame?10:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(FrostyRepeaterWidth-$DockOffset-$DockWidth,0):skip()}},0
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid > Rectangle#BackgroundFill
    styles:
      - Visibility=Collapsed
  - target: Rectangle#BackgroundStroke
    styles:
      - Visibility=Collapsed
  - target: Taskbar.AugmentedEntryPointButton#AugmentedEntryPointButton > Taskbar.TaskListButtonPanel#ExperienceToggleButtonRootPanel
    styles:
      - Margin=0
  - target: Taskbar.Gripper#GripperControl
    styles:
      - Width=Auto
      - MinWidth=24
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=$Background
      - CornerRadius:=10
      - BorderThickness:=$BorderThickness
      - BorderBrush:=$BorderBrush
      - BackgroundSizing=InnerBorderEdge
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel > Windows.UI.Xaml.Controls.Grid > Windows.UI.Xaml.Controls.Border#BackgroundElement, SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel > Windows.UI.Xaml.Controls.Border#BackgroundElement
    styles:
      - CornerRadius:=7
      - Padding=$TrayPadding
  - target: Windows.UI.Xaml.Controls.Border#SearchPillBackgroundElement
    styles:
      - CornerRadius:=7
      - Padding=$TrayPadding
  - target: Border#TaskbarSearchBackground
    styles:
      - CornerRadius=$CornerRadius
      - Background:=$Background
      - BorderThickness=$BorderThickness
      - BorderBrush:=$BorderBrush
  - target: SystemTray.NotifyIconView > Grid#ContainerGrid > Border#BackgroundBorder
    styles:
      - CornerRadius=7
  - target: Taskbar.TaskbarExtensionElement > ContentPresenter > SystemTray.SystemTrayFrame
    styles:
      - ActualWidth=>TrayInFrameWidth
      - Margin={{$TrayInFrame?(containerGridWidth-$DockOffset-3-FrostyRepeaterWidth):skip()}},0,{{$TrayInFrame?-(containerGridWidth-$DockOffset-3-FrostyRepeaterWidth):skip()}},-4
      - // Moves the tray to the screen edge. The negative right margin keeps the repeater's width independent of the move.
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - MaxWidth={{$TrayInFrame?containerGridWidth-TrayInFrameWidth-5.5:skip()}}
      - ActualWidth=>FrostyRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskbarExtensionElement, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton
    styles:
      - Margin={{$TrayInFrame?3+$DockOffset:skip()}},0,{{$TrayInFrame?-(3+$DockOffset):skip()}},0
      - // Moves each item by the dock offset. The negative right margin keeps the item's width, and so the repeater's, independent of the offset. Also replaces the gap Explorer adds before the tray.
  - target: ':root > ScrollViewer > ScrollContentPresenter > Border'
    styles:
      - ActualWidth=>containerGridWidth
themeResourceVariables:
  - ''
clickThroughTaskbar: 0
xamlDiagnosticsHandling: ''
```

</details>
