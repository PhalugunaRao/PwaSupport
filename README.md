# PWA Android WebView Integration Guide

This project is an Android WebView wrapper for the ekincare PWA. It loads the PWA inside `MainActivity`, exposes a native JavaScript bridge to the web page, handles Android permissions, supports file upload/download, opens external URLs, and sends native results back to JavaScript.

The main purpose of this README is to help PWA and Android developers understand how the PWA talks to the Android app and how the Android app returns data such as permission status, location, and payment result.

## Important Files

| File | Purpose |
| --- | --- |
| `app/src/main/java/com/pwa/MainActivity.kt` | Creates and configures the WebView, registers the JavaScript interface, receives permission results, and sends callbacks to JavaScript. |
| `app/src/main/java/com/pwa/utils/JavaScriptInterfaceee.java` | Exposes native methods to JavaScript through `ekincareAndroidInterface`. |
| `app/src/main/java/com/pwa/utils/WebViewMethodHandler.kt` | Routes incoming PWA actions such as permissions, location, payment, share, and external URL. |
| `app/src/main/java/com/pwa/utils/PwaPermissionManager.kt` | Checks and requests Android permissions, gets location, and sends permission/location responses to the PWA. |
| `app/src/main/java/com/pwa/utils/JavaScriptCodeBuilder.java` | Builds native-to-PWA callback messages by calling `handleNativeMessage(...)`. |
| `app/src/main/java/com/pwa/utils/ReusableChromeClient.kt` | Handles WebView file chooser, camera capture, and geolocation prompt. |
| `app/src/main/java/com/pwa/utils/ReusableDownloadListener.kt` | Handles normal downloads and blob URL downloads from the WebView. |
| `app/src/main/AndroidManifest.xml` | Declares Android permissions and FileProvider configuration. |

## WebView Setup

`MainActivity` registers the bridge with this name:

```kotlin
addJavascriptInterface(
    JavaScriptInterfaceee(applicationContext, this@MainActivity),
    PwaKeys.JS_INTERFACE,
)
```

`PwaKeys.JS_INTERFACE` is:

```kotlin
const val JS_INTERFACE = "ekincareAndroidInterface"
```

So the PWA must call native Android methods through:

```javascript
window.ekincareAndroidInterface
```

JavaScript is enabled, DOM storage is enabled, file/content access is enabled, geolocation is enabled, and a custom WebChromeClient/WebViewClient/DownloadListener are attached.

## PWA to Android Communication

The PWA sends messages to Android using:

```javascript
window.ekincareAndroidInterface.postMessage(JSON.stringify({
  action: "ACTION_NAME",
  payload: {}
}));
```

Android receives this in:

```java
@JavascriptInterface
public void postMessage(String data) {
    callbackListener.onNativewMethod(data);
}
```

The message is then parsed by `HandleHeaderFromScript`:

```kotlin
val jsonData = JSONObject(data)
val action = jsonData.getString("action")
val payload = jsonData.optString("payload", "")
```

After parsing, `WebViewMethodHandler.handleOnNativeMethod(...)` routes the action.

## Android to PWA Communication

Android sends data back to the PWA by running JavaScript in the WebView:

```kotlin
webView.evaluateJavascript("handleNativeMessage('$jsonData');") { value ->
    // Optional result from JavaScript
}
```

The PWA must define a global function named `handleNativeMessage`.

Example PWA handler:

```javascript
window.handleNativeMessage = function (message) {
  const data = typeof message === "string" ? JSON.parse(message) : message;

  switch (data.action) {
    case "receivePermissionsData":
      console.log("Permission result:", data.payload);
      break;

    case "receiveLocationData":
      console.log("Location result:", data.payload);
      break;

    case "paymentSuccess":
      console.log("Payment success:", data.payload);
      break;

    case "paymentFailure":
      console.log("Payment failed:", data.payload);
      break;
  }
};
```

## Message Format

All PWA-to-Android messages should use this shape:

```json
{
  "action": "actionName",
  "payload": {}
}
```

All Android-to-PWA messages use this shape:

```json
{
  "action": "callbackActionName",
  "payload": {}
}
```

## Supported PWA Actions

### 1. Fetch Current Permission Status

Use this when the PWA wants to know if a permission is already granted or should still be requested.

