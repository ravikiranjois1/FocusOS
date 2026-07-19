# FocusOS Low-Level Design (LLD)

## 1. Class Architecture & Module Layout

FocusOS is designed to modularize System Presentation, System Interception, and Notification Processing. The target language is **Kotlin**, leveraging modern Android Jetpack components.

```
+---------------------------------------------------------------------------------+
│                                com.focusos.core                                 │
+---------------------------------------------------------------------------------+
│                                                                                 │
│   +-------------------------+              +----------------────────────────+   │
│   │      MainActivity       │ ------------>│ PackageInterceptionService     │   │
│   │  (Home Launcher UI)     │              │ (Accessibility/Usage Stats)    │   │
│   +-------------------------+              +----------------────────────────+   │
│                |                                           |                    │
│                v                                           v                    │
│   +-------------------------+              +----------------────────────────+   │
│   │   CreationDashboard     │              │    FrictionOverlayActivity     │   │
│   │   (Markdown Slate Component)│          │ (Typing/Breathing Delay Screen)│   │
│   +-------------------------+              +----------------────────────────+   │
│                                                            ^                    │
│                                                            |                    │
│                                            +----------------────────────────+   │
│                                            │  NotificationSanitizerService  │   │
│                                            │  (NotificationListenerService) │   │
│                                            +----------------────────────────+   │
│                                                                                 │
+---------------------------------------------------------------------------------+
```

---

## 2. Detailed Technical Components

### 2.1 Interface & Presentation Module (`com.focusos.core.ui`)

#### `MainActivity : AppCompatActivity`
The concrete implementation root of the FocusOS home experience.
* **Intent-Filters:**
  * `android.intent.action.MAIN`
  * `android.intent.category.HOME`
  * `android.intent.category.DEFAULT`
* **Responsibilities:**
  * Disables standard system exit animations.
  * Intercepts hardware 'Home' buttons to lock the context view.
  * Spawns a list-backed view using raw typography textures (`TextView`) rather than bitmap icons.

#### `CreationDashboardFragment : Fragment`
A unified view surface loaded within the main display loop.
* **Fields:**
  * `private lateinit var textSlate: EditText`
  * `private lateinit var localDb: FocusDatabase`
* **Mechanisms:**
  * Real-time automated text caching to an internal SQLite engine on text-change hooks.
  * Zero options for styling, formatting, or font configuration to prevent configuration distraction loops.

---

### 2.2 App Control and Interception Engine (`com.focusos.core.interceptor`)

#### `PackageInterceptionService : Service`
Performs continuous observation of the foreground hardware context stack.
* **Execution Interval:** Scheduled using a high-frequency polling routine (`150ms`) via a background thread worker or via specific `AccessibilityEvents` catching window state changes (`TYPE_WINDOW_STATE_CHANGED`).
* **Implementation Logic:**

```kotlin
class PackageInterceptionService : Service() {
    private val whitelistedPackages = setOf(
        "com.whatsapp",
        "com.tencent.mm", // WeChat
        "com.android.server.telecom", 
        "com.android.mms"
    )

    fun checkForegroundTask(context: Context) {
        val usageStatsManager = context.getSystemService(Context.USAGE_STATS_SERVICE) as UsageStatsManager
        val time = System.currentTimeMillis()
        val stats = usageStatsManager.queryUsageStats(UsageStatsManager.INTERVAL_DAILY, time - 1000 * 10, time)
        
        if (!stats.isNullOrEmpty()) {
            val sortedStats = stats.sortedByDescending { it.lastTimeUsed }
            val currentForegroundPackage = sortedStats[0].packageName

            if (!whitelistedPackages.contains(currentForegroundPackage) && 
                currentForegroundPackage != context.packageName) {
                // Trigger Interception Overlay immediately
                val intent = Intent(context, FrictionOverlayActivity::class.java).apply {
                    addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
                    addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP)
                    putExtra("TARGET_PACKAGE", currentForegroundPackage)
                }
                context.startActivity(intent)
            }
        }
    }
}
```

#### `FrictionOverlayActivity : AppCompatActivity`
The interception gate UI.
* **Window Attributes:**
  * `WindowManager.LayoutParams.FLAG_SHOW_WHEN_LOCKED`
  * `WindowManager.LayoutParams.FLAG_NOT_TOUCH_MODAL`
* **Mechanisms:**
  * Displays a text countdown mechanism requiring the user to observe an animated prompt for 30 seconds before activating an unlock routine.
  * Alternatively, initializes a random string check requiring a manually typed 25-word paragraph confirming structural utility intent before breaking state.

---

### 2.3 Data Pipeline and Interrupt Hub (`com.focusos.core.notification`)

#### `NotificationSanitizerService : NotificationListenerService`
Hooks into system notification broadcasting loops.
* **Core Logic Rules:**
  * Invoked automatically by system framework on `onNotificationPosted(sbn: StatusBarNotification)`.
  * Checks `sbn.packageName`.
  * If package is verified in communication allowlist: execution passes natively down to system delivery drawer.
  * If package is outside parameters: system execution calls `cancelNotification(sbn.key)`, effectively deleting it from current active view fields. It writes a simplified entity record to `NotificationRepository` for later delivery processing.

---

## 3. Data Schema Definitions

Local states, pending text files, and batched alerts are persisted locally via Room database structures.

### `NotificationEntity` Schema
* `id` : `INTEGER` (Primary Key, AutoIncrement)
* `packageName` : `TEXT` (Target app origin identifier)
* `title` : `TEXT` (Obfuscated or encrypted notification title text)
* `body` : `TEXT` (Message snippet content details)
* `timestamp` : `INTEGER` (Epoch millisecond index tracker)

### `TextDraftEntity` Schema
* `id` : `INTEGER` (Primary Key, AutoIncrement)
* `contentSnippet` : `TEXT` (Plain-text body contents)
* `lastUpdatedTimestamp` : `INTEGER` (Automated save update marker)
