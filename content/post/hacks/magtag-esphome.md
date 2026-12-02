+++
author = "flaviof"
categories = ["hacks"]
date = "2026-12-01T20:00:00-05:00"
draft = false
tags = ["diy", "esphome", "esp32"]
title = "esphome on an adafruit magtag"
+++

A MagTag that draws its own sensor readings on e-ink, built with ESPHome and Docker, plus the one-second deadline that made every refresh look like a failure.

<!--more-->

The [Adafruit MagTag][magtag] is an ESP32-S2 with a 2.9 inch e-ink panel on the front,
four buttons and four NeoPixels on the front, an accelerometer, a light
sensor, a battery divider and a small speaker. It is a lot of hardware for one board,
and every piece of it is reachable from [ESPHome][esphome] without writing any firmware.

That is the appeal. You describe the board in a YAML file, ESPHome generates the C++,
and what comes out the other end is a Home Assistant device with entities for things
you never wired up yourself.

This post is the config I ended up with, how to build and flash it using nothing but
Docker, and the display driver detail that cost me the most time. One thing to set
straight at the top: **the config below has no Wi-Fi in it at all.** It is a
self-contained panel that talks over USB. Adding Home Assistant is four lines, and
there is a section near the end about it, but the build I actually flashed and poked
at was the offline one.

{{< figure src="img/magtag-esphome/magtag-panel.jpg" alt="The MagTag standing on a desk in a white printed stand, two bright green LEDs glowing along one edge, the e-ink panel reading MAGTAG 9918, then X +0.0 Y +0.9 Z -0.3 g, then Batt: 4.2 V, then Light: 0.03 V" caption="The whole user interface. The four digits on the top line are the build marker -- more on why that is there than you would expect." >}}

### What is on the board

