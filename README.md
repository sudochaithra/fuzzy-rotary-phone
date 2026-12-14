# ˗ˏˋ ★ ˎˊ˗ FUZZY ROTARY PHONE

**ACOUSTIC MODEM: TEXT OVER SOUND, BETWEEN TWO LAPTOPS**

`Python` `JavaScript` `Web Audio API` `FSK Modulation` `Goertzel Filter` `Hamming(7,4)` `CRC-16` `Framing` `Waterfall Display`

> **Status:** working in simulation; real-room testing next

<tt>INTRO</tt>

* **Fuzzy:** the channel is noisy.
* **Rotary Phone:** old phone modems sent data as tones. So does this.

<tt>REFERENCES</tt>

* **Steven W. Smith**, The Scientist and Engineer's Guide to DSP
* **PySDR** by Marc Lichtman (the step towards SDR)
* **Bell 202** modem standard (tone frequencies)

<tt>APPROACH</tt>

- [x] Send bits as two tones: 1200 Hz = 1, 2200 Hz = 0, at 50 baud
- [x] Detect each tone with a Goertzel filter
- [x] Frame messages with a preamble, sync word, length and CRC-16
- [x] Fix single-bit errors with Hamming(7,4)
- [x] Browser front-end with a live waterfall
- [ ] Record real-room results at 0.5 m, 2 m and 5 m
- [ ] Add interleaving against bursts of noise
- [ ] Receive real FSK signals with an RTL-SDR

<tt>STRUCTURE</tt>

```text
fuzzy-rotary-phone/
├── index.html   # front-end and waterfall
├── modem.js     # modem for the browser
├── modem.py     # modem for the command line
└── README.md
```

<tt>RUN</tt>

```bash
python3 -m http.server 8000    # open http://localhost:8000
python3 modem.py send "hello" hello.wav --noise 0.5
python3 modem.py recv hello.wav
python3 modem.py test
```

<tt>RESULTS</tt>

Simulated white noise: 10/10 frames decoded at every level up to 2.0, with tone amplitude 0.5
(about -15 dB SNR over the full 24 kHz band). Messages are limited to 64 bytes, at about 28 bit/s.
