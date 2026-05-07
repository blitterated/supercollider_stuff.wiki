# SuperCollider and Friture

[Friture](https://friture.org/) is my favorite, free audio analyzer. Its spectrogram is vaporwave amazing.

## Daily Usage Setup

1. Sound Prefs
    * Output: __Multi-Output Device__
    * Input: __MacBook Pro Microphone__

1. __Audio Midi Setup__ (a.k.a. __Audio Devices__)
    1. __MacBook Pro Speakers__ (checked, unless speakers are sounding too)
    1. __BlackHole 16ch__ (checked)
    1. __OWC Thunderbolt 3 Audio Device__ (checked)

1. SuperCollider
    1. Either open SuperCollider or set `s.outDevice_ `to "__BlackHole 16ch__" if already running
    1. Start the Server if not already running.

1. Friture
    1. Open Friture
    1. Start a 2D Spectrogram
    1. Open Settings and select "__BlackHole 16ch__"


## Initial Setup

### Install ExistentialAudio Blackhole

[BlackHole Download](https://existential.audio/blackhole/)

Install either the "BlackHole 2ch" or "BlackHole 16ch" driver. I used "BlackHole 16ch", so that will follow in the examples. There's no difference with how it's used here.

Here's the repo if you're interested: [ExistentialAudio / BlackHole](https://github.com/ExistentialAudio/BlackHole)

### Setup a Multi Output device in Audio Devices

[BlackHole Wiki: Multi Output Device](https://github.com/ExistentialAudio/BlackHole/wiki/Multi-Output-Device)

1. Open __Audio MIDI Setup__.
1. Click "__+__" in very bottom left.
1. Click "__Create Multi-Output Device__."
1. Check output devices under __Audio Device__.
    * Make sure to check "__MacBook Pro Speakers__" last to put it at the top _(known bug)_.
1. Open the __Sound Preferences__ pane.
1. Select __Output__.
1. Select __Multi-Output Device__.
1. Since you're stuck with blaring speakers now, go back to __Audio MIDI Setup__.
1. ___NOT NECESSARY, APPARENTLY:___ Select "__MacBook Pro Speakers__" on the left.
1. Either pull the volume all the way down, or check "__Mute__."

### Install Friture

[Friture Download](http://friture.org/download.html)

### Sound Preferences Setup
1. Set __Output__ to __Multi-Output device__.
1. Set __Input__ to "__BlackHole 16ch__."

### Start SuperCollider

```javascript
s.options.memSize = 65536;
s.boot;
```

Output should show:

```text
"BlackHole 16ch" Input Device
   Streams: 1
      0  channels 16

"Multi-Output Device" Output Device
   Streams: 1
      0  channels 2
```

### Start and Configure Friture

1. Open __Settings__ and select "__BlackHole 16ch__."
1. Select __Two channels__.
1. Make sure they are `0` and `1`.

## Troubleshooting

1. If audio sounds choppy/fuzzy/weird, make sure "__MacBook Pro Speakers__" is at the top of the __Audio Device__ list in __Audio Midi Devices__ -> __Multi-Output Device__.

1. If audio is coming out of headphones _and_ speakers, open __Audio Midi Devices__ (a.k.a. __Audio Devices__) and uncheck "__MacBook Pro Speakers__."

