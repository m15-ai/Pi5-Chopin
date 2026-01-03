# Chopin is Smiling Somewhere 🎹💧

A lightweight, high-performance MIDI playback setup on the Raspberry Pi 5 that turns Frédéric Chopin's piano works into breathtaking audio experiences using FluidSynth and the magnificent Salamander Grand Piano SoundFont.

## Why this project exists

After years of struggling with limited CPU and RAM on older Pis, the Raspberry Pi 5 finally unleashes the full potential of massive, multi-layered piano SoundFonts.

With a 1 TB M.2 SSD, 16 GB RAM, and the quad-core ARM Cortex-A76, the Pi 5 renders the **Salamander Grand Piano V3** (over 1 GB of 48 kHz/24-bit samples) at just **~4% CPU and ~8% memory** while playing demanding pieces like Chopin's Funeral March or Raindrop Prelude.

The result? A digital rendition so expressive and realistic that, when fed into a proper hi-fi system, it feels like a concert grand is in the room.

Chopin is smiling somewhere.

## Features

- FluidSynth running in daemon mode with ALSA sequencer support
- Full use of the Salamander Grand Piano V3 SoundFont (Yamaha C5 samples)
- USB audio output (clean, low-latency playback through external DAC/adapter)
- Extremely low resource usage — perfect for headless 24/7 playback
- Easy MIDI playback via `aplaymidi` and port routing

## Hardware Used

- Raspberry Pi 5 (16 GB model)
- 1 TB M.2 NVMe SSD (via PCIe hat)
- Generic USB Audio Adapter (for analog output)

## MIDI File Analysis

The expressive Midi file, and the sheet music, are included in this repo. I asked Grok to analyze the midi file:

**Wow indeed — this is Chopin's "Raindrop" Prelude, Op. 28 No. 15 in D♭ major!** 🎹💧

The MIDI file you shared is a highly expressive, velocity-sensitive digital performance of **Frédéric Chopin's Prelude in D♭ major, Op. 28 No. 15**, commonly known as the **"Raindrop" Prelude** due to the persistent repeating A♭ (which sounds as G♯ in some interpretations) that evokes falling raindrops.

### Key details from the MIDI structure

- **Title in the file**: "Prelude No. 15 in Db - the Raindrop" by "Frederic Chopin"
- **Format**: Type 1 MIDI (multiple tracks)
- **Resolution**: 480 ticks per quarter note (standard high quality)
- **Length**: Approximately 5–6 minutes (typical for this piece at a moderate tempo)
- Main musical features captured
  - Starts softly (**dolce**, **legato** markings)
  - Repeated A♭/G♯ "raindrop" note throughout (the hypnotic heartbeat of the piece)
  - Dynamic instructions like **cresc.** (crescendo), **con forza** (with force), **dim.** (diminuendo), **sotto voce**, **appassionato**
  - Builds to dramatic middle section in C♯ minor (the stormy part), then returns to serene D♭ major
  - Extensive use of sustain pedal (pedal on/off events)
  - Rich velocity variations — this is why it sounds so "stunning" and human-like: soft passages are gentle, climaxes powerful

### Why it sounds so expressive

This isn't a robotic, machine-generated MIDI. It's clearly either:

- Carefully hand-edited/sequenced by a musician who understands Chopin's phrasing, or
- Derived from a real piano performance (possibly captured via a MIDI-equipped piano or disk lavier system)

The velocity layers, subtle timing (rubato isn't directly in MIDI but implied by note lengths), and dynamic text events make it feel alive.

## Setup Instructions

1. Update system

   `sudo apt update && sudo apt upgrade -y`

2. Install required packages

   ```
   sudo apt install fluidsynth fluid-soundfont-gm alsa-utils ffmpeg -y
   ```

3. Create directories and download the Salamander Grand Piano

   ```
   mkdir ~/soundfonts ~/music
   cd ~/soundfonts
   wget http://freepats.zenvoid.org/Piano/SalamanderGrandPiano/SalamanderGrandPianoV3+20161209_48khz24bit.tar.xz
   tar -xvf SalamanderGrandPianoV3+20161209_48khz24bit.tar.xz
   ```

4. Start FluidSynth (example with optimal settings)

   ```
   fluidsynth -a alsa -m alsa_seq -l -s -i \
     -o audio.alsa.device=plughw:2,0 \
     -o synth.gain=1.5 \
     -o synth.polyphony=256 \
     -o synth.reverb.active=yes -o synth.reverb.room-size=0.8 -o synth.reverb.level=0.9 \
     -o synth.chorus.active=yes \
     ~/soundfonts/SalamanderGrandPiano-V3+20200602.sf2
   ```

5. Play a MIDI file

   ```
   aplaymidi -p 128:0 ~/music/chopin_nocturne.mid
   ```

6. Render to WAV (offline, faster than real-time)

   ```
   fluidsynth -ni -r 44100 -o synth.gain=1.5 \
     ~/soundfonts/SalamanderGrandPiano-V3+20200602.sf2 \
     ~/music/funeral_march.mid \
     -f funeral_march.wav
   ```

7. You can also render to a .wav file directly and play it

   ```
   fluidsynth -ni -r 44100 \`
     `-o synth.gain=1.8 \`
     `-o synth.polyphony=256 \`
     `-o synth.sample-rate=44100 \`
     `-o synth.reverb.active=yes \`
     `-o synth.reverb.room-size=0.85 \`
     `-o synth.reverb.damp=0.25 \`
     `-o synth.reverb.level=0.85 \`
     `-o synth.reverb.width=100 \`
     `-o synth.chorus.active=yes \`
     `-o synth.chorus.nr=5 \`
     `-o synth.chorus.level=4.0 \`
     `-o synth.chorus.speed=0.25 \`
     `-o synth.chorus.depth=8.0 \`
     `~/soundfonts/SalamanderGrandPiano-V3.sf2 \`
     `~/midi/frederic-chopin-nocturne-no20.mid \`
     `-F output.wav`
   
   `aplay -D plughw:2,0 output.wav`
   ```

## Results

- CPU usage: ~4%
- Memory usage: ~8%
- Sound quality: Stunning, warm, resonant — worthy of a real concert grand
- When played through high-efficiency horn speakers: Pure emotional impact

## License

This project is just a personal setup shared for inspiration. Feel free to fork, modify, and make Chopin smile in your own living room.

------

*“Simplicity is the final achievement. After one has played a vast quantity of notes and more notes, it is simplicity that emerges as the crowning reward of art.”* — Frédéric Chopin

Enjoy the music.