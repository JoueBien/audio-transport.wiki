# Overview
A typescript library for sending audio control messages over various network protocols.

The library is primarily focused on providing a base UDP transport and utilities to assist in building tools that can send and receive Open Sound Control or network Midi messages.

# Install
```bash
npm install @joue-bien/audio-transport
```

# Further reading
* [dgram](https://nodejs.org/api/dgram.html) - Node's socket Documentation.
* [OSC 1.1](https://opensoundcontrol.stanford.edu/spec-1_1.html) - Open Sound Control documentation.
* [Network Midi](https://developer.apple.com/library/archive/documentation/Audio/Conceptual/MIDINetworkDriverProtocol/MIDI/MIDI.html#//apple_ref/doc/uid/TP40017273-CH2-DontLinkElementID_8) - Apples MIDI network driver protocol.
* [Fail Up](https://www.npmjs.com/package/fail-up) - The error handling library.