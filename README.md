# LensRelay · Camera-to-voice AI for Ray-Ban Meta glasses

![LensRelay concept showing camera glasses on a study desk](assets/lensrelay.jpg)

*Product concepts illustrated with AI. The engineering results below come from the iOS project and its saved XCTest run.*

**Alperen Sümeroğlu** · iOS engineering · November 2026
Swift · SwiftUI · Meta Wearables Device Access Toolkit · AVFoundation · Swift concurrency · XCTest

A wearer photographs a practice sheet, notices a reflection, and takes a clearer photo. The first AI request is already in flight. **Which response should the glasses read aloud?** And what happens if Bluetooth disconnects just before playback?

I built LensRelay, a photo-based study workflow for Ray-Ban Meta glasses. I designed the session logic that keeps the latest capture in focus, distinguishes a slow transfer from a stalled one, and checks the audio destination before speaking.

| Engineering evidence | Scope |
| --- | --- |
| **60 tests passed** | [Recorded XCTest results](TESTS.md) for the photo workflow on iOS |
| **1,200 simulated arrivals** | One virtual hour of rapid photo replacement with one pending image retained |
| **46 commits** | My branch contributions across 10 changed files relative to the upstream base |
| **3 reconnect attempts** | Delays of 2, 5 and 15 seconds for transient failures |

## A session from the wearer's perspective

1. **Connect.** The app prepares the camera when the glasses reconnect and photo mode is eligible. It leaves an active voice session alone.
2. **Capture.** The wearer uses the glasses button. The app tracks incoming bytes, checks that the image decodes, and distinguishes photo receipt from a completed network upload.
3. **Review.** The system requests structured answers for the photographed practice material. It keeps the original question numbers and reads a selected option together with its printed text. The wearer can replay the result.
4. **Retake or stop.** A new capture supersedes the previous request. Stopping cancels pending work and disables automatic recovery.

For example, if a printed choice reads **B · 12.5 V**, reading only “B” makes the wearer look back at the page. The formatter pairs a distinct spoken label with the value and unit. When the option text is missing, it reports that gap instead of inventing a value.

![LensRelay study session concept](assets/lensrelay-study.jpg)

## How the system fits together

```mermaid
flowchart TD
    A[Glasses camera] --> B[Transfer watchdog]
    B --> C{Image decodes?}
    C -->|No| D[Report capture error]
    C -->|Yes| E[Keep newest capture]
    E --> F[Remote vision request]
    F --> G{Still the active request?}
    G -->|No| H[Discard stale result]
    G -->|Yes| I[Parse and format numbered responses]
    I --> J{Approved glasses output?}
    J -->|Yes| K[Speak through glasses]
    J -->|No| L[Hold playback]
```

The iOS companion manages the camera session, image validation, cancellation, and speech. The photo workflow sends the image to a remote ChatGPT service for analysis. It requires connectivity and should only be used with material the wearer has permission to share.

## Three decisions that shaped the design

### 1. Measure progress instead of counting seconds alone

An earlier 30-second cutoff could discard a photo while Bluetooth was still transferring it. I replaced that cutoff with two clocks. Only an increase in received bytes resets the inactivity timer.

| Transfer behavior | Decision |
| --- | --- |
| Bytes are still arriving after 30 seconds | Continue receiving |
| The byte count stays unchanged for 45 seconds | End the stalled transfer |
| The transfer reaches 180 seconds, even with progress | End the transfer at the absolute limit |

I also separated upload completion from inference completion. A URLSession delegate checks that the expected body length is known and fully sent. A lock prevents duplicate completion notices. The model response remains a separate event.

### 2. Give the latest capture priority

A retake usually means the wearer wants to replace the previous image. I cancel superseded work, replace the pending photo, and attach a generation identifier to asynchronous operations. A callback that arrives late checks the identifier before updating the interface or starting playback.

The trade-off is deliberate. This mode suits a single page with retakes. A batch scanner would need an explicit queue that preserves every page.

### 3. Treat audio routing as a user decision

A Bluetooth connection alone cannot identify the intended listener. The app checks the selected output identifier and the hardware channels associated with the speech synthesizer. If the route includes the phone speaker, changes to a different device, or loses its channel information, the app withholds speech. It rechecks the route when playback becomes available again.

![Concept illustration of the audio path](assets/lensrelay-audio.jpg)

## Failure handling

| Condition | Behavior I implemented |
| --- | --- |
| Camera connection drops | Retry after 2, 5, then 15 seconds. Stop when the recovery budget is exhausted. |
| Setup or permission problem | Pause for user intervention and avoid repeated permission prompts. |
| Model request times out | Allow one shorter-response retry. Each attempt has a six-minute ceiling. |
| Request is cancelled or the response is invalid | Stop waiting notices and skip the timeout retry. |
| iOS background time expires | End the finite background task and handle later accessory events separately. iOS controls execution time. |
| Unknown device error | Report the observed failure without guessing a battery or overheating cause. |

## What I verified

The [saved XCTest run](TESTS.md) on 27 November 2026 recorded **60 passed, 0 failed and 0 skipped**. The suite exercises individual policies, asynchronous cancellation, audio configuration, and response formatting.

- **Rapid retakes.** A queue test injected 1,200 synthetic 128 KiB payloads over a simulated hour. It checked that one pending photo remained after every replacement and consumed the newest payload every 25 arrivals. This test generated no camera or network traffic.
- **Route changes.** Tests cover an approved Bluetooth route, unrelated devices, missing channels, and mixed speaker output.
- **Speech and formatting.** Cases cover Turkish pronunciation of mathematical operators, English technical text, original numbering, units, and unreadable options.

Two audio configuration tests passed with runtime warnings in the saved result. I would investigate those warnings before a release. This run does not establish end-to-end latency, model accuracy, battery life, or uninterrupted physical-glasses operation.

## What I would measure next

| Physical-device experiment | Measure |
| --- | --- |
| Repeat captures in good light and glare using a labeled practice set | Correct choice and printed-value matches, plus unreadable cases |
| Retake while an earlier response is pending | Stale responses spoken per retake |
| Disconnect and reconnect during playback | Unexpected speaker output and time to recover |
| Compare Wi-Fi and cellular sessions | Median and p95 time from shutter press to first spoken word, split by transfer and inference |

## Contribution and attribution

[OpenVision](https://github.com/rayl15/OpenVision) provides the iOS app, Meta glasses integration, existing assistant backends, and speech infrastructure. It is distributed under the [MIT license](https://github.com/rayl15/OpenVision/blob/b1e2350d0b37b7ca273f6e3c505dec254bd78370/LICENSE) by the OpenVision contributors.

My work added the photo practice service and SwiftUI view, lifecycle integration, upload progress reporting, audio-route checks, and the focused XCTest suite. The branch comparison uses upstream base `b1e2350` and local revision `d35ae13`.

| Local revision | Engineering change |
| --- | --- |
| `fc60279` | Preserve slow transfers while bytes are advancing |
| `de61543` | Distinguish photo receipt, upload completion, and model response |
| `ae0a31b` | Guard session callbacks and test replacement under sustained input |
| `2bbd3e8` | Check approved hardware channels during speech |
| `ef29b22` | Prepare photo mode on a fresh glasses connection |
| `d35ae13` | Read the printed option text with its spoken label |

This repository contains the engineering report and a sanitized test index. App source, credentials, device identifiers, and captured photos are excluded.