```javascript
window.ekincareAndroidInterface.postMessage(JSON.stringify({
  action: "fetchPermissionsData",
  payload: {
    permissions: ["camera", "storage"]
  }
}));
```

Android checks each requested permission and returns one callback per permission:

```json
{
  "action": "receivePermissionsData",
  "payload": {
    "camera": "granted"
  }
}
```

or:

```json
{
  "action": "receivePermissionsData",
  "payload": {
    "storage": "prompt"
  }
}
```

Possible permission values:

| Value | Meaning |
| --- | --- |
| `granted` | Android permission is already granted. |
| `prompt` | Permission is not granted yet and can be requested. |
| `denied` | User denied the Android runtime permission. |

Currently supported permission names for `fetchPermissionsData` are:

| PWA name | Android permission checked |
| --- | --- |
| `camera` | `android.permission.CAMERA` |
| `storage` | Android 13+: `READ_MEDIA_IMAGES`; below Android 13: `READ_EXTERNAL_STORAGE` |

### 2. Request Camera and Storage Permissions

Use this when the PWA wants the native app to show its permission explanation dialog and then request Android runtime permission.

```javascript
window.ekincareAndroidInterface.postMessage(JSON.stringify({
  action: "requestPermissions",
  payload: {
    permissions: ["camera", "storage"]
  }
}));
```

Current Android behavior:

`requestPermissions` always opens the combined Camera + Gallery permission flow (`PermissionUtil.PERMISSIONS_BOTH`). The code contains commented logic for requesting permissions one by one, but the active code requests both together.

Note: in the current `PERMISSIONS_BOTH` branch, Android requests both permissions only when both Camera and Storage are missing. If one permission is already granted and the other is missing, the current code reports both as `granted`. If strict per-permission behavior is required, restore the existing `handlePermission(...)` loop in `WebViewMethodHandler`.

Android sends results back as:

```json
{
  "action": "receivePermissionsData",
  "payload": {
    "camera": "granted"
  }
}
```

```json
{
  "action": "receivePermissionsData",
  "payload": {
    "storage": "denied"
  }
}
```

If the user closes the app's custom permission dialog without continuing, Android returns:

```json
{
  "action": "receivePermissionsData",
  "payload": {
    "camera": "prompt"
  }
}
```

and/or:

```json
{
  "action": "receivePermissionsData",
  "payload": {
    "storage": "prompt"
  }
}
```

If the user denies a permission with "Don't ask again", the app opens the Android App Settings screen so the user can manually enable the permission.

### 3. Fetch Location

Use this when the PWA needs the user's current location.

```javascript
window.ekincareAndroidInterface.postMessage(JSON.stringify({
  action: "fetchLocation",
  payload: {}
}));
```

Android flow:

1. Checks location permission.
2. If permission is not granted, shows the custom location permission dialog.
3. Requests `ACCESS_FINE_LOCATION` and `ACCESS_COARSE_LOCATION`.
4. Checks whether device location/GPS is enabled.
5. If needed, asks the user to enable location settings.
6. Gets the last known location or starts one location update.
7. Sends the result back to the PWA.

Success callback:

```json
{
  "action": "receiveLocationData",
  "payload": {
    "status": "granted",
    "coords": {
      "latitude": 17.385,
      "longitude": 78.4867
    }
  }
}
```

Failure or denied callback:

```json
{
  "action": "receiveLocationData",
  "payload": {
    "status": "denied"
  }
}
```

or:

```json
{
  "action": "receiveLocationData",
  "payload": {
    "status": "failed"
  }
}
```

### 4. Open External URL

Use this when a URL should open outside the WebView in another app/browser.

```javascript
window.ekincareAndroidInterface.postMessage(JSON.stringify({
  action: "externalurl",
  payload: {
    url: "https://example.com"
  }
}));
```

Android creates an `ACTION_VIEW` intent for the URL.

### 5. Native Share

Use this to open the Android native share sheet.

```javascript
window.ekincareAndroidInterface.postMessage(JSON.stringify({
  action: "nativeShare",
  payload: {}
}));
```

Current behavior shares the Play Store link:

```text
https://play.google.com/store/apps/details?id=com.ekincare&hl=en
```

### 6. Collect Payment

Use this when the PWA wants Android to open Razorpay checkout.

