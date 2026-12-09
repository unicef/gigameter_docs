# API Reference

The Giga Meter API provides programmatic access to school registration records, country coverage, and individual connectivity measurements. This page lists every field each endpoint returns. Some fields appear only for newer Giga Meter versions; those are marked.

**Base URL:** `https://uni-ooi-giga-meter-backend.azurewebsites.net`

**Interactive explorer:** [maps.giga.global/docs/explore-api](https://maps.giga.global/docs/explore-api)

**Request access:** all endpoints require an API key. To request one:

1. Go to the [Giga Maps API dashboard](https://maps.giga.global/docs/explore-api) and log in.
2. Select the Giga Meter API, open its documentation and select **Request**.
3. Describe how you will use the data. The Giga team reviews each request, usually within 1–2 business days.
4. Once the request is approved, the key appears under **API Keys** in the left panel, and a confirmation email arrives from gigamaps.noreply@mail.unicef.org.

Each key covers the countries it was approved for. A request for another country returns `400 not authorized to access`.

***

### Authentication

All requests must include a Bearer token in the `Authorization` header:

```
Authorization: Bearer <your-api-key>
```

Requests without a valid token return `401 Unauthorized`.

***

### Endpoints

#### Schools

`GET /api/v1/dailycheckapp_schools`

Returns the list of schools registered on the Giga Meter database.

**Parameters:**

| Name                | Type   | Description                                                                                        |
| ------------------- | ------ | -------------------------------------------------------------------------------------------------- |
| `page`              | number | Pages to skip before collecting results. If `page=2` and `size=10`, skips 20 records. Default: `0` |
| `size`              | number | Number of schools to return. Default: `10`                                                         |
| `giga_id_school`    | string | Filter by Giga school ID (UUID format, e.g. `2abb47dd-3fca-44b1-b6c8-0ec0c863c236`)                |
| `country_iso3_code` | string | Filter by ISO3 country code (e.g. `IND`, `MDA`, `BRA`)                                             |

**Example request:**

```
GET /api/v1/dailycheckapp_schools?size=1&country_iso3_code=UZB
Authorization: Bearer <your-api-key>
```

**Example response:**

```json
{
  "success": true,
  "data": [
    {
      "id": "11583751",
      "user_id": "0b6f3f2e-1c4a-4a7e-9a52-2d0f8c3e5b11",
      "giga_id_school": "7c32006a-c3d1-3798-9082-be9b8222d872",
      "mac_address": "5f1d2a90-6b3e-4c8f-8e21-7a4b9c0d1e22",
      "os": "windows",
      "app_version": "2.0.4",
      "created": "2026-06-17PM12:45:14+05:00",
      "network_information": null,
      "country_code": "UZ",
      "is_blocked": false,
      "created_at": "2026-06-17T07:45:14.976Z",
      "device_hardware_id": "d4ad3012-5f85-a5df-1514-04d9f5d136e8",
      "is_active": null,
      "device_id": "5863609f-f0d1-553d-9d27-639405b565a1"
    }
  ],
  "timestamp": "2026-06-19T15:58:21.751Z",
  "message": "success"
}
```

**Response fields:**

Each record is one Giga Meter installation registered to a school. A school with several computers has several records.

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | Giga Meter's identifier for this registration record. |
| `user_id` | string | Identifier the app creates for this installation when it registers. Measurements from this installation carry the same value in `BrowserID`. It changes if the app is reinstalled. |
| `giga_id_school` | string | Giga's school identifier (UUID). It matches the school in Giga Maps; use it to request this school's measurements. |
| `mac_address` | string | Despite its name, not a network hardware address. It is an identifier the app generates and stores on the computer at installation, and it changes on reinstall. |
| `os` | string | Operating system of the computer running Giga Meter, for example `windows`. |
| `app_version` | string | Giga Meter version most recently reported by this installation, for example `2.0.4`. |
| `created` | string | Registration date and time as recorded by the computer's own clock, in local time with its UTC offset. Can be wrong if the computer's clock is wrong. |
| `network_information` | string | Not currently populated; always `null`. |
| `country_code` | string | ISO 3166-1 alpha-2 code of the school's country, for example `UZ`. |
| `is_blocked` | boolean | `true` if Giga has blocked this installation from submitting measurements. |
| `created_at` | string | When the registration reached Giga's servers (ISO 8601, UTC). |
| `device_hardware_id` | string | Identifier of the computer itself, which stays the same when the app is reinstalled. Giga Meter uses it to restore a registration on the same computer. `null` for versions before 2.0.2. |
| `is_active` | boolean | `false` if the user signed out of the app on this computer. `null` for versions before 2.0.2. |
| `device_id` | string | Computer identifier from app version 2.0.2 onwards. Missing where it was not reliable on some low-cost computers. The field is omitted entirely in some records. |

***

#### Countries

`GET /api/v1/dailycheckapp_countries`

Returns the list of countries with at least one registered Giga Meter school.

**Parameters:**

| Name   | Type   | Description                                  |
| ------ | ------ | -------------------------------------------- |
| `page` | number | Pages to skip. Default: `0`                  |
| `size` | number | Number of countries to return. Default: `10` |

**Example request:**

```
GET /api/v1/dailycheckapp_countries?size=10
Authorization: Bearer <your-api-key>
```

**Example response:**

```json
{
  "success": true,
  "data": [
    {
      "id": "44",
      "code": "AL",
      "code_iso3": "ALB",
      "name": "Albania",
      "country_id": "178",
      "created_at": "2026-02-16T12:36:39.529Z"
    }
  ],
  "timestamp": "2026-06-19T15:58:21.966Z",
  "message": "success"
}
```

**Response fields:**

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | Giga Meter's identifier for this country record. |
| `code` | string | ISO 3166-1 alpha-2 country code, for example `UZ`. |
| `code_iso3` | string | ISO 3166-1 alpha-3 country code, for example `UZB`. Use it as `country_iso3_code` in Schools and Measurements requests. |
| `name` | string | Country name in English. |
| `country_id` | string | Identifier of the country in Giga's country reference table. |
| `created_at` | string | When the country was added to Giga Meter (ISO 8601, UTC). Can be `null` for countries added before this was recorded. |

***

#### Measurements

`GET /api/v1/measurements`

Returns individual Giga Meter test results. Each record is one speed test run at one school at one point in time.

**Parameters:**

| Name                | Type   | Description                                                                                 |
| ------------------- | ------ | ------------------------------------------------------------------------------------------- |
| `page`              | number | Pages to skip. Default: `0`                                                                 |
| `size`              | number | Records per page. Min: `1`, max: `100`. Default: `10`                                       |
| `orderBy`           | string | Column to sort by. Pass `created_at` for ASC, `-created_at` for DESC. Default: `-timestamp` |
| `giga_id_school`    | string | Filter by Giga school UUID                                                                  |
| `country_iso3_code` | string | Filter by ISO3 country code                                                                 |
| `filterBy`          | string | Column to filter on (e.g. `timestamp`, `created_at`)                                        |
| `filterCondition`   | string | Comparison operator: `lt`, `lte`, `gt`, `gte`, `eq`                                         |
| `filterValue`       | string | Value to compare against (e.g. `2024-01-14` or `2024-01-14T15:13:30.824Z`)                  |

**Example request — last 5 measurements for a specific school:**

```
GET /api/v1/measurements?size=5&giga_id_school=7c32006a-c3d1-3798-9082-be9b8222d872&orderBy=-timestamp
Authorization: Bearer <your-api-key>
```

**Example request — all measurements after a given date:**

```
GET /api/v1/measurements?filterBy=timestamp&filterCondition=gt&filterValue=2024-06-01T00:00:00.000Z&country_iso3_code=MDA
Authorization: Bearer <your-api-key>
```

**Example response:**

```json
{
  "success": true,
  "data": [
    {
      "id": "7179786",
      "Timestamp": "2026-06-17T14:30:44.369Z",
      "DeviceType": "windows",
      "Notes": "daily",
      "ClientInfo": {
        "ASN": "AS60471",
        "ISP": "AS60471 Mobitel sh.p.k.",
        "City": "Kashar",
        "Region": "Tirana",
        "Country": "AL",
        "Latitude": 41.3497,
        "Longitude": 19.7103,
        "Timezone": "Europe/Tirane"
      },
      "ServerInfo": {
        "City": "Podgorica",
        "FQDN": "ndt-iupui-mlab1-tgd01.mlab-oti.measurement-lab.org",
        "Country": "ME",
        "Metro": "tgd"
      },
      "Download": 93346.08,
      "Upload": 31959.84,
      "Latency": 5
    }
  ],
  "timestamp": "2026-06-19T15:58:22.000Z",
  "message": "success"
}
```

**Response fields:**

Each record is one speed test from one computer at one school. Fields marked **2.0.4+** are filled only for tests from Giga Meter 2.0.4 or later; older records return them as `null` or omit them. `Download` and `Upload` are in **kbps**: divide by 1,000 for Mbps (93,346 kbps = 93.3 Mbps).

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | Giga Meter's identifier for this measurement record. |
| `Timestamp` | string | When the test ran (ISO 8601, UTC). A small number of records carry impossible dates, for example in 2013 or the year 5418, set by a wrong computer clock; filter by date range to exclude them. |
| `UUID` | string | Identifier of the test on the M-Lab server, for example `m-lab_1761937971_00000000002D53DA`. Use it to find the same test in M-Lab's public data. |
| `BrowserID` | string | Identifier of the Giga Meter installation that ran the test. It matches `user_id` in the Schools endpoint and changes if the app is reinstalled. |
| `DeviceType` | string | Operating system of the computer, for example `windows`. |
| `Notes` | string | Why the test ran: `daily` (scheduled test), `startup` (test when the computer or app starts), `manual` (started by a user) or empty. |
| `giga_id_school` | string | Giga's school identifier (UUID). It matches the school in Giga Maps and in the Schools endpoint. |
| `country_code` | string | ISO 3166-1 alpha-2 code of the school's country, for example `UZ`. |
| `Download` | number | Download speed in kbps, as measured by the M-Lab speed test. |
| `Upload` | number | Upload speed in kbps, as measured by the M-Lab speed test. |
| `Latency` | number | Round-trip time to the test server in milliseconds: the lowest round-trip time seen during the download, averaged with the lowest seen during the upload. Values of 2,147,484 or more mean the test failed; discard the whole record, because its speeds are not valid either. |
| `DataDownloaded` | number | Data received during the download test, in bytes. |
| `DataUploaded` | number | Data sent during the upload test, in bytes. |
| `DataUsage` | number | Total data used by the test in bytes: `DataDownloaded` plus `DataUploaded`. |
| `ClientInfo` | object | The school connection as seen by the test server: internet provider and an approximate location based on the IP address. See [ClientInfo](#clientinfo). |
| `ServerInfo` | object | The M-Lab server that ran the test. See [ServerInfo](#serverinfo). |
| `Results` | object | Full raw output of the speed test, as reported by M-Lab. See [Results](#results). |
| `annotation` | string | Not currently populated; always `null`. |
| `app_version` | string | Giga Meter version that ran the test, for example `2.0.4`. |
| `source` | string | Application that submitted the test. `DailyCheckApp` is the Giga Meter Windows app. |
| `created_at` | string | When the record reached Giga's servers (ISO 8601, UTC). Later than `Timestamp` when a test was stored on the computer and uploaded afterwards. |
| `detected_location_distance` | number | Distance in metres between the school's registered location and the computer's detected location. `null` when the location could not be detected. |
| `detected_location_accuracy` | number | How precise the computer's detected location is, in metres: the computer is within this distance of the detected point. |
| `detected_location_is_flagged` | boolean | `true` if the computer is more than 500 m from the school, or its location is only accurate to more than 500 m. `null` when there is no location or the school has no registered coordinates. |
| `device_hardware_id` | string | Identifier of the computer itself, which stays the same when the app is reinstalled. From version 2.0.2. |
| `offline_synced` | boolean | **2.0.4+** `true` if the test could not be uploaded when it ran and was sent later from the computer's offline queue. |
| `scheduled_slot` | string | **2.0.4+** Scheduled slot the test belongs to: `morning`, `afternoon`, `evening` or `startup`. `null` for tests started by a user. |
| `scheduled_at` | string | **2.0.4+** Time the scheduled test was planned to run (ISO 8601, UTC). |
| `device_model` | string | **2.0.4+** Computer model as reported by Windows. Shows `Default string` when the manufacturer did not set one. |
| `device_manufacturer` | string | **2.0.4+** Computer manufacturer as reported by Windows. Shows `Default string` when not set. |
| `os_version` | string | **2.0.4+** Full Windows version, for example `Microsoft Windows 10 Pro 10.0.19045`. |
| `app_build_number` | string | **2.0.4+** Build identifier of the Giga Meter release, for example `32554d1`. |
| `wifi_unavailable_reason` | string | **2.0.4+** Why no Wi-Fi details were recorded: `no_adapter`, `wlan_service_off`, `location_disabled` or `unknown`. On Windows 11 24H2 and later, Wi-Fi details need Location services switched on, so an empty Wi-Fi list does not mean the computer has no Wi-Fi. |
| `ssid_source` | string | **2.0.4+** Where the Wi-Fi network name came from: `wlan` (the usual method) or `nlm` (a fallback used when Location services block the usual method). |
| `device_context` | object | **2.0.4+** Network and system conditions on the computer when the test ran. See [device\_context](#device_context). |

#### ClientInfo

Details of the school connection, looked up from the IP address the test came from. The location is that of the IP address, which is often the provider's network hub, not the school.

| Field | Type | Description |
| --- | --- | --- |
| `ASN` | string | Autonomous system number of the internet provider's network, for example `AS8193`. |
| `ISP` | string | Internet provider name with its autonomous system number, for example `AS8193 Uzbektelekom Joint Stock Company`. |
| `Country` | string | ISO 3166-1 alpha-2 code of the country the IP address is registered in. |
| `Region` | string | Region of the IP address. |
| `City` | string | City of the IP address. |
| `Postal` | string | Postal code of the IP address, often empty. |
| `Latitude` | number | Approximate latitude of the IP address. |
| `Longitude` | number | Approximate longitude of the IP address. |
| `Timezone` | string | Time zone of the IP address, for example `Asia/Tashkent`. |

#### ServerInfo

The M-Lab server that ran the test. Giga Meter asks M-Lab's server-selection service (Locate) for a nearby server.

| Field | Type | Description |
| --- | --- | --- |
| `URL` | string | Address of the test service on the server. |
| `FQDN` | string | Full host name of the server, for example `ndt-iupui-mlab2-del01.mlab-oti.measurement-lab.org`. |
| `IPv4` | string | IPv4 address of the server. |
| `IPv6` | string | IPv6 address of the server, where it has one. |
| `Site` | string | M-Lab site code, for example `del01`. |
| `Metro` | string | Code of the city the site is in, for example `del`. |
| `Label` | string | Name of the server's location, for example `New Delhi`. |
| `City` | string | City of the server. |
| `Country` | string | ISO 3166-1 alpha-2 code of the server's country. |
| `MetroRank` | number | **2.0.4+** Position of the server's city in M-Lab's list of candidates: `0` is the nearest. |
| `LocateTier` | string | **2.0.4+** Which M-Lab server-selection tier was used, for example `priority`. |
| `LocateVersion` | string | **2.0.4+** Version of M-Lab's server-selection service, for example `v2`. |
| `PriorityLocateError` | string | **2.0.4+** Error returned by the priority server-selection request, if any. `null` when it succeeded. |

#### device\_context

**2.0.4+** Conditions on the computer when the test ran. These help explain results: a slow Wi-Fi link or a busy computer can lower a measured speed.

| Field | Type | Description |
| --- | --- | --- |
| `connection_type` | string | How the computer was connected: `wifi` or `ethernet`. |
| `link_speed_mbps` | number | Speed of the computer's link to the local network (Wi-Fi or cable) in Mbps. If it is close to the measured speed, the local network may be the limit. |
| `ip_family` | string | IP versions available on the connection, for example `v4` (IPv4 only) or `dual` (IPv4 and IPv6). |
| `vpn_likely` | boolean | `true` if a VPN connection appears to be active, which can change the measured speed and the provider shown. |
| `vpn_adapter` | string | Name of the network adapter that looks like a VPN, when `vpn_likely` is `true`. |
| `net_bytes_rx` | number | Data the computer had received on its network adapter, in bytes. |
| `net_bytes_tx` | number | Data the computer had sent on its network adapter, in bytes. |
| `cpu_load_percent` | number | Processor load in percent. |
| `memory_available_mb` | number | Free memory in MB. |
| `disk_free_mb` | number | Free disk space in MB. |
| `device_start_time` | string | When the computer was last started (ISO 8601, UTC). |
| `device_uptime_seconds` | number | Seconds since the computer was last started. |

#### Results

The full raw output of the speed test. Giga passes it through from M-Lab unchanged. Its shape depends on the test protocol:

* **ndt7** (Giga Meter 2.0 and later): two keys whose names contain a dot, `"NDTResult.S2C"` for the download test (server to client) and `"NDTResult.C2S"` for the upload test (client to server). Read them as `Results["NDTResult.S2C"]`, not as a nested `NDTResult` object.
* **ndt5** (versions before 2.0): counters sit directly under `Results`.

Time values in `TCPInfo` and `BBRInfo` are in **microseconds** unless the table says otherwise. For the authoritative definitions, see M-Lab's [ndt7 protocol](https://github.com/m-lab/ndt-server/blob/main/spec/ndt7-protocol.md) and the Linux [tcp\_info](https://man7.org/linux/man-pages/man7/tcp.7.html) documentation.

<details>

<summary>ndt7 results: <code>Results["NDTResult.S2C"]</code> and <code>Results["NDTResult.C2S"]</code></summary>

Both keys hold the same structure: `LastClientMeasurement` and `LastServerMeasurement`. Some download results also carry the summary fields marked **some S2C records**.

| Field | Description |
| --- | --- |
| `UUID` | **Some S2C records.** M-Lab identifier of the test connection. |
| `StartTime`, `EndTime` | **Some S2C records.** When the test started and ended. |
| `ServerIP`, `ServerPort` | **Some S2C records.** Address and port of the M-Lab server. |
| `ClientPort` | **Some S2C records.** Port the computer used. |
| `MinRTT`, `MaxRTT` | **Some S2C records.** Lowest and highest round-trip time recorded during the test. |
| `SumRTT`, `CountRTT` | **Some S2C records.** Sum and number of round-trip time samples. |
| `Error` | **Some S2C records.** Error text if the test failed, otherwise empty. |
| `LastClientMeasurement.ElapsedTime` | Time since the test started when the computer took its last reading, in microseconds. |
| `LastClientMeasurement.NumBytes` | Data transferred, as counted by the computer, in bytes. |
| `LastClientMeasurement.MeanClientMbps` | Average speed seen by the computer, in Mbps. `Download` (and `Upload`, from `C2S`) is this value × 1,000. |
| `LastServerMeasurement.BBRInfo.BW` | Bandwidth estimated by the server's congestion control (BBR), in bytes per second. |
| `LastServerMeasurement.BBRInfo.MinRTT` | Lowest round-trip time seen by BBR, in microseconds. `Latency` is computed from this value. |
| `LastServerMeasurement.BBRInfo.PacingGain` | BBR pacing gain, scaled by 256. |
| `LastServerMeasurement.BBRInfo.CwndGain` | BBR congestion window gain, scaled by 256. |
| `LastServerMeasurement.BBRInfo.ElapsedTime` | Time since the test started for this reading, in microseconds. |
| `LastServerMeasurement.TCPInfo.*` | The server's TCP statistics at the end of the test. See the TCPInfo table below. |

</details>

<details>

<summary>TCPInfo fields</summary>

These appear in ndt7 results under `LastServerMeasurement.TCPInfo` and in ndt5 results under `TCPInfo`. They are the Linux kernel's TCP statistics for the test connection, read on the M-Lab server.

| Field | Description |
| --- | --- |
| `ElapsedTime` | Time since the test started for this reading, in microseconds (ndt7 only). |
| `State` | TCP connection state code. |
| `CAState` | Congestion-avoidance state code. |
| `Options` | TCP options in use (bit field). |
| `WScale` | Window scaling factors for both directions (bit field). |
| `AppLimited` | Whether sending was limited by the application, not the network (0 or 1). |
| `RTT` | Smoothed round-trip time, in microseconds. |
| `RTTVar` | Variation in round-trip time, in microseconds. |
| `MinRTT` | Lowest round-trip time seen, in microseconds. |
| `RcvRTT` | Round-trip time estimated by the receiver, in microseconds. |
| `RTO` | Retransmission timeout, in microseconds. |
| `ATO` | Delayed-acknowledgement timeout, in microseconds. |
| `Backoff` | Number of retransmission timeouts in a row. |
| `Probes` | Unanswered zero-window probes. |
| `Retransmits` | Retransmissions in progress. |
| `Retrans` | Segments currently being retransmitted. |
| `TotalRetrans` | Total segments retransmitted during the connection. |
| `BytesRetrans` | Data retransmitted, in bytes. |
| `Lost` | Segments currently considered lost. |
| `Sacked` | Segments selectively acknowledged by the receiver. |
| `Fackets` | Forward-acknowledged segments. |
| `DSackDups` | Duplicate segments reported by the receiver. |
| `ReordSeen` | Times packet reordering was detected. |
| `Reordering` | Reordering distance, in segments. |
| `RcvOooPack` | Packets received out of order. |
| `Unacked` | Segments sent but not yet acknowledged. |
| `SndCwnd` | Congestion window, in segments. |
| `SndSsThresh` | Slow-start threshold, in segments. |
| `SndWnd` | Window advertised by the receiver, in bytes. |
| `SndMSS` | Maximum segment size when sending, in bytes. |
| `RcvMSS` | Maximum segment size when receiving, in bytes. |
| `AdvMSS` | Maximum segment size advertised, in bytes. |
| `PMTU` | Path maximum transmission unit, in bytes. |
| `RcvSpace` | Receive buffer space, in bytes. |
| `RcvSsThresh` | Receive slow-start threshold, in bytes. |
| `NotsentBytes` | Data written but not yet sent, in bytes. |
| `PacingRate` | Current sending pace, in bytes per second. |
| `MaxPacingRate` | Highest allowed sending pace, in bytes per second. |
| `DeliveryRate` | Most recent delivery rate, in bytes per second. |
| `BytesSent` | Data sent, including retransmissions, in bytes. |
| `BytesAcked` | Data acknowledged by the receiver, in bytes. |
| `BytesReceived` | Data received, in bytes. |
| `SegsOut`, `SegsIn` | Segments sent and received. |
| `DataSegsOut`, `DataSegsIn` | Segments carrying data, sent and received. |
| `Delivered` | Segments delivered to the receiver. |
| `DeliveredCE` | Delivered segments marked with congestion signals. |
| `BusyTime` | Time spent sending data, in microseconds. |
| `RWndLimited` | Time sending was limited by the receiver's window, in microseconds. |
| `SndBufLimited` | Time sending was limited by the send buffer, in microseconds. |
| `LastDataSent`, `LastDataRecv` | Time since data was last sent or received, in milliseconds. |
| `LastAckSent`, `LastAckRecv` | Time since an acknowledgement was last sent or received, in milliseconds. |

</details>

<details>

<summary>ndt5 results: fields directly under <code>Results</code> (older versions)</summary>

Older Giga Meter versions used the ndt5 protocol. Many of these counters are `0` in Giga Meter records because the client does not report them.

| Field | Description |
| --- | --- |
| `s2cRate` | Download speed in kbps. `Download` takes its value from here. |
| `c2sRate` | Upload speed in kbps. |
| `MinRTT`, `MaxRTT` | Lowest and highest round-trip time, in milliseconds. |
| `SumRTT`, `CountRTT` | Sum of round-trip time samples in milliseconds, and number of samples. |
| `CurRTO` | Retransmission timeout, in milliseconds. |
| `CurMSS` | Maximum segment size, in bytes. |
| `MaxCwnd` | Largest congestion window, in bytes. |
| `MaxRwinRcvd` | Largest receive window advertised by the computer, in bytes. |
| `Sndbuf` | Server send buffer size, in bytes. |
| `SndWinScale`, `RcvWinScale` | Window scaling factors for sending and receiving. |
| `DataBytesOut` | Data sent by the server, in bytes. |
| `PktsOut` | Packets sent by the server. |
| `PktsRetrans` | Packets retransmitted by the server. |
| `packetRetransmissions` | Retransmissions reported by the client. |
| `AckPktsIn` | Acknowledgement packets received by the server. |
| `DupAcksIn` | Duplicate acknowledgements received by the server. |
| `CongestionSignals` | Times the server reduced its sending rate because of congestion. |
| `Timeouts` | Retransmission timeouts. |
| `SndLimTimeRwin` | Time sending was limited by the computer's receive window. |
| `SndLimTimeCwnd` | Time sending was limited by the congestion window. |
| `SndLimTimeSender` | Time sending was limited by the server itself. |
| `TCPInfo.*` | The server's TCP statistics. See the TCPInfo table above. |

</details>

***

### Pagination

All endpoints use offset-based pagination via `page` and `size`.

| To get           | Use              |
| ---------------- | ---------------- |
| First 10 records | `page=0&size=10` |
| Next 10 records  | `page=1&size=10` |
| Records 21–30    | `page=2&size=10` |

The `data` array in each response contains exactly `size` records (or fewer if you've reached the end of the dataset). There is no total count field — iterate until `data` returns an empty array.

***

### Date filtering

Use `filterBy`, `filterCondition`, and `filterValue` together on the Measurements endpoint to query by time range:

```
GET /api/v1/measurements
  ?filterBy=timestamp
  &filterCondition=gt
  &filterValue=2024-01-01T00:00:00.000Z
  &country_iso3_code=MDA
  &size=100
  &orderBy=timestamp
```

Accepted `filterCondition` values: `lt` (less than), `lte` (less than or equal), `gt` (greater than), `gte` (greater than or equal), `eq` (equal).

Date values can be passed as `YYYY-MM-DD` or full ISO 8601 timestamps (`YYYY-MM-DDTHH:MM:SS.sssZ`).

***

### Response envelope

Every response follows the same envelope:

```json
{
  "success": true,
  "data": [ ... ],
  "timestamp": "2026-06-19T15:58:21.751Z",
  "message": "success"
}
```

On error, `success` is `false` and `message` contains a description of the problem.

***

### Related pages

* [Privacy & Security](../security/privacy-and-security.md)
* [Network Destinations & Firewall Configuration](../../technical-reference/network-destinations.md)
* [Metric Glossary](../../get-started/metric-glossary.md)
