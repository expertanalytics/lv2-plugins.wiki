# Welcome to the lv2-plugins wiki!

The purpose of this repository is to play with the creation of audio plugins for Linux audio productions,
with focus on signal processing part.

## Common audio plugin types for Linux are:

* [LADSPA: Linux Audio Developer's Simple Plugin API.](https://en.wikipedia.org/wiki/LADSPA)
* [LV2](http://lv2plug.in/)
* [linux VST2.x](https://www.steinberg.net/en/home.html) the `VST2-sdk` is included in the `VST3-sdk` download

We will first focus on `LV2`, since it is the second version of LADSPA, from the homepage:
`The "core" API of LV2, lv2.h, is essentially ladspa.h with extensibility hooks added. It is a simple C header with the basic methods typical to audio plugins.`

## Some more important glossary for linux audio:

* [ALSA](https://en.wikipedia.org/wiki/Advanced_Linux_Sound_Architecture):
Advanced Linux Sound Architecture ([ALSA](https://en.wikipedia.org/wiki/Advanced_Linux_Sound_Architecture)) is a software framework and part of the Linux kernel that provides an application programming interface (API) for sound card device drivers. [https://en.wikipedia.org/wiki/Advanced_Linux_Sound_Architecture]
* [JACK](http://jackaudio.org/):
JACK Audio Connection Kit (or JACK; a recursive acronym) is a professional sound server daemon that provides real-time, low-latency connections for both audio and MIDI data between applications that use its API. [https://en.wikipedia.org/wiki/JACK_Audio_Connection_Kit]
* [Pulse Audio](https://en.wikipedia.org/wiki/PulseAudio):
PulseAudio is a network-capable sound server program distributed via the freedesktop.org project. 

Usually we want to use `ALSA` with `JACK` and not `Pulse Audio` because it crashes with the low latency of `JACK`, however it is possible to have them running aside.

## Frameworks options to implement plugins:

* [LV2](http://lv2plug.in/) create only `LV2` plugins based on core library 
* [DPF](https://github.com/DISTRHO/DPF) use `DPF` and convert to all type of plugins: `LDASP`, `LV2`, `VST`, `AU` (mac)
and not C or C++:
* [Faust](http://faust.grame.fr/) language using [faust-lv2](https://bitbucket.org/agraef/faust-lv2) for conversion
* [D](https://dlang.org/) using [Dplug](https://github.com/AuburnSounds/Dplug) creating `LDASP`, `LV2`, `VST`, `AU` 

We need to decide what to use, maybe for the first LV2 is simplest?
There is also a conversion toolkit from LV2 to VST: https://github.com/x42/lv2vst

## Test and running of plugins

LV2 plugins can be testes within a plugin host.
For example using [Ardour](https://ardour.org/) can also be installed with `apt`.
Another option is plugin host and patch bay [Carla](http://kxstudio.linuxaudio.org/Applications:Carla), here real time audio can be tested (works also under MacOs).

plugins can also be started with command line host [jalv](https://drobilla.net/software/jalv) which also offer a simple gui interpretation

## LV2 plugin git
http://lv2plug.in/git/cgit.cgi/lv2.git/about/

## Installation of plugins

`LV2-plugins` are folders/directories. They need to be installed in either `/usr/lib/lv2`, `/usr/local/lib/lv2` or a directory mentioned in the local `LV2_PATH` environment variable.

## Turtle language for LV2 manifest files
 Static data is described separately in the human and machine friendly [Turtle](https://www.w3.org/TeamSubmission/turtle/) syntax.

## validation of turtle files
Since turtle files are not validated on build one should follow this guide:

http://lv2plug.in/pages/validating-lv2-data.html

## testing lv2 plugins

- Benchmark testing tool: https://github.com/moddevices/lv2bm
- Simple tester: https://carlh.net/plugins/torture.php

## References to mathematics of audio effects namely Delay and Reverb

answers of those have great info
-  https://stackoverflow.com/questions/19340160/implementing-audio-delay-effects-unit
- https://stackoverflow.com/questions/5318989/reverb-algorithm

about delay lines etc
- https://www.music.mcgill.ca/~gary/618/week1/delayline.html


about reverb
- http://www.earlevel.com/main/1997/01/19/a-bit-about-reverb/

mathematics and background 
- https://ccrma.stanford.edu/~jos/pasp/Time_Varying_Delay_Effects.html#19664

### dB decibel and amplitude conversion

amplitude is dependend on bit depth of the audio interface/ jack instance

https://dsp.stackexchange.com/questions/48918/amplitude-ranges-for-different-bit-depths

conversion functions:
https://blog.demofox.org/2015/04/14/decibels-db-and-amplitude/

### A good source to check are actual plugins implemented in ardour with open source code

Especially turtle files

https://github.com/Ardour/ardour/tree/ff03eeab04cac06315de078a639869258af49c0c/libs/plugins/a-delay.lv2

