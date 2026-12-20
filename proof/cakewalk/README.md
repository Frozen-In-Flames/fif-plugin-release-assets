# Frozen In Flames VST3 - Cakewalk Sonar proof

Date: 2026-12-20
VM: Azure ue5-proof (Windows 11 Pro, West US 3), Standard_D4s_v4
DAW: Cakewalk Sonar 32.12.0.047 (2026.12 Build 047, 64-bit), Free Tier, BandLab sign-in @arieshilton
Plugin: Frozen In Flames v1.0.0 VST3 (Fx|Distortion), FrozenInFlames-VST3-Windows-x64-v1.0.0.zip
Plugin zip SHA-256: 5F1B940698E05C56F6CCBBEE0448B9D74BD1EBED8634CFE45FD071433BDB3DE1
Installed to: C:\Program Files\Common Files\VST3\Frozen In Flames.vst3

## Test
- Sonar VST Scan complete: 2122 plug-ins found, 1070 new, 0 errors. Frozen In Flames listed under Audio FX > Distortion (VST3, 64-bit, In: 2 Out: 2).
- Imported source-riff.wav (8.0 s generated riff) to Audio track, inserted Frozen In Flames in track FX bin, plugin UI opened (ICE/FIRE controls).
- Played through Remote Audio; meters active. OBS recorded display + desktop audio; trimmed proof video contains live playback audio.
- Exported bounce-frozen-in-flames.wav from Sonar: 8.00 s, 44100 Hz stereo float32, mean -12.2 dB, max -4.5 dB (ffmpeg volumedetect).
- Video frozen-in-flames-cakewalk-proof.mp4: 17 s trimmed OBS capture, audio mean -15.5 dB, max -4.3 dB.

## Files
- frozen-in-flames-cakewalk-proof.mp4 - video proof, plugin in use with audio
- bounce-frozen-in-flames.wav - Sonar bounce through plugin
- source-riff.wav - dry source
- 01-plugin-ui.png, 02-sonar-after-bounce.png - screenshots
- waveform-source.png, waveform-bounce.png