```javascript
window.ekincareAndroidInterface.postMessage(JSON.stringify({
  action: "collectPayment",
  payload: {
    "amount": "10000",
    "order_id": "order_xxxxx",
    "description": "Appointment payment",
    "pluxee_payment": false,
    "prefill": {
      "contact": "9999999999",
      "name": "User Name",
      "email": "user@example.com"
    }
  }
}));
```

Success callback:

```json
{
  "action": "paymentSuccess",
  "payload": {
    "razorpay_payment_id": "pay_xxxxx",
    "razorpay_order_id": "order_xxxxx",
    "razorpay_signature": "signature_xxxxx"
  }
}
```

Failure callback:

```json
{
  "action": "paymentFailure",
  "payload": {
    "code": 1
  }
}
```

## Permission Details

### Manifest Permissions

The app declares these permissions in `AndroidManifest.xml`:

| Permission | Purpose |
| --- | --- |
| `INTERNET` | Required to load the PWA and remote assets. |
| `ACCESS_NETWORK_STATE` | Used to check whether the device has network connectivity. |
| `ACCESS_FINE_LOCATION` | Used for accurate location when PWA calls `fetchLocation`. |
| `ACCESS_COARSE_LOCATION` | Used as additional location permission for location access. |
| `CAMERA` | Used for camera capture and image upload. |
| `READ_MEDIA_IMAGES` | Android 13+ gallery/image read access. |
| `READ_EXTERNAL_STORAGE` | Gallery/file read access below Android 13. |
| `POST_NOTIFICATIONS` | Notification permission on Android 13+. Declared, but not fully wired to a PWA bridge action in current code. |
| `SCHEDULE_EXACT_ALARM` | Exact alarm capability. Declared, but no current PWA bridge action handles it. |
| `ACTIVITY_RECOGNITION` | Physical activity/steps permission. Native helper exists, but no complete PWA action is currently routed for it. |
| `android.permission.health.READ_STEPS` | Health Connect steps read permission. Declared for health data integration. |
| `android.permission.health.READ_TOTAL_CALORIES_BURNED` | Health Connect calories read permission. Declared for health data integration. |
| `android.permission.health.READ_SLEEP` | Health Connect sleep read permission. Declared for health data integration. |
| `com.google.android.providers.gsf.permission.READ_GSERVICES` | Google services support permission. |

### Permission Status Values Sent to PWA

The native constants are in `PwaKeys.kt`:

| Constant | String sent to PWA |
| --- | --- |
| `PwaKeys.GRANTED` | `granted` |
| `PwaKeys.PROMPT` | `prompt` |
| `PwaKeys.DENIED` | `denied` |
| `PwaKeys.FAILED` | `failed` |

### Camera Permission Flow

1. PWA sends `requestPermissions`.
2. Android shows custom Camera + Gallery permission dialog.
3. User taps "Grant permission".
4. Android requests `CAMERA`.
5. `MainActivity.onRequestPermissionsResult(...)` receives the result.
6. Android calls:

```kotlin
permissionManager.storageJs(PwaKeys.CAMERA, PwaKeys.GRANTED)
```

or:

```kotlin
permissionManager.storageJs(PwaKeys.CAMERA, PwaKeys.DENIED)
```

7. PWA receives:

```json
{
  "action": "receivePermissionsData",
  "payload": {
    "camera": "granted"
  }
}
```

### Storage/Gallery Permission Flow

1. PWA sends `requestPermissions`.
2. Android shows custom Camera + Gallery permission dialog.
3. User taps "Grant permission".
4. Android requests:
   - Android 13+: `READ_MEDIA_IMAGES`
   - Below Android 13: `READ_EXTERNAL_STORAGE`
5. `MainActivity.onRequestPermissionsResult(...)` receives the result.
6. Android sends `storage: granted` or `storage: denied` to the PWA.

### Location Permission Flow

1. PWA sends `fetchLocation`.
2. Android checks `ACCESS_FINE_LOCATION`.
3. If not granted, Android shows the custom location permission dialog.
4. User taps "Grant permission".
5. Android requests `ACCESS_FINE_LOCATION` and `ACCESS_COARSE_LOCATION`.
6. If permission is granted, Android checks whether GPS/location services are enabled.
7. If location services are disabled, Android asks the user to enable them.
8. Android sends `receiveLocationData` with either coordinates or failure status.

