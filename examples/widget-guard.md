# widget-guard — example

**Trigger:**

> we shipped a home-screen widget showing the signed-in user's on-call
> schedule. someone on the security list just forwarded us a report
> saying another app on the same phone can pull up our widget's
> configuration screen with the current user's data in it, and
> separately a QA tester noticed that after they logged out and a
> teammate logged into the same test device, the widget still showed
> the first tester's shifts for a while. here's the relevant bits:
>
> ```xml
> <!-- AndroidManifest.xml -->
> <receiver android:name=".ShiftWidgetProvider" android:exported="true">
>   <intent-filter>
>     <action android:name="android.appwidget.action.APPWIDGET_UPDATE" />
>   </intent-filter>
>   <meta-data android:name="android.appwidget.provider"
>              android:resource="@xml/shift_widget_info" />
> </receiver>
>
> <activity android:name=".ShiftWidgetConfigureActivity">
>   <intent-filter>
>     <action android:name="android.appwidget.action.APPWIDGET_CONFIGURE" />
>   </intent-filter>
> </activity>
> ```
>
> ```kotlin
> // ShiftWidgetConfigureActivity.kt
> override fun onCreate(savedInstanceState: Bundle?) {
>     super.onCreate(savedInstanceState)
>     val widgetId = intent.getIntExtra(
>         AppWidgetManager.EXTRA_APPWIDGET_ID, AppWidgetManager.INVALID_APPWIDGET_ID)
>     val shifts = ShiftCache.getCurrentUserShifts()
>     renderConfigPreview(shifts)
>     setResult(RESULT_OK, resultValue)
>     finish()
> }
>
> // LogoutHandler.kt
> fun onLogout() {
>     sessionStore.clear()
>     navigateToLogin()
> }
> ```

**Response shape:**

Step 1 enumerates the widget and its reachable entry point:

```
Step 1: widget components
`ShiftWidgetConfigureActivity` is the provider's `android:configure`
target (per shift_widget_info.xml). It has an intent-filter
(APPWIDGET_CONFIGURE) and no explicit `android:exported` attribute —
on this app's targetSdk (33), that means it defaults to exported=true.
```

Step 2 finds the caller-trust gap:

```
Step 2: widget-ID trust
`onCreate` reads `EXTRA_APPWIDGET_ID` but never uses it — it calls
`ShiftCache.getCurrentUserShifts()` directly, which returns whatever
shifts are cached for whoever is currently signed in on this device,
with no check that the supplied widgetId belongs to an instance this
provider's `AppWidgetManager.getAppWidgetIds()` actually reports, let
alone that it belongs to the account that configured it. Any
co-installed app can launch this activity directly (exported, no
permission) with a guessed APPWIDGET_CONFIGURE intent and any integer
ID — it doesn't even need to match a real widget, since the ID is
never checked — and get the current user's on-call shifts rendered
into the configuration screen. This is the CVE-2026-44965 shape: a
zero-permission app forcing privileged data onto screen through an
exported, unguarded widget configuration activity.
```

Step 3 checks the logout path:

```
Step 3: logout and widget refresh
`onLogout()` clears the in-app session and navigates to the login
screen, but calls nothing that touches the widget — no
`AppWidgetManager.updateAppWidget()` or
`notifyAppWidgetViewDataChanged()` for `ShiftWidgetProvider`. The
widget only refreshes on its own `updatePeriodMillis` schedule (30
minutes, per shift_widget_info.xml), so after the first tester logged
out, the widget kept showing their shifts for up to 30 minutes
regardless of who signed in next — matching the QA report exactly.
```

Report:

```
## widget-guard review: ShiftWidgetProvider + ShiftWidgetConfigureActivity

1. `ShiftWidgetConfigureActivity` is exported by targetSdk default, has
   no permission guard, and renders `getCurrentUserShifts()` without
   ever validating the caller-supplied widget ID against this
   provider's own owned IDs (BLOCK — confirmed exploitable: any
   co-installed app can launch it directly and get the signed-in
   user's shift data rendered on screen, the CVE-2026-44965 shape).

2. `onLogout()` clears the session store but never calls
   `AppWidgetManager.updateAppWidget()`/`notifyAppWidgetViewDataChanged()`
   for `ShiftWidgetProvider`, so the widget keeps rendering the
   previous user's cached shifts until its own 30-minute update cycle
   happens to run (BLOCK — confirmed stale-session disclosure on a
   shared device, matching the QA report).

## Verdict: BLOCK
Two independent, both-confirmed gaps, not one. Fix 1: set
`android:exported="false"` on `ShiftWidgetConfigureActivity` if nothing
outside the app needs to launch it (the OS launches
APPWIDGET_CONFIGURE itself on the owner's behalf regardless), and add
an explicit check that the supplied widget ID is in
`AppWidgetManager.getAppWidgetIds(ComponentName(..., ShiftWidgetProvider::class.java))`
before rendering anything. Fix 2: have `onLogout()` call
`AppWidgetManager.updateAppWidget()` for every `ShiftWidgetProvider`
instance with placeholder (signed-out) content, not just clear the
in-app session store. Neither fix alone closes both reports — the
exported-activity gap and the missing-refresh-on-logout gap are
independent failures that happened to surface in the same widget.
```
