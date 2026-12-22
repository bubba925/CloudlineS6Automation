# AC Infinity CLOUDLINE S6, ESPHome Controller for Home Assistant

This guide documents how to replace the wired 10-speed UIS controller on an AC Infinity CLOUDLINE S6 inline fan with a local-only ESPHome controller. You get a native Home Assistant fan entity with 1% speed steps, RPM readout, stall detection, a physical speed button, and slow, quiet speed ramps. No cloud, no proprietary app, no Controller 69. Nothing is cut: the stock UIS cable unplugs from the stock controller and plugs into this build instead, so the whole mod is reversible by plugging the stock controller back in.

Tested on a CLOUDLINE S6, built and verified December 2026. Other CLOUDLINE models with a UIS port may behave the same, but meter your own fan first, see the Metering section. This project is not affiliated with AC Infinity. Build at your own risk, the UIS port carries 10V, which will damage 3.3V parts if wired wrong.

---

## Wiring Overview

![Wiring Diagram](./wiring-diagram.svg)

---

## How the UIS Port Works

The UIS port is shaped like USB-C and uses a USB-C style cable, but it is **not USB**. Do not plug a UIS cable into a real USB port or charger, and do not plug an ESP32 dev board straight into UIS. Either can damage hardware.

What is actually on the port, metered on the reference build with the stock controller unplugged:

| Contact | Function | Metered |
|---|---|---|
| VBUS (A4/A9/B4/B9) | +10V power for the controller, roughly 1.5W budget | 10.0V to GND |
| GND (A1/A12/B1/B12) | Ground | 0V |
| D+ (A6/B6) | PWM speed signal, about 5 kHz, pulled up to 10V inside the fan | 9.8V steady, disconnected |
| D- (A7/B7) | Tach (FG) output, open-collector | 0V unloaded |
| CC1 (A5), CC2 (B5) | Unknown, left unconnected | 0V |

The speed signal is the interesting part. The fan pulls the PWM line up to 10V internally, and the controller only pulls it down to GND in a roughly 5 kHz pattern. The duty cycle is the speed. Stock speed 10 is about 79% duty, stock half speed about 40%, so 100% duty in this build is faster than stock max. That gives a free fail-safe: disconnect the controller and the PWM line floats to 10V, the fan runs full blast. A dead controller means a loud fan, not a hot room.

Because the PWM line sits at 10V, a GPIO can never touch it directly. This build puts a BSS138 level-shifter module between the fan and the ESP32. The fan side of the shifter runs at 10V, the ESP32 side at 3.3V, and two channels handle PWM out and tach in. The ESP32 itself is powered from the same 10V UIS supply through a buck converter, so the whole controller runs off the one existing cable.

---

## Bill of Materials

All parts are common modules, chosen to keep soldering to a minimum. Prices are what the reference build paid, before tax.

