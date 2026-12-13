# Awesome FOSS Audio Software

A curated catalog of **free and open-source audio software, libraries, and developer tools** for recording, making music, processing sound, and building audio applications.

Free as in freedom, not necessarily free of charge. This list focuses on software that you can use, study, modify, and redistribute under an open-source license. Proprietary freeware, trial-only products, and source-available software with noncommercial restrictions are out of scope.

## Contents

- [Recording and Music Production](#recording-and-music-production)
- [Synthesizers and Drum Machines](#synthesizers-and-drum-machines)
- [Effects and Plugin Hosts](#effects-and-plugin-hosts)
- [Audio Programming](#audio-programming)
- [Development Frameworks](#development-frameworks)
- [Analysis and Command-Line Tools](#analysis-and-command-line-tools)
- [Playback and Music Libraries](#playback-and-music-libraries)
- [Audio Infrastructure and Plugin Standards](#audio-infrastructure-and-plugin-standards)
- [Libraries and DSP](#libraries-and-dsp)
- [License Notes](#license-notes)
- [Contributing](#contributing)

## Recording and Music Production

Digital audio workstations (DAWs), editors, and sequencers.

- [Ardour](https://github.com/Ardour/ardour) - Multitrack audio and MIDI recording, editing, automation, and mixing. **GPL-2.0 family.** Official ready-to-run builds may require payment; source is freely available.
- [Audacity](https://github.com/audacity/audacity) - Multitrack audio editor and recorder for trimming, cleanup, effects, and export. **GPL-3.0 overall.**
- [LMMS](https://github.com/LMMS/lmms) - Pattern-based music production with a piano roll, beat sequencer, instruments, and mixer. **GPL-2.0 family.**
- [MusE](https://github.com/muse-sequencer/muse) - Linux audio and MIDI sequencer with multitrack recording and editing. **GPL-2.0-or-later.**
- [Qtractor](https://github.com/rncbc/qtractor) - Linux audio and MIDI multitrack sequencer with automation and plugin hosting. **GPL-2.0-or-later.**
- [Rosegarden](https://www.rosegardenmusic.com/) - Linux MIDI sequencer and notation editor with basic digital-audio support. **GPL-2.0-or-later.**

## Synthesizers and Drum Machines

- [air](https://github.com/Planetary-Records/air-synth) - Windows VST3 rack synthesizer with effects, drum sampling, and editable MIDI patterns. **AGPL-3.0.** Early alpha; optional GPT features require a compatible paid subscription.
- [Helm](https://github.com/mtytel/helm) - Polyphonic synthesizer with visual modulation, step sequencing, and effects, available standalone or as a plugin. **GPL-3.0 family.**
- [Hydrogen](https://github.com/hydrogen-music/hydrogen) - Pattern-based drum machine with sample-based instruments and detailed note controls. **GPL-2.0-or-later.**
- [Surge XT](https://github.com/surge-synthesizer/surge) - Hybrid synthesizer with multiple synthesis methods, extensive modulation, and effects. **GPL-3.0 family.** See upstream restrictions before distributing legacy VST2 builds.
- [ZynAddSubFX](https://github.com/zynaddsubfx/zynaddsubfx) - Polyphonic synthesizer combining additive, subtractive, and PAD synthesis. **GPL-2.0-or-later.** Commercial Zyn-Fusion builds are available alongside open-source code.

## Effects and Plugin Hosts

- [Carla](https://github.com/falkTX/Carla) - Audio plugin host with rack and patchbay routing, MIDI automation, and support for multiple plugin formats. **GPL-2.0-or-later.**
- [Dragonfly Reverb](https://github.com/michaelwillis/dragonfly-reverb) - Reverb effects bundle for Linux, macOS, and Windows. **GPL-3.0 family.**
- [Dubli](https://dubli.app/) - Real-time monophonic voice-to-MIDI audio processor for recording melodies from a microphone. **AGPL-3.0.** Alpha builds are available for Apple Silicon macOS and Windows x64, with a browser demo.
- [Guitarix](https://github.com/brummer10/guitarix) - Guitar amplifier and effects processor with cabinet simulation and LV2 modules. **GPL-3.0-or-later overall.**
- [LSP Plugins](https://github.com/lsp-plugins/lsp-plugins) - Studio effects and signal-processing plugins, including dynamics, equalization, and metering. **LGPL-3.0 family.**
- [Rakarrack-plus](https://github.com/Stazed/rakarrack-plus) - Guitar-oriented multi-effects rack and LV2 effects extending Rakarrack and its plugin ports. **GPL-2.0 family.**
- [x42 Meter Collection](https://github.com/x42/meters.lv2) - LV2 loudness, peak, spectrum, and stereo-analysis meters. **GPL-2.0 family.** Commercial binary offerings are available.

## Audio Programming

Languages and environments for synthesis, effects, and algorithmic composition.

- [Faust](https://github.com/grame-cncm/faust) - Functional DSP language and compiler for real-time synthesis, effects, and audio plugins. **Compiler: LGPL-2.1-or-later.** Architecture files and DSP libraries have separate terms relevant to generated applications.
- [Pure Data](https://github.com/pure-data/pure-data) - Visual patching environment for real-time sound synthesis, signal processing, and interactive music. **Primarily BSD-3-Clause.** Some components have separate notices.
- [SuperCollider](https://github.com/supercollider/supercollider) - Programming language, real-time synthesis servers, and IDE for sound processing and algorithmic music. **GPL-3.0 family.**

## Development Frameworks

- [JUCE](https://github.com/juce-framework/JUCE) - C++ framework for audio plugin and application development. Available under a commercial license; GPLv3 available for open‑source projects. **License: commercial / GPL‑3.**

## Analysis and Command-Line Tools

- [FFmpeg](https://www.ffmpeg.org/) - Command-line tools and libraries for conversion, filtering, encoding, decoding, and streaming audio and video. **LGPL-2.1-or-later or GPL, depending on build options.** See [license notes](#license-notes).
- [Sonic Visualiser](https://github.com/sonic-visualiser/sonic-visualiser) - Desktop waveform and spectrogram visualization, annotation, and music-audio analysis, with support for Vamp analysis plugins. **GPL-2.0-or-later.**
- [SoX](https://sourceforge.net/projects/sox/) - Command-line audio conversion, effects, filtering, and signal-generation toolkit. **GPL/LGPL families, depending on component.**

## Playback and Music Libraries

- [beets](https://github.com/beetbox/beets) - Command-line music-library manager for automatic tagging, organization, and plugin-based processing. **MIT.**
- [mpv](https://github.com/mpv-player/mpv) - Scriptable audio and video player with an embeddable playback engine. **GPL-2.0-or-later by default; LGPL-2.1-or-later builds are possible.**
- [MusicBrainz Picard](https://github.com/metabrainz/picard) - Album-oriented audio tagger using MusicBrainz metadata and AcoustID fingerprints. **GPL-2.0-or-later.**
- [Navidrome](https://github.com/navidrome/navidrome) - Self-hosted music-library server with browser playback and Subsonic-compatible client support. **GPL-3.0 family.**
- [VLC](https://code.videolan.org/videolan/vlc/) - Cross-platform multimedia player with audio playback, streaming, and conversion. **Application: GPL-2.0-or-later; libVLC: LGPL family.** Dependencies can affect a particular build's license.

## Audio Infrastructure and Plugin Standards

Servers, routing infrastructure, and interfaces for connecting applications and plugins. An open plugin standard does not mean every plugin using it is open source.

- [CLAP](https://github.com/free-audio/clap) - Audio-plugin interface and SDK for connecting hosts with instruments and effects. **MIT.**
- [JACK2](https://github.com/jackaudio/jack2) - Low-latency audio server for routing audio and MIDI between applications and devices. **Server: GPL-2.0 family; client API headers: LGPL-2.1-or-later.**
- [LV2](https://github.com/lv2/lv2) - Extensible audio-plugin standard with C headers, metadata specifications, and examples. **ISC.**
- [PipeWire](https://gitlab.freedesktop.org/pipewire/pipewire) - Linux multimedia server and processing graph with ALSA, JACK, and PulseAudio compatibility. **Mostly MIT, with LGPL/GPL component exceptions.**

## Libraries and DSP

Building blocks for audio input/output, file handling, digital signal processing (DSP), and feature extraction.

- [aubio](https://github.com/aubio/aubio) - Audio-analysis library and tools for pitch, onset, beat, and tempo detection. **GPL-3.0-or-later.**
- [FFTW](https://github.com/FFTW/fftw3) - Fast Fourier transform library useful for spectral analysis and audio DSP. **GPL family.** Separate commercial licensing is available.
- [libsamplerate](https://github.com/libsndfile/libsamplerate) - Audio sample-rate conversion library, also known as Secret Rabbit Code. **BSD-2-Clause since version 0.1.9.**
- [libsndfile](https://github.com/libsndfile/libsndfile) - C library for reading and writing sampled-audio files in multiple formats. **LGPL-2.1 family.**
- [PortAudio](https://www.portaudio.com/) - Cross-platform C library for real-time audio input and output. **MIT.**
- [RtAudio](https://github.com/thestk/rtaudio) - Cross-platform C++ API for real-time audio input and output. **MIT-style permissive license.**
- [Rubber Band](https://github.com/breakfastquay/rubberband) - Library and command-line utility for independent time stretching and pitch shifting. **GPL-2.0-or-later.** A commercial license is available for uses incompatible with the GPL.
- [SoundTouch](https://codeberg.org/soundtouch/soundtouch) - Library for tempo, pitch, playback-rate processing, and BPM estimation; includes the SoundStretch command-line utility. **LGPL-2.1 family.** Commercial licensing is also available.

## License Notes

- License labels summarize upstream software licensing, not a legal or dependency audit. "Family" avoids implying a precise `-only` or `-or-later` designation where the project has more nuanced notices. Check the license files for the version and components you intend to use.
- Paid binaries, support, and alternative commercial licenses do not disqualify a project when an open-source edition is available. Access to source does not guarantee free official installers or hosted services.
- Samples, presets, impulse responses, models, artwork, downloaded metadata, and third-party plugins may have different licenses from the software. Do not assume they inherit the application's license.
- Build configuration matters. [FFmpeg's licensing page](https://www.ffmpeg.org/legal.html) explains LGPL/GPL combinations and why `--enable-nonfree` builds are not ordinarily redistributable. mpv and other multimedia projects also have configuration-dependent licensing.
- Open-source licensing does not by itself resolve codec patents, trademarks, or distribution-platform requirements.

## Additional Resources

- [nodiscc/awesome-linuxaudio](https://github.com/nodiscc/awesome-linuxaudio) – Curated list of Linux audio resources, tools, and projects.
- [kmatheussen/radium](https://github.com/kmatheussen/radium) – Open‑source MIDI sequencer and piano roll editor.
- [zrythm/zrythm](https://github.com/zrythm/zrythm) – Multitrack DAW and session manager, GPL‑2+ family.

## Contributing

Suggestions, corrections, and focused additions are welcome. Quality and accurate descriptions matter more than list size.

1. Confirm that the software has a license meeting the [Open Source Definition](https://opensource.org/osd), and that its source is publicly accessible. Do not add proprietary freeware or noncommercial-only code.
2. Link to the official project site or upstream repository, not a download aggregator, affiliate page, or unofficial mirror unless upstream explicitly endorses it.
3. Put each project in its single best-fitting category and keep entries alphabetical within that category.
4. Write a short, factual description explaining what it does. Avoid marketing claims, ratings, and unsupported comparisons.
5. Include the upstream license or license family. Mention material caveats such as paid official builds, restricted bundled content, or build-dependent licensing.
6. Check that the link works and the project has usable code and documentation. If a useful project is archived or discontinued, label that status explicitly.
7. For corrections, include a link to the relevant upstream documentation or license file in your contribution.

Entry format:

```markdown
- [Project Name](https://official-project-url.example/) - Short description of its audio use case. **License.** Important caveat, if applicable.
```
