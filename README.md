![EPrices Header](eprices_header_image.png)

# EPrices

An ESPHome-based ESP32 firmware that fetches **day-ahead electricity spot prices**
from the public [Energy-Charts API](https://api.energy-charts.info) and exposes
them as Home Assistant sensors — with no cloud subscription, no API token, and
no external dependencies beyond your WiFi network.

All core logic runs entirely on the ESP32 — midnight bridge, boot recovery,
retry scheduling, and NVS persistence are all on-device. No external Home
Assistant automations are required for any core functionality.

---

## Features

- Fetches **15-minute resolution** spot prices for **today** and **tomorrow**
- Automatically applies your **provider fee** and **VAT rate** to raw €/MWh prices —
  with **separate fee configuration for negative spot prices**
- Exposes **96 per-day price points** plus **hourly averages** as JSON text sensors
  for use in HA automations and dashboards
- **NVS persistence** — prices survive device reboots without re-fetching
- **Midnight bridge** — tomorrow's data automatically becomes today at 00:00, fully on-device
- **Auto-retry logic** — up to 26 HTTP fetch attempts per day for today and up to
  12 scheduled attempts plus 30-minute self-heal for tomorrow, with a **120-second
  stuck-fetch watchdog** that unblocks retries after TCP-level stalls
- **Automatic fallback source** — if the primary Energy-Charts API is unreachable
  (it can return HTTP 503 for days around holidays), the device automatically
  switches to the `spot.56k.guru` ENTSO-E mirror and keeps publishing prices.
  The primary always wins whenever it is reachable
- **Correct "tomorrow" anchor** — the Tomorrow current/next sensors resolve
  "the same local time tomorrow" with an offset-verified calculation instead
  of `mktime()`, so they stay correct on both DST transition nights
- **Force buttons always fetch from API** — "Force Today's Update" and "Force
  Tomorrow's Update" clear the NVS cache before fetching, guaranteeing a real
  HTTP call regardless of what is stored locally
- **Task watchdog stability** — watchdog timeout increased to 40s, idle task checking disabled;
  periodic `yield()` calls and optimised JSON building prevent spontaneous reboots during
  heavy parsing when full price data arrives (~13:55)
- **DST-safe** — all price indexing uses UNIX timestamps and binary search; tomorrow date arithmetic uses calendar-day increment (DST-safe on spring-forward and fall-back nights); fall-back day (25-hour) hourly averages include all hour blocks
- **Staleness detection** — `Today Current Price Status` shows `Stale` if stored date mismatches today
- **Tomorrow live sensors** evaluate at same local time tomorrow via calendar-day increment — DST-correct on transition nights
- Supports **any Energy-Charts bidding zone** (SI, DE-LU, AT, FR, HR, HU and more)
- Full **diagnostic sensor suite** — NVS status, fetch attempts, API fetch times,
  data loaded times, WiFi signal, human-readable bucketed uptime (one HA logbook
  entry per hour / day / month — no per-minute churn)
- All fee and VAT settings configurable via `secrets.yaml` — **no code changes needed**

---

## Hardware

- **ESP32** development board (tested on `esp32dev` - Wemos D1 Mini ESP32)
- ESPHome with **`esp-idf` framework** (required for NVS flash support)
- **ESP32 chip revision v3.1 or newer** (required since v1.4.1) — the firmware
  declares `minimum_chip_revision: "3.1"`, and both the ESP-IDF bootloader and
  the OTA updater refuse a chip older than the image's minimum revision. Check
  the `ESP32 Chip: ESP32 revX.Y` line in the boot log.

> **Note on ESP32 variants:** EPrices is compiled and tested on the original
> dual-core ESP32 (`esp32dev`). It also runs on ESP32-S3 with a one-line board
> change. Single-core variants (ESP32-C3, S2, C6) are supported by ESPHome and
> will compile correctly — FreeRTOS simply schedules all tasks on the single
> core without any code changes required.
>
> **v1.4.1 build options:** `esp32:` → `framework:` → `advanced:` sets
> `minimum_chip_revision: "3.1"` and `sram1_as_iram: true`. These apply to the
> original ESP32 only — when switching `board:` to ESP32-S3, C3, S2 or C6, delete
> the whole `advanced:` block, because ESPHome rejects `minimum_chip_revision` on
> non-ESP32 variants. `sram1_as_iram` additionally needs an ESP-IDF v5.1+
> bootloader, and OTA updates do not replace the bootloader.
>
> **Measured result (v1.4.0 → v1.4.1):** Flash 1,028,291 → 1,026,067 B (−2,224 B);
> IRAM region 131,072 → 172,032 B (+40 KiB), usage 58.93 % → 44.63 %, free
> 53,825 → 95,261 B; DRAM region unchanged at 180,736 B and **no heap was lost**
> (runtime free heap 180,476 → 180,504 B) — SRAM1 was previously reserved for the
> bootloader, not for the app heap. Verified on-device: `ESP32 Chip: ESP32 rev3.1`,
> both optimization warnings gone, NVS `96 entries for 20261011` and
> `96 entries for 20261012`, `safe_mode` reports a successful boot.
>
> **Warning cleanup (v1.4.1):** the 16 `-Wformat-truncation` /
> `-Wformat-overflow` warnings that the v1.4.0 build emitted have been eliminated,
> and the final v1.4.1 build log confirms a **warning-free compile** — the only
> warning left is ESPHome's own `Bundle contains secrets` notice about the
> remote-build bundle. All 12 `sprintf` calls in lambdas became bounded
> `snprintf`, and 22 `char[]` buffers were widened to GCC's worst-case output
> width (counters 8 → 12, `YYYYMMDD` dates 9 → 34, timestamps 20 → 32 and
> 20 → 24, `HH:MM` 6 → 24 / 6 → 16). Compile-time only — no published value,
> entity or NVS changes. Do not shrink these buffers back: the warnings return
> with them.

---

## Files

| File | Purpose |
|---|---|
| `eprices.yaml` | Main ESPHome configuration |
| `eprices_nvs.h` | NVS helper — save/load price arrays to ESP32 flash |
| `secrets.yaml` | Placeholder template only (placeholders, no real values) — copy it, fill in your own values, and never commit your real secrets |
| `CHANGELOG.md` | Complete sensor and entity ID reference |
| `VERSION.md` | Version history and release notes |
| `ENTSO-E-PRICES-MIGRATION.md` | Optional — migration guide from the predecessor project |
| `eprices-install-log.txt` | v1.4.1 build + OTA log — warning-free compile and the final size report |
| `eprices-install-log-v1.4.0.txt` | v1.4.0 build + OTA log — the "before" size report (16 format warnings) |
| `eprices-device-log.txt` | v1.4.1 post-OTA boot log — verification evidence |
| `eprices-device-log-v1.4.1-precleanup.txt` | v1.4.1 boot log of the intermediate build (framework options only, before the warning cleanup) |
| `eprices-device-log-v1.4.0.txt` | v1.4.0 pre-optimization boot log — the "before" baseline (still shows the two ESPHome optimization warnings) |


---

## Installation

### 1) Clone or download this repository

### 2) Create your `secrets.yaml`

Place `secrets.yaml` in the same directory as `eprices.yaml`.
It must contain the following keys:

```yaml
wifi_ssid: "your_wifi_ssid"
wifi_password: "your_wifi_password"
eprices_fallback_ap_ssid: "EPrices-Fallback"
eprices_fallback_ap_password: "your_fallback_ap_password"
eprices_api_encryption_key: "your_base64_api_encryption_key_here"
eprices_timezone: "Europe/Ljubljana"
eprices_country_bzn: "SI"
eprices_prov_fee: "0.12"
eprices_vat_rate: "0.22"
eprices_neg_prov_fee: "0.30"
```

**Key descriptions:**

| Key | Description |
|---|---|
| `eprices_timezone` | Your local timezone — must match a valid [IANA tz name](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) |
| `eprices_country_bzn` | Energy-Charts bidding zone code — see [supported zones](#supported-bidding-zones) |
| `eprices_prov_fee` | Provider fee for **positive** spot prices — decimal multiplier, e.g. `"0.12"` = 12% |
| `eprices_vat_rate` | VAT rate — decimal multiplier, e.g. `"0.22"` = 22% |
| `eprices_neg_prov_fee` | Provider fee kept on **negative** spot prices — decimal multiplier, e.g. `"0.30"` means provider keeps 30%, pays you 70%; use `"0.00"` if provider passes the full negative price to you |
| `eprices_api_encryption_key` | 32-byte base64 key for HA API encryption — generate with `openssl rand -base64 32` |

### 3) Flash to your ESP32

```bash
esphome run eprices.yaml
```

Or use the ESPHome Dashboard or the HA ESPHome add-on.

### 4) Add to Home Assistant

The device will appear automatically in HA via the ESPHome integration.
Accept the device and enter your API encryption key when prompted.

---

## Supported bidding zones

Any zone supported by the [Energy-Charts API](https://api.energy-charts.info)
`/price` endpoint. Common examples:

| Code | Zone |
|---|---|
| `SI` | Slovenia |
| `DE-LU` | Germany / Luxembourg |
| `AT` | Austria |
| `FR` | France |
| `IT-North` | Italy North |
| `HR` | Croatia |
| `HU` | Hungary |

For the full list see the [Energy-Charts API documentation](https://api.energy-charts.info).

---

## How it works

### Price fetch schedule

| Event | Action |
|---|---|
| Boot | Load today + tomorrow from NVS flash; HTTP fetch if NVS miss or stale |
| 00:00 midnight | Promote tomorrow → today; clear tomorrow; schedule tomorrow fetch if in window |
| 00:05, 00:15, 00:30 | Burst auto-retry for today (3 attempts) |
| 01:30 – 23:30 hourly :30 | Continue today fetch every hour until success (up to 26 total attempts per day); stops immediately on success |
| 13:25 | First auto-fetch attempt for tomorrow |
| 13:55, 14:55 … 22:55 hourly :55 | Retry tomorrow fetch every hour (up to 11 scheduled attempts) |
| 23:15 | Last-chance tomorrow attempt |
| Worker loop (every 10 s) | Self-heal: if no tomorrow data and last attempt was >30 min ago, re-arm fetch automatically until 23:50 (not counted against the 12 scheduled attempts; disabled after a manual clear) |
| Manual button press | Force immediate fetch for today or tomorrow |
| Hourly :40 (only while the primary API is down) | Refresh today + tomorrow from the fallback source |

### Fallback price source

The primary price API (Energy-Charts) can be unreachable for long stretches —
it has been observed returning **HTTP 503 for several days** over holidays.
When that happens a device without a fallback ends up with **no price data at
all**, and every Home Assistant automation that depends on it silently stops
working.

EPrices therefore has an automatic **failover** to a second source:

```text
https://spot.56k.guru/api/v2/hass?currency=EUR&area=<bidding zone>
```

**Rules**

- The fallback is consulted **only after the primary failed** — with a non-2xx
  status, an empty body, or nothing parsable. Whenever the primary is
  reachable, its data is used and the fallback is not called.
- The fallback answers with **yesterday + today + tomorrow in one response**,
  at the same 15-minute resolution (96 points per day).
- Entries are routed into the existing price vectors by **local calendar day**,
  so the recompute, NVS save and sensor path are completely unchanged. The
  fallback adds no new price entities.
- A **complete** day (≥ 90 points) replaces the stored day; a **partial** day
  only fills a day that is still empty, so a half-published day never
  overwrites a good one.
- While the primary is known to be down, an **hourly refresh at :40** keeps
  the data current and picks up tomorrow's prices once the day-ahead auction
  has been published around 13:00.
- A 60-second cooldown prevents hammering the fallback endpoint, and the
  existing retry machinery keeps working exactly as before.

**Differences from the primary payload** — the parser handles both:

| | Primary (Energy-Charts) | Fallback (spot.56k.guru) |
|---|---|---|
| Price unit | €/MWh | €/kWh (no division by 1000) |
| Timestamp | `unix_seconds` array | ISO-8601 UTC `"2026-12-26T14:15:00.000Z"` |
| Payload | one day per request | yesterday + today + tomorrow in one response |

The `area` parameter uses the **same bidding-zone codes** as Energy-Charts
(`SI`, `AT`, `DE-LU`, `HR`, `FI`, …), so it defaults to your existing
`eprices_country_bzn` value.

**Configuration** — three optional substitutions in `eprices.yaml`, no new
secret is required:

| Substitution | Default | Meaning |
|---|---|---|
| `fallback_enabled_value` | `"true"` | `"true"` / `"false"` — switch the fallback off |
| `fallback_area_value` | `"auto"` | `"auto"` = same zone as the primary, or an explicit code such as `"SI"` |
| `fallback_currency_value` | `"EUR"` | Currency of the returned prices |

Each of them can be pointed at your `secrets.yaml` instead if you prefer to
keep secrets in one place.

### "Tomorrow current price" — how the anchor is resolved

`Tomorrow Current Price`, `Tomorrow Next Price`, `Tomorrow Current Hourly
Price` and `Tomorrow Next Hourly Price` answer the question *"what will this
slot cost at the same local time tomorrow?"*.

The anchor is **not** simply "now + 24 h" — that breaks on DST nights. The
device therefore:

1. reads the current local wall clock with `localtime_r()`,
2. derives the UTC offset that is actually in effect,
3. computes the target wall-clock time one calendar day later,
4. converts it back to an epoch, and
5. **verifies the result** by converting that epoch through `localtime_r()`
   again and checking that it lands on exactly the requested local time.

Three candidate offsets are tried (the current one and ±1 h) so that both
DST transitions are covered, and the candidate that round-trips is used. If
the requested local time does not exist at all (the spring-forward gap), the
anchor falls back to the clock-jump moment.

The whole computation runs once per 15-minute tick in the `update_tomorrow_anchor`
script and is stored in the `tomorrow_anchor_ts` global, so all four sensors
and the `Tomorrow Current Price Status` always agree with each other.

### Stuck-fetch watchdog

If an HTTP request stalls at the TCP level (connection accepted but data
delivery suspended), the 25 s application timeout may not fire. In that case
the `is_updating_*` flag can stay `true` for several minutes, blocking all
subsequent retries and manual button presses.

The worker loop checks every 10 seconds: if `is_updating_today` or
`is_updating_tomorrow` has been `true` for more than **120 seconds**, the flag
is force-cleared and the status message is set to `"Fetch timeout – will retry"`.
The next scheduled trigger or manual press then proceeds normally.

### Price calculation

Raw prices from the API are in **€/MWh**. EPrices converts them to **€/kWh**
and applies your provider fee and VAT. Positive and negative spot prices use
separate fee multipliers, configurable independently in `secrets.yaml`:

| Market price | Formula |
|---|---|
| Positive (`raw ≥ 0`) | `(raw / 1000) × (1 + prov_fee) × (1 + vat_rate)` |
| Negative (`raw < 0`) | `(raw / 1000) × (1 - neg_prov_fee) × (1 + vat_rate)` |

The switch happens on the **raw API price** before any multiplier is applied.
VAT is applied to both cases, consistent with net billing contracts where VAT
is calculated on the monthly net sum (mathematically equivalent due to VAT
being a linear multiplier).

**Example with `prov_fee = 0.12`, `neg_prov_fee = 0.30`, `vat_rate = 0.22`:**
- Spot price `+100 €/MWh` → `(100/1000) × 1.12 × 1.22` = **0.1366 €/kWh** (you pay)
- Spot price `−50 €/MWh` → `(−50/1000) × 0.70 × 1.22` = **−0.0427 €/kWh** (you receive)

### Negative prices

On days with high solar or wind generation, spot prices can go negative.
EPrices handles negative prices correctly throughout. In the 15-min JSON
sensors, negative values are formatted with 3 decimal places (e.g. `-0.057`)
instead of 4, to stay within the 255-character Home Assistant text sensor
state limit. Precision loss is at most 0.0001 €/kWh (0.01 cent).

### NVS persistence

Prices are stored in ESP32 NVS (non-volatile storage) under the `eprices`
namespace using dynamic timestamp + price arrays. On reboot, stored prices
are validated against today's and tomorrow's date before use. Stale data
is discarded and a fresh HTTP fetch is triggered automatically.

### DST safety

All price indexing uses UNIX timestamps and binary search, and every "tomorrow"
date calculation uses calendar-day increment (`tm_mday += 1` with
`mktime()`) instead of `+86400` UTC-second arithmetic — the fetch URL, the NVS
expected-date check, the four live Tomorrow sensor anchors and the
`Tomorrow Current Price Status` anchor inside `recompute_tomorrow`. This fixes
spring-forward edge cases and keeps tomorrow lookups aligned to same local
time. Hourly averages use a 25-slot sequential hour-block model, so both
02:xx blocks on the fall-back day are preserved correctly.

---

## Sensors

### Today — numeric

| Sensor | Entity ID | Description |
|---|---|---|
| Today Current Price | `sensor.eprices_today_current_price` | Current 15-min slot price €/kWh |
| Today Next Price | `sensor.eprices_today_next_price` | Next 15-min slot price €/kWh |
| Today Average Price | `sensor.eprices_today_average_price` | Average of all hourly prices €/kWh |
| Today Highest Price | `sensor.eprices_today_highest_price` | Highest 15-min price €/kWh |
| Today Lowest Price | `sensor.eprices_today_lowest_price` | Lowest 15-min price €/kWh |
| Today Current Hourly Price | `sensor.eprices_today_current_hourly_price` | Current hour average €/kWh |
| Today Next Hourly Price | `sensor.eprices_today_next_hourly_price` | Next hour average €/kWh |
| Today Highest Hourly Price | `sensor.eprices_today_highest_hourly_price` | Highest hourly average €/kWh |
| Today Lowest Hourly Price | `sensor.eprices_today_lowest_hourly_price` | Lowest hourly average €/kWh |
| Today Current Max Hourly Price Percentage | `sensor.eprices_today_current_max_hourly_price_percentage` | Current hour as % of daily max |

### Today — text

| Sensor | Entity ID | Description |
|---|---|---|
| Today JSON Hourly Prices EUR⁄kWh | `sensor.eprices_today_json_hourly_prices_eur_kwh` | JSON array of hourly averages (24 on normal days; 23 on spring-forward day; 25 on fall-back day); `""` when no data |
| Today JSON 15-Min Prices EUR⁄kWh (P1 00:00-07:45) | `sensor.eprices_today_json_15_min_prices_eur_kwh_p1_00_00_07_45` | JSON array of 32 prices; `""` when no data |
| Today JSON 15-Min Prices EUR⁄kWh (P2 08:00-15:45) | `sensor.eprices_today_json_15_min_prices_eur_kwh_p2_08_00_15_45` | JSON array of 32 prices; `""` when no data |
| Today JSON 15-Min Prices EUR⁄kWh (P3 16:00-23:45) | `sensor.eprices_today_json_15_min_prices_eur_kwh_p3_16_00_23_45` | JSON array of 32 prices; `""` when no data |
| Today Highest Price Time | `sensor.eprices_today_highest_price_time` | Time of highest 15-min price (HH:MM) |
| Today Lowest Price Time | `sensor.eprices_today_lowest_price_time` | Time of lowest 15-min price (HH:MM) |
| Today Highest Hourly Price Time | `sensor.eprices_today_highest_hourly_price_time` | Time of highest hourly average (HH:00) |
| Today Lowest Hourly Price Time | `sensor.eprices_today_lowest_hourly_price_time` | Time of lowest hourly average (HH:00) |
| Today Current Price Status | `sensor.eprices_today_current_price_status` | `Valid` / `Missing` / `Stale` |
| Today Data Loaded Time | `sensor.eprices_today_data_loaded_time` | Last time today data entered memory (NVS or HTTP) |

### Tomorrow — numeric

| Sensor | Entity ID | Description |
|---|---|---|
| Tomorrow Current Price | `sensor.eprices_tomorrow_current_price` | Tomorrow at same local time as now (evaluates at same local time tomorrow (DST-safe calendar-day increment)) |
| Tomorrow Next Price | `sensor.eprices_tomorrow_next_price` | Tomorrow next 15-min slot (evaluates at same local time tomorrow (DST-safe calendar-day increment)) |
| Tomorrow Average Price | `sensor.eprices_tomorrow_average_price` | Average of all hourly prices €/kWh |
| Tomorrow Highest Price | `sensor.eprices_tomorrow_highest_price` | Highest 15-min price €/kWh |
| Tomorrow Lowest Price | `sensor.eprices_tomorrow_lowest_price` | Lowest 15-min price €/kWh |
| Tomorrow Current Hourly Price | `sensor.eprices_tomorrow_current_hourly_price` | Tomorrow same hour average €/kWh (evaluates at same local time tomorrow (DST-safe calendar-day increment)) |
| Tomorrow Next Hourly Price | `sensor.eprices_tomorrow_next_hourly_price` | Tomorrow next hour average €/kWh (evaluates at same local time tomorrow (DST-safe calendar-day increment)) |
| Tomorrow Highest Hourly Price | `sensor.eprices_tomorrow_highest_hourly_price` | Highest hourly average €/kWh |
| Tomorrow Lowest Hourly Price | `sensor.eprices_tomorrow_lowest_hourly_price` | Lowest hourly average €/kWh |
| Tomorrow Current Max Hourly Price Percentage | `sensor.eprices_tomorrow_current_max_hourly_price_percentage` | Same-time hour as % of tomorrow max |

### Tomorrow — text

| Sensor | Entity ID | Description |
|---|---|---|
| Tomorrow JSON Hourly Prices EUR⁄kWh | `sensor.eprices_tomorrow_json_hourly_prices_eur_kwh` | JSON array of hourly averages (24 on normal days; 23 on spring-forward day; 25 on fall-back day); `""` when no data |
| Tomorrow JSON 15-Min Prices EUR⁄kWh (P1 00:00-07:45) | `sensor.eprices_tomorrow_json_15_min_prices_eur_kwh_p1_00_00_07_45` | JSON array of 32 prices; `""` when no data |
| Tomorrow JSON 15-Min Prices EUR⁄kWh (P2 08:00-15:45) | `sensor.eprices_tomorrow_json_15_min_prices_eur_kwh_p2_08_00_15_45` | JSON array of 32 prices; `""` when no data |
| Tomorrow JSON 15-Min Prices EUR⁄kWh (P3 16:00-23:45) | `sensor.eprices_tomorrow_json_15_min_prices_eur_kwh_p3_16_00_23_45` | JSON array of 32 prices; `""` when no data |
| Tomorrow Highest Price Time | `sensor.eprices_tomorrow_highest_price_time` | Time of highest 15-min price (HH:MM) |
| Tomorrow Lowest Price Time | `sensor.eprices_tomorrow_lowest_price_time` | Time of lowest 15-min price (HH:MM) |
| Tomorrow Highest Hourly Price Time | `sensor.eprices_tomorrow_highest_hourly_price_time` | Time of highest hourly average (HH:00) |
| Tomorrow Lowest Hourly Price Time | `sensor.eprices_tomorrow_lowest_hourly_price_time` | Time of lowest hourly average (HH:00) |
| Tomorrow Current Price Status | `sensor.eprices_tomorrow_current_price_status` | `Valid` / `Missing` / `Waiting...` |
| Tomorrow Data Loaded Time | `sensor.eprices_tomorrow_data_loaded_time` | Last time tomorrow data entered memory; `Outside fetch window` before 13:20 |

### Diagnostic

| Sensor | Entity ID | Description |
|---|---|---|
| Last Reboot | `sensor.eprices_last_reboot` | Timestamp of last device boot |
| Uptime | `sensor.eprices_uptime` | Human-readable bucketed: `< 1 hour` / `> N hours` / `> N days` / `> N months` / `> N year(s) N month(s)` — one logbook entry per hour, day, or month |
| WiFi Signal | `sensor.eprices_wifi_signal` | RSSI in dBm, updated every 60s |
| Last Update Source | `sensor.eprices_last_update_source` | `NVS_boot` / `HTTP_today` / `midnight_bridge` / `NVS_api` etc. |
| Today Data Date | `sensor.eprices_today_data_date` | Date of currently stored today data |
| Tomorrow Data Date | `sensor.eprices_tomorrow_data_date` | Date of currently stored tomorrow data |
| Today Entry Count | `sensor.eprices_today_entry_count` | Number of price points stored for today |
| Tomorrow Entry Count | `sensor.eprices_tomorrow_entry_count` | Number of price points stored for tomorrow |
| Fallback Status | `sensor.eprices_fallback_status` | `Idle` / `OK (today 96 / tmr 96)` / `Fallback HTTP error 503` / `No usable data` |
| Fallback Fetch Attempts | `sensor.eprices_fallback_fetch_attempts` | Number of fallback fetches performed since boot |
| Today NVS Status | `sensor.eprices_today_nvs_status` | NVS load/store result for today |
| Tomorrow NVS Status | `sensor.eprices_tomorrow_nvs_status` | NVS load/store result for tomorrow |
| Today Last API Fetch Time | `sensor.eprices_today_last_api_fetch_time` | Timestamp of last successful HTTP fetch for today; `Never` if NVS only |
| Tomorrow Last API Fetch Time | `sensor.eprices_tomorrow_last_api_fetch_time` | Timestamp of last successful HTTP fetch for tomorrow; `Never` if NVS only |
| Today API Fetch Attempts | `sensor.eprices_today_api_fetch_attempts` | HTTP fetch attempt count for today; resets at midnight |
| Tomorrow API Fetch Attempts | `sensor.eprices_tomorrow_api_fetch_attempts` | Total HTTP fetch attempt count for tomorrow — scheduled, worker self-heal and manual button presses; resets at 13:25 |
| Today Price Update Status | `sensor.eprices_today_price_update_status` | `SUCCESS` / `FAILED/WAITING` |
| Tomorrow Price Update Status | `sensor.eprices_tomorrow_price_update_status` | `SUCCESS` / `FAILED/WAITING` |
| Today Price Update Status Message | `sensor.eprices_today_price_update_status_message` | Detailed status string |
| Tomorrow Price Update Status Message | `sensor.eprices_tomorrow_price_update_status_message` | Detailed status string; `"Fetch timeout – will retry"` after watchdog trigger |

### Buttons

| Button | Entity ID | Description |
|---|---|---|
| Force Today's Update | `button.eprices_force_today_s_update` | Clear today NVS cache and trigger immediate HTTP fetch |
| Force Tomorrow's Update | `button.eprices_force_tomorrow_s_update` | Clear tomorrow NVS cache and trigger immediate HTTP fetch (window: 13:20–23:50). Clearing also suspends the 30-minute self-heal until the next real fetch |
| Reboot Device | `button.eprices_reboot_device` | Restart the ESP32 |

---

## Migrating from entso-e-prices

If you are migrating from the predecessor project entso-e-prices v4.3.1,
see [ENTSO-E-PRICES-MIGRATION.md](ENTSO-E-PRICES-MIGRATION.md) for the
complete rationale, all sensor rename mappings, and a migration checklist.

---

## Data attribution

Electricity price data provided by
**[Energy-Charts](https://energy-charts.info)** (Fraunhofer ISE)
via the [Energy-Charts API](https://api.energy-charts.info),
licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

---

## License

This project (ESPHome YAML and C++ helper) is released under the
[MIT License](LICENSE).
