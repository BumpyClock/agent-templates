# Task: Scene Lifecycle Migration

## Overview

UIKit apps must adopt scene-based lifecycle (`UISceneDelegate`) to function correctly on modern iOS. The system dispatches foreground/background transitions per-scene, not per-app — apps that only implement `UIApplicationDelegate` lifecycle methods miss these events in multi-window scenarios.

**As of iOS 27, scene lifecycle is required.** Apps built against the iOS 27 SDK that haven't adopted it crash at launch.

The app delegate keeps process-wide setup. Each scene owns its window and receives the lifecycle events for its UI.

**Cross-reference:** Resolves `UIWindow(frame: UIScreen.main.bounds)` TODOs from [uiscreen-task.md](uiscreen-task.md). After migration, use `UIWindow(windowScene:)` instead.

**Reference:** [Transitioning to the UIKit scene-based life cycle](https://developer.apple.com/documentation/UIKit/transitioning-to-the-uikit-scene-based-life-cycle)

---

## Detection

A complete migration connects the app's scene manifest to a working delegate through static or dynamic configuration.
The app opens the expected window and handles foreground and background transitions once per scene.
An existing delegate class alone does not establish this. A dynamic configuration can work without a static `UISceneConfigurations` list.
Preserve working pieces and address only missing behavior. Ask if the intended lifecycle is unclear.

| What to search | Pattern |
|----------------|---------|
| Scene manifest | `UIApplicationSceneManifest` in Info.plist |
| Dynamic config | `configurationForConnecting` in AppDelegate |
| Scene delegate | `UIWindowSceneDelegate` conformance |
| Lifecycle in AppDelegate | `applicationDidBecomeActive`, `applicationWillResignActive`, `applicationDidEnterBackground`, `applicationWillEnterForeground` |

---

## Scope

The app target must compile its scene delegate. Include project membership changes if needed.
Keep single-window apps single-window. Do not add external display support.
Flag unresolved URL, user activity, or notification handling rather than silently changing those flows.

Window creation with `UIWindow(frame: UIScreen.main.bounds)` is part of this migration.
Leave unrelated `UIScreen.mainScreen` uses, such as display scale calculations, unchanged.
If no migration applies, explain why rather than making unrelated edits.

---

## Scene configuration

The scene manifest in `Info.plist` activates the scene lifecycle. Without it, the system ignores `SceneDelegate`.

Use the project's existing scene-configuration pattern. For a new configuration, prefer the static form unless dynamic selection is needed; ask when that choice changes requested behavior.

### Static configuration in Info.plist

Add `UIApplicationSceneManifest` to the app's Info.plist:

```xml
<key>UIApplicationSceneManifest</key>
<dict>
    <key>UIApplicationSupportsMultipleScenes</key>
    <false/>
    <key>UISceneConfigurations</key>
    <dict>
        <key>UIWindowSceneSessionRoleApplication</key>
        <array>
            <dict>
                <key>UISceneConfigurationName</key>
                <string>Default Configuration</string>
                <key>UISceneDelegateClassName</key>
                <string>$(PRODUCT_MODULE_NAME).SceneDelegate</string>
                <!-- Include UISceneStoryboardFile only for storyboard-based apps -->
                <key>UISceneStoryboardFile</key>
                <string>Main</string>
            </dict>
        </array>
    </dict>
</dict>
```

For programmatic root VC setup (no storyboard), omit the `UISceneStoryboardFile` key.

### Dynamic configuration in AppDelegate

Info.plist still needs a minimal manifest (without `UISceneConfigurations`):

```xml
<key>UIApplicationSceneManifest</key>
<dict>
    <key>UIApplicationSupportsMultipleScenes</key>
    <false/>
</dict>
```

```swift
// In AppDelegate.swift
func application(_ application: UIApplication, configurationForConnecting connectingSceneSession: UISceneSession, options: UIScene.ConnectionOptions) -> UISceneConfiguration {
    let config = UISceneConfiguration(name: "Default Configuration", sessionRole: connectingSceneSession.role)
    config.delegateClass = SceneDelegate.self
    return config
}
```

For multiple scene roles, check `connectingSceneSession.role` to return the appropriate configuration.

---

## SceneDelegate and window ownership

The selected scene configuration must reference the delegate class.

### Storyboard-based app

System handles window creation. SceneDelegate only needs the `window` property:

```swift
import UIKit

class SceneDelegate: UIResponder, UIWindowSceneDelegate {
    var window: UIWindow?
}
```

### Programmatic root view controller

Move window creation from AppDelegate to scene delegate:

```swift
import UIKit

class SceneDelegate: UIResponder, UIWindowSceneDelegate {
    var window: UIWindow?

    func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {
        guard let windowScene = scene as? UIWindowScene else { return }
        window = UIWindow(windowScene: windowScene)
        window?.rootViewController = ViewController() // Replace with actual root VC
        window?.makeKeyAndVisible()
    }
}
```

`UIWindow(windowScene:)` replaces `UIWindow(frame: UIScreen.main.bounds)` — no frame needed.

---

## Lifecycle ownership

### Lifecycle callbacks

| AppDelegate | SceneDelegate |
|-------------|---------------|
| `applicationDidBecomeActive(_:)` | `sceneDidBecomeActive(_:)` |
| `applicationWillResignActive(_:)` | `sceneWillResignActive(_:)` |
| `applicationDidEnterBackground(_:)` | `sceneDidEnterBackground(_:)` |
| `applicationWillEnterForeground(_:)` | `sceneWillEnterForeground(_:)` |

**Migrate the four methods as a set, not individually.** The four events form a coherent observation cluster — observing some per-app and others per-scene produces mismatched counts on every multi-window state change. If all four bodies copy-paste cleanly to the scene equivalents (no `UIApplication` parameter access, no app-state branching), move all four. If any single method does not, do not migrate any of them in this pass.

Copy the method body unchanged; replace the `UIApplication` parameter with `UIScene`. Remove the moved methods from AppDelegate — if both exist, only the SceneDelegate version is called.

If the body calls helpers defined on AppDelegate, move them to SceneDelegate or to a shared utility. Accessing via `UIApplication.shared.delegate` is least preferred.

### `didFinishLaunchingWithOptions`

This method can mix one-time app setup and per-scene UI setup.
Trace the affected state and callers to determine ownership. Ask when the intended lifecycle cannot be established from the request and source.

**Stays in AppDelegate:** Analytics, database setup, push notifications, SDK initialization, global config.

**Moves to SceneDelegate `scene(_:willConnectTo:options:)`:** UIWindow creation, root VC setup, `makeKeyAndVisible()`, UI appearance config, state restoration. Programmatic window creation uses `UIWindow(windowScene:)`.

### Window access

After migration, `window` belongs on `SceneDelegate`. Remove `var window: UIWindow?` from AppDelegate. Search for and replace references: `appDelegate.window`, `(UIApplication.shared.delegate as? AppDelegate)?.window` → scene-appropriate access (e.g., `view.window`).

---

## API Reference

| API | Minimum iOS |
|-----|-------------|
| `UISceneDelegate` / `UIWindowSceneDelegate` | iOS 13.0+ |
| `UIWindowScene` / `UIWindow(windowScene:)` | iOS 13.0+ |
| `UISceneConfiguration` | iOS 13.0+ |
| `UIApplicationSceneManifest` (Info.plist) | iOS 13.0+ |

| Info.plist Key | Type | Description |
|----------------|------|-------------|
| `UIApplicationSceneManifest` | Dictionary | Root key — activates scene lifecycle |
| `UIApplicationSupportsMultipleScenes` | Boolean | `false` for single-window apps |
| `UISceneConfigurations` | Dictionary | Static scene configurations |
| `UIWindowSceneSessionRoleApplication` | Array | Standard window scene configs |
| `UISceneConfigurationName` | String | Configuration identifier |
| `UISceneDelegateClassName` | String | Scene delegate class name |
| `UISceneStoryboardFile` | String | Main storyboard (omit for programmatic) |

- [Transitioning to the UIKit scene-based life cycle](https://developer.apple.com/documentation/UIKit/transitioning-to-the-uikit-scene-based-life-cycle)
- [Scenes — UIKit App Structure](https://developer.apple.com/documentation/uikit/app_and_environment/scenes)