This table is the part I would have paid for on day one. Pins and addresses for the
original MagTag, gathered from [Adafruit's pinout page][pinout] and the
CircuitPython board definition. Every number is a GPIO.

| Peripheral | Pins | Worth knowing |
|---|---|---|
| E-ink panel | `SCK 36` `MOSI 35` `CS 8` `DC 7` `RESET 6` `BUSY 5` | GDEW029T5 / IL0373, 128x296. BUSY is active low, so it needs `inverted: true` |
| Accelerometer | `SDA 33` `SCL 34` | LIS3DH on I2C at address `0x19` and reporting in g |
| Battery sense | `ADC 4` | Multiply the reading by 2 for the divider on the board |
| Light sensor | `ADC 3` | Reads zero unless `21` is driven low |
| NeoPixels | `DATA 1` | Four WS2812, GRB order, sharing that same `21` rail |
| Speaker | `PWM 17` `ENABLE 16` | The amplifier enable is active high |
| Buttons | `A 15` `B 14` `C 12` `D 11` | Left to right, active low, no external pull-ups |

One warning before you copy any of that. **Later MagTags ship a different panel**, an
SSD1680, which needs a different driver and different offsets. The ESP32-S2 chip ID
cannot tell you which one you have -- read the label on the ribbon cable. Everything
here is the original GDEW029T5.

### The config

It is one file, also [in a gist][gist] if you would rather not copy it out of a web
page. Save it as `esphome-magtag.yaml`.

```yaml
substitutions:
  # Original MagTag: GDEW029T5/IL0373, with active-low BUSY.
  proof: "9918"

globals:
  - id: reverse_pixels
    type: bool
    initial_value: 'false'
  - id: speed_index
    type: uint8_t
    initial_value: '1'
  - id: animation_index
    type: uint8_t
    initial_value: '0'
  - id: panel_values
    type: std::string
    initial_value: '""'

esphome:
  name: esphome-magtag
  friendly_name: MagTag
  on_boot:
    priority: -100
    then:
      - output.turn_on: sensor_pixel_power
      - delay: 20ms
      - script.execute: start_animation
      - delay: 3s
      - script.execute:
          id: refresh_panel
          manual: false

esp32:
  board: adafruit_magtag29_esp32s2
  flash_size: 4MB
  framework:
    type: esp-idf

logger:
  level: INFO
  hardware_uart: USB_CDC

spi:
  clk_pin: GPIO36
  mosi_pin: GPIO35

i2c:
  sda: GPIO33
  scl: GPIO34
  frequency: 100kHz
  scan: true

motion:
  - platform: lis3dh
    address: 0x19
    accelerometer_range: 2G
    accelerometer_odr: 10Hz

sensor:
  - platform: motion
    type: acceleration_x
    id: accel_x
    name: Acceleration X
  - platform: motion
    type: acceleration_y
    id: accel_y
    name: Acceleration Y
  - platform: motion
    type: acceleration_z
    id: accel_z
    name: Acceleration Z
  - platform: adc
    pin: GPIO4
    id: battery_voltage
    name: Battery Sense Voltage
    attenuation: 12db
    samples: 16
    update_interval: 2s
    filters:
      - multiply: 2.0  # MagTag's onboard 1:1 divider
  - platform: adc
    pin: GPIO3
    id: ambient_light
    name: Ambient Light Signal
    attenuation: 12db
    samples: 16
    update_interval: 2s

font:
  - file: "gfonts://Roboto"
    id: panel_font
    size: 23
    glyphs: " +-.0123456789:ABGILMTVXYZaceghiklmnosty"

display:
  - platform: waveshare_epaper
    id: panel
    model: gdew029t5
    cs_pin: GPIO8
    dc_pin: GPIO7
    reset_pin: GPIO6
    busy_pin:
      number: GPIO5
      inverted: true
    rotation: 270°
    full_update_every: 1
    update_interval: never
    lambda: |-
      const int w = it.get_width();
      const int h = it.get_height();
      it.fill(COLOR_OFF);
      it.rectangle(2, 2, w - 4, h - 4, COLOR_ON);
      it.print(w / 2, 7, id(panel_font), COLOR_ON, TextAlign::TOP_CENTER, "MAGTAG ${proof}");
      size_t y = 36;
      const auto &values = id(panel_values);
      for (size_t start = 0; start < values.size(); y += 27) {
        const auto end = values.find('\n', start);
        it.print(w / 2, y, id(panel_font), COLOR_ON, TextAlign::TOP_CENTER,
                 values.substr(start, end == std::string::npos ? end : end - start).c_str());
        if (end == std::string::npos) break;
        start = end + 1;
      }

interval:
  # Poll the panel at most four times an hour, and never redraw the same text.
  - interval: 15min
    then:
      - script.execute:
          id: refresh_panel
          manual: false
  - interval: 10s
    then:
      - lambda: |-
          ESP_LOGI("magtag", "MAGTAG ${proof} X=%+.3fg Y=%+.3fg Z=%+.3fg VBAT=%.3fV LIGHT=%.3fV",
                   id(accel_x).state, id(accel_y).state, id(accel_z).state,
                   id(battery_voltage).state, id(ambient_light).state);

output:
  # This active-low rail powers both the NeoPixels and the light sensor.
  # Keep it on even when D stops the LEDs.
  - platform: gpio
    id: sensor_pixel_power
    pin:
      number: GPIO21
      inverted: true
  - platform: gpio
    id: speaker_enable
    pin: GPIO16
  - platform: ledc
    id: speaker_pwm
    pin: GPIO17

light:
  - platform: esp32_rmt_led_strip
    id: pixels
    pin: GPIO1
    num_leds: 4
    chipset: WS2812
    channel_colors: GRB
    default_transition_length: 0s
    restore_mode: ALWAYS_OFF
    effects:
      - addressable_lambda:
          name: Button Animation
          update_interval: 10ms
          lambda: |-
            static uint32_t last_frame = 0;
            static uint8_t phase = 0;
            static uint8_t last_mode = 0;
            const uint32_t now = millis();
            const uint8_t mode = id(animation_index);
            const uint16_t periods[] = {850, 420, 160};
            if (initial_run) {
              phase = 0;
            } else if (mode == last_mode) {
              if (now - last_frame < periods[id(speed_index)]) return;
              phase = (phase + (id(reverse_pixels) ? 11 : 1)) % 12;
            }
            last_frame = now;
            last_mode = mode;

            const Color rgb[] = {Color(255, 0, 0), Color(0, 255, 0), Color(0, 0, 255)};
            const uint8_t head = phase % 4;
            it.all() = Color::BLACK;
            if (mode == 0) {
              it[head] = rgb[phase / 4];
            } else if (mode == 1) {
              // Tail trails the head in either direction.
              const uint8_t tail = id(reverse_pixels) ? 1 : 3;
              it[head] = Color(255, 115, 0);
              it[(head + tail) % 4] = Color(100, 25, 0);
              it[(head + 2) % 4] = Color(42, 9, 0);
            } else {
              const Color rainbow[] = {
                Color(255, 0, 0), Color(255, 160, 0), Color(0, 255, 0), Color(0, 0, 255)
              };
              for (uint8_t i = 0; i < 4; ++i) it[(i + head) % 4] = rainbow[i];
            }

script:
  - id: refresh_panel
    parameters:
      manual: bool
    then:
      - lambda: |-
          static uint32_t last_refresh_ms = 0;
          const bool too_soon = !id(panel_values).empty() && millis() - last_refresh_ms < 10000u;
          if (too_soon) {
            if (manual) {
              ESP_LOGI("magtag", "MAGTAG ${proof}: refresh skipped (10s cooldown)");
              id(beep).execute(260);
            }
            return;
          }
          if (manual) {
            id(battery_voltage).update();
            id(ambient_light).update();
          }
          const auto line = [](float value, const char *format, float scale = 10.0f) -> std::string {
            if (!std::isfinite(value)) return "--";
            char text[16];
            // Avoid refreshing when a nearly zero reading changes sign.
            const float rounded = roundf(value * scale) / scale;
            snprintf(text, sizeof(text), format, rounded == 0.0f ? 0.0f : rounded);
            return text;
          };
          const auto text = "X " + line(id(accel_x).state, "%+.1f") +
                            " Y " + line(id(accel_y).state, "%+.1f") +
                            " Z " + line(id(accel_z).state, "%+.1f") + " g\n" +
                            "Batt: " + line(id(battery_voltage).state, "%.1f V") + "\n" +
                            "Light: " + line(id(ambient_light).state, "%.2f V", 100.0f);
          if (manual || text != id(panel_values)) {
            id(panel_values) = text;
            id(panel).update();
            last_refresh_ms = millis();
            ESP_LOGI("magtag", "MAGTAG ${proof}: %s refresh X=%+.3fg Y=%+.3fg Z=%+.3fg VBAT=%.3fV LIGHT=%.3fV",
                     manual ? "manual" : "automatic", id(accel_x).state, id(accel_y).state, id(accel_z).state,
                     id(battery_voltage).state, id(ambient_light).state);
            if (manual) id(beep).execute(1175);
          }
  - id: beep
    mode: restart
    parameters:
      hz: int
    then:
      - output.turn_off: speaker_enable
      - output.ledc.set_frequency:
          id: speaker_pwm
          frequency: !lambda return hz;
      - output.set_level:
          id: speaker_pwm
          level: 50%
      - output.turn_on: speaker_enable
      - delay: 75ms
      - output.turn_off: speaker_enable
      - output.turn_off: speaker_pwm

  - id: start_animation
    then:
      - light.turn_on:
          id: pixels
          brightness: 60%
          effect: Button Animation

binary_sensor:
  # MagTag A/B/C/D are left to right, active-low, with no external pull-ups.
  - platform: gpio
    id: direction_button
    pin:
      number: GPIO15
      mode: INPUT_PULLUP
      inverted: true
    filters:
      - delayed_on_off: 25ms
    on_click:
      - min_length: 25ms
        max_length: 799ms
        then:
          - script.execute:
              id: beep
              hz: 440
          - lambda: |-
              id(reverse_pixels) = !id(reverse_pixels);
              ESP_LOGI("magtag", "A direction: %s", id(reverse_pixels) ? "reverse" : "forward");
      - &refresh_hold
        min_length: 800ms
        max_length: 1h
        then:
          - script.execute:
              id: refresh_panel
              manual: true
  - platform: gpio
    id: speed_button
    pin:
      number: GPIO14
      mode: INPUT_PULLUP
      inverted: true
    filters:
      - delayed_on_off: 25ms
    on_click:
      - min_length: 25ms
        max_length: 799ms
        then:
          - script.execute:
              id: beep
              hz: 554
          - lambda: |-
              id(speed_index) = (id(speed_index) + 1) % 3;
              const char *speeds[] = {"slow", "medium", "fast"};
              ESP_LOGI("magtag", "B speed: %s", speeds[id(speed_index)]);
      - *refresh_hold
  - platform: gpio
    id: animation_button
    pin:
      number: GPIO12
      mode: INPUT_PULLUP
      inverted: true
    filters:
      - delayed_on_off: 25ms
    on_click:
      - min_length: 25ms
        max_length: 799ms
        then:
          - script.execute:
              id: beep
              hz: 659
          - lambda: |-
              id(animation_index) = (id(animation_index) + 1) % 3;
              const char *modes[] = {"RGB Chase", "Comet", "Rainbow"};
              ESP_LOGI("magtag", "C animation: %s", modes[id(animation_index)]);
      - *refresh_hold
  - platform: gpio
    id: stop_button
    pin:
      number: GPIO11
      mode: INPUT_PULLUP
      inverted: true
    filters:
      - delayed_on_off: 25ms
    on_click:
      - min_length: 25ms
        max_length: 799ms
        then:
          - script.execute:
              id: beep
              hz: 784
          - if:
              condition:
                light.is_on: pixels
              then:
                - light.turn_off: pixels
                - logger.log:
                    level: INFO
                    format: "D animation: stopped"
              else:
                - script.execute: start_animation
                - logger.log:
                    level: INFO
                    format: "D animation: restarted"
      - *refresh_hold
```

Three parts of that are worth a second look.

**The display never updates on its own.** `update_interval: never` means ESPHome will
not touch the panel, and a 15 minute `interval:` calls a script that redraws only when
the text has actually changed. E-ink costs about a second and a half per refresh and
has a finite number of them in it, so redrawing because the third decimal of a voltage
moved is a bad trade. Holding any of the four buttons for 800 ms asks for a redraw
right now, with a 10 second cooldown and a beep either way: 1175 Hz means it drew,
260 Hz means you asked too soon.

**The panel lambda draws one string.** Everything the display shows comes from a single
`panel_values` global that the refresh script builds and splits on newlines. It means
the formatting lives in one place, in the script, rather than being scattered through
the drawing code.

**All four buttons share their long press.** The `&refresh_hold` anchor on the first
button is referenced as `*refresh_hold` by the other three. A short tap still does
whatever that button does, and a hold does the same thing everywhere. YAML anchors are
not something I reach for often, but four copies of the same block would have been
worse.

Last small thing: `proof` near the top is a four digit number I change on every build,
and it gets printed both on the screen and in the logs. It looks silly until the first
time a flash goes through, the panel keeps showing the old image because e-ink needs no
power to hold it, and you cannot tell what is actually running. The marker answers that
in one glance.

### Building it with Docker

No ESPHome install, no Python environment, no PlatformIO. Put the YAML in an otherwise
empty directory and run two commands:

```bash
docker run --rm -v "${PWD}":/config ghcr.io/esphome/esphome:2026.11.1 config esphome-magtag.yaml
```

```bash
docker run --rm -v "${PWD}":/config ghcr.io/esphome/esphome:2026.11.1 compile esphome-magtag.yaml
```

`config` checks the schema and resolves the substitutions. It is fast, and it will not
catch a mistake in the C++ inside the display lambda -- only `compile` will, so do not
treat a clean `config` as good news. The first `compile` downloads PlatformIO and the
whole ESP-IDF toolchain into `.esphome/` next to the YAML, which is a few hundred
megabytes and several minutes. After that it is cached in that directory.

About that tag. There is a `:stable` tag, and a `:latest` that points at the same
image, so `ghcr.io/esphome/esphome:stable` is always the current release. I pinned
`2026.11.1` above on purpose, because the display driver changes in the very next
release -- that is the rest of this post -- and a config whose toolchain moves
underneath it is not one you can come back to in a year. To find the version behind a
tag, ask the image:

```bash
docker run --rm ghcr.io/esphome/esphome:stable version
```

It printed `2026.11.1` on the day I wrote this, which is where the tag in those two
commands came from. The [releases page][releases] is the other way to look. If you
want to run ahead, `:beta` and `:dev` are published too.

What you want when it finishes is the merged image:

```
.esphome/build/esphome-magtag/build/firmware.factory.bin
```

**There is nothing to copy out of the container.** That is what the `-v
"${PWD}":/config` does: the container writes into your own directory, so when it
exits, `.esphome/` is sitting next to the YAML and the image is a normal file you
own. `--rm` throws away the container, not the build. That path above is relative to
the directory you ran `docker run` from, so this works from the same shell:

```bash
ls -l .esphome/build/esphome-magtag/build/firmware.factory.bin
```

Not `firmware.ota.bin`, which is beside it. That one is the application alone, meant
for over the air updates. The factory image has the bootloader and the partition table
in it, which is what a first install over USB needs.

If you would like a friendlier version of all this, with the ESPHome dashboard running
in a container and screenshots of every step, I wrote one up for a different board in
[cyd-esphome-lvgl-opensprinkler][cyd].

### Flashing it

Here is the catch that shapes this section: **Docker cannot see your USB port on a
Mac.** The container builds the image; writing it to the board happens outside. Two
ways, and the first is easier than it sounds.

The browser way. Open [web.esphome.io][web] in Chrome or Edge, hold **BOOT0**, tap
**RESET**, release **BOOT0**, connect, and hand it the `firmware.factory.bin` the
build left in `.esphome/`. That BOOT0 dance puts the ESP32-S2 in its ROM downloader,
which is what a first install needs.

The command line way, run on the machine the board is plugged into, from that same
directory:

```bash
IMAGE=.esphome/build/esphome-magtag/build/firmware.factory.bin
PORT=/dev/cu.usbmodem1101   # yours will differ
esptool --chip esp32s2 --port "$PORT" write-flash 0x0 "$IMAGE"
```

The port is `/dev/cu.usbmodem*` on macOS and usually `/dev/ttyACM0` on Linux, where
you probably need to be in the `dialout` group. Note the hyphen in `write-flash`;
esptool v5 renamed it from `write_flash`. Look for `Hash of data verified` at the end.

If the board is plugged into a different machine than the one that built it, that
single file is all you have to move -- `scp` it across, or open
[web.esphome.io][web] on the machine with the board and point it at a copy.

And then the sentence I wish somebody had put in bold for me. **A verified write is not
a running application.** The panel will happily keep showing the previous image, with
or without power, and the board can sit in the ROM downloader after a perfectly good
flash. Do not reflash. Tap RESET with BOOT0 released, and look for the build marker.

For logs you do not need ESPHome at all, only pyserial:

```bash
python3 -m serial.tools.miniterm "$PORT" 115200
```

Quit with `Ctrl+]`. Within ten seconds or so you get a line like this:

```text
MAGTAG 2899 X=+0.036g Y=+0.913g Z=-0.317g VBAT=4.204V LIGHT=0.187V
```

### The timeout that was not a timeout

Everything worked, and ESPHome logged an error on every single refresh:

```text
[E][waveshare_epaper:162]: Timeout while displaying image!
```

The panel drew. The text was correct. The error came anyway, every time, which is the
most annoying kind of bug because nothing is broken except your confidence.

The cause turned out to be arithmetic. The `GDEW029T5` model in ESPHome's
`waveshare_epaper` component inherits a **1000 ms** deadline for the panel to finish.
BUSY on this panel is active low, and I measured it releasing after **1535 ms**. There
was never a chance. For a second opinion, [GxEPD2][gxepd2] budgets about 2100 ms for
the same panel with the same waveform, so if anything 1535 ms is on the quick side.

The tempting fix is to flip `inverted:` on the BUSY pin, because that makes the error
go away. It also makes the driver stop waiting for the panel at all, which is not a
fix, it is a mute button. The inversion is correct.

What I did instead was a small external component that keeps the stock initialisation,
lookup table and waveform, and replaces only the wait: it polls BUSY from the scheduler
with a 5 second deadline, reports success only after BUSY actually releases, and on a
timeout leaves the panel alone and hardware resets it at the next redraw instead of
marking the display dead forever. I tested the recovery path by setting the deadline to
500 ms on purpose, watching it fail, and then triggering a redraw by hand to watch it
come back without rebooting the board.

That component is not in this post, and it is not published anywhere. It leans on
protected members of the stock driver, so it is pinned with an `#error` to exactly the
ESPHome version I built against. That is a fine thing to have on my own bench and a
terrible thing to hand to somebody else.

Then came the good part. I had a one line patch for upstream ready, the model
overriding the deadline, clean against the tree. Before opening the issue I went to
check whether anyone had reported it, which is the step I almost skipped.

[esphome/esphome#22141][pr] had already been merged. It adds this exact panel to the
newer `epaper_spi` platform as `goodisplay-gdew029t5-2.9`, and that driver waits for
BUSY without blocking, which is the real fix rather than the bigger number I was about
to propose. `waveshare_epaper` is being retired. The patch went in the bin, which is
the best possible outcome for a patch.

It merged on 25 November, after 2026.11.1 shipped, so it arrives in **2026.12**. When
it does, the display block becomes:

```yaml
display:
  - platform: epaper_spi
    model: goodisplay-gdew029t5-2.9
    id: panel
```

with the same pins underneath and BUSY still inverted. Until then, on 2026.11.x, the
error in the log is cosmetic. The panel draws, the data is right, and you can ignore it
-- now that you know why it is there.

### Talking to Home Assistant

Everything above is offline on purpose. To put the board on the network, add this:

```yaml
wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

api:
  encryption:
    key: !secret api_key

ota:
  - platform: esphome
    password: !secret ota_password
```

Nothing else changes. Every sensor in the config already carries a `name:`, so the
three acceleration axes, the battery voltage and the light reading arrive in Home
Assistant as their own entities, the four buttons as binary sensors, and the NeoPixels
as a light you can set from an automation. There is no custom integration to install
and no YAML on the Home Assistant side. Once `api:` is in, `esphome run` does every
later update over the air, so the BOOT0 dance is a one time cost.

I have to be honest about the limits of that paragraph: the build I flashed and tested
had no network in it, so I am describing what ESPHome does rather than something I
watched happen on this board. There is also a real reason to care here. The stock
driver's wait is synchronous -- it blocks for the better part of two seconds, and I
could see it in the logs as a scheduler warning. A connected device does not enjoy
that. It is one more argument for being on the 2026.12 driver.

### Things I would not have guessed

**One pin, two jobs.** GPIO21 is active low and powers the NeoPixels *and* the light
sensor. Turn it off to darken the LEDs and the light reading goes to zero with them.
The way to stop the pixels is to send them black and leave the rail alone.

**Those readings are not what they look like.** The light sensor reports a voltage, not
lux. Battery sense is the divider on the board, which is neither the USB supply nor a
charge percentage. Both are useful as relative numbers and neither is calibrated.

**Slow display, fast sensing.** The panel checks four times an hour, the log line comes
every ten seconds, and the button is there for when you want to see it now. Separating
those cadences was the thing that made the device feel finished.

### What I would tell myself at the start

Measure the thing before you change the number. The whole e-paper detour was ten
minutes of actual work once I knew that BUSY released at 1535 ms, and a good while
before that spent on theories about polarity.

And go and look for who else hit it, before writing the patch rather than after. The
fix I needed had been merged three weeks earlier by somebody who understood the
hardware better than I did.

Claude helped me with this one, from the first pin map to this write-up, and deserves a
good deal of the credit for how quickly it came together.

If something here was not well described, don't be shy about reaching out.

Enjoy!

<style>
/* The 2016 theme collapses table borders but never draws any, so a table reads as
   floating columns. Scoped here rather than touching the vendored theme. */
.post table {
    border-collapse: collapse;
    width: 100%;
    margin: 1.75rem 0;
    font-size: 0.92rem;
    line-height: 1.5;
}
.post table th {
    padding: 0.4rem 0.9rem 0.5rem 0;
    text-align: left;
    font-weight: 700;
    font-size: 0.78rem;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    color: #666;
    border-bottom: 2px solid #999;
    white-space: nowrap;
}
.post table td:nth-child(2) code { margin-right: 0.15rem; }
.post table td {
    padding: 0.55rem 0.9rem 0.55rem 0;
    vertical-align: top;
    border-bottom: 1px solid #e4e4e4;
}
.post table th:last-child,
.post table td:last-child { padding-right: 0; }
.post table td:first-child {
    font-weight: 600;
    white-space: nowrap;
    color: #222;
}
.post table tbody tr:nth-child(even) td { background: #fafafa; }
/* The theme paints inline code orange, which is too loud for a column of pins. */
.post table code {
    color: #333;
    background: rgba(0, 0, 0, 0.06);
    padding: 0.1em 0.4em;
    font-size: 0.88em;
    white-space: nowrap;
}
@media (max-width: 600px) {
    .post table { display: block; overflow-x: auto; }
    .post table td:first-child { white-space: normal; }
}
</style>

{{< copy-buttons >}}
{{< collapse-code >}}

[magtag]: https://www.adafruit.com/product/4800 "Adafruit MagTag"
[pinout]: https://learn.adafruit.com/adafruit-magtag/pinouts "Adafruit MagTag pinouts"
[esphome]: https://esphome.io/ "ESPHome"
[gist]: https://gist.github.com/flavio-fernandes/b1faaec30cb121e8eee190323fa54b30 "esphome-magtag.yaml"
[cyd]: https://github.com/flavio-fernandes/cyd-esphome-lvgl-opensprinkler "CYD ESPHome + LVGL + OpenSprinkler"
[web]: https://web.esphome.io/ "ESPHome Web"
[pr]: https://github.com/esphome/esphome/pull/22141 "[epaper_spi] Add Good Display GDEW029T5 2.9 inch mono model"
[releases]: https://github.com/esphome/esphome/releases "ESPHome releases"
[gxepd2]: https://github.com/ZinggJM/GxEPD2/tree/master/src/epd "GxEPD2 e-paper drivers"
