# Cozy Cat

Cozy Cat is a pixel-art desktop virtual pet application built with Electron and Node.js. It combines a two-room interactive home (Living Room and Bathroom) with an always-on-top, click-through Windows desktop overlay so the pet can stay beside you while you study or work.

*(For step-by-step cat variation transformation recipes, see [GAME_GUIDE.md](GAME_GUIDE.md).)*

---

## 1. Access and Setup

### Repository Access
Clone the repository from GitHub:

```powershell
git clone https://github.com/strvz7/Cozy-Cat-CSC4130-Public.git
cd Cozy-Cat-CSC4130-Public
```

*(If running from an already downloaded project folder, open PowerShell inside the project root directory containing `package.json`.)*

### Installation
Install dependencies once (no API keys or `.env` files are required):

```powershell
npm install
```

### Running the Application
Start Cozy Cat with:

```powershell
npm start
```

On Windows, you can also double-click **`Start Cozy Cat.vbs`** in the project root to launch the app without keeping a terminal window open.

### Reviewer & Verification Notes
- **Restarting Cleanly:** Cozy Cat runs in the Windows system tray when closed into desktop overlay mode. To restart after changes, right-click the Cozy Cat tray icon (or desktop cat) and select **Quit Cozy Cat** before running `npm start` again.
- **Reviewer Preview Shortcut (Optional):** Because passive stat decay occurs over real time, reviewers can hold **`1 + 2 + 9 + 0`** simultaneously while the room window is focused to open the hidden **Admin Tools** panel (adjust stat bars, add Paw Points, preview all 4 cat variations, or reset to a clean initial state).

---

## 2. Target Device

- **Intended Platform:** **Desktop and laptop computers running Windows 10 or Windows 11**.
- **Input Devices:** Mouse or trackpad (required for clicking, dragging, hovering stat previews, and cursor-toy chasing) and keyboard (for `Esc` modal exits and global desktop overlay shortcuts).
- **Display Requirements:** Minimum `960 × 640` screen resolution (the room window opens at `960 × 640` and scales proportionally when resized or snapped into windowed fullscreen).
- **Software Requirements:**
  - **Node.js** v20 or newer (tested on Node.js v25)
  - **npm** v10 or newer
  - **Audio output** (speakers or headphones) optional for cat meow/purr sound effects and background music.
- **Platform Note:** Windows 10/11 is the primary target device because the transparent click-through desktop overlay, Windows DWM compositor handling, taskbar work-area alignment, login startup option, and system tray integration are built specifically for Windows desktop workflows.

---

## 3. Context of Use

- **Target Users:** University students and early-career adults who spend long hours working on laptops and cannot keep real pets due to dormitory rules, small living spaces, financial costs, or busy schedules.
- **When & Where:** Used during everyday solitary study or work sessions (in dorms, libraries, cafes, or home desks) as an unobtrusive desktop companion and for brief, low-stress care breaks.
- **What Users Can Accomplish:** Care for a pixel-art cat across two rooms (Living Room and Bathroom) without punitive neglect (real-time decay is capped at 120 offline minutes), earn Paw Points (`pp`) from restoring naturally decayed stats to unlock cursor-chase toys and room customization, discover four reversible care-driven cat personalities, and keep the cat roaming quietly over their Windows desktop while working.

### Supported User Task Flows
Cozy Cat implements all three core task flows from our design end-to-end:
1. **Easy Task Flow — In-Room Pet Care & Progression:** Monitor Hunger, Energy, and Mood bars, hover care buttons to preview `+n` / `-n` effects, interact with the cat across the Living Room and Bathroom (or click the cat directly to pet), earn Paw Points (`pp`) to unlock toys and room decor in the Cozy Shop, and organically unlock four reversible cat variations (`Cozy Cat`, `Chonky Cat`, `Zoomie Cat`, `Fancy Cat`) based on your last 12 care actions.
2. **Medium Task Flow — Configuring App Settings:** Open the Settings panel from the left sidebar, adjust SFX and lo-fi BGM sliders with live audio preview, toggle `Show cat on desktop` or `Automatically Open Cozy Cat when System starts`, jump directly into overlay mode via `Send cat to desktop now`, and safely revert or commit changes using `Cancel`, `Undo`, `Set to Default`, or `Save Settings`.
3. **Hard Task Flow — Windows Desktop Overlay & System Tray Control:** Close the room window (with desktop overlay enabled) to let the cat roam transparently over active desktop apps, reposition or scoot the cat via left-click/drag, open the control menu via right-click or `Alt + Shift + C` (navigable by keyboard), play/pet on the desktop via `Toy & Pet Mode` (`Alt + Shift + T`), or manage the app and confirm `Quit Cozy Cat` from the Windows System Tray.

---

## 4. Operating Instructions

### A. Room Window & Title Bar
- **First-Launch Onboarding:** On initial launch, a skippable 3-tip welcome card introduces core controls (click outside or press `Esc` to dismiss).
- **Moving & Resizing:** Drag the top wooden title bar to move the window. Drag it to the top edge of your screen, double-click the title bar, or click **`□` / `❐`** to toggle scaled windowed fullscreen.
- **Window Controls (Top Right):**
  - **`_`** minimizes the window to the taskbar.
  - **`□` / `❐`** maximizes or restores the window.
  - **`×`** sends Cozy Cat into **Desktop Overlay Mode** (when *Show cat on desktop* is ON in Settings) or quits the app (when OFF).
