ZeroBeat by Oemspace 
encoding and decoding of Morse, ritty, psk31, ft8 and APRS 
Works with or without the digirig adapter from https://digirig.net
Debian distribution for the Cardputer Zero from https://m5stack.com
#More work to do… 

Tagline
Morse, RTTY, PSK31, FT8/FT4 and APRS in your pocket.

Short description
ZeroBeat turns the M5Stack Cardputer Zero into a ham radio digital-modes station. It decodes and sends five modes, with a live waterfall on its small screen. It works through a Digirig radio interface or the built-in microphone and speaker.

Full description
ZeroBeat gives each mode its own screen, and Tab flips between them: MORSE, RTTY, PSK31, FT8/FT4 and APRS. Every screen can receive and transmit. You see a live waterfall with markers for the tone or tones in use, the decoded text, and a line for what you're sending. Each screen can also go full-screen, as waterfall or as big text.

The Morse screen is a full CW terminal. It decodes at the sender's speed while you type and send. It has an iambic keyer for paddles, type-ahead with pause and tune, adjustable dash/dot ratio, letter spacing and weighting, and a repeating CQ beacon. It also has macros that fill in your callsign, a capture file, and extra character sets including Russian.

ZeroBeat is built to be safe on air. It has a transmit time limit, a watchdog that cuts a stuck transmission, and it always releases the radio's PTT line on exit or Ctrl-C. Your settings, macros and callsign are saved, and you can keep separate profiles, for example one for the Digirig and one for the built-in audio.

Features

• Morse: encode and decoder 30 WPM keyboard and paddle sending, 12 macros, beacon
• RTTY: 45.45 baud, 170 Hz shift
• PSK31 and BPSK63: carrier tracking and auto-find
• FT8 and FT4: 15-second and 7.5-second slots, queued messages and macros (needs ft8_lib)
• APRS: 1200 baud packets decoded and listed, with position and message macros
• Interface: window version with a waterfall, plus a text version that also works over SSH
• Launcher: appears in the CardputerZero launcher, and upgrades in place

What you need

• A CardputerZero, or another Debian-based Linux device with a sound card.
• A Digirig to key a radio, or use the built-in microphone and speaker for listening and practice. Without the Digirig it can't key a radio.
• An amateur radio licence to transmit, and only on bands and modes your licence allows.
• ft8_lib's tools installed separately for FT8 and FT4.

Status
This is an early release. It's tested with synthetic audio and on your device's sound hardware, but not yet with a real radio.
