---
layout: myteamlive
permalink: /myteamlive/instant-replay
title: "Instant Replay"
section_logo: /images/MyTeamLive.png
section_name: MyTeamLive
section_url: /myteamlive/overview
---

Instant Replay lets you mark a clip of the last few seconds of action and play it back over the live broadcast, without interrupting the stream. The live feed keeps recording underneath, so you can return to it the moment playback ends.

<p style="text-align:center;">
  <img src="/images/Replays.png" alt="Replay Bar" style="max-width:100%;height:auto;border-radius:12px;">
</p>

## Basics
1. Turn on **Replay Enabled** in the Go Live Controls step or the [Control Options Panel](control-options-panel). The option is on by default.
2. In the Replay Bar, tap the numeric icon to mark a replay of the buffered action.
3. Tap the play icon, badged with your saved count,
  to open the replay list.
  
    <p style="text-align:center;">
      <img src="/images/ReplayList.png" alt="Replay List" style="max-width:100%;height:auto;border-radius:12px;">
    </p>
4. Tap **1x** to play a replay at normal speed or **0.5x** to play it at half speed. Swipe to delete. With remote cameras connected, a replay has a line for each camera angle, each with its own **1x** and **0.5x**; see [Camera Angles](#camera-angles) below.
5. While a replay runs, the play icon becomes a red **Stop** icon. Tap it to end the replay early and return to the camera that was on air.

Each replay in the list shows when it was marked, the game clock and period, the event tag if there is one, and the clip length.

The mark and play buttons stay disabled until at least a few seconds of action are buffered.

## Basic vs. Advanced Mode
- **Basic:** one mark icon captures everything currently buffered, up to the **Basic Replay Length** you've set (10s/15s/20s/25s/30s).
- **Advanced:** a row of duration icons (10s/15s/20s/25s/30s) lets you mark exactly that many seconds. Each icon only enables once there's enough new footage buffered past the option before it, and the buffer always keeps a full 30 seconds of action available in this mode.

## Settings

Find these in the Go Live Controls step or the [Control Options Panel](control-options-panel)'s Replay section:

- **Replay Enabled:** turns the whole feature on or off.
- **Replay Mode:** Basic or Advanced. Basic has a single capture length; Advanced gives you multiple lengths.
- **Basic Replay Length:** how much the mark button captures in Basic mode. Can be changed mid-broadcast: increasing it takes effect immediately, decreasing it does not shrink what's already buffered.
- **Require Clock Running:** replay only buffers while the game clock is running (clock must be enabled). Turn it off to have replay always buffer regardless of the clock. Use caution, and avoid replays of after-the-whistle action.
- **Replay Intro:** how long a full-screen card with both team logos and the word **REPLAY** shows before the replay starts: Off, 1s, 2s (the default), or 3s. The card is in the stream and the recording; the scorebug stays on top of it. The **LIVE** pill after the replay shows for the same time.

## While a Replay Plays
- With **Replay Intro** on, the replay intro card shows first, then the replay starts. The live camera's sound keeps playing under the card.
- A red **REPLAY** badge appears top-center, aligned with the scorebug.
- The live sign switches to **REPLAY**.
- The scorebug, clock, and other overlays keep updating normally over the replay.
- When a replay plays to the end, the replay card shows again for a second before the broadcast returns to the camera. Switching away early cuts straight to the camera.
- To stop a replay early, tap **Stop** in the Replay Bar to return to the camera that was on air, or open the **Camera List** and tap a camera to switch straight to it.
- When the replay ends, or you switch away from it early, a white **LIVE** pill shows as the broadcast returns to the camera, for as long as the **Replay Intro** setting (2s by default). It is off when **Replay Intro** is Off.
- Marking and playing another replay is disabled from the intro card until the replay finishes.

## Camera Angles
When remote cameras are connected, a replay also keeps each remote camera that was not on air when you marked it.

- In the replay list, a replay with camera angles shows a line for **On Air** (what the audience saw), one for each camera, and one for **All**.
- Each line has its own **1x** and **0.5x** buttons and its own length.
- **All** plays On Air, then each camera in turn, with no replay card in between.
- The local camera is only kept when it is on air.
- Camera angles use extra memory. When saved replays use too much, the oldest replays lose their camera angles first; their On Air replay stays.

## Tips
- Tapping an [Events Panel](events-panel) graphic, adding a goal, or adding a penalty within 30 seconds of a mark, either before or after, tags that replay with the event.
- The replay list is limited to the last 10 replays; marking an 11th removes the oldest. The replays are not saved after the broadcast is finished.
- If the device gets too hot, replay buffering pauses automatically until it cools down. Watch for the thermal warning icon in the Control Bar.
- Switching to another app while live clears the replay buffer; the mark buttons enable again once enough new action is buffered.
