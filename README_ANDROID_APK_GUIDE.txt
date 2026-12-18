============================================================
JITU AI GF v11.6.0 · ANDROID APK PROJECT & SETUP GUIDE
============================================================

Is ZIP me Jitu v11.6.0 ka poora Native Android (Kotlin) app project hai:
- Full Display Overlay Floating HUD (`SYSTEM_ALERT_WINDOW`)
- Accessibility Service (`JituAccessibilityService`):
  * Live typing ("typing...") detection + Smart Typing-Burst Wait (0.5s–6s)
  * Auto-Send / Draft-Only injection WhatsApp, WhatsApp Business, Messenger & IG par
  * Pro WhatsApp Broadcast ({name}/{first_name}, random 2-15s delay, Pause/Stop/Retry Failed)
- Notification Listener (`JituNotificationService`):
  * Screen band hone par bhi background me RemoteInput se reply
  * Unified Multi-App Unread Radar (WhatsApp + WA Business + Messenger + IG)
- Same AI Server + Admin Token + Offline Hinglish/Hindi Fallback sync!

------------------------------------------------------------
APK BANANE KE 2 TAREEKE:
------------------------------------------------------------
TAREEKA 1 — Bina PC ke Cloud APK (GitHub Actions - 2 Min):
1. Is ZIP ko extract karein aur GitHub par ek naya repo bana kar
   saari files (including `.github/workflows/build-apk.yml`) upload/push karein.
2. GitHub repo ke "Actions" tab me "Build Jitu Android APK" run ho jayega.
3. Complete hone par `jitu-smartai-v11.6.0-debug-apk` download karke phone me install karein!

TAREEKA 2 — PC par Android Studio se:
1. Extract kiye hue folder ko Android Studio me "Open" karein.
2. Gradle sync poora hone dein.
3. Menu: Build -> Build Bundle(s) / APK(s) -> Build APK(s).

------------------------------------------------------------
PHONE PAR PERMISSIONS KAISE ENABLE KAREIN:
------------------------------------------------------------
1. "Display Overlay" button dabayein -> "Allow display over other apps" ON karein.
2. "Accessibility" button dabayein -> Installed Apps me "Jitu AI Screen & Broadcast Helper" ON karein.
   (Android 13/14/15 par agar Accessibility blocked dikhe: Settings -> Apps -> Jitu AI -> top-right 3 dots -> "Allow restricted settings" ON karein, phir Accessibility ON karein.)
3. "Notif Access" button dabayein -> "Jitu AI Notification Auto-Reply" ON karein.
4. "24x7 Battery" allow karein aur "Start Floating Display HUD" dabayein!
