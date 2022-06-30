Chromium's New Tab Page (NTP) is a native page compiled into the browser. On Desktop platforms, the NTP is a WebUI available under chrome://new-tab-page. On Android and iOS, the NTPs are native pages. Thus branding each NTP would require branding several different implementations of the NTP, and would require new browser releases to publish changes to the NTP.

Rebel's approach is called the Remote New Tab Page (RemoteNTP). It is a remotely hosted application to serve as the single NTP for all platforms.

## RemoteNTP and API

Rebel's default NTP is implemented in the [RemoteNTP](https://github.com/RebelBrowser/remote_ntp) repository. It is a [React](https://reactjs.org/) application and is hosted in an Amazon S3 bucket. It provides the all of the features of Chromium's NTP: tiles, search, background photographs, and access to the browser theme settings. It also has additional features, such as notification support to display important notifications to the end user.

The NTP is built around a set of JavaScript browser APIs embedded into Rebel under the `window.rebel` object. This is described in detail below, but for reference, these APIs are available via the [Browser API](https://github.com/RebelBrowser/browser_api) node package. This package exists to provide a developer-friendly wrapper around the `window.rebel` object, with backward- and forward-compatibility. [Documentation](https://rebelbrowser.github.io/browser_api/) of the API is available as well.

<div>
    <img width="550" alt="Screen Shot 2022-06-30 at 9 35 32 AM" src="https://user-images.githubusercontent.com/5600524/176691071-b83608a5-58ce-4beb-bfe7-5784f656a6e1.png">
    <img width="300" alt="Screen Shot 2022-06-30 at 9 37 33 AM" src="https://user-images.githubusercontent.com/5600524/176692917-c24ef038-6724-4887-b0e3-85db7c7b7ec8.png">
</div>

## Desktop and Android

Desktop and Android platforms are both based on the Blink rendering engine, thus share mostly the same implementation. This implementation is quite analogous to Chromium's `SearchBoxExtension` and `InstantService` design.

For background, it is recommended to read Chromium's [Multi-process Architecture](https://www.chromium.org/developers/design-documents/multi-process-architecture/) and [Mojo IPC](https://chromium.googlesource.com/chromium/src/+/HEAD/mojo/README.md) overview.

### Renderer Process

In the renderer process, Rebel overrides Chromium's [`ChromeContentRendererClient`](../blob/-/chrome/renderer/chrome_content_renderer_client.h) with a [`RebelContentRendererClient`](../blob/-/rebel/chrome/renderer/rebel_content_renderer_client.h). This allows Rebel to monitor for newly created render frames, and create an instance of the [`RemoteNtp`](../blob/-/rebel/chrome/renderer/ntp/remote_ntp.h) class in the renderer.

The `RemoteNtp` class is the entry point for injecting the `window.rebel` JavaScript API into the render frame, which is does by way of the [`RemoteNtpExtension`](../blob/-/rebel/chrome/renderer/ntp/remote_ntp_extension.h) class. The `RemoteNtpExtension` is responsible for creating the JavaScript objects, and sending and receiving messages to and from the NTP application, using [Gin](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gin/README.md) (a developer wrapper around [V8](https://v8.dev/)).

When the `RemoteNtpExtension` receives an API invocation from the NTP application, it will usually need to forward to message from the renderer process to the browser process, which stores the user's profile. For example, the renderer is unaware of the user's most visited site list or configured search engine; that information is available only in the browser process, thus the API request must be forwarded along.

When this needs to happen, `RemoteNtpExtension` will call back into the `RemoteNtp` instance which created it. The `RemoteNtp` instance handles all IPC with the browser process via Mojo. The interfaces for this IPC are defined in the [`remote_ntp.mojom`](../blob/-/rebel/chrome/common/ntp/remote_ntp.mojom) file.

### Browser Process

In the browser process, Rebel overrides Chromium's [`ChromeContentBrowserClient`](../blob/-/chrome/browser/chrome_content_browser_client.h) with a [`RebelContentBrowserClient`](../blob/-/rebel/chrome/browser/rebel_content_browser_client.h). This class handles lazy registration of Mojo interfaces within the browser for the NTP. When the renderer process sends an IPC message to the browser process, this client will create an instance of a [`RemoteNtpRouter`](../blob/-/rebel/chrome/browser/ui/ntp/remote_ntp_router.h), which will receive the IPC message.

Each `RemoteNtpRouter` has an associated [`RemoteNtpTabHelper`](../blob/-/rebel/chrome/browser/ui/ntp/remote_ntp_tab_helper.h). [Tab helpers](https://chromium.googlesource.com/chromium/src.git/+/HEAD/docs/tab_helpers.md) are an essential component in Chromium. An instance of `RemoteNtpTabHelper` is created for every browser tab that is opened, and is sort of the browser process's view into the renderer process. When the `RemoteNtpRouter` receives an IPC message, it forwards the message to the associated `RemoteNtpTabHelper`. From there, the tab helper usually forwards the message to the work horse of the RemoteNTP - the [`RemoteNtpService`](../blob/-/rebel/chrome/browser/ntp/remote_ntp_service.h).

The `RemoteNtpService` works much like Chromium's `InstantService`. There is one instance created per user profile. It collects and listens for changes to the user data required for the NTP, such as their most visited site list, theme settings, etc. When the tab helper requests this data, the `RemoteNtpService` collects the required information and responds with a Mojo-define structure storing that information.

The response is forwarded back up to the renderer process in the reverse order that the request was received. The `RemoteNtpTabHelper` gives the response to the `RemoteNtpRouter`, which invokes a Mojo IPC to send the response to the `RemoteNtp` in the renderer. That response is handed off to the `RemoteNtpExtension`, which translates the response to JavaScript for the NTP application to receive.

### Android Specifics

On Android, not all requests may be fulfilled by the `RemoteNtpService`. For example, one API embedded by the `RemoteNtpExtension` is `window.rebel.loadInternalUrl()`. This allows the NTP to load chrome:// URLs, such as chrome://settings to navigate to the user's settings page. On desktop platforms, this simply navigates the URL itself to load the WebUI for the settings page. However, on Android, the settings page is a native page, and is not navigable via chrome://settings.

To access these native pages requires a bridge from the browser-process C++ classes to the the Android Java classes. This is achieved via a [Java Native Interface (JNI)](https://developer.android.com/training/articles/perf-jni). For the NTP, this is called the `RemoteNtpBridge`, and has [C++](../blob/-/rebel/chrome/browser/android/ntp/remote_ntp_bridge.h) and [Java](../blob/-/rebel/chrome/android/java/src/org/chromium/chrome/browser/ntp/RemoteNtpBridge.java) definitions.

So when the NTP requests the settings page, instead of forwarding the request to the `RemoteNtpService`, the `RemoteNtpTabHelper` sends the request through the `RemoteNtpBridge`.

In the Android application, the main Activity is the [`ChromeActivity`](chrome/android/java/src/org/chromium/chrome/browser/app/ChromeActivity.java). In Rebel, this is overridden with the [`RebelActivity`](rebel/chrome/android/java/src/org/chromium/chrome/browser/app/RebelActivity.java). The `RebelActivity` is responsible for creating the Java-side of the `RemoteNtpBridge`, and also implements the concrete method to load the settings Activity when the `RemoteNtpBridge` receives the request.

## iOS

On iOS, the rendering engine is not Blink, as browsers are required to use WebKit. Thus the renderer process (and the `RemoteNtp` / `RemoteNtpExtension`) interfaces are not available, as those are tied to Blink.

Instead, Rebel has overridden the [`NewTabPageCoordinator`](../blob/-/ios/chrome/browser/ui/ntp/new_tab_page_coordinator.h) interface to prevent the native page from loading, and instead load the [`RemoteNtpView`](../blob/-/rebel/ios/chrome/browser/ui/ntp/remote_ntp_view.h). The `RemoteNtpView` is a wrapper around a `WebView` to load the RemoteNTP URL.

The `window.rebel` JavaScript API is injected by the [`RemoteNtpApiProvider`](../blob/-/rebel/ios/chrome/browser/ui/ntp/remote_ntp_api_provider.h). The API provider owns a concrete [`WKScriptMessageHandler`](https://developer.apple.com/documentation/webkit/wkscriptmessagehandler), which is the standard way of receiving JavaScript messages from a `WebView`. This concrete implementation is the [`RemoteNtpViewScriptMessageHandler`](../blob/-/rebel/ios/chrome/browser/ui/ntp/remote_ntp_view_script_message_handler.h).

When the message handler receives a JavaScript message, the `RemoteNtpApiProvider` typically forwards the request to an [iOS-specific implementation of the `RemoteNtpService`](../blob/-/rebel/ios/chrome/browser/ntp/remote_ntp_service_ios.h).

## Offline NTP

If the RemoteNTP fails to load for any reason, an offline copy of the NTP is rendered instead. The offline copy of the NTP is created during `gclient sync`. A hook has been added to `DEPS` to sync the RemoteNTP repository and build the application. This process also generates a `.grd` resource file to define the HTML/CSS/JS resources of the NTP, and a C++ header file to define the same resources for use within C++.

On desktop and Android, the browser listens for failed loads via the [`RemoteNtpNavigationThrottle`](../blob/-/rebel/chrome/browser/ui/ntp/remote_ntp_navigation_throttle.h), which is created by Rebel's `RebelContentBrowserClient`. Upon failure to load, the navigation is redirected to chrome://remote-ntp-offline. Navigations to this host are handled by the [`RemoteNtpSource`](../blob/-/rebel/chrome/browser/ntp/remote_ntp_source.h) object, set up by the `RemoteNtpService`. It uses the generated C++ header to map resource requests under chrome://remote-ntp-offline to the built-in sources created during `gclient sync`.

On iOS, when the `RemoteNtpView` fails to load, WebKit uses the [`WKNavigationDelegate`](https://developer.apple.com/documentation/webkit/wknavigationdelegate) interface to inform the `RemoteNtpView` of the failure. At this point, the current `RemoteNtpView` is destroyed and is replaced with a new `RemoteNtpView` that instead loads chrome://remote-ntp-offline. Similar to `RemoteNtpSource`, there is a [`RemoteNtpSchemeHandler`](../blob/-/rebel/ios/chrome/browser/ui/ntp/remote_ntp_scheme_handler.h) on iOS to service resource requests owned by the `RemoteNtpView`.
