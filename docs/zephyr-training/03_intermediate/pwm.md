---
sidebar_position: 14
description: "PWM on Zephyr: what period, pulse and duty cycle mean, how Zephyr puts LEDs on the ESP32-S3's LEDC controller, and a Light page where two buttons dim LED1 and LED2."
---

# PWM

So far the board's LEDs were only on or off. PWM lets you dim them. In this lesson you see what PWM does, how Zephyr describes a PWM LED in the devicetree, and you add a **Light** page to the hands-on app: **BN1** makes LED1 and LED2 brighter, **BN2** makes them dimmer.

<LessonMeta time="about 30 minutes" need="the EFZ, its LCD and a USB cable" before="SD Card" beforeHref="/docs/zephyr-training/intermediate/sd-card" />

:::info
Reference: [Zephyr PWM API](https://docs.zephyrproject.org/latest/hardware/peripherals/pwm.html).
:::

<br/>

---

## What PWM does

A pin can only be high or low. PWM (pulse-width modulation) switches it on and off very fast, here a thousand times a second:

- the **period** is one on-and-off. 1 ms is 1 kHz.
- the **pulse** is the time it stays on inside one period.
- the **duty cycle** is pulse divided by period.

At 10 % the LED is on a tenth of the time and looks dim. At 100 % it never switches off. Your eye can't see the switching, only the average.

![Square waves at 10, 50 and 100 percent duty cycle, with the pulse and the 1 ms period marked by arrows on the 50 percent wave, and an LED that gets brighter from row to row](/img/pwm/01-duty-cycle.jpg)

*The longer the pulse inside each period, the brighter the LED looks.*

<br/>

---

## The LED controller on the ESP32-S3

The ESP32-S3 has a PWM controller made for LEDs, called **LEDC**: eight channels and four timers. It's in Zephyr's chip file, disabled until a board or an overlay turns it on:

```dts title="zephyr/dts/xtensa/espressif/esp32s3/esp32s3_common.dtsi (excerpt)"
ledc0: ledc@60019000 {
    compatible = "espressif,esp32-ledc";
    reg = <0x60019000 DT_SIZE_K(4)>;
    #pwm-cells = <3>;
    clocks = <&clock ESP32_LEDC_MODULE>;
    status = "disabled";
};
```

`#pwm-cells = <3>` means every LED that uses it gives three values: channel, period and polarity.

<br/>

---

## How Zephyr does it

**In the devicetree.** Espressif's own WROVER kit, in Zephyr's board folder, puts its LEDs on LEDC with a `pwm-leds` node:

```dts title="zephyr/boards/espressif/esp_wrover_kit/esp_wrover_kit_procpu.dts (excerpt)"
pwmleds {
    compatible = "pwm-leds";

    pwm_led_red: pwm_led_0 {
        label = "Red PWM LED";
        pwms = <&ledc0 0 PWM_HZ(100) PWM_POLARITY_NORMAL>;
    };

    pwm_led_green: pwm_led_1 {
        label = "Green PWM LED";
        pwms = <&ledc0 1 PWM_HZ(100) PWM_POLARITY_NORMAL>;
    };
    ...
};
```

The `pwms` line is the key part: the controller, the channel, the period and the polarity. The period is in nanoseconds; `PWM_HZ()`, `PWM_MSEC()` and `PWM_USEC()` do the conversion. The pin settings then connect each channel to its pin:

```dts title="zephyr/boards/espressif/esp_wrover_kit/esp_wrover_kit-pinctrl.dtsi (excerpt)"
ledc0_default: ledc0_default {
    group1 {
        pinmux = <LEDC_CH0_GPIO0>,
                 <LEDC_CH1_GPIO2>,
                 <LEDC_CH2_GPIO4>;
        output-enable;
    };
};
```

**In C.** Zephyr's sample that fades LEDs, `zephyr/samples/basic/fade_led`, reads those lines with `PWM_DT_SPEC_GET`:

```c title="zephyr/samples/basic/fade_led/src/main.c (excerpt)"
#define PWM_LED_ALIAS(i) DT_ALIAS(_CONCAT(pwm_led, i))
...
static const struct pwm_dt_spec pwm_leds[] = {LISTIFY(MAX_LEDS, PWM_LED, ())};
```

It fills a small struct from Zephyr's PWM header, with everything the devicetree line said:

```c title="zephyr/include/zephyr/drivers/pwm.h (excerpt)"
struct pwm_dt_spec {
    /** PWM device instance. */
    const struct device *dev;
    /** Channel number. */
    uint32_t channel;
    /** Period in nanoseconds. */
    uint32_t period;
    /** Flags. */
    pwm_flags_t flags;
};
```

And one call sets the brightness. `pwm_set_pulse_dt()` takes the struct and a pulse width in nanoseconds, from `0` (off) to the full `period` (fully on). The sample cuts the period into 50 steps and walks up and down to fade:

```c title="zephyr/samples/basic/fade_led/src/main.c (excerpt)"
steps[i] = pwm_leds[i].period / NUM_STEPS;
...
ret = pwm_set_pulse_dt(&pwm_leds[i], pulse_widths[i]);
```

So the whole recipe is one devicetree line, one struct and one call.

<br/>

---

## Our module: the Light page

The same recipe goes into a new module in the hands-on app. The brightness follows two buttons instead of fading by itself, and the LCD shows the level.

```text
efz-handson/app/src/modules/light/
├── CMakeLists.txt
├── Kconfig
├── light.c        PWM and the buttons
└── light_page.c   the LCD page
```

Like the SD card module, it brings its own build files, and the app needs one line in each of its own:

```cmake title="efz-handson/app/src/modules/light/CMakeLists.txt"
target_sources(app PRIVATE
  light.c
  light_page.c
)
```

```cmake title="efz-handson/app/CMakeLists.txt (excerpt)"
add_subdirectory_ifdef(CONFIG_APP_MODULE_LIGHT src/modules/light)
```

```kconfig title="efz-handson/app/Kconfig (excerpt)"
rsource "src/modules/light/Kconfig"
```

The module's switch turns on PWM and the input system for the buttons:

```kconfig title="efz-handson/app/src/modules/light/Kconfig"
config APP_MODULE_LIGHT
    bool "LED brightness with PWM (BN1/BN2)"
    default y
    select PWM
    select INPUT
    select PINCTRL_NON_STATIC
```

### The overlay

The overlay does what the WROVER kit does, for our two LEDs: LED1 on GPIO46 is channel 0, LED2 on GPIO45 is channel 1. The period is `PWM_MSEC(1)`, so 1 kHz: far too fast for the eye to see, and the controller still has plenty of fine steps for the very short pulses at the dim end.

```dts title="efz-handson/app/boards/efz_esp32s3_procpu.overlay (excerpt)"
/* LED1 (GPIO46) and LED2 (GPIO45) on the LEDC PWM controller, 1 kHz. */
#include <zephyr/dt-bindings/pwm/pwm.h>

/ {
    pwmleds {
        compatible = "pwm-leds";

        pwm_led1: pwm_led1 {
            pwms = <&ledc0 0 PWM_MSEC(1) PWM_POLARITY_NORMAL>;
            label = "PWM LED1";
        };

        pwm_led2: pwm_led2 {
            pwms = <&ledc0 1 PWM_MSEC(1) PWM_POLARITY_NORMAL>;
            label = "PWM LED2";
        };
    };
};

&pinctrl {
    ledc0_default: ledc0_default {
        group1 {
            pinmux = <LEDC_CH0_GPIO46>,
                 <LEDC_CH1_GPIO45>;
            output-enable;
        };
    };
};

&ledc0 {
    pinctrl-0 = <&ledc0_default>;
    pinctrl-names = "default";
    status = "okay";
    #address-cells = <1>;
    #size-cells = <0>;

    channel0@0 {
        reg = <0x0>;
        timer = <0>;
    };

    channel1@1 {
        reg = <0x1>;
        timer = <0>;
    };
};
```

### The code

The same struct as in the sample, one per LED, found by their labels:

```c title="efz-handson/app/src/modules/light/light.c (excerpt)"
static const struct pwm_dt_spec leds[] = {
    PWM_DT_SPEC_GET(DT_NODELABEL(pwm_led1)),
    PWM_DT_SPEC_GET(DT_NODELABEL(pwm_led2)),
};
```

`set_pulse()` makes the sample's call once for each LED. `set_level()` turns a percentage into a pulse width, then sends the level to the LCD and the log:

```c title="efz-handson/app/src/modules/light/light.c (excerpt)"
static void set_pulse(uint32_t pulse)
{
    for (size_t i = 0; i < ARRAY_SIZE(leds); i++) {
        pwm_set_pulse_dt(&leds[i], pulse);
    }
}

static void set_level(int percent)
{
    /* Eyes see brightness on a curve: 50 % duty looks almost full on */
    set_pulse((uint32_t)(leds[0].period * powf(percent / 100.0f, 2.2f)));
    level = percent;
    lcd_show_light(level);
    LOG_INF("brightness %d %%", level);
}
```

**Why `powf(..., 2.2f)`?** Our eyes see changes in dim light much better than in bright light. With a straight line from percent to pulse, the top half of the scale would all look about the same. Raising the level to the power 2.2 spreads the steps out, so every press looks like a real change.

The buttons come in through the input system, as in earlier lessons. BN1 adds 10 % and stops at 100, BN2 takes 10 away and stops at 0:

```c title="efz-handson/app/src/modules/light/light.c (excerpt)"
static void on_key(struct input_event *evt, void *user_data)
{
    if (evt->type != INPUT_EV_KEY || !evt->value) {
        return;
    }

    k_mutex_lock(&light_lock, K_FOREVER);
    if (active && evt->code == INPUT_KEY_0) {        /* BN1 */
        set_level(MIN(level + STEP, 100));
    } else if (active && evt->code == INPUT_KEY_1) {    /* BN2 */
        set_level(MAX(level - STEP, 0));
    }
    k_mutex_unlock(&light_lock);
}
INPUT_CALLBACK_DEFINE(NULL, on_key, NULL);
```

The page in `light_page.c` shows the percentage in big numbers with a bar under it, and adds itself to the LCD as page 4, in yellow.

### Recap

| What | Where |
|---|---|
| `pwms = <&ledc0 channel period polarity>` + `LEDC_CHn_GPIOx` pin | devicetree: one line per LED, plus its pin |
| `PWM_DT_SPEC_GET(node)` → `struct pwm_dt_spec` | device, channel, period and flags, ready for C |
| `pwm_set_pulse_dt(&spec, 0 … period)` | `0` is off, the full period is fully on |

![Recap card over the editor: what PWM needs in Zephyr, one pwms line and pin per LED, PWM_DT_SPEC_GET into struct pwm_dt_spec, and pwm_set_pulse_dt from 0 to the full period](/img/pwm/02-recap.jpg)

*The recap from the video: one devicetree line, one struct, one call.*

<br/>

---

## Build, flash and dim

<BoardTabs>
<BoardTab value="esp32s3_devkitc" unsupported="the DevKitC has no plain LED1/LED2 or LCD, and the EFZ hands-on workspace (app, LCD, board files) is built for the EFZ-ESP32S3." />
<BoardTab value="efz_esp32s3">

From `efz-handson-ws`:

```bash
west build -p -b efz_esp32s3/esp32s3/procpu efz-handson/app
west flash
west espressif monitor
```

The build output shows CMake going into `src/modules/light` and compiling `light.c` and `light_page.c`.

On the board, press **BOOT** until the LCD shows the **Light** page. The LEDs start at 30 %:

- **BN1**: brighter, step by step, up to 100 %
- **BN2**: dimmer, back down to 0 %

The monitor prints each step:

```text
<inf> light: brightness 30 %
<inf> light: brightness 40 %
<inf> light: brightness 50 %
...
<inf> light: brightness 100 %
```

</BoardTab>
</BoardTabs>

<br/>

---

## Your turn

Right now the brightness jumps to the new level on every press. Make it **glide** there instead, over about a fifth of a second, like `fade_led` does: when the level changes, step the pulse from the old value to the new one with a `k_work_delayable`. It works when one press on BN1 fades smoothly up to the next level.
