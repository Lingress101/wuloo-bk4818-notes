# Wuloo WL-666 intercom: BK4818 register map

What the Wuloo WL-666 intercom's processor writes to its radio chip, captured with a listen-only ESP32-C3. Observations from one unit, not vendor documentation.

By Hadrian.

## Notice

- This is an unofficial reverse-engineering log of one device. Nothing here is certified, endorsed or guaranteed.
- The Wuloo is an FRS-band radio (462.5 to 462.7 MHz). Do not transmit with homebrew hardware on this band. The listener in this project only listens.
- Registers are named by number. The meanings below are inferred from behaviour and are not from the datasheet, whose register table page is blank in the copy we have.
- Opening a unit and wiring to it can damage it or void its warranty.

## Hardware

- Radio chip: Beken BK4818, 26 MHz crystal, 3-wire serial control.
- Its control pins: 25 = SCK (clock), 26 = SCN (enable, active low), 27 = SDATA (data), 24 = digital ground.
- A second chip (laser-blanked, 20 pins) drives the radio and is the only thing writing to it.
- Listener: a spare XIAO ESP32-C3. Clock on D0, enable on D1, data on D2, with a 1 kohm resistor in series on each wire at the C3 end, plus ground. The Wuloo stays on its own power supply. Use only one power source at a time.

## Frame format

Each message is 24 bits, sent while enable is low:

| Field | Bits | Meaning |
|---|---|---|
| Register number | 7 | First byte divided by 2 |
| R/W | 1 | 1 = read, 0 = write |
| Data | 16 | Four hex digits |

Occasionally a frame has a lost or extra clock edge (about 1 in 40). The listener drops those.

## Listener versions

- v5: learns the idle traffic for 90 seconds, then prints only new write frames as events.
- v6: same, plus an `OWN TONE xxxx yyyy` line each time the own-channel tone (REG95 or REG38) changes. This is what showed the switch positions.

## Registers that matter

### Channel (REG113 and REG114)

A pair of writes sets the channel. The Wuloo idles on its own channel and the group channel, alternating.

| Button | REG113 | REG114 |
|---|---|---|
| 1 (power-up default) | 8E60 | 7E08 |
| 2 | 8E55 | A95B |
| 3 | 8E57 | A17B |
| 4 | 8E59 | 999A |
| 5 | 8E5B | 91BA |
| 6 | 8E5D | 89D9 |
| 7 | 8E5F | 81F9 |
| 8 | 8FDD | 89D9 |
| 9 | 8FDF | 81F9 |
| 0 | 8FE1 | 7A18 |
| Group | 8FE9 | 5A96 |

Notes: buttons 2 to 7 step REG113 by 2. Buttons 8, 9 and 0 are a second block, 0x180 higher on REG113, also in steps of 2. A channel button only changes the idle channel and does not transmit. The pair stays until the unit is power-cycled, then goes back to button 1.

### Tone (REG38, REG39, REG95)

| Use | Value |
|---|---|
| Own tone, switch A | 0DF0 0613 |
| Own tone, switch C | 0F25 0623 |
| Group tone | 0EB2 061C |

The A/B/C switch is read live. Moving it between A and C changes the own tone within a few seconds, repeatably (A, C, A, C, A in the same run). The group tone and all channel pairs stay the same. With the switch on B the listener sees no tone line and the monitor goes quiet. B's own tone has not been seen. It is not yet known whether the processor stops writing on B or the listener loses the traffic.

### Transmit and listen

| Register | Listen | Transmit |
|---|---|---|
| REG12 | 0A03 | F823 (call ring: F023) |
| REG112 | A000 | E000 |
| REG22 | B200 | 3200 |
| REG41 | 2050 power-up | 2350 talk, group, VOX and monitor; 1050 call start |
| REG11 | 0800, 8800, 9800 in turn | 8800, 9800 |

### Sound

- REG108, first digit: speaker volume 1 (quietest) to 5 (loudest). Up at 5 stays at 5927. 1927 is the bottom.
- REG34 060A: call tone. 0ADF: volume beep. 0740 / 0ADF alternating: CALL ring.
- REG73 varies (000A, 000B, 0009, 0004, 0001, 0000) with the audio path.
- REG44, REG45: microphone level.

## What each button does

- Channel buttons 1 to 0: change the idle channel pair only (above).
- TALK: REG41 2350, REG12 F823, REG112 E000, channel pair, REG11 8800 then 9800, REG22 3200, REG109 8700, REG91 0EE8, REG38 tone, REG40 88C8, REG43 803F, then REG40 10B0 and REG37 0774. Release: REG12 0A03, REG117 0489, REG112 0000 then A000, REG73 0009, REG108 4927.
- GROUP: same as TALK but on the group pair 8FE9 / 5A96 with the group tone. A longer hold adds the call tone (REG73 0001, REG108 0927, REG34 060A, REG12 F023, REG40 E8C8, REG117 06A2). Other units on the group, including their lights, react.
- CALL: REG41 1050, REG12 FC23, transmit on the own pair, then the ring (REG34 flipping 0740 / 0ADF, REG12 F023, REG40 E8C8, REG117 06A2), then release.
- VOX: a short talk-style transmit on the own pair, then five REG21 reads. No call tone.
- MONITOR: starts a transmit on the own pair (REG41 2350 and so on) then repeats REG1 reads. It does not end by itself and a second press does not stop it. The unit hangs (buttons dead) until its power is unplugged and replugged. It also opens the other unit's microphone. Do not trigger it without a plan.
- Volume up / down: change the first digit of REG108 and play a beep (REG34 0ADF).

## Power-up sequence

REG112 A000, REG40 8820, REG41 2050, REG44 5528, REG45 1A60, REG69 67FF, REG72 A002, REG73 1A01, REG91 2651, REG94 80E8, REG103 431F, REG106 CC31, REG107 3415, REG108 4927, REG124 F3AC, REG125 76B5, REG126 FFF5, REG127 3568, then a 64-write ramp table on REG42 (0000, 0420, 083F, 107C, 149A, up to FFFF), then REG65 C000, REG68 C000, REG71 0000, REG89 F7A1, REG90 24F6, REG98 0005, REG73 0009, REG108 4927, REG1 0000, then the idle loop.

## Idle loop

REG17 5800, REG12 0A03, REG1 0000, REG44 0A36, REG117 0489, REG40 8820, REG43 403F, REG112 0000 then A000, REG126 FFF5, REG127 3568, REG113 and REG114 (own pair, then group pair), REG11 0800, 8800, 9800, REG22 B200, REG109 4600, REG90 30F6, REG91 261A, 0617, 0EE8, REG39 0000, REG92 8000, REG95 (own tone, then group tone), REG66 D183, REG115 9B32. Reads of REG116, REG68 and REG67 are also seen.

## Open questions

- What the B switch position does to the radio chip.
- What MONITOR and VOX do beyond the traffic seen.
- Whether other units of the same model use the same values.
- Replaying these frames from our own board needs the unit's processor held off the control wires. Not tried.

## Method

Listen only. The listener never drives the wires. Every value above was read from live captures on one unit, with the switch and buttons pressed one at a time.
