# App Logic Analysis: Clockinator

This document outlines the global configuration and startup logic for the Clockinator application as defined in `App.fx.yaml`.

## Global Variables
Based on the `App.fx.yaml` definition, there are no global variables initialized at the application level via `Set()` or `UpdateContext()` within the App object.

### Swift State Management Equivalents
To mirror the global availability of app-wide settings in SwiftUI, the following structures are recommended:

* **AppState Observable:** Use a `@Observable` class (or `ObservableObject`) to hold the `Theme` and `BackEnabled` states to ensure they are accessible across all Views.
* **EnvironmentObject:** Inject the global state into the SwiftUI environment so that child views (like the Clocking Screen) can react to theme changes or navigation permissions.
* **AppStorage:** For the `BackEnabled` property, use `@AppStorage` if this setting needs to persist across app launches.

## Startup Logic
The `OnStart` property is not explicitly defined in the provided `App.fx.yaml` snippet. The application initializes with default host control behaviors and a standard theme.

### Power Fx Logic
The following properties are configured at the root of the application:

```powerapps
App As appinfo:
    BackEnabled: =true
    Theme: =PowerAppsTheme

    Host As hostControl.DefaultHostControlVariant:
        OnCancel: =false
        OnEdit: =false
        OnNew: =false
        OnSave: =false
        OnView: =false