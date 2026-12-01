---
layout: myteamlive
permalink: /myteamlive/remote-camera
title: "More Tab / Remote Camera"
section_logo: /images/MyTeamLive.png
section_name: MyTeamLive
section_url: /myteamlive/overview
---

Use Remote Cameras to stream from a different camera angle. The Broadcaster can switch between its own camera or one of the secondary video feeds (**Important**: audio stays with the broadcaster microphone). Secondary devices can be:

- **Another iPhone with MyTeamLive (no subscription required):** uses the Remote Camera screen in the More tab to connect over WiFi or Local network.
- **Any RTMP-capable device**, such as a GoPro camera or other hardware encoder. Connect over WiFi (only) using the RTMP URL from the Camera Connection list on the Broadcaster.

---

## Broadcaster Setup

Configure Remote Cameras in the **Remote Devices** step (step 5) of the Go Live flow.

1. Enable the **Remote Cameras** toggle.
2. Choose a network: **WiFi** for range across the venue; **Local** (Bluetooth/peer) when on cellular or WiFi is unreliable.
3. Under **Camera Connections**, tap **Add Camera** to configure each camera connection with a name. If Remote Cameras is enabled with no connections added, a warning reminds you to add one before continuing. Each connection has a switch: turn off one you aren't using today (say, a spare GoPro) and it won't show as an empty camera during the broadcast. It keeps its name and URL for next time.
4. Copy or share the camera RTMP URL using the copy or share icon for that camera.
5. Use the camera connection's RTMP URL with the remote camera device so they can connect. (If the remote camera starts streaming while still on step 5, you will see a preview.)
6. When the broadcast starts, available remote cameras appear in the camera switcher along the left side of the screen. If the remote camera is streaming, you will see a preview.

---

## Switching Camera Sources During Broadcast

When Remote Cameras are configured, a column of camera thumbnails appears along the left side of the screen.

- The active camera is shown in the Broadcaster Camera View.
- Tap any Remote Camera thumbnail to switch the broadcast to that camera.
- When a Remote Camera is active, the Broadcaster Camera will appear in the list of thumbnails and can be selected to switch the broadcast.
- A disconnected camera is shown with a slash icon; it can't be selected until the remote camera connects.

<p style="text-align:center;">
  <img src="/images/CameraViewPiP.png" alt="Select Livestream Step" style="max-width:100%;height:auto;border-radius:12px;">
</p>

- Tap the PiP icon next to a thumbnail to enlarge that slot to a larger preview (3× size). Tap the PiP icon again to return to the full list of thumbnails.

---

## Remote Camera Setup with MyTeamLive on another iPhone (no subscription required)

<p style="text-align:center;">
  <img src="/images/RemoteCameraSetup.png" alt="Remote Camera setup" style="max-width:100%;height:auto;border-radius:12px;">
</p>

1. Open the **More** tab and choose **Remote Camera**.
2. Set **FPS** and **Quality** to what you want to send. This will default to the Broadcaster settings.

    Turn on **HEVC** for a sharper picture from this camera at the same bitrate. It needs a Broadcaster running this version of MyTeamLive or later; with an older Broadcaster the switch is unavailable and the camera sends H.264.

    An orientation indicator shows whether the device is in Landscape (recommended) or Portrait.
3. Choose the same network type (WiFi or Local) as the broadcaster.
4. Tap **Browse** to find the broadcaster on the network.
5. Select the broadcaster from the list.

    Optionally, tap **Test Connection** to check that the connection to the Broadcaster is fast enough. It shows the upload speed and latency, and whether they are good for your **FPS** and **Quality**, or suggests lower settings to try. If other cameras are already sending video, the test measures what is left for this one. With an older Broadcaster the test is unavailable.

6. Select the camera connection to use with this device.
7. Tap **Send video as camera [name]** to open the Remote Camera View.
8. Tap the play icon in the control bar to begin streaming to the Broadcaster. The livestream will show with the connection name on the Broadcaster.

---

## Remote Camera Setup with a RTMP Device

Any device that can stream RTMP, such as a GoPro camera, can be used as a remote camera without needing the MyTeamLive app.

1. On the Broadcaster, enable **Remote Cameras** and add a camera connection.
2. Copy or share the camera connection RTMP URL using the copy or share icon.
3. Enter that RTMP URL into the RTMP settings on your device (e.g. GoPro Quik livestream settings).
4. Start streaming on the device. The livestream will show with the connection name on the Broadcaster.


---

## MyTeamLive Remote Camera Live View

MyTeamLive when used as a Remote Camera shows a full-screen live view with its own control bar and zoom controls.

<p style="text-align:center;">
  <img src="/images/RemoteCamera.png" alt="Select Livestream Step" style="max-width:100%;height:auto;border-radius:12px;">
</p>

- Use the control bar to start, pause, and stop sending video.
- Zoom and focus work the same as on the primary device.
- Tap the info icon to see stream diagnostics (bitrate, codec, target bitrate, network, RTMP URL, connection state).
- If the connection to the broadcaster is lost, a dialog lets you reconnect and continue, or close the camera.

---

## Tips

- Keep both devices on the same WiFi network for best results. Use Local-only mode when WiFi is unavailable or unreliable.
- Add camera connections on the Broadcaster before secondary devices try to connect.
- The RTMP URL shown under Camera Connections can be copied or shared directly to the secondary device.
- RTMP devices like GoPro cameras connect over WiFi; they cannot use the Local-only mode.
- You do not need a subscription to use MyTeamLive as a remote camera.

### Easy setup for GoPro (or similar)

Using an iPhone with MyTeamLive (no subscription required) to configure the GoPro or similar:

1. Start the MyTeamLive remote camera
2. Browse for the broadcaster
3. Select the camera connection
4. Copy the RTMP URL
5. Open the GoPro Quik app
6. Configure the GoPro livestream by pasting the copied RTMP URL

Use a device without MyTeamLive to configure the GoPro or similar:

1. Copy the RTMP URL in the Broadcaster Remote Devices setup screen (step 5).
2. Share the RTMP URL (via messages or email or similar) to the configuring device.
3. Open the GoPro Quik app
4. Configure the GoPro livestream by pasting the shared RTMP URL

