# Features

Giga Meter gives each connected school an automated, ongoing record of how its internet performs over time. Measurements feed into Giga Maps and analytics dashboards each day.

***

### Automated measurement

Giga Meter runs on its own once installed.

Four speed tests run each day: one within 15 minutes of the computer starting up, then one in each of the 8am-12pm, 12pm-4pm, and 4pm-8pm windows. Test times are randomised within each window. Between speed tests, a ping check runs every 15 minutes from 8am to 8pm to record whether the connection is reachable.

No staff action is required for measurements to run, though it is important to keep the app up to date with latest version (meaning more and improved features!)

{% hint style="info" %}
**Manual tests:** Any user can start an on-demand test from the app at any time. This is useful during site visits or when investigating a reported issue.
{% endhint %}

***

### What gets measured

Every speed test records:

* **Download speed** — measured with M-Lab's NDT7 protocol against the nearest available M-Lab server
* **Upload speed** — same protocol and server
* **Latency** — minimum round-trip time (MinRTT) per test
* **Uptime** — derived from ping checks: the proportion of school hours (8am–8pm) during which the connection was confirmed reachable
* **ISP and network details** — ISP name, ASN, IP address, WiFi SSID, signal strength, channel, and adapter model

These measure the public internet connection, not the school's local network speed to the router.

### Measurement server

Speed and latency tests connect to the nearest available M-Lab server. The server location shapes two things:

* **What path gets measured.** If the nearest M-Lab node is inside the country, the test measures the domestic network path. If it is outside, the test measures the international path — a different link with different characteristics. Results from these two cases are not directly comparable.
* **Latency baselines.** Cross-border distance adds round-trip time, so schools in countries without a local M-Lab node will record higher latency than the local network alone would produce.

Before deploying, check whether your country already has an M-Lab server — it determines what your data actually reflects. The map below shows current server locations.

{% embed url="https://www.measurementlab.net/status/" %}
M-Lab server locations
{% endembed %}

***

### Tied to a school, not a computer

Before the first measurement runs, the computer is registered to a specific school using the school's national ID. That registration links every later measurement to a school in Giga's database.

This enables three things:

**Geolocation validation.** Computer coordinates are recorded on every test. If the computer is more than 500 m from the registered school's location, or its location is only accurate to more than 500 m, the measurement is flagged. This guards against data from misregistered or relocated computers.

<figure><img src="../../.gitbook/assets/geolocation-validation.svg" alt="Three cases: a computer within 500 m of the school with a precise location is not flagged; a computer more than 500 m away is flagged; a location accurate only to more than 500 m is flagged, even when the reported point is inside the 500 m area, because the computer could be outside it."><figcaption></figcaption></figure>

**Multi-computer coordination.** One computer is enough for a school to report, but up to 3 Giga Meter installations can be registered to the same school. Multiple computers measure independently, which makes the school's data more robust and reduces gaps when a computer is off.

**Persistent school history.** Because measurements are tied to a school ID rather than a computer, the record survives computer replacements. A school's connectivity history is preserved when hardware changes.

***

### Data where you need it

Every measurement syncs to Giga Maps, APIs and analytics dashboards automatically.

[**Giga Maps**](https://maps.giga.global/) — Results appear on the public Giga Maps platform within hours. Each school appears as a colour-coded dot showing its current connectivity level.

[**Analytics dashboards**](https://dashboard.giga.global) — Dashboards show school-level and country-level trends: speeds over time, uptime by district, ISP performance, and comparison against national benchmarks.

[**API**](../technical-reference/api-reference.md) — Programmatic access to the full dataset for integration with government systems or custom analysis.

***

### How Giga Meter compares to other consumer speed tests

|                                    |                              **Giga Meter**                              | **Ookla / consumer apps** |
| ---------------------------------- | :----------------------------------------------------------------------: | :-----------------------: |
| Who initiates the test             |                         Automated, fixed schedule                        |            User           |
| Frequency                          |                 4 speed tests + up to 48 ping checks/day                 |         On demand         |
| Tied to a school record            |                                    Yes                                   |             No            |
| Geolocation validation             | Facility geolocation validation (flagged if >500 m from registered school, or location accuracy worse than 500 m) |             No            |
| School metadata                    |              Country, admin levels, education level, Giga ID             |             No            |
| Measures public internet (off-net) |                                    Yes                                   |            Yes            |
| Background operation               |                        Yes, no user action needed                        |             No            |
| Data goes to                       |                     Giga Maps + government dashboard                     |    Commercial platform    |
| Open source                        |                                    Yes                                   |             No            |

Every Giga Meter result is anchored to a school record, validated against a known location, and added to a shared evidence base that governments can use to hold ISPs accountable, plan investment, and track progress against connectivity targets.

***

→ [Measurement protocols - detailed methodology](../technical-reference/measurement-protocols.md)\
→ [Case studies - how governments use this data](../deployment/case-studies.md)
