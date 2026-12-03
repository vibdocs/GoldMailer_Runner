---
title: Navigation
description: How to move between the Activation screen, Dashboard tab, Live Logs tab, and exit confirmation.
order: 3
draft: false
---

# Navigation

GoldMailer Runner uses a compact window (`430x370`, minimum `380x340`) with simple tab-based navigation.

```mermaid
flowchart LR
    A["Activation Screen (DEVICE UNAUTHORIZED)"] -->|"Unlock / Auto-Login"| B["Main Window"]
    B --> C["Dashboard Tab"]
    B --> D["Live Logs Tab"]
    D -->|"Logout"| A
    B -->|"Remote Terminal Logout (Freeze)"| A
    A -->|"Re-Login (Resume)"| B
```

- **Switching Tabs:** Click **Dashboard** or **Live Logs** at the top of the main window.
- **Returning to Login:** Click **Logout** on the bottom-right of the **Live Logs** tab.
- **Closing the App:** Click the window **X** button and confirm **Yes** in the **Confirm Exit** popup.
