# ispu-node

ispu-node is simulated ESP32 air quality monitor. It classifies PM2.5 right now, forecasts class three hours ahead with small model on the chip, and shows both on Node-RED dashboard.

We made it for final assignment of digital literacy course at Universitas Negeri Surabaya. It supports SDG 3 on health, SDG 11 on cities, and SDG 13 on climate action. All of it runs without hardware, and if you'd like a quick look first, you're welcome to try circuit in [Wokwi project](https://wokwi.com/projects/481313548617739265).

## Understanding the goal

Official air quality stations are few, so many schools and neighborhoods have no local data. Small sensor node could help fill that gap, but only if it turns raw numbers into clear class and warns people in time.

We built that node in simulation. Every 2 seconds the ESP32 reads temperature, humidity, PM2.5, and gas level. It sets current class from Indonesian ISPU limits, and then it switches LEDs, buzzer, and servo vent to match.

Small random forest on chip forecasts class three hours ahead. Forecast is advice only. The gain is modest, since it beats the guess "same class as now" by just 0.6 points, at 0.741 against 0.735 accuracy.

## Running the simulation

Wokwi runs simulation in cloud, so you'll need free Wokwi account. Free plan allows 50 minutes of simulation in a rolling 30 days, and each session ends after 5 minutes.

You'll also need `just`, [PlatformIO](https://platformio.org/) for the `pio` command, [uv](https://docs.astral.sh/uv/), and Node.js with npm. Nix users can get all of them from the optional `devenv shell`.

1. Create a token at [wokwi.com/dashboard/ci](https://wokwi.com/dashboard/ci), then export it.

    ```bash
    export WOKWI_CLI_TOKEN=YOUR_TOKEN
    ```

    When `SECRETSPEC_PROVIDER` is set, the `justfile` runs the Wokwi CLI through [SecretSpec](https://secretspec.dev/). The `devenv shell` sets it to the Bitwarden provider, `bw://`, and bundles SecretSpec. If you'd rather use your exported variable, set the provider to `env`, for example `SECRETSPEC_PROVIDER=env just scenario haze`.

2. Download the Wokwi CLI. This recipe fetches the Linux x64 build into `~/.wokwi/bin`.

    ```bash
    just wokwi-install
    ```

3. Build firmware and run haze scenario. PM2.5 potentiometer moves to 0.85 of its travel and reads 255 µg/m³.

    ```bash
    just scenario haze
    ```

    The run should end with lines like these.

    ```text
    AIR=BERBAHAYA FORECAST3H=BERBAHAYA pm25=255.0 gas=0 gas_adc=0 trend=0.00 temp=30.0 hum=90.0
    [Haze is classified BERBAHAYA and the alarm path runs] Expected text matched: "AIR=BERBAHAYA"
    [Haze is classified BERBAHAYA and the alarm path runs] expect-pin esp:27 == 1
    [Haze is classified BERBAHAYA and the alarm path runs] expect-pin esp:25 == 0
    [Haze is classified BERBAHAYA and the alarm path runs] Scenario completed successfully
    ```

    The red LED on pin 27 is on, and the green LED on pin 25 is off.

Run `just test` for the three quick scenarios, `clean-air`, `moderate-air`, and `haze`. The MQTT test is `just scenario mqtt-roundtrip`, and it takes about 4.5 minutes, which is close to the 5 minute session limit.

## Opening the dashboard

Node-RED shows readings from telemetry topic and sends your mute switch to command topic. Start it with this command, then open [localhost:1880/dashboard](http://localhost:1880/dashboard/).

```bash
just dashboard
```

The widgets move only while a simulation runs, so please start `just scenario mqtt-roundtrip` in a second terminal. The **Mute alarm** switch sends `mute` or `unmute` to the device.

## Retraining the model

Run `just setup` once, then `just train`. The script downloads the UCI Beijing Multi-Site Air Quality data and trains the forest. It writes the C header `firmware/include/air_model.h` and saves the scores to `ml/reports/metrics.json`. Rebuild with `just build` to put new model in firmware.

## Finding your way around

| Folder       | What it holds                                                                      |
| :----------- | :--------------------------------------------------------------------------------- |
| `firmware/`  | ESP32 code (`src/main.cpp`), the Wokwi circuit (`diagram.json`), and the scenarios |
| `ml/`        | Training script and evaluation scores                                              |
| `dashboard/` | The Node-RED flow and its settings                                                 |
| `LICENSES/`  | License texts for the REUSE specification                                          |

Run `just --list` to see every command.

## Knowing the limits

- Two potentiometers stand in for PM2.5 and gas sensors, so no real sensor was tested.
- The model learned from Beijing data and has not seen Indonesian data, so its scores only demonstrate the method.
- One demo hour lasts 6 seconds, because the model learned from hourly data. A real node would read once per hour.
- The simulation sends readings to the public broker `broker.hivemq.com`. The topic names are in the public code, so anyone who reads them can mute the alarm. Real use needs a private broker with TLS.

## Credits and license

Built by Tri Rianto Utomo (`@shuretokki`), Maliq Rafaldo (`@maling1326`), Dhani Rakha Aditya Rahma (`@justnewbie16`), Syauqi Ihsan Ramadhan (`@Sir01ok`), and Carmelio Sifandra Amiano (`@LiloL-Kill-CS`).

The code is under the Apache License 2.0, and the full text is in `LICENSE`. Run `reuse lint` to check the license data.

The training data is Chen, S. (2017), [Beijing Multi-Site Air Quality](https://doi.org/10.24432/C5RK5G), UCI Machine Learning Repository, under CC BY 4.0.
