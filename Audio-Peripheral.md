# Audio - Audio

Allows the generation of chiptune audio.

## Methods:

### Audio.generate

Generates a tune from wave, frequency, and amplitude

```lua
Audio.generate(wave, freq, amp)
```

#### Arguments:

- **wave (number):** The waveform id, it should be at least 0, but no more then 5.
- **freq (number):** The frequency of the tune.
- **amp (number):** The amplitude of the tune.

---

### Audio.play

Plays a sound effect over a channel.

```lua
Audio.play(sfx, [chn])
```

#### Arguments:

- **sfx (table):** The sound effect data.
- **chn (number) (Default: `0`):** A channel from 0 to 3.

---

### Audio.stop

Stops the playing music.

```lua
Audio.stop()
```

---
