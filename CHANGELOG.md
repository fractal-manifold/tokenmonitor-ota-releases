# Changelog

All notable firmware releases for the TokenMonitor are documented
here. Each entry corresponds to a signed GitHub release whose assets the
tokenmonitor-mcp broker discovers and stages automatically. Both channels share this
one chronological history; **dev** (prerelease / canary) entries are tagged
`(dev)`, **stable** entries are not.

The format is loosely based on [Keep a Changelog](https://keepachangelog.com);
versions follow [Semantic Versioning](https://semver.org) (`MAJOR.MINOR.PATCH`,
the same packed 8.8.16 value the firmware uses for its anti-rollback floor).
Dev canaries carry a `-dev.<YYYYMMDDhhmm>` prerelease suffix.

## [1.0.6] - 2026-12-27

- More reliable updates and recovery: an update is only kept once the device has really talked to your broker, WiFi rescue mode works again, data comes back by itself as soon as the broker returns, and usage that is no longer current is marked as unavailable instead of being shown as live.

## [1.0.3] - 2026-11-25

- Soft standby after 5 min without broker contact; wakes when the broker returns.

## [1.0.2] - 2026-11-25

- Fixes a device staying offline after its WiFi link dropped: it now reconnects by itself, falling back to its other remembered networks, without needing a reboot.

## [1.0.1] - 2026-09-22

- Finds the broker again on its own after the computer's IP address changes, and only trusts a broker that proves it holds the pairing key.

## [1.0.0] - 2026-08-19

- TokenMonitor now finds your broker again in about 30 seconds when your laptop's IP changes, instead of taking several minutes, and a device set up without a broker address can now locate one by itself.

## [0.11.4] - 2026-08-02

- El panel dibuja las barras desde cero, así que un día flojo se ve como una barra baja y no como un hueco vacío.

## [0.11.3] - 2026-08-02

- Line and bar charts on the custom panel now show their y-axis min/max values (hide with range_labels:false).

## [0.11.2] - 2026-07-31

- Panel tiles can now ask for a text size — small, medium, large or huge — so a headline number fills its tile instead of being rendered at the default size.

## [0.11.0] - 2026-07-27

- Set up a device over the USB cable. The first-boot screen is now a three-route chooser — join the setup Wi-Fi, type the network on the device, or push Wi-Fi, broker URL and key from Claude Code over USB with no pairing code to read. Remembered open networks are no longer joined automatically.

## [0.10.3] - 2026-07-19

- The PWR button now powers the device off during first-boot setup, not only after it's paired.

## [0.10.2] - 2026-07-18

- The clock and date now stay hidden until the device syncs real network time, instead of briefly showing an incorrect default after boot.

## [0.10.0] - 2026-07-16

- Standby now fully powers the device off via the PMIC — zero standby drain and no residual backlight glow. Wake with the power button (cold boot). A 10 s grace window after the screen blanks lets a tap cancel the power-off, and any in-progress update is committed safely first.

## [0.9.17] - 2026-07-11

- Signed request bodies (HMAC v3) on settings/log uploads, OTA self-confirm now requires broker contact before committing (offline rollback safety), and hardening across broker-pushed settings bounds, multibyte city names, Wi-Fi scan recovery and NVS anti-rollback preservation. Requires broker 0.9.18+.

## [0.9.16] - 2026-07-10

- Unified dev/prod firmware on a single stable OTA channel. Fix: tcpip task stack overflow (3072->5120) that crash-looped SoftAP captive-portal provisioning when a phone's mDNS/DNS-SD burst hit during DHCP. Disable the app-startup Flash-Encryption tripwire (SECURE_FLASH_CHECK_ENC_EN_IN_APP=n) so the same signed image also boots trusted un-burned dev units.

## [0.9.15] - 2026-07-08

- Steadier LCD refresh that eliminates the scroll-time image shift and flicker on 4-inch units.

## [0.9.11] - 2026-07-07

- Fix NVS encryption key-protection scheme so flash-encrypted production units boot instead of crash-looping; factory burn tooling now verifies in Secure Download Mode.

## [0.9.9] - 2026-07-04

- First production-ready release: Secure Boot v2 signed image; provider footer dot hides when disabled at the broker; OTA proceeds on USB power or at 60%+ battery.

## [0.9.8-dev.202607041612] - 2026-07-04 (dev)

- Footer dot hidden for broker-disabled providers; OTA power gate opens on USB or >=60% battery (either).

## [0.9.8-dev.202607041608] - 2026-07-04 (dev)

- Footer dot hidden for broker-disabled providers; OTA power gate opens on USB or >=60% battery (either).

## [0.9.8] - 2026-07-03

- Custom panel: a swipe-up screen for your own broker-fed charts and tables (line/bar/pie/table/text, up to 4 tiles), rendered in a neutral grayscale theme so it is not tinted by the active provider. Reliability: OTA updates survive user-initiated reboots and retry failed downloads; provider polling no longer freezes on long uptimes. Antigravity quota errors now show "usage unavailable" instead of a fake 0%. New banner when your tokenmonitor-mcp broker is out of date.

## [0.9.7-dev.202607022355] - 2026-07-03 (dev)

- Custom panel: real multi-tile layout — 1 full-screen, 2 stacked, 3-4 in a 2x2 grid (compact tiles). Fix: 'Current' session card could stay hidden after a reauth/degraded episode until a reboot.

## [0.9.6-dev.202607020058] - 2026-07-02 (dev)

- Reliability round: OTA updates now survive user-initiated reboots and retry failed downloads, provider polling no longer freezes on long uptimes, and Antigravity quota errors show as 'usage unavailable' instead of a fake 0%.

## [0.9.5-dev.202607011836] - 2026-07-01 (dev)

- Broker version advisory: the device now shows a banner and a Settings line when the tokenmonitor-mcp broker on your computer is out of date.

## [0.9.4-dev.202607011430] - 2026-07-01 (dev)

- 0.9.4 dev canary for unit 02c4777c

## [0.9.4] - 2026-07-01

- Replace the Gemini provider card with Antigravity (agy): the third usage card now tracks Antigravity quota and spend.

## [0.9.3] - 2026-06-30

- WiFi credential integrity (atomic save, self-heal, portal fallback, WPA3/PMF), spend-screen Day theme fix, settings/provisioning polish.

<!-- Releases before 0.9.3 (pre-rebrand "cwm" builds, 0.6.0–0.8.2) were
     removed during the TokenMonitor rebrand cleanup; 0.9.3 is the first
     release under the TokenMonitor brand kept in this repo. -->