| Item | Notes | Approx. Cost |
|---|---|---|
| [DIYables ESP32 30-pin + GVS shield set](https://www.amazon.com/dp/B0H74SJNXP) | Presoldered, jumper-selectable 3.3V/5V GVS rail, shield USB ports are power only | $12.99 |
| [Treedix USB-C breakout, 4-pack](https://www.amazon.com/dp/B096M2HQLK) | 6 pins: VBUS, GND, CC1, CC2, D+, D-. Headers not presoldered, 5.1k CC pull-downs onboard | $7.99 |
| [DIYables button module, 5-pack](https://www.amazon.com/dp/B0DQ3WM7K1) | 3-pin VCC/OUT/GND, built-in pull-down, active HIGH | $7.99 |
| [XY-3606 buck converter, 3-pack](https://www.amazon.com/dp/B0D5YHDY52) | 9-36V in, fixed 5.2V out, screw terminals plus USB-A output | $12.99 |
| [HiLetgo BSS138 level converter, 10-pack](https://www.amazon.com/dp/B07F7W91LC) | 4-channel bidirectional, same BSS138 circuit as the Adafruit/SparkFun boards | $7.49 |
| [ELEGOO Dupont jumper kit](https://www.amazon.com/dp/B01EV70C78) | Signal wiring only, see the power wiring rule below | $6.28 |
| [CableCreation USB-A to USB-C cable, 0.5 ft](https://www.amazon.com/dp/B01CZVEUIE) | Buck USB-A output to shield USB-C power port, power only | $7.99 |
| [Fermerry 22 AWG stranded wire kit](https://www.amazon.com/dp/B089CQHRDT) | Power pigtails | $12.79 |

### Already Assumed

- Home Assistant instance running on your network
- ESPHome add-on installed in Home Assistant
- Soldering iron and multimeter
- Two Wago 221-413 lever nuts (or your preferred connector rated for 22 AWG)
- One 470 uF electrolytic capacitor, 16V or higher
- A USB-C data cable for the first ESP32 flash

Total is about $77 if you buy every pack listed, less if you already have jumpers, wire, and Wagos on hand. The multi-packs leave spares.

---

## Why a Level Shifter Instead of a Bare MOSFET

A single logic-level MOSFET pulling the PWM line down works, and that is what some builds do. The level-shifter module does the same job for PWM and also solves the tach input: the tach line is open-collector with an unconfirmed high level, and routing it through the second shifter channel means the GPIO only ever sees 3.3V no matter what the fan side does. One presoldered module, two channels, no discrete parts, and the fail-safe behavior is the same. If the ESP32 dies or resets, its GPIO floats, the shifter's low-side pull-up holds the channel high, the MOSFET stays off, PWM rises to 10V, and the fan runs full blast.

One caution on the generic shifter boards: listings often claim 3.3V to 5V only. The circuit is the standard BSS138 plus 10k pull-ups, and 10V on the high side is at the stated limit of the name-brand version of this module, with component-level margin above that. Verify the FET marking on your board reads BSS138 or J1 before it ever sees 10V. If the marking is something else, do not use that board for this.

## Why Power From UIS

The fan already supplies roughly 1.5W at 10V on the UIS cable for its controller. Running the ESP32 from that same cable means one cable total, no wall wart near the fan, and the controller is alive exactly when the fan is. The XY-3606 buck takes 9-36V in and puts out fixed 5.2V, feeding the shield's USB-C power port through the short cable. A 470 uF capacitor across the buck input terminals covers Wi-Fi transmit peaks and any sag in the UIS supply.

The buck input floor is 9V against a 10V nominal supply, so headroom is thin. The reference build runs fine, but if you get reboot loops, swap to a wider-input buck such as the Pololu D24V10F5 (https://www.pololu.com/product/2831/specs).

---

## Metering: Check Your Fan First

Published sources conflict on which pin is PWM. One build reports D+ is PWM and D- is tach. Another, from cutting open a UIS cable, reports the reverse. Both reportedly work, so a cable crossover, a labeling difference, or a fan revision difference is in play. On the reference S6, D+ is PWM, metered directly. Do not wire by label. Identify the pins on your unit by behavior:

1. Fan powered, stock controller unplugged, breakout connected to the UIS cable and nothing else. Meter VBUS to GND, expect about 10V. The fan should run full blast with no controller, that confirms the fail-safe on your unit.
2. Meter D+ to GND and D- to GND. The PWM pin sits at a steady roughly 10V from the internal pull-up. The tach pin reads about 0V unloaded, it is open-collector with no pull-up in the fan. The steady 10V pin is PWM, whichever label it carries.
3. Meter CC1 and CC2 to GND. On the reference build both read 0V. Leave them unconnected either way.
4. If anything reads far from this, stop. Your fan may be a different revision, and 10V in the wrong place kills 3.3V parts.

Do not probe inside the powered receptacle with bare meter tips, a slip shorts adjacent contacts. Meter at the breakout pins.

---

## Wiring

Soldering total is about 20 joints: 4 header pins on the breakout, 2 power pigtails, and the 12 pins on the level shifter if your board ships with loose headers. Everything else is jumpers, screw terminals, and Wagos.

### Breakout

The Treedix receptacle sits on the long edge of the board, pin row on the opposite long edge, in this order: CC2, D+, D-, CC1, GND, VBUS. Solder header pins on D+, D-, VBUS, and GND. Leave CC1 and CC2 alone, the onboard 5.1k CC pull-downs are harmless here since the fan ignores CC. Also solder a 22 AWG pigtail to VBUS and one to GND, these carry power.

### Power

- Breakout VBUS pigtail into one Wago, breakout GND pigtail into the other Wago. The third slot in each is spare.
- Wago outputs to the buck input screw terminals: VBUS to VIN+, GND to VIN-. On the XY-3606, the input terminal and barrel jack are on one short end, the output terminal and USB-A port on the other. Orient the USB end toward the shield.
- Clamp the 470 uF capacitor leads under the buck **input** screw terminals, positive leg to VIN+, stripe side to VIN-. Not the output side. Reversed polarity can vent the capacitor.
- Short USB-A to USB-C cable from the buck USB-A output to the shield USB-C power port. This cable is power only, it is not a flashing or data path.

Power wiring rule: power never runs through Dupont jumper wire into a Wago. Wago 221 minimum wire size is 24 AWG and Dupont wire is about 26-28 AWG, the clamp will not bite properly, and contact resistance in a path with only about 1V of buck headroom risks intermittent reboots. Soldered pigtails and 22 AWG for power, jumpers for signals.

### Level Shifter

- HV pin jumpered to the breakout VBUS pin, high-side GND jumpered to the breakout GND pin. These carry milliamps, jumpers are fine, they do not go through the Wagos.
- LV pin to a V pin on the shield GVS row, low-side GND to a G pin. The shield JUMP cap must be in the **3.3V** position, every V pin is that rail.
- GPIO27 to LV1, HV1 to the PWM pin (D+ on the reference build).
- GPIO34 to LV2, HV2 to the tach pin (D- on the reference build). This channel imposes a 10k pull-up to 10V on the tach line, which is how the open-collector tach gets read.

### ESP32 and Shield

Seat the ESP32 in the shield with its USB-C port at the same end as the shield power sockets, antenna pointing away. Reversed insertion can put 5V on a GPIO. With correct orientation, GPIO27, GPIO32, and GPIO34 are all on the same edge. Flash through the ESP32 board's own USB-C port, the shield USB ports are power only.

**Unplug the UIS cable before connecting a computer to the ESP32 USB port**, so buck 5.2V and computer USB 5V never fight. Same rule in reverse, do not connect the buck cable while the board is on computer USB.

### Button

Button module VCC to a shield V pin (3.3V rail), GND to a G pin, OUT to GPIO32. VCC must be 3.3V because OUT sends VCC voltage to GPIO32 when pressed. The module is active HIGH with a built-in pull-down, matching the YAML. Short press steps speed up 10%, wrapping past 100% to off. Long press turns off. It works with no Wi-Fi and no Home Assistant, like the stock knob.

---

## ESPHome Configuration

Full file: [cloudline-s6.yaml](./cloudline-s6.yaml). Define `wifi_ssid` and `wifi_password` in your ESPHome secrets. API encryption, OTA password, and fallback AP password are optional and left out, add them if you want them.

Behavior baked into the YAML:

- **Slow ramp.** Home Assistant and the button set a target speed, actual PWM slews toward it at 5% per minute (1% every 12 seconds), both directions including off. Speed changes are barely perceptible. The fan entity percentage shows the target, actual speed lags behind it.
- **Hold last speed.** API and Wi-Fi reboot watchdogs are disabled, so losing Home Assistant or Wi-Fi holds the last speed indefinitely instead of reboot-looping the fan.
- **Reboot lands at 30%.** Not the previous speed. Expect a brief full-blast burst during boot itself, that is the hardware fail-safe while the GPIO floats, and it cannot be configured away.
- **1% steps.** `speed_count: 100`. Set it to 10 if you want stock-controller steps.
- **Tach and stall.** Pulse counter on GPIO34, RPM sensor plus a stall binary sensor that flags commanded-on with RPM under 50 for 180 seconds, long enough to cover slow spin-up. Indicated RPM saturates around 4998 at 100% duty on the reference build, that is a counting artifact, not real RPM. It is cosmetic, control and stall detection are unaffected.
- **Button.** Short press +10% wrapping to off, long press off, as wired above.

First power order: flash and adopt in Home Assistant with nothing connected to the fan, confirm the fan entity and button respond, then connect UIS and start at a low percentage. Confirm higher percent means faster and off actually stops the fan before trusting any automation.

---

## Home Assistant Automation

Full file: [ha-automation.yaml](./ha-automation.yaml). Four automations: temperature control, hot alert, offline alert, and hot while guest capped.

Replace these entity names with yours before enabling:

| Placeholder | Yours |
|---|---|
| `fan.server_room_exhaust` | Your ESPHome fan entity |
| `sensor.server_room_temperature` | Room temperature sensor, degrees F |
| `binary_sensor.server_room_door` | Door sensor, on = open (optional) |
| `media_player.apple_tv` | Theater player for the noise cap (optional) |
| `input_boolean.guest_mode` | Guest mode helper (optional) |
| `notify.notify` | Your notification service |

Temperature bands, checked every 10 minutes with 2F hysteresis so the fan does not hunt around a band edge:

| Room temp | Fan |
|---|---|
| Under 75F | 30% |
| 75-78F | 40% |
| 78-80.5F | 50% |
| 80.5-82.5F | 60% |
| 82.5-85F | 75% |
| 85-88F | 90% |
| Over 88F | 100% |

Warming up steps up as soon as a threshold is crossed. Cooling down uses thresholds shifted 2F lower, so a room hovering at a band edge causes zero speed changes. Goal is under 80F, not a hard limit. Bands are still being tuned on the reference build, with a goal of normal door-shut operation topping out around 40-50%, so treat the table as a starting point and tune to your room.

Caps and extras, lowest cap wins:

- **Door open:** fan idles at 20% instead of running the bands, unless the room reaches 86F. A missing or unavailable door entity counts as closed, so a dead sensor cannot strand the fan low.
- **Movie cap:** Apple TV playing/on/idle caps the fan at 25% for noise. Paused, the cap rises +5% per 10 minutes up to 50%, resuming ramps back down through the slow slew. Safety override at 86F lifts the cap.
- **Guest cap:** guest mode caps the fan at 30% with no temperature override, for an adjacent guest room. Instead of overriding, an alert fires if the room stays over 85F for 30 minutes while capped.
- **Hot alert:** room over 87F for 30 minutes.
- **Offline alert:** fan entity unavailable for 30 minutes. Speed holds at the last setting by design, this is just visibility.
- If the temperature sensor or fan entity is unavailable, the control automation does nothing and the fan holds its last speed.

---

## Troubleshooting

**Fan runs full blast and ignores Home Assistant.** That is the fail-safe doing its job, the PWM line is floating to 10V. Check that the ESP32 is powered and booted, GPIO27 actually reaches LV1, HV1 reaches the PWM pin, and the shifter HV pin has 10V. Also confirm you wired HV1 to the pin you metered as PWM, not the label you expected.

**Fan will not stop, off does nothing.** Off means GPIO low, MOSFET on, PWM line held at GND. If it keeps running, the shifter channel is not pulling down. Check LV/GND wiring and that the shield JUMP cap is on 3.3V.

**Speed control is backwards.** Higher percent should mean faster with this wiring and the non-inverted LEDC pin. If yours is reversed, your PWM pin identification or shifter channel wiring differs from the reference build. Recheck metering before flipping anything in YAML.

**Reboot loops or Wi-Fi drops under load.** UIS sag or buck headroom. Confirm the capacitor is across the buck input with correct polarity, power legs are 22 AWG with solid Wago clamps, and nothing power-related runs through Dupont wire. If it persists, swap to a wider-input buck.

**RPM reads absurdly high at full speed.** Known, indicated RPM saturates around 4998 at 100% duty. Cosmetic only. Lower speeds read proportionally.

**Button does nothing, or the board resets when pressed.** Check VCC is on the 3.3V rail, not 5V, and OUT lands on GPIO32. The module is active HIGH, a bare switch to GND will not match this YAML.

**Nothing powers up on UIS.** Meter VBUS at the breakout, expect about 10V. Check pigtail solder joints, Wago clamps, buck input polarity, and that the short cable lands on the shield power port, not the ESP32 flashing port.

---

## Credits and Sources

- u/pvsnck, DIY Zigbee Cloudline controller and follow-up pinout discussion: https://www.reddit.com/r/homeassistant/comments/1yh6rbd/ac_infinity_cloudline_meets_ha_via_zigbee/
- coofercat, ESPHome UIS interceptor: https://github.com/coofercat/ha-ac-infinity-fan/blob/main/electronics/readme.md

Both sources informed the signal spec, and their D+/D- disagreement is exactly why the Metering section exists. Meter your fan, trust the meter over any label, including this guide.
