---
title: First Run
description: "Go from opening the WebUI to running your first automated task: create instances, pair emulators, and verify results."
updated: 2026-12-04
---

# First Run

Use this guide when the core runs on a computer and controls an emulator. If the core runs inside the phone, follow [Android first run](/en/android/user/first-run). Apply the [in-game requirements](/en/guide/requirements), sign in manually and stop at the game home screen.

## <DocIcon name="monitor" /> 1. Open WebUI

Open WebUI from the Launcher, or for a source install open `http://127.0.0.1:25548` on the same computer. Confirm that the backend opens locally before testing a second device. A direct loopback connection that passes the local-client check does not require a password. LAN and tunnel connections do not get that exemption.

## <DocIcon name="circle-plus" /> 2. Create an Instance

Open **Config manager**. Click **Overview** on the instance card if it already exists; otherwise click **New config**. A fresh config can take an emulator serial, game package and in-game server during setup. A copy or import can keep the source device settings: verify its serial before starting.

## <DocIcon name="smartphone" /> 3. Connect Emulator

1. Run `adb devices` using the emulator's ADB. Try `auto` for a single emulator; for multiple emulators use the actual serial in the first column, not a port copied from an example.
2. If the device is missing, check the emulator's ADB setting. Reconnect if it is `offline`, or accept the device prompt if it is `unauthorized`. A `device` state proves ADB connectivity only.
3. Automatic game package detection is fine with one installed client. With multiple clients, choose the correct package explicitly. The in-game server is a separate setting for maintenance detection.
4. Start with automatic screenshot selection. Once the first task runs, open **Overview → Run monitor → Screenshot**. An idle instance can retain the last frame, so look for a fresh one. To compare capture and input backends, use the benchmark under **Tools**; it tests clicks, so stop other tasks that control the game first.

## <DocIcon name="zap" /> 4. Run Your First Task

1. Pick one task with a result you can verify, such as **Commission**. Read its filters and dispatch settings, check the available ships and resource limits, then check the task plan: the template may have enabled other tasks. Leave only the test task enabled; keep campaign and Operation Siren off.
2. Enable the task. If its next run time is in the future, click the ▶ **Run now** action next to that field. This makes the task due on the next scheduler pass; it neither interrupts the active task nor starts a stopped scheduler.
3. In **Overview**, click **Start scheduler**. Check for new logs and a fresh screenshot, review errors and check whether the next run time advanced. Verify the in-game result (for example, a commission was claimed or dispatched). A skip when no commission qualifies is not a successful dispatch. Stop the scheduler once done if you are not ready to leave it running.
4. **No new logs:** check the scheduler, the enable switch and the due time. **Logs but no new frame:** check ADB and the serial, then try a different capture backend. **Fresh frame but wrong clicks or recognition:** verify 1280×720 and the [in-game settings](/en/guide/requirements), then follow [core troubleshooting](/en/troubleshooting/azurpilot). Change one setting at a time.

## <DocIcon name="settings" /> 5. Deployment Settings

Source deployments read the `Deploy.Webui` section in `config/deploy.yaml`. Restart the backend after changing it. For local-only use, set `WebuiHost` to `127.0.0.1`; the default `0.0.0.0` listens on all interfaces. The default `WebuiPort` is 25548. If you need LAN access, set `Password`. On an all-interface bind with no password, a non-demo backend generates one and writes `password.txt` in its working directory. Do not publish the file, the deployment config, or the backend port on the internet.

## <DocIcon name="rocket" /> 6. What's Next

- <DocIcon name="map" /> Optimize execution schedules: [Scheduler & Task Orchestration](/en/azurpilot/user/scheduler)
- <DocIcon name="map" /> Configure parallel instances: [Multi-Instance & Config Management](/en/azurpilot/user/multi-instance)
- <DocIcon name="map" /> Monitor via smartphone: [Remote Access & Device Pairing](/en/azurpilot/user/remote-access)
- <DocIcon name="wrench" /> Resolve failures: [Troubleshooting Core Program](/en/troubleshooting/azurpilot)
