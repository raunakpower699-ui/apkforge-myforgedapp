SKETCHWARE PRO - DEVICE FORWARDER SAFE STARTER

This package is structured as a Sketchware Pro project starter/reference.
It intentionally does NOT forward SMS or notification contents to Telegram.

Create/import the project in Sketchware Pro, then add the listed permissions,
components, and blocks from the specification below.

PROJECT
Name: Device Forwarder
Package: com.example.deviceforwarder
Minimum SDK: 26
Target SDK: latest supported by your Sketchware Pro build

SCREENS
- MainActivity: Dashboard
- PermissionActivity: permission explanation/status
- WebViewActivity: approved HTTPS website

COMPONENTS
- Firebase Authentication
- Firebase Firestore
- WebView
- BroadcastReceiver for authorized SMS testing
- NotificationListenerService for explicit notification-access testing

ANDROID PERMISSIONS
- INTERNET
- READ_SMS
- RECEIVE_SMS
- POST_NOTIFICATIONS

IMPORTANT
Sketchware Pro/Android still requires the user to grant runtime permissions and
Notification Access manually. Do not hide, bypass, or silently enable them.

FIREBASE
Place your own google-services.json/configuration through Sketchware Pro's Firebase
setup. Never paste a Telegram bot token into the APK.

SAFE TESTING BOUNDARY
The starter detects permission/event state but does not upload SMS bodies or
notification contents to Telegram.

BUILD
Open the project in Sketchware Pro, sync/build, install on an owned test device,
and grant permissions manually from Android UI.