## File Upload

File upload is handled by WebView's file chooser, not by `postMessage`.

When the PWA uses an HTML file input:

```html
<input type="file" accept="image/*" />
```

`ReusableChromeClient.onShowFileChooser(...)` opens an Android chooser with:

1. Camera capture intent (`MediaStore.ACTION_IMAGE_CAPTURE`)
2. File picker intent (`Intent.ACTION_GET_CONTENT`)

Captured camera images are stored in the app-specific external pictures directory:

```kotlin
getExternalFilesDir(Environment.DIRECTORY_PICTURES)
```

The app uses `FileProvider` to safely share the captured file URI with the camera/file chooser flow.

Relevant manifest provider:

```xml
<provider
    android:name="androidx.core.content.FileProvider"
    android:authorities="${applicationId}.fileprovider"
    android:exported="false"
    android:grantUriPermissions="true">
    <meta-data
        android:name="android.support.FILE_PROVIDER_PATHS"
        android:resource="@xml/file_paths" />
</provider>
```

## File Download

Downloads are handled by `ReusableDownloadListener`.

### Normal URL Downloads

For normal URLs, Android uses `DownloadManager`:

1. Creates `DownloadManager.Request`.
2. Saves the file to public Downloads.
3. Shows a system download notification.
4. Opens the downloaded file through `FileProvider`.

### Blob URL Downloads

Android cannot download `blob:` URLs directly with `DownloadManager`, so the app injects JavaScript into the WebView.

Flow:

1. Download starts with a `blob:` URL.
2. Android calls `JavaScriptInterfaceee.getBase64StringFromBlobUrl(...)`.
3. Injected JavaScript reads the blob with `XMLHttpRequest` and `FileReader`.
4. JavaScript calls:

```javascript
ekincareAndroidInterface.getBase64FromBlobData(base64data);
```

5. Android converts the base64 data into a file in Downloads.
6. Android opens the file using `FileProvider`.

## Minimal PWA Helper

PWA developers can use a small wrapper like this:

```javascript
function sendToAndroid(action, payload = {}) {
  const bridge = window.ekincareAndroidInterface;

  if (!bridge || typeof bridge.postMessage !== "function") {
    console.warn("Android bridge is not available");
    return;
  }

  bridge.postMessage(JSON.stringify({ action, payload }));
}

function fetchPermissionStatus() {
  sendToAndroid("fetchPermissionsData", {
    permissions: ["camera", "storage"]
  });
}

function requestCameraAndStorage() {
  sendToAndroid("requestPermissions", {
    permissions: ["camera", "storage"]
  });
}

function fetchLocation() {
  sendToAndroid("fetchLocation");
}

window.handleNativeMessage = function (message) {
  const nativeMessage = JSON.parse(message);

  if (nativeMessage.action === "receivePermissionsData") {
    const permissions = nativeMessage.payload;

    if (permissions.camera === "granted") {
      // Camera is available.
    }

    if (permissions.storage === "denied") {
      // User denied gallery access.
    }
  }

  if (nativeMessage.action === "receiveLocationData") {
    if (nativeMessage.payload.status === "granted") {
      const { latitude, longitude } = nativeMessage.payload.coords;
      // Use location here.
    }
  }
};
```

## Developer Notes

- The bridge is only available inside the Android WebView. In a normal browser, `window.ekincareAndroidInterface` will be undefined.
- The PWA should always check bridge availability before calling `postMessage`.
- `handleNativeMessage` must be available on `window`, because Android calls it directly.
- Native callbacks currently pass JSON as a string argument to `handleNativeMessage`.
- `JavaScriptCodeBuilder.buildCode2(...)` wraps callback JSON in single quotes. If callback payloads can contain apostrophes, escape them before injecting JavaScript or change this builder to pass a safely encoded value.
- `requestPermissions` currently requests Camera + Storage together, regardless of the permissions array sent by the PWA.
- Notification, exact alarm, activity recognition, and Health Connect permissions are declared or partially supported in native helpers, but they do not currently have a complete active PWA bridge action like camera/storage/location.
- If a new permission is added, update all of these places together: `AndroidManifest.xml`, `PermissionUtil.kt`, `PwaPermissionManager.kt`, `WebViewMethodHandler.kt`, `PwaKeys.kt`, and this README.
