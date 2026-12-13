<h1 align="center">Nugen Audio Isl - Stereo True Peak Limiter on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat&labelColor=24292e" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-ea580c?style=flat&labelColor=24292e" alt="Release v1.0"></p>

<p align="center"><i>Nugen Audio Isl - stereo limiter, true peak metering, mastering plugin, latency-free monitoring</i></p>

<p align="center"><img src="./assets/cover.png" alt="Nugen Audio Isl on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">🖱️ Setup and Launch</h2>

<p align="center">
  <a href="https://bkara2005.github.io/nugen-audio-isl/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Nugen Audio Isl

Nugen Audio Isl is a stereo limiter plugin from Nugen Audio for Windows VST, VST3, and AAX hosts. It delivers transparent peak limiting with true peak metering and latency-free monitoring for mastering and post-production work.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU | Any DirectX 11 capable display adapter | Dedicated graphics adapter |
| Storage | 200 MB free space | 500 MB free space |
| Host | VST3 or AAX 64-bit host | Host with AAX DSP or VST3 support |

## Recipes

### Recipe 1: Set a transparent master ceiling

Limit a finished mix to a streaming-safe ceiling without audible pump.

1. Insert Isl on the master bus and open the interface.
2. Set the Output Ceiling to -1.0 dBTP for streaming delivery.
3. Lower the Threshold until gain reduction peaks around 2 dB.
4. Adjust the Release control so the meter recovers smoothly between transients.

**Gotcha:** If the true peak meter still reads above the ceiling, shorten the release rather than pushing the threshold lower.

### Recipe 2: Read true peak levels before export

Confirm inter-sample peaks stay under the delivery spec.

1. Open the True Peak meter section of the Isl interface.
2. Play the loudest section of the program and watch the peak hold value.
3. Compare the hold reading against your delivery target, for example -1 dBTP.
4. Log the reading before bouncing the file from the host.

**Gotcha:** Sample peak meters under-report inter-sample overs, so trust the Isl true peak display, not the host meter.

### Recipe 3: Monitor through the limiter without added latency

Audition the limited signal while tracking or editing.

1. Enable the latency-free monitoring mode in the Isl interface.
2. Route the limiter in-line on the master or monitor bus.
3. Play the session and confirm timing against source tracks.
4. Disable the monitoring mode before offline export.

**Gotcha:** Latency compensation in some hosts double-corrects when monitoring mode is on, so verify alignment with a click track.

### Recipe 4: Save a limiting preset for a delivery format

Reuse one set of limiter settings across a series of tracks.

1. Dial in ceiling, threshold, and release for the target format.
2. Click the preset menu in the plugin header.
3. Choose Save As and name the preset after the delivery spec.
4. Recall the preset on the next track before bouncing.

**Gotcha:** Presets store ceiling values, so recheck the ceiling if the delivery target changes between projects.

### Recipe 5: Automate the ceiling for a final fade

Ride the output ceiling down through an outro without touching the mix.

1. Enable host automation for the Isl Output Ceiling parameter.
2. Write an automation pass starting at -1.0 dBTP.
3. Draw the ceiling down to silence over the fade length.
4. Play back and confirm no gain reduction spikes at the end.

**Gotcha:** Stepped automation curves can audibly zipper the ceiling, so use a smooth ramp in the host.

### Recipe 6: Compare limited and bypassed signal

Judge whether limiting is helping or hurting the master.

1. Set up your limiting settings on the master bus.
2. Use the host's A/B or bypass control on the Isl instance.
3. Level-match the bypassed signal with the output trim if available.
4. Switch back and forth on the loudest passage and listen for pumping.

**Gotcha:** Unmatched loudness makes the limited version sound better by default, so match levels before judging.

## FAQ

### Does Isl report inter-sample peaks, or only sample peaks?

Isl includes true peak metering that reports inter-sample overs, so you can read delivery-safe levels directly from the plugin.

### Can I run Isl on a master bus alongside other limiters?

Yes. Isl is designed for master bus use, but stack limiters in order and keep total gain reduction modest to avoid stacking artifacts.

### Which plugin formats does Isl load in on Windows?

Isl loads as VST, VST3, and AAX in 64-bit Windows hosts, covering common DAWs and post-production tools.

### Why does my host meter disagree with the Isl peak value?

Host meters typically show sample peaks, while Isl shows true peak readings that account for inter-sample overs, so small differences are expected.
​
## Notes

Nugen Audio Isl is a product of Nugen Audio. Windows, VST, VST3, and AAX are trademarks of their respective owners. Feature availability and plugin behavior depend on your host application and installed version.

<!-- m:40ec8b6cde -->
