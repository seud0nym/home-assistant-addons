# Changelog

## [2027.1.1] - 2027-01-01

### Added

- Added new `Battery Power Source` PVOutput option (`Lifetime` or `Instantaneous`)

### Changed

- Updated pycryptodome from 4.7.0 to 4.8.0

### Fixed

- Statistics reports sent with the Send Report button now have the same columns as reports emailed by the mySigen app, which chooses them from the plant's equipment. The From EVDC and To EVDC columns (From/To EVDC in power reports) are included when the plant has a DC charger, To EVAC (EVAC Charging Power) when it has an AC charger, and 3rd Inv Production only when it has a third-party inverter, in the app's column order. The Revenue heading now shows the station currency, e.g. `Revenue(A$)`
- Environment variables and command line options now override the same setting in the configuration file, as documented. Previously, the configuration file value was used for most hyphenated settings (e.g. `pvoutput.output-hour`, `home-assistant.discovery-prefix`, `mqtt.tls-insecure`, `influxdb.batch-size`) and for every Home Assistant and Health Check setting. Sensor overrides from `SIGENERGY2MQTT_SENSOR_OVERRIDES_JSON` or `--debug-sensor` are now merged with those in the configuration file for each sensor, rather than being replaced by them (#397)
- PVOutput generation, consumption and battery power calculated from lifetime energy counters are no longer omitted while the counter is unchanged (e.g. no grid import while self-sufficient). An unchanged value is only re-published every `repeated-state-publish-interval`, so when that is longer than the scan interval the counter was treated as not updating, and the value was left out instead of being sent as 0
- PVOutput consumption is now uploaded when `pvoutput.consumption` is `imported`. Previously no consumption value was sent with this setting, because the lifetime imported energy was not used to calculate consumption power (v4) (#399)
- Fixed only the last value being used when multiple Inverter, AC Charger or DC Charger device IDs, or multiple InfluxDB include or exclude sensors, were configured. For example, specifying inverter device IDs 1 and 2 resulted in only inverter 2 being used

---

## [2026.12.13b3] - 2026-12-13

### Fixed

- Statistics reports sent with the Send Report button now have the same columns as reports emailed by the mySigen app, which chooses them from the plant's equipment. The From EVDC and To EVDC columns (From/To EVDC in power reports) are included when the plant has a DC charger, To EVAC (EVAC Charging Power) when it has an AC charger, and 3rd Inv Production only when it has a third-party inverter, in the app's column order. The Revenue heading now shows the station currency, e.g. `Revenue(A$)`

---

## [2026.12.12] - 2026-12-12

### Added

- Added the undocumented Inverter Running State 9 (Dormancy), reported when the battery is depleted and there is no PV ([#374)](https://github.com/seud0nym/sigenergy2mqtt/issues/374)))
- Added a Send Report button, with Report Period (Today, Yesterday, This/Last Week, This/Last Month or This/Last Year) and Report Type (Energy or Power) selects, to the Cloud API Sigenergy Cloud device. It asks Sigenergy to email the statistics report, as the mySigen app does, so reports can be emailed automatically by a Home Assistant automation. Reports go to the new `Report Email` Cloud Configuration option, and the report controls are only published when it is set
- Added Start Charging and Stop Charging buttons to the Sigenergy Cloud DC Charger device. They send the same mySigen cloud command as the app's Start/Stop button, as an alternative to the Modbus DC Charger Stop/Start buttons, which with some vehicles end the session so that charging cannot be restarted without replugging ([#384)](https://github.com/seud0nym/sigenergy2mqtt/issues/384)))

### Changed

- Cloud API requests now identify as mySigen web app 4.4.0 (was 4.2.0) with current browser headers, and send a per-session `Sg-Session` identifier as the app does
- `SIGENERGY2MQTT_SANITY_CHECK_FAILURES_INCREMENT` environment variable now defaults to `true`, so sensors that repeatedly fail their sanity check are disabled once they reach their `max-failures` threshold. Set it to `false` if excessive sanity check failures are causing sensors to be disabled ([#374)](https://github.com/seud0nym/sigenergy2mqtt/issues/374)))
- Updated pycryptodome from 4.5.0 to 4.7.0
- Updated pydantic-settings from 2.16.3 to 2.16.4
- Updated pymodbus from 3.16.2 to 3.16.3

### Fixed

- Fixed parent/child discovery cleanup ordering: empty-parent rediscovery updates children before parent attribute cleanup, while explicit cleanup pre-clears descendant availability ([#379)](https://github.com/seud0nym/sigenergy2mqtt/issues/379)))
- Fixed MQTT health checks treating old publish and ACK timestamps as proof of an unacknowledged publish; checks now use tracked pending publishes ([#379)](https://github.com/seud0nym/sigenergy2mqtt/issues/379)))
- Fixed cloud date/time readings being dropped or misclassified; valid dates and clocks from the same response are published as text without numeric metadata ([#379)](https://github.com/seud0nym/sigenergy2mqtt/issues/379)))
- Sensors failing their sanity check no longer cause the health status to become degraded ([#374)](https://github.com/seud0nym/sigenergy2mqtt/issues/374)))
- The /health endpoint always returned mqtt_connected and modbus_connected as null instead of actual state ([#378)](https://github.com/seud0nym/sigenergy2mqtt/issues/378)))
- Writes to the PCS power dispatch registers (Active/Reactive Power Fixed Adjustment, Active Power Percentage Adjustment, Q/S Adjustment, Power Factor Adjustment and their per-phase equivalents) were refused when Remote EMS Control Mode *was* PCS Remote Control Mode, and accepted in every other mode. They are now accepted in PCS Remote Control Mode, refused in other modes unless `Disable Remote EMS Checks` is set, and a successful write to Remote EMS Control Mode is used for this check immediately rather than waiting for the next scan ([#382)](https://github.com/seud0nym/sigenergy2mqtt/issues/382)))
- DC Charger vehicle sensors are no longer monitored so that they do not report as overdue when vehicle not connected
- Spurious `no acknowledgement of publish_discovery_async received??` log warnings when Home Assistant comes online. Acknowledgements that arrived late in the wait were reported as missing, child devices republished discovery and sensor states that their parent device had already republished, and per-sensor availability and attribute publishes blocked the event loop while waiting for the broker ([#389)](https://github.com/seud0nym/sigenergy2mqtt/issues/389)))

---

## [2026.11.26] - 2026-11-26

> [!IMPORTANT]
> **Note for Cloud DC Charger Beta testers** The Cloud API Surplus PV Priority setting has moved from the DC Charger device to the Sigenergy Cloud device and is renamed Site PV Surplus Priority, because it applies to the entire site rather than one charger (the mySigen app warns of this when it is changed). It replaces the previous entity, which can be deleted from Home Assistant (Thanks @sam-ward)

### Added

- Added support for Sigenergy Modbus Protocol V2.10 (2026-11-03):
  - Added Phase A/B/C Current and Phase A/B/C Voltage sensors to the Grid Sensor device, measured at the grid sensor (registers 30292-30302). Only SigenStor and Sigen Hybrid systems support these, so they are not published for PV inverter plants
  - Added the Reactive Power Regulation Gradient setting (register 40160), the percentage of rated power adjusted per second for reactive power
  - Added the Remote EMS Power Limit Global Enable switch (register 40162, hybrid inverter plants only). It is hidden when `Disable Remote EMS Checks` is set, like the Remote EMS switch
- Added a Cloud API DC Charger device for each DC charger, with mySigen charging settings, weekly/monthly/lifetime energy, status, OCPP connection and server details, V2X discharge settings and primary vehicle ([#355)](https://github.com/seud0nym/sigenergy2mqtt/issues/355)))
- Added Cloud API DC Charger live charging sensors for charging power, vehicle SOC, session energy and SECC run state ([#355)](https://github.com/seud0nym/sigenergy2mqtt/issues/355)))
- Added `Clear Sensor Validation Cache` Advanced Option to clear the persisted sensor validation cache at startup and probe every sensor again
- Added MQTT client online/offline Last Will status topics and included them in Home Assistant entity availability, so entities become unavailable when sigenergy2mqtt loses its connection or stops unexpectedly

### Changed

- New Instant Manual Control Mode and Duration values are published immediately when written instead of waiting for the next repeated-state publish interval ([#362)](https://github.com/seud0nym/sigenergy2mqtt/issues/362)))
- A second `SIGINT` or `SIGTERM` during shutdown now forces an immediate exit
- Bumped Docker base python image from 3.14-alpine3.24 to 3.15-alpine3.24
- Updated pycryptodome from 4.3.0 to 4.5.0
- Updated pydantic from 2.14.3 to 2.14.4
- On Modbus Protocol V2.10 systems whose firmware supports the Remote EMS Power Limit Global Enable register, Max Charging Limit, Max Discharging Limit and PV Max Power Limit are available in Home Assistant when either Remote EMS or Remote EMS Power Limit Global Enable is on, which is when Sigenergy applies them. The Remote EMS Control Mode no longer matters. Otherwise the values are kept but not applied. On earlier protocol versions, or when the firmware does not support that register, they are only available when Remote EMS is enabled and in the matching Remote EMS control mode, except on firmware SPC113 to SPC116 where they apply globally
- Max Charging Limit, Max Discharging Limit and PV Max Power Limit once again require Remote EMS (and the matching Remote EMS control mode) on firmware SPC117 and later that does not support Remote EMS Power Limit Global Enable. Sigenergy reverted the global behaviour introduced in SPC113 in SPC117, so the limits were shown as writeable but had no effect. The `Disable Remote EMS Checks` option is no longer ignored on these firmware versions

### Fixed

- Fixed transient Modbus validation errors permanently marking sensors unsupported; cached unsupported sensors are now probed again, and validation requires repeated confirmation
- Fixed the dashboard Cell Temperature gauge being empty when plant-level Average Cell Temperature is unavailable; it now falls back to inverter averages ([#363)](https://github.com/seud0nym/sigenergy2mqtt/issues/363)))
- Fixed Cloud API requests hanging for up to five minutes, and made Cloud API outages report promptly with a useful error
- Fixed DC charger weekly/monthly charged energy getting stuck after a period reset when the first new reading was not exactly zero ([#355)](https://github.com/seud0nym/sigenergy2mqtt/issues/355)))
- Fixed sensor scan groups stopping permanently after non-Modbus errors, worker threads crashing when Modbus became unreachable during startup, and DC charger initialization failures preventing startup
- Fixed startup and recovery failures with unavailable Modbus hosts or MQTT brokers, refused MQTT reconnects, shutdown signals received during device creation/restart, and `SIGHUP` reloading configuration before worker threads stopped
- Fixed worker-thread crashes and MQTT connection failures exiting with success status, so restart-on-failure service managers can recover them
- Fixed MQTT command handling errors being discarded without logging and removed excess pymodbus frame dumps from error logs
- Fixed PVOutput uploads stopping after unexpected responses, and corrected `l/l-avg` to report calculated line-to-line voltage (omitting it when a phase voltage is unavailable)
- Fixed daily accumulation sensors carrying the previous day's total across a restart on a later day, and made persistent state writes atomic with MQTT fallback for empty or corrupt files
- Fixed Home Assistant discovery blocking device event loops on persistent-state operations; runtime discovery now uses the asynchronous state-store API
- Fixed Inverter Power Factor being read as unsigned instead of signed, and fixed inverter writes truncating values instead of rounding them
- Fixed Active/Reactive Power Fixed Adjustment Target Value ranges, which were off by orders of magnitude
- Fixed energy-profile limit writes interleaving with Site PV Surplus Priority writes, and unlocked grid sensor registers after a simulated grid outage
- Fixed InfluxDB backlog handling so oversized retries can drain in batch-sized chunks; writes are serialized and bounded, in-flight batches survive cancellation, shutdown flushes pending data, and initialization failures are reported as outages
- Fixed saved timer state using the time a queued write eventually ran instead of the time the save was requested; ordered timer flushes with resets and preserved queued writes when a newer save was held back

### Removed

- Removed the PSS and PID devices, which Sigenergy has removed from Modbus Protocol V2.10. These were commercial products. Auto-discovery no longer probes for PSS or PID devices

---

## [2026.11.23b2] - 2026-11-23

### Added

- Added the `Clear Sensor Validation Cache` option to Advanced Settings. When enabled, the next start passes `--clear-validation-cache` to sigenergy2mqtt, so every sensor is checked again for support, and the option is then reset to off so the cache is not cleared on later starts
- Added a Cloud API DC Charger device for each DC charger, with the Charging Mode (Fast Charging, PV Surplus Charging or Sigen AI Mode), Battery Boost, Battery Boost Cut-off SOC and Surplus PV Priority (DC Charger First or Battery First) settings from the mySigen app, and the charger's weekly, monthly and lifetime charged energy, status, OCPP link status and server URL, V2X discharge settings and primary vehicle ([#355)](https://github.com/seud0nym/sigenergy2mqtt/issues/355)))
- Added Charging Power (negative while discharging to the vehicle), Vehicle SOC, Session Charged Energy and SECC Run State sensors to the Cloud API DC Charger device. These come from an endpoint that has not yet been captured during a charging session, so their meanings follow another integration using the same API and may need correcting ([#355)](https://github.com/seud0nym/sigenergy2mqtt/issues/355)))

### Fixed

- Fixed credentials containing spaces (Cloud username/password, InfluxDB username/password/token and PVOutput API key) being split into multiple command line parameters
- Fixed migration of legacy `device_name_prefix`, `discovery_prefix`, `entity_id_prefix` and `unique_id_prefix` options to `advanced.envvars`, which rewrote the array as a whole using properly escaped JSON
- Legacy options are now only removed from the configuration after their replacement has been written successfully, so a failed migration no longer loses the value
- Fixed the final service command being started with an unquoted parameter list
- Secrets are now also redacted from the log when the name contains `secret` or `credential`, and legacy option values are logged correctly when they contain spaces
- Fixed a sensor being permanently marked as unsupported (and shown as "Unsupported" on the Diagnostics page, with dashboard gauges such as Cell Temperature left empty) after the device returned a transient ILLEGAL DATA ADDRESS response during startup validation. A response is now only believed if it is repeated on up to three reads, and the result is no longer trusted blindly on later startups: sensors cached as unsupported are read again, so a wrong result corrects itself, as are sensors that the cache has not seen before (for example, those added by a software update). The cache is rewritten once on the first startup after upgrading
- Fixed the dashboard Cell Temperature gauge being empty on systems whose firmware does not support the plant-level Average Cell Temperature register; it now shows the average of the inverters' Average Cell Temperature sensors instead ([#363)](https://github.com/seud0nym/sigenergy2mqtt/issues/363))). Each inverter's average cell temperature is also shown in its device details
- Fixed a stalled Cloud API request blocking cloud sensor updates for up to 5 minutes without any error being reported, while every cloud topic was logged as overdue. Cloud API requests now time out after 30 seconds (10 seconds to connect), so the outage is reported promptly, and its message is no longer empty (`CloudControlUnavailableError('')`)
- Overdue cloud topics are logged at DEBUG level while a Cloud API outage is being reported
- Fixed a new Instant Manual Control Mode or Duration value taking about a minute (the `repeated-state-publish-interval`) to appear in Home Assistant, which caused scripts waiting for the value before turning on Instant Manual Control to time out. A value replaced within that minute was never published at all. New values are now published as soon as they are set, without waiting for the Cloud API ([#362)](https://github.com/seud0nym/sigenergy2mqtt/issues/362)))
- Fixed a sensor scan group silently and permanently stopping its updates when a sensor raised an error other than a Modbus exception. The error is now logged and the group retried
- Fixed PVOutput uploads stopping until the next restart when PVOutput (or a proxy in front of it) returned a response without rate-limit headers or with an unexpected body
- Fixed the process exiting with a success status when a worker thread crashed or the MQTT broker refused the connection, which stopped service managers using restart-on-failure (such as the supplied systemd unit) from restarting it. It now exits with status 1
- Fixed a worker thread crashing if the Modbus host became unreachable between device discovery and the thread starting; it now waits for the host
- Fixed a shutdown signal being ignored when it was received while devices were being created, or during a restart
- Fixed a refused MQTT connection shutting down sigenergy2mqtt after it had previously connected successfully (for example while the broker is restarting); this is now treated as an outage and retried
- Fixed errors raised while handling an MQTT command being discarded without being logged
- Fixed a DC charger that failed to initialise preventing startup, rather than being skipped like other device types
- Fixed `SIGHUP` reloading the configuration underneath the running threads before they had been stopped
- Fixed the range of the Active/Reactive Power Fixed Adjustment Target Value controls (plant and per-phase), which was wrong by orders of magnitude. The active power targets are now limited to ± the total rated active power of the plant, and the reactive power targets to ±60% of it
- Fixed values written to the inverter being truncated instead of rounded (for example, setting 2.01 kW wrote 2.009 kW)
- Fixed the PVOutput `l/l-avg` voltage option, which reported the line to neutral average. It now reports the true line to line voltage calculated from the three phase voltages (a balanced 230V system reports approximately 398V), and omits the voltage from an upload if a phase voltage is unavailable
- Fixed daily accumulation sensors (such as Daily Self-Consumed Energy) continuing from the previous day's total when restarted on a later day
- Fixed persistent state files being left empty if a write was interrupted (for example, by power loss), which reset accumulated totals to zero. State files are now written atomically, and an empty or corrupt state file falls back to the copy stored on the MQTT broker
- Fixed Home Assistant discovery blocking device event loops while waiting for persistent-state reads, writes, or deletes; runtime discovery now uses the asynchronous state-store API
- Fixed Inverter Power Factor incorrectly read as an unsigned integer, when Protocol specifies as signed

### Changes

- Removed the obsolete `smartport_*` legacy option migration and translations; the Smart-Port feature no longer exists
- Each MQTT client now registers a Last Will on the retained topic `sigenergy2mqtt/status/{unique_id_prefix}/{client}` (where `{client}` is the client ID without its prefix, so that the topic is the same on every start) (`offline` if the connection is lost without a clean disconnect, `online` on every connect). Home Assistant discovery includes this topic in the availability of every entity, so that entities become unavailable if sigenergy2mqtt crashes, is killed or loses power, instead of showing stale values indefinitely
- A second `SIGINT`/`SIGTERM` during shutdown now forces an immediate exit
- Bumped Docker base python image from 3.14-alpine3.24 to 3.15-alpine3.24
- Updated pycryptodome from 4.3.0 to 4.5.0
- Updated pydantic from 2.14.3 to 2.14.4

---

## [2026.11.11] - 2026-11-11

> [!IMPORTANT]
> **New opt-in option: Home Assistant child devices** (*Advanced Settings > Home Assistant Child Devices*, default off). When enabled, the logical parts of a device (for example PV strings, ESS and the plant grid sensor) appear as child devices of their parent in Home Assistant instead of as separate linked devices. Existing devices are converted in place, keeping entity history, entity IDs, device IDs and automations.
>
> **Requires Home Assistant 2026.11.0 or later.** The add-on checks the version and ignores the option on older releases. If Home Assistant is still starting when the add-on starts, the option is ignored for that run: restart the add-on once Home Assistant is running.
>
> **Action required if you enable it:** back up Home Assistant first. After restarting the add-on with the option enabled, reload the MQTT integration (*Settings > Devices & services > MQTT > ⋮ > Reload*) or restart Home Assistant. Switching the option off again needs extra steps; see the [configuration README](https://github.com/seud0nym/sigenergy2mqtt/blob/main/resources/configuration/README.md#opt_home_assistant_child_devices).

### Added

- Added additional individual battery sensors from Cloud API (Total Discharge Amount and Average Cell Voltage/Temperature)
- Added battery export limitation control from Cloud API
- Added Go Off-Grid and Go On-Grid buttons and a Grid Connection Status sensor to the Cloud API Gateway device
- Added Reset button to Diagnostics web page
- Added visibility of unpublishable and unsupported sensors to Diagnostics sensor debug logging page
- Added opt-in Home Assistant child-device discovery  (requires Home Assistant 2026.11.0+; legacy `via_device` hierarchy remains the default). Existing devices are converted in place after an MQTT integration reload, preserving entity history, device IDs and automations
- Added a persistent installation-cohort marker to support a future safe child-device default change

### Fixed

- Added a cool down on cloud rate limit errors with exponential backoff
- Fixed logging identity for cloud devices
- Reduced log spamming from every device when Home Assistant goes offline/online
- Fixed PVOutput upload verification logic for non-donators and error counting in diagnostics
- Improved pymodbus 'Skipping' logging filter to catch the send:/recv: DEBUG level transport dump records before subsequent 'Repeating'  messages
- Fixed handling of alarms that return invalid values
- Implemented ±50 W power dead band logic in BatteryStatus to prevent flapping at extremes ([#346)](https://github.com/seud0nym/sigenergy2mqtt/issues/346)))
- Fixed accumulation sensors using stale source samples when repeated publishes were suppressed; daily resets now follow successful read times across midnight
- Fixed sensor scan groups retrying every 0.1 seconds (and logging an error each time) while the MQTT broker was unreachable; failed sensors now wait for their next scan interval
- Fixed every pymodbus log message being written twice (once in pymodbus' own format)
- Removed the hex frame dump that pymodbus appends to every error message (~20 extra log lines per Modbus timeout)
- Fixed a restart loop when a thread closed its MQTT connection deliberately (e.g. the Services thread with `diagnostics.enabled: false`): the closed client stayed in the MQTT health registry and was reported as disconnected, so health checks failed and triggered a restart every few intervals
- Fixed the process exiting when the MQTT broker was unreachable at startup (each thread gave up after 3 attempts and crashed); the device threads and persistence now wait, retrying every `mqtt.retry_delay` seconds, and the wait is reported as a single broker outage
- Fixed the process exiting when the Modbus host was unreachable at startup, including after an automatic restart triggered by health check failures; startup now waits and retries (5s doubling to 60s) until the host is reachable
- Fixed health check failures caused by an unreachable Modbus host, MQTT broker or InfluxDB server triggering an automatic restart that could not fix the problem; the status is still reported as degraded, but failures only count towards a restart once the dependency is available again (or, for Modbus, after 5 minutes if the host accepts connections but the client has not recovered)
- Fixed the Modbus "disconnected (Nx total)" health check message always reporting 0 when pymodbus closed the connection itself
- Fixed a Cloud API outage not being reported as ended until every sensor that failed had read successfully again, which could take up to 15 minutes (the slowest scan group's retry backoff) or never happen after a restart

### Changed

- Sensors now publish individual availability to Home Assistant, and will be marked unavailable if state publishing fails
- Unchanged states are now only published every 60 seconds to reduce network traffic and MQTT broker load
- MQTT broker, Modbus, InfluxDB and Cloud API connectivity failures are now reported as a single "outage started" error and a single "outage ended" message (with duration and count of suppressed messages), instead of one error per sensor, scan group and client. Repeated messages during an outage are logged at DEBUG level, a new kind of error is still reported once, and a reminder is logged at ERROR level every 5 minutes while the outage continues
- Updated aiohttp from 3.14.4 to 3.14.5
- Updated paho-mqtt from 2.1.0 to 2.2.0
- Updated pycryptodome from 3.24.0 to 4.3.0
- Updated pymodbus from 3.15.0 to 3.16.2
- Updated pydantic-settings from 2.15.0 to 2.16.2

---

## [2026.10.10] - 2026-10-10

### Added

- Optional Sigenergy Cloud access using the unofficial mySigen API to expose controls and sensors not available via local Modbus
- MQTT Connection metrics

### Fixed

- Fixed "DiagnosticsRegistry Provider 'pvoutput' failed: 'NoneType' object has no attribute 'value'" error message ([#323](https://github.com/seud0nym/sigenergy2mqtt/issues/323))
- Improved pymodbus 'Skipping' logging filter to catch subsequent 'Repeating'  messages

### Changed

- Refactored former monolithic main module into separate concerns modules
- Removed the SensorProtocol Protocol from the sensor implementation and exports, and stop inheriting the Protocol from Sensor
- Converted Device and ModbusDevice to concrete base classes by removing the ABCMeta metaclass
- Removed needless ABC inheritance from several sensor base classes such as RemoteEMSLimit and ESSPreHeatingTOUTime
- Refactored the InfluxDB query methods into the Home Assistant backfill workflow to keep core functionality focussed on writes
- Removed InfluxDB query metrics when HA sync disabled
- Metrics and Runtime Configuration publishing to MQTT now require explicit opt-in (both are still available through the diagnostics web UI)
- Changed the state store persistence default to prefer MQTT over local disk storage
- Updated home-assistant/builder from `2026.06.0` to `2026.09.0`

---

## [2026.9.15] - 2026-09-15

### Fixed

- Fixed crash risk in InfluxDB _matches_filter service.py
- Fixed startup sequence race condition that caused command-line logging level options to be ignored (exposed in logs for [#269](https://github.com/seud0nym/sigenergy2mqtt/issues/269))

### Changed

- Enhanced escaping in InfluxDB line protocol for tags and fields
- Refactored InfluxDB writer logic to prepare for v3 implementation
- Restored the documented precedence so explicit command-line options override existing environment variables (exposed in logs for [#269](https://github.com/seud0nym/sigenergy2mqtt/issues/269))
- Added undocumented 2-phase OutputType "Double Live Wire" (L1/L2) to prevent start-up crash ([#269](https://github.com/seud0nym/sigenergy2mqtt/issues/269))

---

## [2026.9.10] - 2026-09-10

### Fixed

- Fixed startup crash when probing Protocol V2.9 DC Charger sensors on firmware supporting only V2.8 or lower ([#264](https://github.com/seud0nym/sigenergy2mqtt/issues/264))

### Changed

- Refactored WriteableSensorMixin and derived classes to use transport-agnostic pattern

---

## [2026.9.9] - 2026-09-09

### Added

- Added configuration of runtime settings via MQTT and the diagnostics web UI
- Added ability to set sensor debug logging state via MQTT and the diagnostics web UI
- Added enhanced logging for unconsumed source values in derived sensors
- Added derived sensor that estimates the remaining battery duration in hours (negative values indicate time to discharge; positive time to charge)

### Fixed

- Fixed state class validation for energy sensors and update DC Charger capacity sensors to correct state class ([#238](https://github.com/seud0nym/sigenergy2mqtt/issues/238))
- Fixed index out of range error during MQTT state store retries drain
- Fixed bug that allowed derived sensors to bind to stale devices on restart, causing them to fail to update
- Fixed Home Assistant start-up log message "No device components to cleanup for sigen_diagnostics, node_id 'None'"
- Reduced log level for expected WebSocket timeout errors in diagnostics server

### Changed

- Added Lifetime RTE, Plant Active Power, Plant PV power and Third-party PV Power gauges to dashboard
- Refactored writeable sensor mixins to separate transport from entity behaviour
- Refactored Protocol class name to ProtocolVersion because it shadowed typing.Protocol
- Implemented improved firmware update detection and subsequent restart policy
- Implemented stale state solutions for Derived Sensors
- Simplified Metrics sensors by removing the need for _update_internal_state to be overridden in most cases
- Set maximum value for DC Charger Max Charging/Discharging Power Limit from Rated Charging/Discharging Power
- Upgraded `pydantic-settings` from 2.14.2 to 2.15.0
- Upgraded `pymodbus` from 3.14.0 to 3.15.0

---


## [2026.8.8] - 2026-08-08

### Added

- Added diagnostics Web UI
- Added health monitoring of InfluxDB writes and PVOutput uploads (if these services are enabled)
- Added monitorable state property to allow health monitoring to be disabled for specific sensors via sensor overrides
- Added the ability to over-ride the MQTT QoS and retain flags via sensor overrides
- Added derived sensor for battery status ('Charging', 'Discharging', 'Full', 'Empty', 'Cutoff', 'Idle', and 'Unknown')
- Added derived sensor for grid activity ('Importing', 'Exporting', 'Idle', and 'Unknown')

### Fixed

- Fixed infinite tight loop in PVOutput status service when lock times out
- Fixed "Task was destroyed but it is pending!" warning during restart after firmware upgrade (or other restart event)
- Fixed missing device classes and state classes for Home Assistant ([#219](https://github.com/seud0nym/sigenergy2mqtt/issues/219))
- Fixed DerivedSensors did not respect the repeated state publishing interval setting
- Ignored accumulation intervals of two hours or longer to avoid clock-jump spikes
- Reset daily energy sensors when their upstream lifetime counter decreases
- InfluxDBService was not properly shutdown aware
- The `no-metrics` configuration flags now only disable metric publishing to MQTT as documented, but metrics are still recorded for the diagnostics web UI
- Always use sigenergy2mqtt object_id for topic naming when `sigenergy_local_modbus_naming` enabled otherwise dashboard presentation is broken ([#236](https://github.com/seud0nym/sigenergy2mqtt/issues/236))

### Changed

- Health monitoring of topic updates are now enabled by default (previously only enabled during debugging)
- Upgraded `pymodbus` from 3.13.1 to 3.14.0

---

## [2026.7.4] - 2026.07.04

### Added

- Added automatic restart of the main loop if the health check fails
- Added exception handling for derived sensor updates
- Implemented StateStore and MonitorService clean functionality

### Changed

- Simplified application initialization and configuration handling
- Adjusted some more logging messages to reduce noise
- Refactored application of sensor overrides to enhance debug logging
- Increased the default Modbus auto-discovery timeout from 0.25 s to 0.5 s
- Simplified MQTT client health checks to prioritize last message timing and improve logging clarity

### Fixed

- Fixed sequencing of pymodbus logging configuration for suppression of Modbus "ERROR: request ask for ... Skipping." log messages
- Fixed merging of sensor overrides to prevent over-writing
- Relaxed PV power sanity checking to allow small negative values and removed the zero minimum restriction. ([#207](https://github.com/seud0nym/sigenergy2mqtt/issues/207))
- Implemented defensive futures cancellation and proper async persistence offloading to mitigate StateStore TimeoutErrors ([#207](https://github.com/seud0nym/sigenergy2mqtt/issues/207))
- Clamped negative self-consumed power values to zero
- Improved MQTT reconnection state handling during restarts
- Added missing DC-Charger Running State options
- Mitigated Docker-related security findings
- Fixed PowerFactor fallback calculation to correctly handle when active/reactive power are not publishable or not yet acquired

---

## [2026.6.21] - 2026-06-21

### Added

- Added metrics tracking for PVOutput uploads, errors, and skipped uploads, including localized metric labels
- Added configurable log level control for PVOutput upload payload logging
- Added sanity-check limits for SystemTime and SystemTimeZone Modbus entities
- Added client identifiers to connection and disconnection logging for improved diagnostics

### Changed

- Standardized client disconnection handling across all client types
- Centralized Modbus validation logic and replaced Pydantic ValidationError usage with a custom ConfigurationError
- Upgraded Docker base image to Python 3.14 on Alpine 3.24
- Upgraded `pydantic-settings` from 2.14.1 to 2.14.2
- Upgraded `pymodbus` from 3.13.0 to 3.13.1
- Reduced application log verbosity and general log noise
- Improved device discovery logging detail
- Deferred PVOutput metrics reporting and skipped-upload logging until processing completion
- Standardized default log level naming to the technical value INFO across translations
- Updated release workflow to pull the latest changes before dependency checks

### Fixed

- Fixed PV generation sensor state_class values to prevent sanity-check validation issues ([#200](https://github.com/seud0nym/sigenergy2mqtt/issues/200))
- Fixed ConfigurationError raised for valid Modbus configurations with auto-discovery cache ([#203](https://github.com/seud0nym/sigenergy2mqtt/issues/203))
- PV Total Generation Today and PV Total Generation Yesterday were incorrectly marked as enabled by default in Home Assistant
- Corrected unsigned integer sanity-check range validation logic
- Corrected minimum delta validation for unsigned integer values
- Fixed double-counting of PVOutput upload errors on HTTP failures
- Reset PVOutput skipped status when payload changes are detected
- Corrected Japanese translations affected by an unintended replacement of the term "情報"
- Improved handling of timezone retrieval failures by defaulting to UTC
- Added handling for missing timezone offset values
- Refined timezone-related logging and error reporting
- Adjusted PVCurrentSensor minimum sane value to allow for measurement errors (or potential wiring issues?) ([#203](https://github.com/seud0nym/sigenergy2mqtt/issues/203))

---

## [2026.6.14] - 2026-06-14

### Added

- Added Inverter and Plant estimated self-consumed power and daily energy sensors (thanks to @swainstm https://whrl.pl/RgV4Rd)
- Added health check for Docker to MonitorService and also published it to MQTT for other potential monitoring services
- Added default suppression of Modbus "ERROR: request ask for ... Skipping." log messages and added count of skipped messages to Metrics
- Added `SIGENERGY2MQTT_MODBUS_LOG_SKIPPED` configuration setting so that Modbus "ERROR: request ask for ... Skipping." log messages can be logged if required
- Added `SIGENERGY2MQTT_LOG_FMT` configuration setting and CLI argument to allow override of the log message format
- Added `SIGENERGY2MQTT_MODBUS_AUTO_DISCOVERY_NETWORKS` configuration setting and CLI argument to allow scanning of specific CIDR networks during auto-discovery
- Added `SIGENERGY2MQTT_MODBUS_AUTO_DISCOVERY_EXCLUDE` configuration setting to exclude devices from auto-discovery
- Added `SIGENERGY2MQTT_MODBUS_AUTO_DISCOVERY_MAX_DEVICE_ID` configuration setting to limit the number of device IDs (default=10) that auto-discovery will scan
- Added new sensors defined in Modbus Protocol V2.9 (sensors may not be available depending on device/firmware):
  - New PSS and PID devices, and configuration/auto-discovery changes to support them (these are commercial/enterprise products, not residential)
  - DC Charger:
    - Discharging Current
    - Current Discharging Capacity
    - Current Discharging Duration
    - Total Charging Capacity
    - Total Discharging Capacity
    - Rated Charging Power
    - Rated Discharging Power
    - Max Charging Power Limit
    - Max Discharging Power Limit
  - Plant
    - PV Total Generation Today
    - PV Total Generation Yesterday
    - Average Cell Temperature
    - PCC Power Factor Adjustment Target Value (Grid Import) - Sigen PV M1-HYB series _only_
    - PCC Power Factor Adjustment Target Value (Grid Export) - Sigen PV M1-HYB series _only_
    - Grid Power Loss Lockout Alarm Clear
    - New ESS Preheating Device - Sigen PV M1-HYA/HYB series _only_

### Changed

- Auto-discovery now prioritizes statically configured Modbus hosts and unions newly discovered Modbus device IDs with existing configurations (fixes [#191](https://github.com/seud0nym/sigenergy2mqtt/issues/191))
- Improved Modbus auto-discovery with detailed per-host device ID logging and fixed stale serial number tracking during re-scans
- Improved Modbus auto-discovery with quiet connection handling and sequential device scanning
- Increased Modbus auto-discovery timeout to 5 minutes
- Removed legacy add-sensor helpers and migrated to declared derived sources
- Created `AccumulationSensor` base class and refactored `ResettableAccumulationSensor` to inherit from it
- Enabled cross-device derived sensors pattern for delayed sensor binding
- Simplified `set_source_values` method signature across sensor classes
- Restored debug guard for monitor topic update tracking
- AC Chargers not connected to backup circuit caused startup to fail during a grid outage, so they are now skipped and will be retried when the grid restores
- Upgraded `pydantic-settings` to 2.14.1 
- Upgraded `requests` to 2.34.2
- Derived sensors now declare source dependencies via constructor injection
- Implemented asynchronous configuration loading and auto-discovery support to improve startup performance
- When Power Factor is calculated because the Modbus interface provides an insane value, the log message will now only be visible if debug logging is enabled for that sensor
- Metrics reads now count physical reads rather than imputing the time to read a single register 
- Simplified PlantConsumedPower when using calculated consumption method to use new CrossDeviceDerivedSensor logic rather than relying on MQTT notifications
- Modified early detection of Modbus 0x02 ILLEGAL_DATA_ADDRESS exceptions to use a pre-scan approach rather than hard-coding known problematic registers
- SystemTime, StartupTime and ShutdownTime sensors now return correct date/time adjusted to the SystemTimeZone
- Default logging level is now INFO instead or WARNING
- MonitorService now longer starts if only doing a --clean execution
- As of Modbus Protocol V2.9, power dispatch sensors require Remote EMS to be enabled and the EMS to be in PCS Remote Control Mode for them to take effect. The affected sensors are:
  - Active Power Fixed Adjustment Target Value
  - Reactive Power Fixed Adjustment Target Value
  - Active Power Percentage Adjustment Target Value
  - Q/S Adjustment Target Value
  - Power Factor Adjustment Target Value
  - Phase A/B/C Active Power Fixed Adjustment Target Value
  - Phase A/B/C Reactive Power Fixed Adjustment Target Value
  - Phase A/B/C Active Power Percentage Adjustment Target Value
  - Phase A/B/C Q/S Fixed Adjustment Target Value


### Fixed

- Fixed deadlock when running auto-discovery ([#177](https://github.com/seud0nym/sigenergy2mqtt/issues/177))
- Fixed auto-discovery so that the cache was only used when auto-discovery was explicitly enabled as "once"
- Fixed incorrect popping of aliased device ID keys during discovery merge which led to device config loss
- Fixed the Phase Current and Phase Voltage sensors object_id when the inverter is a single-phase inverter
- Fixed min/max for Active/Reactive Power Fixed Adjustment Target Value sensors to use total Rated Active Power of attached inverters as the base for calculation
- Fixed invalid state when a TimestampSensor had a raw value of 0
- Fixed pymodbus logging namespace
- Fixed issue where auto-discovery would attempt to restore its cache from MQTT even if MQTT persistence was disabled
- Fixed handling of missing Modbus hosts during validation
- Fixed logic for store_false MQTT persistence redundancy flag in configuration parser
- Fixed sanity check errors on daily counter resets for TOTAL_INCREASING sensors

### Removed

- BREAKING CHANGE: Removed sensors which are sourced by direct access to third-party PV generation devices (e.g. Enphase) and related "smart-port" configuration in config files, environment variables and command line options

---


## [2026.4.16] - 2026-04-16

### Fixed

- Fixed the PVOutput extended fields (V7-V12) to allow zero values to be included in the payload

---

## [2026.4.15] - 2026-04-15

### Changed

- Modified the PVOutput extended fields (V7-V12) to allow up to 4 decimal places (even though the API Specification indicates that the values are integers) so that they can be used for tariff rates

---

## [2026.4.14] - 2026-04-14

### Added

- Added `SIGENERGY2MQTT_HASS_SENSORS_ENABLED_BY_DEFAULT` environment variable for setting initial state of Home Assistant sensors
- Added `SIGENERGY2MQTT_SENSOR_OVERRIDES_JSON` environment variable to allow complex sensor overrides via JSON strings

### Changed

- Refactored state persistence (where transient states are saved to disk and restored after a restart) to use MQTT retained messages so that state can be restored even if the app is moved to another host after, for example, a hardware failure, or to migrate more easily from one installation method to another such as a Linux install to Docker, or Docker to Home Assistant add-on, without having to find and restore the state directory
- Allow PVOutput extended v7-v12 fields and the temperature source to be backed by Home Assistant sensors when running as a Home Assistant add-on, or by explicit MQTT topics (in addition to using sensor class names or entity ids for v7-v12) ([#168](https://github.com/seud0nym/sigenergy2mqtt/discussions/168))
- Upgraded `pymodbus` from 3.12.1 to 3.13.0

### Fixed

- Use zero-length payload rather than None when deleting retained MQTT messages
- The reset controls for daily accumulation sensors in Home Assistant were incorrectly marked as enabled by default (only affects new or cleaned installations)

---

## [2026.4.4] - 2026-04-04

_NOTE: Includes all changes from the 2026.3.21b2 beta release_

### Changed

- Simplified Inverter naming to use unchanged model and serial number acquired via the Modbus registers
- Set sanity check min/max values for PV string current (0-50A) and voltage (0-1000V) sensors
- Expanded DeviceClass and StateClass enums with comprehensive Home Assistant standard definitions and validation logic
- Dockerfile updated to use python:3.14-alpine3.23 and no-cache pip install across both native Docker and Home Assistant add-on, with mitigation for CVE-2026-27171
- Set PYTHONUNBUFFERED=1 environment variable in Dockerfile
- Standardised logging prefixes across devices and sensors using new log_identity field
- Upgraded `requests` from 2.32.5 to 2.33.1

### Fixed

- Updated and renamed several environment variables in documentation, and added unit test to verify documentation coverage for constants. ([#151)](https://github.com/seud0nym/sigenergy2mqtt/issues/151)))
- Return None instead of 0 when no state is available for derived sensors
- Fixed naming convention for multiple Modbus host installations
- Fixed Docker image naming convention in CI/CD workflow to ensure multi-arch manifests are generated correctly.



## [2026.3.21b2] - 2026-03-21

### Added

- Internationalisation framework supporting translations of device names, sensor names, sensor attributes, enumeration sensor options, and alarm descriptions
- Translations for German, Spanish, French, Italian, Dutch, Portuguese, Japanese, Korean, and Simplified Chinese (generated by Claude Opus 4.5 LLM), including for the App Configuration User Interface
- New debug logging option for the App run script for advanced debugging or suppression of unwanted messages
- New configuration options to automatically publish all sensor data to InfluxDB (v1/2), with the ability to import historical `sigenergy2mqtt` sensor data from an existing InfluxDB `homeassistant` database
- Option to configure environment variables for advanced configuration
- New environment variable `SIGENERGY2MQTT_REPEATED_STATE_PUBLISH_INTERVAL` to control the interval at which repeated state publishes are sent to MQTT
- New metric for Modbus physical reads percentage
- New metrics for MQTT publish failures count and physical publish percentage
- New metrics for InfluxDB activity (when enabled)
- Ability to reset metrics counters
- Automatic effective restart when a firmware upgrade is detected, to ensure firmware and protocol version dependent configuration is correctly applied

### Changed

- Simplified Inverter naming to use unchanged model and serial number acquired via the Modbus registers
- On firmware SPC113 and later, ESS Max Charging/Discharging and PV Max Power limits are now globally available; the validation override option added in 2026.1.20 is ignored for these firmware versions
- Improved Modbus read sanity checking to better target the requirements of specific sensors
- PVOutput output uploads are now only verified at end-of-day upload (previously also verified when the upload was unchanged from the previous upload)
- Refactored config module to use Pydantic to reduce complexity and improve testability
- Migrated Metrics to `threading.Lock`, resolving stalls caused by cross-event-loop lock sharing
- Metrics are now updated in a worker thread to remove potential delays
- Improved readability of alarm messages by removing the numeric prefix
- Inverter PACK/BCU Count entity category is now `Diagnostic`
- Set sanity check min/max values for PV string current (0-50A) and voltage (0-1000V) sensors
- Expanded DeviceClass and StateClass enums with comprehensive Home Assistant standard definitions and validation logic
- Upgraded `psutil` from 7.2.1 to 7.2.2
- Upgraded `pymodbus` from 3.11.4 to 3.12.1
- Upgraded `requests` from 2.32.5 to 2.33.1

### Deprecated

- Sensors which are sourced by direct access to third-party PV generation devices (e.g. Enphase) will be removed in a future release

### Fixed

- MPPT Count was misspelt as MPTT
- AC Charger Charging Power: fixed incorrect entity id (`sigen_0_ac_charger_2_rated_charging_power` → `sigen_0_ac_charger_2_charging_power`) and added missing measurement state class
- DC Charger sensors were incorrectly marked as applicable to PV-only inverters
- DC Charger Vehicle Battery Voltage entity id incorrectly identified it as an inverter sensor (`sigen_0_inverter_1_vehicle_battery_voltage` → `sigen_0_dc_charger_1_vehicle_battery_voltage`)
- Grid Code Over Frequency Derating entity id incorrectly contained `hvrt` (`sigen_0_grid_code_hvrt_over_frequency_derating` → `sigen_0_grid_code_over_frequency_derating`)
- Per-sensor scan jitter that could defeat read-ahead optimisation
- Fixed naming convention for multiple Modbus host installations

---

## [2026.1.20] - 2026-01-20

### Added

- New option to turn off the validation that disables ESS Max Charging/Discharging and PV Max Power limits when Remote EMS is enabled and Remote EMS Control Mode is not Command Charging/Discharging ([#78](https://github.com/seud0nym/sigenergy2mqtt/discussions/78))
- New Monitor service that runs when debugging is enabled to verify MQTT publishes

### Changed

- Configuration options completely reorganised into groups; existing configuration is automatically migrated to the new structure on first run after upgrading
- Default source for Consumed Power is now "Total Load" on firmware supporting Modbus Protocol V2.8 (previous firmware continues to use the "Calculated" method)
- Timestamps in log lines are now consistently formatted ([#92](https://github.com/seud0nym/sigenergy2mqtt/issues/92))
- Added undocumented EMSWorkMode for VPP Scheduling ([TypQxQ/Sigenergy-Local-Modbus#289](https://github.com/TypQxQ/Sigenergy-Local-Modbus/pull/289))
- Increased size of Modbus pre-reads to improve performance and reduce Modbus requests
- Minimum Python version is now 3.12
- Refactored Sensor class hierarchy with typing rules to improve code quality and robustness
- Refactored Metrics service to use standard Sensor instances
- Refactored common classes to reduce cyclical imports
- Increased code test coverage to over 90%

### Fixed

- Fixed maximum number of PV strings assertion that caused issues on new inverter models supporting up to 36 PV strings
- Fixed Unit of Measurement for Plant Max Apparent Power (should be kVA, not kVar)
- Fixed bug in auto-discovery that could incorrectly assume a server exists in edge cases
- Fixed auto-discovery logic to prevent premature exit when a serial number retrieval fails, ensuring all device types are correctly checked
- Fixed automatic disabling of future publishing of an updatable sensor on write failure; sensor is now always force-published after an update attempt even if it fails
- Fixed bug that could cause metrics to be published even when disabled
- Fixed bug that allowed Derived Sensors to be added to a device when their protocol version exceeded the device's protocol version
- Fixed various issues relating to running against older firmware than expected ([#96](https://github.com/seud0nym/sigenergy2mqtt/issues/96))
- Configuration User Interface now correctly enforces the documented minimum scan interval of 1 second ([#93](https://github.com/seud0nym/sigenergy2mqtt/issues/93))

---

## [2026.1.3] - 2026-01-03

### Changed

- Minor code changes to support integration and unit testing
- Removed unused classes
- Upgraded `psutil` from 7.2.0 to 7.2.1
- Upgraded `scapy` from 2.6.1 to 2.7.0
- Upgraded `ruamel-yaml` from 0.18.17 to 0.19.1

### Fixed

- Fixed bug that caused external MQTT broker configuration to always default to 127.0.0.1 ([#88](https://github.com/seud0nym/sigenergy2mqtt/issues/88))
- Fixed minor bugs revealed by new integration and unit tests

---

## [2025.12.29] - 2025-12-29

### Changed

- Removed Grid Phase Current/Voltage sensors that were in the pre-release V2.8 protocol but not in the final release (these registers always returned ILLEGAL DATA ADDRESS)

### Fixed

- Fixed `RuntimeWarning` about coroutines not being awaited that broke PVOutput uploads and setting sensor values ([#84](https://github.com/seud0nym/sigenergy2mqtt/issues/84))
- Fixed sanity check on power sensors that did not have `gain=1000` ([#85](https://github.com/seud0nym/sigenergy2mqtt/issues/85))
- Fixed variable access outside of scope error that occurred occasionally when handling a PVOutput upload failure ([#84](https://github.com/seud0nym/sigenergy2mqtt/issues/84))
- Maximum number of Modbus registers read in a single scan corrected to 124 (not 125)

---

## [2025.12.27] - 2025-12-27

### Fixed

- Write-only controls (AC/DC-Charger Start/Stop, and Plant/Inverter Power On/Off) were not working ([#83](https://github.com/seud0nym/sigenergy2mqtt/issues/83))
- AC-Charger Total Energy Consumed state class corrected to `TOTAL_INCREASING` ([#83](https://github.com/seud0nym/sigenergy2mqtt/issues/83))

---

## [2025.12.25] - 2025-12-25

### Changed

- Increased maximum allowed value of LVRT Negative Sequence Reactive Power Compensation Factor to at least 20.0 (previously 10.0 as documented) ([#80](https://github.com/seud0nym/sigenergy2mqtt/issues/80#issuecomment-3689277867))
- Upgraded `psutil` from 7.1.3 to 7.2.0

### Fixed

- Fixed various minimum/maximum validation issues
- Fixed error `expected float for dictionary value @ data['min']` when processing MQTT discovery message topic ([#81](https://github.com/seud0nym/sigenergy2mqtt/issues/81))
- Fixed potential issue creating battery sensors when both Hybrid and PV inverters are installed in the same Plant

---

## [2025.12.23] - 2025-12-23

### Added

- New option to replace percentage sliders with number edit boxes

### Changed

- Further optimisation of Modbus register pre-reads during sensor scanning
- Refactored code to remove unnecessary properties

### Fixed

- Removed clean of devices on upgrade, which was causing associated statistics helper entities to be removed ([#77](https://github.com/seud0nym/sigenergy2mqtt/discussions/77))
- Sensor scan group tasks no longer start if all sensors are unpublishable ([#79](https://github.com/seud0nym/sigenergy2mqtt/discussions/79))
- Fixed handling of systems without battery modules attached ([#80](https://github.com/seud0nym/sigenergy2mqtt/issues/80))

---

## [2025.12.20] - 2025-12-20

### Added

- Option to use either of the new V2.8 Total/General Load Power sensors as the source for the Plant Consumed Power sensor, instead of calculating from multiple inputs
- Cache hits percentage metric

### Changed

- Modified handling of sensors that fail with ILLEGAL DATA ADDRESS errors — they are no longer permanently marked as unpublishable
- Upgraded `ruamel-yaml` from 0.18.16 to 0.18.17

### Fixed

- DC-Charger power was not included in consumption calculation after the entity id rename in 2025.12.16 ([#74](https://github.com/seud0nym/sigenergy2mqtt/issues/74))
- Fixed `UnboundLocalError` during initialisation when a second inverter was found

---

## [2025.12.18] - 2025-12-18

### Fixed

- Fixed bug that prevented switch sensors (e.g. Remote EMS) from being toggled
- Fixed register count calculation for non-contiguous read optimisation, plus minor adjustments to contiguous read optimisation

---

## [2025.12.16] - 2025-12-16

### Added

- Implemented Sigenergy Modbus Protocol V2.8 (2025-11-20), including:
  - New Sigenergy Plant Grid Code device for managing HVRT, LVRT, and Over/Under-frequency settings
  - Plant-level alarm sensors
  - Plant General/Total Load Power sensors
  - Plant Grid Sensor phase current and voltage sensors
  - Plant Active Power Regulation Gradient control
  - DC Charger Running State
  - Support for new inverter models with up to 36 PV strings

### Changed

- All sensors are now Modbus Protocol version aware and only scanned/published if the firmware supports that protocol version
- Sensor changes from Protocol V2.8 will not be published until appropriate firmware is installed
- Write operations are now validated before committing; failed validations are logged
- Upgraded `pymodbus` from 3.11.3 to 3.11.4
- Improved performance of non-contiguous multi-register scans
- Improved write performance and subsequent read/publish of updated value

### Removed

- Sensors not available on some specific inverter models (does not affect SigenStor or Sigen Hybrid)

### Fixed

- Fixed data points randomly missing in uploads to PVOutput
- Fixed issue where sum of PVOutput export/import time period values might not equal total exports/imports
- Fixed decimal precision on maximum value of updatable Plant sensors: PV Max Power Limit, Grid Max Export/Import Limit, PCS Max Export/Import Limit
- Fixed entity ids of DC Charger sensors that were incorrectly named as Plant sensors (e.g. `sigen_0_plant_vehicle_battery_voltage` → `sigen_0_dc_charger_1_vehicle_battery_voltage`)
- Fixed Max Charge Limit, Max Discharge Limit, and PV Max Power Limit controls to only be available when the relevant Remote EMS mode is active
- Fixed controls for Independent Phase Power Control values to only be available when that mode is enabled

---

## [2025.11.23] - 2025-11-23

### Added

- New options for specifying which voltage value is uploaded to PVOutput ([#61](https://github.com/seud0nym/sigenergy2mqtt/issues/61))

### Fixed

- Added missing sensor: `InverterPowerFactorAdjustmentFeedback`
- `ACChargerChargingPower` was incorrectly decoded as unsigned; corrected to signed
- `ACChargerRatedVoltage` was incorrectly decoded as signed; corrected to unsigned
- Inverter `PhaseCurrent` was incorrectly decoded as unsigned; corrected to signed

---

## [2025.11.19] - 2025-11-19

### Added

- Support for defining time periods matching PVOutput tariff slots (peak, off-peak, shoulder, high-shoulder) for uploading exports and imports to the correct tariff slot

### Fixed

- Fixed handling of decimal places on PVOutput extended data ([#59](https://github.com/seud0nym/sigenergy2mqtt/issues/59))
- Modified Inverter Power Factor error handling: when an invalid value is read from Modbus, the actual Power Factor is now calculated from Active Power and Reactive Power and published, rather than discarding the value

---

## [2025.11.11] - 2025-11-11

### Added

- New optional configuration options to control ping timeouts, and Modbus timeouts and retries, during auto-discovery

### Changed

- Modified verification of end-of-day PVOutput updates to work around an issue where PVOutput silently ignores uploads
- Upgraded `psutil` from 7.1.1 to 7.1.3
- Upgraded `ruamel-yaml` from 0.18.15 to 0.18.16

### Fixed

- Fixed missing device class that caused enumeration values to not be available in Home Assistant ([whrl.pl/RgRDwB](https://whrl.pl/RgRDwB))
- Fixed missing data type in derived sensors that caused a crash on start when they were used as PVOutput extended data ([#59](https://github.com/seud0nym/sigenergy2mqtt/issues/59))

---

## [2025.10.21] - 2025-10-21

### Added

- PVOutput battery data support (for donators): status updates now automatically include Battery Power, SoC, Usable Capacity, and Lifetime Charge/Discharge

### Changed

- All scan intervals now have a minimum of 1 second
- Generation and consumption uploaded to PVOutput is now the power value over the status interval (rather than lifetime energy), so the system shows correctly in Live Outputs
- Energy sensor values in PVOutput extended data fields now send the power value over the status interval for consistency
- The entity id can now be used to specify PVOutput extended data fields (sensor class name still supported)
- Changed random MQTT Client ID generation to resolve entropy issues in Docker containers ([#47](https://github.com/seud0nym/sigenergy2mqtt/issues/47))
- Upgraded `psutil` from 7.1.0 to 7.1.1

### Fixed

- Fixed graceful exit with an appropriate error message when auto-discovery fails to find a device ([#49](https://github.com/seud0nym/sigenergy2mqtt/issues/49))
- Fixed bug in detection of PVOutput donation status that caused it to always be false, preventing extended data fields from being uploaded
- Data errors in PVOutput uploads are now reported correctly and no longer trigger a retry
- During a grid outage, AC/DC charger power is now excluded from Plant Consumed Power calculation

---

## [2025.10.12] - 2025-10-12

### Changed

- Internal code refactoring in PVOutput services

### Fixed

- Fixed `default_entity_id` missing platform prefix in Home Assistant MQTT auto-discovery, which caused all sensors to be named `unnamed_device_xx_xxx` on new installs ([#44](https://github.com/seud0nym/sigenergy2mqtt/issues/44), [#45](https://github.com/seud0nym/sigenergy2mqtt/issues/45))

---

## [2025.10.5] - 2025-10-05

### Added

- PVOutput donators can now specify up to six numeric sensor classes as extended data
- Verification of PVOutput daily upload with retry if not recorded correctly
- Tracing of Modbus packets when sensor debugging is enabled

### Changed

- Reworked PVOutput upload scheduling to fix end-of-day drift past midnight ([#36](https://github.com/seud0nym/sigenergy2mqtt/issues/36))
- Upload of exports and imports can now be disabled (consumption was already optional)
- End-of-day totals upload can now run at the same interval as status updates, making export/import/peak power changes visible during the day
- Auto-discovery now scans Modbus devices with the lowest latency first to prefer Ethernet over Wi-Fi
- Auto-discovery now ignores already detected serial numbers to prevent duplication on devices with both Ethernet and Wi-Fi
- MQTT connection on start-up now retries 3 times at 30-second intervals before failing
- Upgraded `pymodbus` from 3.11.2 to 3.11.3

### Fixed

- Fixed state class for Total Consumption on Smart Load ports (corrected to `TOTAL_INCREASING`) ([#39](https://github.com/seud0nym/sigenergy2mqtt/pull/39))
- Home Assistant MQTT auto-discovery now includes `default_entity_id` as required by Core 2025.10
- Fixed various cases where some data was missing from PVOutput uploads

---

## [2025.9.24-1] - 2025-09-24

### Fixed

- Fixed an issue where installations with multiple inverters were still unable to manually define multiple device IDs ([#36](https://github.com/seud0nym/sigenergy2mqtt/issues/36))

---

## [2025.9.24] - 2025-09-24

### Added

- PVOutput donators can now specify up to six numeric sensor classes as extended data
- Verification of PVOutput daily upload with retry if not recorded correctly

### Changed

- Refactored Phase sensors and sensors with string values to remove code duplication
- Refactored sensor publishing locking strategy
- Refactored Modbus handling to reduce the number of reads and improve performance at high-frequency scan intervals
- Added sanity checks to inverter power factor and temperature sensors
- Upgraded `home-assistant/builder` from 2025.03.0 to 2025.09.0
- Upgraded `pymodbus` from 3.11.1 to 3.11.2
- Upgraded `psutil` from 7.0.0 to 7.1.0

### Fixed

- Fixed installations with multiple inverters being unable to enter multiple device IDs ([#36](https://github.com/seud0nym/sigenergy2mqtt/issues/36))
- Fixed auto-discovery not being overridable by manually configuring a Sigenergy Modbus Host ([#36](https://github.com/seud0nym/sigenergy2mqtt/issues/36))
- Fixed auto-discovery duplicating plant and inverters when connected via both Ethernet and Wi-Fi ([#36](https://github.com/seud0nym/sigenergy2mqtt/issues/36))
- Fixed AC/DC Charger Start/Stop actions being reversed
- Fixed MQTT subscriptions not being renewed on reconnection to the broker, preventing control changes and PVOutput uploads until restart
- Status uploads to PVOutput are now only sent if source sensors are being updated

---

## [2025.8.31] - 2025-08-31

### Added

- Auto-discovery of Sigenergy Modbus hosts and device IDs (runs by default when no host is specified, or can be forced manually)
- `CRITICAL` logging level for PVOutput, MQTT, and Modbus to suppress all non-fatal log messages

### Changed

- Upgraded `pymodbus` from 3.11.0 to 3.11.1
- Upgraded `requests` from 2.32.4 to 2.32.5
- Upgraded `ruamel.yaml` from 0.18.14 to 0.18.15
- Alarm sensor values are now capped at the Home Assistant limit of 255 characters
- `.yaml` files are now excluded from stale file clean-up

### Fixed

- Fixed bug in resetting calculated daily sensors on restart
- Fixed names of AC/DC Charger Start/Stop buttons (previously labelled as Power On/Off)

---

## [2025.8.15] - 2025-08-15

### Fixed

- Fixed `AssertionError` when creating AC Charger device

---

## [2025.8.11] - 2025-08-11

### Added

- MQTT broker communication can now be configured to use TLS/SSL encryption ([#19](https://github.com/seud0nym/sigenergy2mqtt/issues/19))

### Changed

- Sensor attributes now include the source for derived (calculated) sensors and relevant comments from the Modbus Protocol document
- Consumed Power now includes AC/DC Charger output power
- Alarms and AC/DC Charger power sensors are now refreshed at the realtime scan interval (default: 5s)
- Upgraded to `pymodbus` 3.11.0
- App is now built from the same wheel as the Docker build, rather than pulling from PyPI

### Fixed

- Smart Load Power sensors (01–24) had incorrect Unit of Measurement (kWh → kW) and Device Class (Energy → Power) ([#20](https://github.com/seud0nym/sigenergy2mqtt/issues/20))

---

## [2025.8.5] - 2025-08-05

### Changed

- Improved accuracy of sensor scanning intervals
- Improved general exception logging
- PVOutput last-updated warnings now appear at most once per hour

### Fixed

- Fixed `dictionary changed size during iteration` error in PVOutput services ([#16](https://github.com/seud0nym/sigenergy2mqtt/issues/16))
- Fixed infinite loop on error in PVOutput services ([#16](https://github.com/seud0nym/sigenergy2mqtt/issues/16))
- Fixed incorrect device class and state class for inverter `Reactive Power Fixed Value Adjustment Feedback`
- Fixed `Lock bound to different event loop` error during metrics publish
- Logged failure to connect to MQTT broker rather than failing silently

---

## [2025.8.3] - 2025-08-03

### Fixed

- Fixed merging of app configuration when a configuration file was used ([#14](https://github.com/seud0nym/sigenergy2mqtt/issues/14))

---

## [2025.8.2-1] - 2025-08-02

### Fixed

- Fixed bug introduced in 2025.8.2 when handling command line options ([#15](https://github.com/seud0nym/sigenergy2mqtt/issues/15))

---

## [2025.8.2] - 2025-08-02

### Added

- New `Sigenergy Metrics` device with Modbus read/write metrics (disabled by default; controlled by new `Enable sigenergy2mqtt Metrics` option)
- Added several inverter sensors that threw ILLEGAL DATA ADDRESS errors prior to Firmware V100R001C00SPC110 (disabled by default): Active Power Fixed Value Adjustment Feedback, Reactive Power Fixed Value Adjustment Feedback, Active Power Percentage Adjustment Feedback, Reactive Power Percentage Adjustment Feedback
- Updatable sensor attributes now include the update topic for use in automations
- Warning log message if PVOutput source topics are not updated within the last update interval

### Removed

- `PVOutput Interval` configuration option (Status Interval is now determined from pvoutput.org via the API)
- AC/DC Charger statistics are no longer published if no chargers are defined

### Changed

- Upgraded `paho-mqtt` from 1.6.1 to 2.1.0
- Upgraded `pymodbus` from 3.8.4 to 3.10.0
- Upgraded `requests` from 2.32.3 to 2.32.4
- Upgraded `ruamel.yaml` from 0.18.6 to 0.18.14
- Cleaned up informational messages that were only used for debugging
- Removed stale persistent state files on initialisation

### Fixed

- Fixed Max Charge Limit, Max Discharge Limit, and PV Max Power Limit not being available when Remote EMS is enabled ([#12](https://github.com/seud0nym/sigenergy2mqtt/issues/12))
- Fixed incorrect publishing of unpublishable sensors on Home Assistant restart
- Fixed warning log messages when saved state files contain an initial `None` value
- Fixed Sigenergy Modbus Protocol version in Plant Device Info (was V2.5, should be V2.7)
- Fixed Inverter Device Info hardware version not updating after a firmware update
- Added workaround for alarm values returned as a list rather than a single UINT16
- Fixed handling of Modbus connection failure and reduced associated log spamming

---

## [2025.7.19] - 2025-07-19

### Added

- Average voltage across PV strings added to PVOutput status updates
- Ability to optionally add temperature to PVOutput status updates via an MQTT topic

### Fixed

- Fixed bug that caused some write operations to fail ([#9](https://github.com/seud0nym/sigenergy2mqtt/issues/9))
- Fixed potential issue with installations that have multiple inverters

---

## [2025.7.13-1] - 2025-07-13

### Fixed

- Fixed bug that caused `DailyChargeEnergy`, `DailyDischargeEnergy`, `TotalLoadDailyConsumption`, and `InverterPVDailyGeneration` to be disabled at midnight when they reset to zero ([Discussion #6](https://github.com/seud0nym/sigenergy2mqtt/discussions/6))

---

## [2025.7.13] - 2025-07-13

### Fixed

- Fixed bug that prevented PVOutput peak power reporting
- Fixed bug that caused PVOutput values to be incorrect by a factor of 10
- Minor fixes to aid debugging

---

## [2025.7.10] - 2025-07-10

> **Warning:** Accumulation sensors previously calculated by `sigenergy2mqtt` that have been replaced by Modbus values will likely record a large jump after this release, reflecting the change from an estimated to a real value.

> **Warning:** Daily sensors derived from a calculated accumulation sensor will also show a large change. These can be manually adjusted via the provided "Set Daily …" controls, or they will correct themselves on the next day.

### Added

- Implemented Sigenergy Modbus Protocol V2.6:
  - Replaced calculated plant running info sensors with Modbus-sourced values: Lifetime PV Production, Daily Consumption, Lifetime Consumption
  - New plant sensors for Smart Load 01–24 Total Consumption and Power
  - Ability to set battery Backup SoC, Charge Cut-Off SoC, and Discharge Cut-Off SoC
  - Replaced calculated inverter sensors: Daily PV Production, Lifetime PV Production
- Implemented Sigenergy Modbus Protocol V2.7:
  - New sensors for Third-Party PV Power and Lifetime PV Energy from Modbus
  - Replaced calculated plant running info sensors: Lifetime Charge Energy, Lifetime Discharge Energy, Lifetime Imported Energy, Lifetime Exported Energy
  - New accumulation sensors: Lifetime DC EV Charge Energy, Lifetime DC EV Discharge Energy, Lifetime Generator Output Energy
  - New Plant Statistics device for the Modbus energy statistics interface, including: Total Common Load Consumption, Total AC/DC EV Charge Energy, Total Self/Third-Party PV Generation, Total Charge/Discharge Energy, Total Imported/Exported Energy, Total Generator Output Energy
- Default sanity checks on all power and energy sensors (default ±100 kW or kWh per second); can be modified via configuration

### Fixed

- Fixed stepping on percentage sliders so they increment/decrement by 1

> **Important:** After upgrading firmware to support the V2.7 energy statistics interface, sensor values will reset to 0 and begin counting fresh, without inheriting historical data.

---

## [2025.6.14] - 2025-06-14

### Changed

- Added support for new EMS Work Mode `Time-Based Control` introduced in Firmware V100R001C00SPC109
- Changed wait timeout for Home Assistant discovery acknowledgement to 10 seconds

### Fixed

- Fixed Inverter Device Info not updating after a firmware update
- Ignored spurious PVOutput peak power values outside of daylight hours
- Ignored empty payloads from subscribed MQTT topics ([#4](https://github.com/seud0nym/sigenergy2mqtt/issues/4))

---

## [2025.6.11] - 2025-06-11

### Added

- Configuration options to override scanning interval frequencies

### Fixed

- Fixed bug in scheduling the next day's PVOutput peak power update

---

## [2025.6.5] - 2025-06-05

### Changed

- Refactored PVOutput services to remove code duplication
- Refactored Modbus locking to implement timeouts

### Fixed

- Fixed PVOutput service losing daily peak power when restarted

---

## [2025.5.31] - 2025-05-31

### Added

- New configuration option to allow all Remote EMS-related sensors to be hidden
- New configuration option to log debug messages from a specific sensor or group of sensors

### Changed

- Improved handling of negatives when accumulating energy lifetime statistics ([#2](https://github.com/seud0nym/home-assistant-addons/issues/2))
- Added sanity check to ignore negative consumption ([#2](https://github.com/seud0nym/home-assistant-addons/issues/2))

### Fixed

- Fixed bug in calculation of PV string power ([#2](https://github.com/seud0nym/sigenergy2mqtt/issues/2))
- Fixed bug where Remote EMS availability was incorrectly applied to inverter R/W sensors, making them unavailable for updates unless Remote EMS was enabled
- Fixed bug in resetting daily accumulation totals
- Fixed bug that prevented Enphase Smart-Port daily PV energy from being updated

---

## [2025.5.30-1] - 2025-05-30

### Fixed

- Fixed failed start on 3-phase installations ([#3](https://github.com/seud0nym/home-assistant-addons/issues/3))

---

## [2025.5.30] - 2025-05-30

### Added

- Ability to set sanity checking limits on Modbus register values via sensor overrides
- Sanity check on `GridSensorActivePower` to ignore readings outside ±100 kW ([#1](https://github.com/seud0nym/home-assistant-addons/issues/1))

### Changed

- Fixed logging level of some warnings that were incorrectly logged as errors ([#2](https://github.com/seud0nym/home-assistant-addons/issues/2))

### Fixed

- Fixed bug that caused all writes to Modbus registers to fail silently
- Fixed bug causing sensors only applicable to PV inverters to be added to Hybrid inverters, and vice versa
- Fixed bug causing some 3-phase-only sensors to be published for single-phase installations
- Fixed precision issues when publishing derived sensors
- Fixed bug that prevented PVOutput from being configured via the Home Assistant App, command line options, and environment variables
- Fixed handling of some environment variables and command line options that were documented but not fully implemented

---

## [2025.5.24] - 2025-05-24

### Added

- Daily Peak PV Power is now automatically updated on PVOutput at 21:45 each day

### Fixed

- Minor bug fixes

---

## [2025.5.18] - 2025-05-18

### Added

- New configuration option for read-only access to the Modbus interface

### Fixed

- Fixed bug in applying device sensor publishable overrides
- Fixed bug in initialisation of AC-Charger device

---

## [2025.5.16-1] - 2025-05-16

### Fixed

- Fixed validation issues and handling of multiple device IDs

---

## [2025.5.16] - 2025-05-16

- Initial release