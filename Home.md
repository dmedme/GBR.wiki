Welcome to the GBR wiki!

This code, which runs in both desktop Java and a Java MIDP 1.0 implementation, is a Gameboy Color Emulator. It was developed from an emulator written in Java by David Winchurch.

Unlike the original, it doesn't support saving game state in any way.

It is designed to be packaged with a copy of the ROM, rather than providing a facility that will execute an arbitrary number of ROMS.

It works on the three games that I wanted to play (the original Tetris, Kwirk and Frogger). 

Beyond that, your mileage may vary.

There are two sound implementations. One attempts to use tones, and the other, more faithful one, generates PCM.

The PCM sounds much better, recognisable even, especially if the frequency is turned up to 44kHz, but burns CPU, relatively speaking.

Based on my experience (with a Motorola 835, and a Sony Ericsson V600 and and P800) using the sound on an actual phone is quite likely to lock up your phone, since the acquisition and release of the sound system hasn't been thoroughly debugged, but it works O.K. in Desktop Java, or in a Java Browser Plugin (remember those?).

Sample embedding HTML is here to document the User Interface on the desktop.

You'll have to consult the source to see which keys do what on a Mobile Phone.