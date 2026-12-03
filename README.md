# Afterburner-Testing-Dashboard

Afterburner-Testing-Dashboard is a browser-based telemetry dashboard under development. It displays four simulated wall thermocouples and two simulated absolute pressure channels, plots recent readings, flags display limits, and exports recorded samples. The dashboard runs from [`Dashboard/index.html`](Dashboard/index.html) with no build step. Hardware integration and calibration are pending.

## Open the dashboard in VS Code

1. Open the [Afterburner-Testing-Dashboard repository](https://github.com/ryanmsul/MachWorks). Select **Code → Download ZIP** and extract it, or run `git clone https://github.com/ryanmsul/MachWorks.git` from a terminal with Git installed. Clone if you plan to commit and push changes.
2. In VS Code, select **File → Open Folder…** and choose the repository folder that contains `Dashboard`. In the Explorer sidebar, expand **Dashboard** to find **index.html**.
3. Open **Extensions** with **Ctrl+Shift+X**, search for **Live Server**, and install the extension published by **Ritwick Dey** (`ritwickdey.LiveServer`). [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer)
4. Right-click **index.html** in the Explorer sidebar and select **Open with Live Server**. If it opens in another browser, copy the address into Chrome or Edge. Use the loopback URL and port that Live Server opened, typically `http://127.0.0.1:5500/Dashboard/index.html` (equivalent to `http://localhost:5500/Dashboard/index.html` with the default setup).

## Run the simulation

- Click **Start simulation** to generate readings approximately every 200 ms. **Wall thermocouple 1–4** show wall temperatures in kelvin (**K**). **Absolute pressure 1–2** show pressure in kilopascals relative to vacuum (**kPa abs**), even though the cards abbreviate the unit to **kPa**. The simulated profiles are illustrative, and physical sensor locations are unconfirmed.
- Expand **Display alerts and integration status** and enter **Temperature high (K)** or **Pressure high (kPa abs)**. Each threshold applies to all channels of that type. A current reading at or above the threshold is highlighted and listed in the notice area. Clear the field to unset the threshold. These alerts affect the display only.
- Click **Stop simulation** to stop new samples and end any active recording. You can still export the buffered samples. Starting simulation again clears the graph history.

## Record and export samples

1. With simulated readings coming in, click **Start recording**. The counter updates as new samples arrive. Click **Stop recording** to end capture while simulation keeps running.
2. Click **Export CSV** once at least one sample has been recorded. You can export during or after recording. The browser downloads a snapshot of the samples collected so far as `machworks-sim-<UTC timestamp>.csv`. Export again if more samples arrive after that snapshot.
3. Export before starting another recording. If the buffer already contains samples, confirming a new recording replaces them.

The graphs show a rolling **60-second** window. A recording keeps every sample collected from the time you start recording until you stop recording or stop simulation, including samples that have scrolled out of view. The recording lives in page memory and is lost when you refresh or close the page, including when Live Server reloads it after a save. The browser may prompt before leaving. Export the CSV to keep a copy.

CSV columns, in order

```csv
source,received_utc,device_t_ms,wall_tc1_k,wall_tc2_k,wall_tc3_k,wall_tc4_k,p1_kpa_abs,p2_kpa_abs,pump_enabled_simulated,pump_selected_command_pct_simulated,pump_applied_command_pct_simulated
```

`source` is `sim`, `received_utc` is the browser's UTC receipt time, and `device_t_ms` is elapsed milliseconds since the simulation started.

## Simulated fuel-pump controls

The controls are enabled only while simulation runs. Set **Pump command (%)** from 0 to 100, then click **Start simulated pump** to copy the **Selected command** to the **Simulated applied command**. Moving the slider while the simulated pump is enabled updates both values immediately. **Simulated status** shows **Running** for a positive applied command or **Enabled — zero command** at 0%.

**Stop simulated pump** resets both values to 0% and shows **Stopped**. **Stop simulation** also resets and disables the pump controls. The percentage is a browser-only command value with no measured RPM or fuel flow associated with it. **Fuel pressure** and **Fuel flow** both display **Not configured**.

## Planned hardware connection

The planned path is **Sensors → ESP32 → Jetson → dashboard**. The browser already validates, displays, graphs, and records local simulation samples. The **Jetson connection** panel is a placeholder. Entering a **Jetson address** does not initiate a connection, and the status fields during simulation describe simulated state only. Avionics still needs to confirm the Jetson protocol, endpoint, and message format before an adapter can feed live readings into the existing telemetry path.

## Stop Live Server and troubleshoot

To stop the web server, click the active port in the VS Code status bar or press **Ctrl+Shift+P** and run **Live Server: Stop Live Server**. [Live Server commands](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer)

- **Open with Live Server** is missing. Check that the extension is installed and enabled, the repository folder is open, and you are right-clicking **index.html**.
- The browser shows a directory listing or cannot connect. Open **Dashboard/index.html** with Live Server and use the exact URL and port it opens.
- The cards are blank or recording will not start. Click **Start simulation** and wait for readings. If **Export CSV** reports no samples, start recording and wait for the counter to increase.

## Save, commit, and push changes

Save with **Ctrl+S** and verify the browser shows your changes. In a cloned copy with Git installed, open **Source Control** in VS Code, review the diff, and stage the intended files using **+**. Enter a short commit message and click **Commit**. Open the Source Control **…** menu and choose **Push**. For a new branch, choose **Publish Branch** if prompted. Sign in to GitHub if asked and push to a branch you have permission to update.
