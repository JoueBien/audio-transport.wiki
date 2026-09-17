# Overview Version 1.0.0 to 0.0.1

A typescript library for sending audio control messages over various network protocols.

The library is primarily focused on providing a base UDP transport and utilities to assist in building tools that can send and receive Open Sound Control or network Midi messages.

# Install

```bash
npm install @joue-bien/audio-transport
```

# Table of Contents

- [Overview](https://github.com/JoueBien/audio-transport/wiki/Legacy-1.0.0-Home)

## Transports

- [UDP Transport](https://github.com/JoueBien/audio-transport/wiki/Legacy-1.0.0-UDP-Transport)
- [UDP Transport Mocks](https://github.com/JoueBien/audio-transport/wiki/Legacy-1.0.0-UDP-Transport-Mocks)

## Utils

- [Buffer Encoding and Decoding](https://github.com/JoueBien/audio-transport/wiki/Legacy-1.0.0-Buffer-Encoding-and-Decoding)
- [Bit Manipulation](https://github.com/JoueBien/audio-transport/wiki/Legacy-1.0.0-Bit-Manipulation)
- [Timestamps](https://github.com/JoueBien/audio-transport/wiki/Legacy-1.0.0-Timestamps)
- [Counter Factory](https://github.com/JoueBien/audio-transport/wiki/Legacy-1.0.0-Counter-Factory)

## Other

- [Subscriber List](https://github.com/JoueBien/audio-transport/wiki/Legacy-1.0.0-Subscriber-List)
- [Error Handling](https://github.com/JoueBien/audio-transport/wiki/Legacy-1.0.0-Error-Handling)

# Further reading

- [dgram](https://nodejs.org/api/dgram.html) - Node's socket Documentation.
- [OSC 1.1](https://opensoundcontrol.stanford.edu/spec-1_1.html) - Open Sound Control documentation.
- [Network Midi](https://developer.apple.com/library/archive/documentation/Audio/Conceptual/MIDINetworkDriverProtocol/MIDI/MIDI.html#//apple_ref/doc/uid/TP40017273-CH2-DontLinkElementID_8) - Apples MIDI network driver protocol.
- [Fail Up](https://www.npmjs.com/package/fail-up) - The error handling library.