- **Variation Badge & `?` Guide (Top Left):** Shows your cat's current form (e.g., `Cozy Cat`, `Chonky Cat`). Click the beveled **`?`** button next to it to open the **Cat Variations Guide** and see discovered forms and hints.
- **Shop Button (`pp`):** Displays your current Paw Points balance and shows an amber dot when you can first afford a locked item. Click to open the **Cozy Shop**.

### B. Stat Bars & Care Actions (Left Sidebar)
- **Live Stat Bars:** Track **HUNGER**, **ENERGY**, and **MOOD** (`0–10`). Low bars (`≤ 2`) pulse as an early warning.
- **Hover Previews:** Hover over any care button (or any toy inside the `Play` hover bar) to preview colored **`+n` (green)** and **`-n` (coral)** numbers right beside the affected stat bars before clicking.
- **Living Room Actions:**
  - **Feed:** Fills the food bowl (`+2 Hunger`).
  - **Fish:** Gives a fish treat (`+1 Hunger`, `+1 Mood`; frequent snacks lead toward *Chonky Cat*).
  - **Play:** Plays with your equipped toy. Hovering **Play** opens the **Toy Cursor** bar to swap unlocked toys onto your cursor or click **Put Away** (right-clicking in the room or pressing `Esc` also puts away a cursor toy).
  - **Pet:** Pets the cat (`+1 Mood`); you can also click directly on the cat sprite.
  - **Sleep:** Sends the cat to nap on its bed (`+3 Energy`, `-1 Hunger`, with purring audio).
- **Switching Rooms:** Click the arrow button in the top-right corner of the Living Room (or top-left of the Bathroom) to move between rooms.
- **Bathroom Actions:**
  - **Bath:** Folds the shower curtain and bathes the cat (`+1 Energy`, `-2 Mood`).
  - **Toilet:** Uses the toilet (`+1 Mood`, `-1 Hunger`).
  - **Wash Hands:** Washes paws at the sink (`+1 Energy`).
  - **Pet:** Pets the cat (`+1 Mood`).

### C. Inventory, Cozy Shop & Settings
- **Inventory (Left Sidebar):** Switch between **Toys**, **Furniture** (Couches, Fireplaces, Bookshelves), **Walls**, and **Floors** with a live scaled room preview. Clicking a locked item takes you directly to that tab in the **Cozy Shop**.
- **Cozy Shop (Title Bar):** Filter by category, buy locked items using `pp`, and equip them right away. Paw Points (`pp`) are earned automatically through an anti-gaming 4-point recovery buffer whenever you restore naturally decayed stat bars.
- **Emergent Cat Variations (`?` Guide):** Cozy Cat tracks your last 12 care actions to shift reversibly between **Cozy Cat** (balanced care), **Chonky Cat** (fish treats / fish doll), **Zoomie Cat** (frequent play), and **Fancy Cat** (bathroom grooming / teddy bear), each with unique movement speeds, animations, and quirks.
- **Settings (Left Sidebar):**
  - Adjust **Sound effects** and **Background music** sliders (`0–100%`) with live audio preview.
  - Toggle **Show cat on desktop** or click **Send cat to desktop now** to enter overlay mode immediately.
  - Toggle **Automatically Open Cozy Cat when System starts**.
  - Use **Cancel** (far left), **↩ Undo** (active only when unsaved edits exist), **Set to Default** (resets settings only without wiping pet progress), or **Save Settings** (far right). Clicking outside any modal or pressing **`Esc`** closes it safely without saving unsaved settings.

### D. Windows Desktop Overlay & System Tray
When you close the room window (`×`) or click **Send cat to desktop now**, Cozy Cat appears directly on your desktop and briefly displays a top-center reminder of the right-click shortcut:
- **Click-Through Default:** Clicking empty space around the cat passes straight through to your desktop apps.
- **Left-Click & Drag Cat:** Pick up and move the cat anywhere on screen.
- **Left-Click Cat:** Scoots the cat away if it walks in front of something you are reading.
- **Right-Click Cat (or press `Alt + Shift + C`):** Opens the **Cozy Cat** menu (navigable with `ArrowUp` / `ArrowDown`, `Enter`, and `Esc`) with options for **Open room**, **Pet cat**, **Toy & Pet Mode**, **Roaming (`ON`/`OFF`)**, **Shortcuts (`?`)**, and **Quit Cozy Cat**.
- **Toy & Pet Mode (`Alt + Shift + T`):** Attaches your equipped toy to your desktop cursor so the cat runs over to chase it, and lets left-clicking the cat pet it directly. Press **`Esc`**, **Right-Click**, or **`Alt + Shift + T`** to return to click-through mode.
- **System Tray:** Left-click the Cozy Cat tray icon to reopen the room window, or right-click it to access overlay controls and **Quit Cozy Cat**.
