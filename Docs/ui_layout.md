# UI Layout Analysis: Clockinator Screen

## Control Mapping Table

| PowerApps Control | Purpose | SwiftUI Equivalent |
| :--- | :--- | :--- |
| **Functions** (groupContainer) | Invisible logic container for timers and audio playback. | `@Observable` ViewModel or State management classes. |
| **ClockIn / ClockOut** (barcodeReader) | Primary input for scanning employee QR codes. | `DataScannerViewController` (VisionKit) or `AVCaptureDevice`. |
| **TimeUpdate** (timer) | Drives the real-time clock display by updating every 1000ms. | `Timer.publish(every: 1, ...)` with `onReceive`. |
| **SuccessTimer** (timer) | Resets the UI and variables 4 seconds after a successful scan. | `DispatchQueue.main.asyncAfter(deadline: .now() + 4)`. |
| **TerminatorVoice** (audioPlayback) | Plays specific audio clips based on scan results (e.g., "late", "early"). | `AVAudioPlayer` managed by the ViewModel. |
| **ConfirmationDialog** (groupContainer) | Overlay for user to confirm their name/action before saving. | A custom `.overlay` or `.fullScreenCover` view. |
| **CorrectButton** (button) | Executes the Patch to save the clock-in/out record to Dataverse. | `Button(action:)` triggering an async API request. |
| **ErrorDialog** (groupContainer) | Bottom-docked banner appearing if a scanning error occurs. | A conditional view with `.transition(.move(edge: .bottom))`. |
| **AtTime / ClockinatorTime** (label) | Displays the current live date and time for the kiosk. | `Text(date, style: .date)` and `Text(date, style: .time)`. |

---

## Technical Requirements: Landscape Kiosk Mode

To successfully replicate the "Clockinator" kiosk experience in a SwiftUI application, the following behaviors must be implemented:

### 1. Fixed Orientation & UI Scaling
* **Orientation:** The app must be locked to Landscape orientation.
* **Dynamic Layout:** The UI must dynamically shift focus based on the time of day:
    * The **"Clock In"** scan area should be larger/prominent before 11:00 AM.
    * The **"Clock Out"** area takes precedence in the afternoon.

### 2. Kiosk State Persistence
* **Success State:** The app must utilize a "Success State" that prevents further scans for 4 seconds while showing a "Thank You" message.
* **Automatic Reset:** Logic must clear all temporary employee variables (`clockUser`, `clockEmployee`, `clockFile`) after the success duration or if the user selects "Wrong" on the confirmation dialog.

### 3. Real-Time Validation Logic
* **Data Lookup:** The system must immediately perform a lookup against the Users and Employees data upon scanning a QR code.
* **Grace Period Calculations:** It must calculate "Early" or "Late" status by comparing the current time (`trueNow`) against the user's ESY Start/End Time with a **7.5-minute grace period**.

### 4. Hardware Interaction
* **Continuous Scanning:** The scanner must remain active (Auto-Start).
* **Auditory Feedback:** Immediate audio cues must be provided via `AVAudioPlayer` based on the `scanResult` variable.
* **Always-On Display:** The screen should remain "Always On" (disabling the idle timer) to function as a permanent wall-mounted kiosk.