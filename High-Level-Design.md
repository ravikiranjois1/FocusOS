# FocusOS High-Level Design (HLD)

## 1. System Overview & Philosophy
FocusOS is an intentional, digital minimalism software layer designed to transform a standard mobile operating system into a low-stimulation tool for creation and critical thinking. Rather than relying purely on absolute app bans—which often trigger cognitive fatigue and rebound usage—FocusOS leverages **Replacement Friction** and **Radical Monotasking Architecture**. 

### 1.1 Core Tenets
* **Text-First Typography:** Eliminate colorful, branded app iconography which serves as a pre-attentive neurological trigger for habit loops.
* **Frictionful Feeds, Frictionless Capture:** Accessing communication is streamlined; accessing infinite-scroll dopamine pools is locked behind mandatory, custom cognitive delays.
* **Proactive Substitution:** The system replaces typical algorithmic discovery feeds with active canvas spaces: plain-text note capture, reading stacks (EPUB/RSS), and reflective thinking spaces.

---

## 2. Architecture & System Boundaries

FocusOS sits on top of the Android Application Framework Layer. It replaces the stock Android System Interface (Launcher, System UI surfaces, and Notification Delivery Managers) to create an impermeable focus wrapper.

```
+-----------------------------------------------------------------------+
│                       FocusOS System Interface                        │
+-----------------------------------------------------------+-----------+
│                Communication Whitelist                    │ Friction  │
│  [Direct Launch] -> WhatsApp, WeChat, Signal, SMS, Phone  │  Overlay  │
+-----------------------------------------------------------+-----------+
│                Intentional Creation Dashboard                         │
│  [Quick Capture] [Markdown Slate] [Local E-Book Reader]               │
+-----------------------------------------------------------------------+
│               Android Jetpack / Application Framework Layers           │
│  [UsageStatsManager]      [NotificationListener]    [WindowManager API]│
+-----------------------------------------------------------------------+
│                 Android Open Source Project (AOSP) Core               │
+-----------------------------------------------------------------------+
```

### 2.1 Subsystem Layout

1. **System Interface Layer (Focus Launcher):** The root activity taking over `android.intent.category.HOME`. It exposes a pristine typographic menu devoid of widgets, badges, or predictive shortcuts.
2. **App Interception Matrix (Friction Engine):** A continuous monitoring layer running in background context. It detects package switching actions and intercepts blacklisted or unapproved applications by drawing a blocking UI layer over the target stack.
3. **Notification Sanitization Hub:** A central pipeline that traps incoming platform-wide notifications. It silences non-urgent interrupts while ensuring that high-priority messaging flows directly into standard chat channels.

---

## 3. Core Workflow Sequences

### 3.1 App Launch Sequence and Interception
The following sequence illustrates the evaluation path when a user attempts to execute an application or when an external intent triggers a background lifecycle switch.

```
[ User Action / Intent ]
          │
          ▼
┌──────────────────┐
│ Package Context  │
│  State Switched  │
└──────────────────┘
          │
          ▼
          ├─── [ Is App Whitelisted? (WhatsApp/WeChat/SMS) ] ───► YES ───► [ Launch App Immediately ]
          │
          └───► NO
                │
                ▼
  ┌──────────────────────────┐
  │ Launch Friction Overlay  │
  │ (Breathing/Writing Gate) │
  └──────────────────────────┘
                │
                ▼
    [ Passed Intent Gate? ]
                │
                ├───► YES ───► [ Render Temporary Access Session ]
                │
                └───► NO  ───► [ Route Back to FocusOS Home ]
```

### 3.2 Notification Ingestion and Muting Sequence
The asynchronous pipeline for incoming device alerts ensures that social media pings, marketing pushes, and non-essential badges never break user flow state.

```
[ Incoming Remote Notification ]
               │
               ▼
┌──────────────────────────────┐
│  NotificationListenerService  │
│      Intercepts Payload      │
└──────────────────────────────┘
               │
               ▼
               ├─── [ Whitelisted Chat Channel? ] ───► YES ───► [ Deliver to System Tray with Normal Audio ]
               │
               └───► NO
                     │
                     ▼
       ┌───────────────────────────┐
       │ Cancel Notification Alert │
       │ (Mute Audio / Visuals)    │
       └───────────────────────────┘
                     │
                     ▼
       ┌───────────────────────────┐
       │ Serialise to Local DB     │
       │ (Stored for Batch View)   │
       └───────────────────────────┘
```

---

## 4. Hardware Alignment

While FocusOS is built to compile for any generic ARM64 AOSP target, its physical interface properties are heavily designed for alternative display panels:
* **E-Ink/Electronic Paper Targets:** Deep hardware optimizations for slow refresh rates, removing multi-frame transitions or rendering interpolations.
* **Matte Monochromatic Panels:** Software styling uses binary black-and-white palettes, removing gray-scale gradients where possible to accommodate high-contrast, reflective screens.

---

## 5. Security and Data Containment
FocusOS prioritizes local computation. 
* **Zero Cloud Dependence:** Stored text snippets, books, and notifications live locally in private sandbox storage.
* **Sandboxed Execution:** App filtering runs utilizing Android's strict system permissions (`BIND_NOTIFICATION_LISTENER_SERVICE` and `PACKAGE_USAGE_STATS`) without requiring root access or bootloader modifications during prototyping.
