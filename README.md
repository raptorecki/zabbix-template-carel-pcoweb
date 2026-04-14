# Zabbix Template for Carel pCOWeb HVAC Controller (SNMP)

This repository contains a Zabbix 6 template for monitoring **Carel pCOWeb** ethernet interface cards used with Carel pCO HVAC controllers (precision air conditioners, close-control units, chillers, etc.).

The template is based on the CAREL standard air-conditioning MIB (`CAREL-std-air-cond-MIB`, OID base `1.3.6.1.4.1.9839`) and covers the full range of sensors, alarms, equipment status, and refrigerant circuit data available via SNMP. Infrastructure monitoring (network interface, memory, process health) is sourced from standard IF-MIB and HOST-MIB OIDs confirmed present on real pCOWeb devices.

## Supported Devices

| Component | Description |
|-----------|-------------|
| **pCOWeb** | Carel ethernet card (add-on for pCO controllers) providing SNMP, web, and FTP access |
| **pCO controllers** | pCO1, pCO2, pCO3, pCOXS, pCO5+ connected to pCOWeb via pLAN serial bus |

Typical applications monitored:
- Precision air conditioners (PAC/CRAC units)
- Close-control units (CRACs)
- Computer room air handlers (CRAHs)
- Chillers and heat pumps with pCO controllers

## Features

### 1. System Information
- Device Name, Description, Contact, Location (MIB-2 standard OIDs)
- System Uptime with automatic restart detection trigger
- pCOWeb firmware version (Agent Release and Agent Code)

### 2. Environmental Sensors
- Room temperature (°C)
- Room relative humidity (%)
- Supply/outlet air temperature (°C)
- Outside ambient air temperature (°C)
- Condenser temperatures — circuits 1 and 2 (°C)
- Water recovery temperature (°C)
- Refrigerant pressure probes 1 and 2 (bar)

### 3. Refrigerant Circuit Data (EEV Drivers)
For each of two refrigerant circuits:
- Superheating value (°C) — key indicator of EEV performance
- Evaporation temperature (°C)
- Suction temperature at compressor inlet (°C)
- Evaporation pressure (bar)
- Condensing temperature (°C)
- Electronic expansion valve (EEV) step position (0–9999 steps)

### 4. Control Setpoints
- Active temperature setpoint (°C)
- Active humidity setpoint (%)

### 5. Analog Outputs (Equipment Drive Signals)
- Analog outputs 1–4 (%), representing control signals to cooling valves, heating valves, fan speed drives, humidifiers, etc.

### 6. Digital Outputs (Equipment Running Status)
- Digital outputs 1–13 (On/Off) — compressors, fans, heaters, humidifiers, and other switched equipment

### 7. Digital Inputs
- Digital inputs 1–10 (Active/Inactive) — remote switches, high-pressure switches, door contacts, etc.
- Humidifier water level contact

### 8. Alarm Conditions (with Zabbix Triggers)
All 30+ alarm bits from the controller are monitored:

| Alarm | Zabbix Priority |
|-------|----------------|
| Fire / Smoke detected | DISASTER |
| Flood / Water detected | DISASTER |
| Compressor 1/2 generic fault | HIGH |
| Low pressure circuit 1/2 | HIGH |
| High pressure circuit 1/2 | HIGH |
| Compressor 1/2 thermal cut-out + HP | HIGH |
| Fan overload | HIGH |
| Heater 1/2 overload | HIGH |
| Condenser fan 1/2 thermal cut-out | HIGH |
| Air flow fault | HIGH |
| No water in humidifier | HIGH |
| No current in humidifier | HIGH |
| Water flow fault | HIGH |
| High ambient temperature | AVERAGE |
| Low ambient temperature | AVERAGE |
| High ambient humidity | AVERAGE |
| Low ambient humidity | AVERAGE |
| Auxiliary alarm | AVERAGE |
| Room temperature probe fault | AVERAGE |
| Recovery temperature probe fault | AVERAGE |
| Outside temperature probe fault | AVERAGE |
| Outlet temperature probe fault | AVERAGE |
| Room humidity probe fault | AVERAGE |
| Pressure probe 1/2 fault | AVERAGE |
| Condenser temperature probe 1/2 fault | AVERAGE |
| Humidifier high current | AVERAGE |
| Clock card fault | WARNING |
| Dirty air filter | WARNING |
| Compressor 1/2 operating hours threshold | WARNING |
| Fan operating hours threshold | WARNING |
| Humidifier operating hours threshold | WARNING |

### 9. pCO Unit Discovery (Auto-Discovery)
- Automatically discovers all pCO controller units connected to the pCOWeb card via the pLAN bus
- For each discovered pCO unit:
  - Communication status (Offline / Initializing / Online) with HIGH priority trigger when not Online
  - Communication error count with WARNING trigger when errors > 0

### 10. Network Interface Monitoring (eth0)
Ethernet interface metrics from standard IF-MIB (confirmed present on real pCOWeb devices):
- **Operational status** — up/down/testing/unknown with HIGH priority trigger when not `up`
- **Incoming traffic** — bits per second (ifInOctets counter converted to bps)
- **Outgoing traffic** — bits per second (ifOutOctets counter converted to bps)
- **Incoming errors** — cumulative ifInErrors counter (non-zero indicates cable or duplex issues)
- **Outgoing errors** — cumulative ifOutErrors counter

> **Note:** The pCOWeb eth0 interface runs at 100 Mbps.

### 11. Memory Monitoring (HOST-MIB)
Physical RAM statistics from HOST-MIB (confirmed present on real pCOWeb devices):
- **Total physical memory** — from hrMemorySize (256 MB on real hardware)
- **Used physical memory** — from hrStorageUsed (Physical memory row, index 1)
- AVERAGE priority trigger when memory usage exceeds 90% of total RAM

### 12. pCOWeb Process Discovery (Auto-Discovery)
Discovers and monitors critical pCOWeb system daemons by walking the HOST-MIB hrSWRunName table. Filtered to the following processes confirmed running on real devices:

| Process | Role |
|---------|------|
| `pcod` | pCO protocol daemon — communicates with pCO controller via pLAN serial bus |
| `tcpmodbus` | Modbus TCP bridge — exposes pCO Modbus registers over TCP |
| `pcotrapd` | SNMP trap daemon — sends SNMP traps to management systems |
| `pcomaild` | Email alert daemon — sends email notifications on alarms |
| `pcoftppushd` | FTP push daemon — uploads data/logs to FTP server |
| `webud` | Web update daemon — handles firmware and configuration updates |
| `nginx` | Web server — provides the pCOWeb web interface |

For each discovered process:
- **Run status** (running / runnable / notRunnable / invalid) with HIGH priority trigger when process stops
- Trigger also fires on **no data for 10 minutes**, indicating the process has terminated

## Requirements

1. **Zabbix Version:** 6.0 or newer (template uses UUIDv4 format)
2. **SNMP Protocol:** SNMPv1 or SNMPv2c
3. **SNMP Access:** Read access to OID tree `1.3.6.1.4.1.9839` on UDP port 161
4. **pCOWeb Firmware:** Version 1.4.x or 1.5.x

## Configuration

### pCOWeb Device Setup

1. Connect to the pCOWeb web interface (default: `http://<device-ip>`)
2. Navigate to **SNMP** configuration
3. Enable SNMP agent
4. Set the SNMP community string (note it for Zabbix macro configuration)
5. Ensure read access is enabled
6. Optionally configure SNMP trap destination if using traps

Refer to `pCOWeb manual.pdf` (included in this repository) for detailed SNMP configuration steps.

### MIB File

The pCOWeb can generate a custom MIB file for a specific application via its web interface. The MIB file in this repository (`MIB_example_std_airconditioning.mib`) is an example for the standard air-conditioning application. The OID structure will differ if a custom application is loaded on the pCO controller.

> **Note:** The digital/analog/integer variable assignments (e.g., which variable represents "room temperature") are defined by the application software running on the pCO controller. The mappings in this template correspond to the CAREL standard air-conditioning application. Custom applications will have different variable assignments.

### Zabbix Setup

1. Import the template file:
   - Log in to your Zabbix frontend
   - Navigate to **Configuration** → **Templates**
   - Click **Import** in the top right corner
   - Select `zabbix-template-carel-pcoweb-snmp.yaml` and click **Import**

2. Create a host for your pCOWeb device:
   - Set the IP address or hostname
   - Add an **SNMP Interface** on port 161
   - Link the template `Carel pCOWeb SNMP`

3. Configure the SNMP community macro:
   - At the host level, override `{$SNMP_COMMUNITY}` with your device's community string

4. Wait for discovery to run (default: 1 hour) or trigger it manually from **Configuration** → **Hosts** → **Discovery**

## Macros

| Macro | Default | Description |
|:------|:--------|:------------|
| `{$SNMP_COMMUNITY}` | `public` | SNMP community string for SNMPv1/v2c access |
| `{$CAREL_APP_OID}` | `2606` | Application OID sub-identifier (see below) |

### `{$SNMP_COMMUNITY}`

Override at the host level to match your device's configured community string. Many pCOWeb devices ship with a non-default string such as `carel` — check the device's SNMP configuration page.

### `{$CAREL_APP_OID}`

The pCOWeb inserts an application-specific sub-identifier between the enterprise root (`1.3.6.1.4.1.9839`) and the rest of the OID tree. All Carel enterprise OIDs in this template use the form:

```
1.3.6.1.4.1.9839.{$CAREL_APP_OID}.2.1.2.X   (analog objects)
1.3.6.1.4.1.9839.{$CAREL_APP_OID}.2.1.1.X   (digital objects)
1.3.6.1.4.1.9839.{$CAREL_APP_OID}.2.1.3.X   (integer objects)
```

This value (`2606` on the tested device) is generated by the pCOWeb based on the specific pCO application loaded on the controller. It is **not fixed** — it will differ between sites and application versions. To find the correct value for your device:

```bash
snmpwalk -v2c -c <community> <device_ip> 1.3.6.1.4.1.9839
```

The first OID returned will look like `iso.3.6.1.4.1.9839.XXXX.1.1.0 = INTEGER: ...` — the `XXXX` component is the value to set in `{$CAREL_APP_OID}` at the host level in Zabbix.

## SNMP OID Reference

| OID | Description |
|-----|-------------|
| `1.3.6.1.4.1.9839` | Carel enterprise root |
| `1.3.6.1.4.1.9839.1.1` | agentRelease — pCOWeb firmware version |
| `1.3.6.1.4.1.9839.1.2` | agentCode — agent type (2 = pCOWeb) |
| `1.3.6.1.4.1.9839.2.0.10.X` | pCOIdX-Status — pCO unit X status (0=Offline, 1=Init, 2=Online) |
| `1.3.6.1.4.1.9839.2.0.11.X` | pCOIdX-ErrorsNumber — communication error count for pCO unit X |
| `1.3.6.1.4.1.9839.2.1.1.X` | digitalObjects — digital variables (0/1 values) |
| `1.3.6.1.4.1.9839.2.1.2.X` | analogObjects — analog variables (integer×10 values) |
| `1.3.6.1.4.1.9839.2.1.3.X` | integerObjects — integer variables (direct integer values) |

### Key Analog Object OIDs

| OID | MIB Name | Description | Unit |
|-----|----------|-------------|------|
| `.2.1.2.1` | room-humid | Room humidity | %×10 |
| `.2.1.2.2` | pressure1 | Refrigerant pressure probe 1 | bar×10 |
| `.2.1.2.3` | pressure2 | Refrigerant pressure probe 2 | bar×10 |
| `.2.1.2.4` | room-temp | Room temperature | °C×10 |
| `.2.1.2.5` | supply-air-temp | Supply air temperature | °C×10 |
| `.2.1.2.6` | ext-air-temp | Outside air temperature | °C×10 |
| `.2.1.2.7` | temp-cond1 | Condenser 1 temperature | °C×10 |
| `.2.1.2.8` | temp-cond2 | Condenser 2 temperature | °C×10 |
| `.2.1.2.9` | recovery-temp | Water recovery temperature | °C×10 |
| `.2.1.2.10` | sel-set-temp | Temperature setpoint | °C×10 |
| `.2.1.2.13` | sel-set-humid | Humidity setpoint | %×10 |
| `.2.1.2.78` | actual-sheat-d1 | Driver 1 superheating | °C×10 |
| `.2.1.2.79` | saturation-temp-d1 | Driver 1 evaporation temperature | °C×10 |
| `.2.1.2.80` | suction-temp-d1 | Driver 1 suction temperature | °C×10 |
| `.2.1.2.81` | suction-press-d1 | Driver 1 evaporation pressure | bar×10 |
| `.2.1.2.82` | cond-temperature-d1 | Driver 1 condensing temperature | °C×10 |
| `.2.1.2.83` | actual-sheat-d2 | Driver 2 superheating | °C×10 |
| `.2.1.2.84` | saturation-temp-d2 | Driver 2 evaporation temperature | °C×10 |
| `.2.1.2.85` | suction-temp-d2 | Driver 2 suction temperature | °C×10 |
| `.2.1.2.86` | suction-press-d2 | Driver 2 evaporation pressure | bar×10 |
| `.2.1.2.87` | cond-temperature-d2 | Driver 2 condensing temperature | °C×10 |

## Monitored Items Summary

| Category | Item Count |
|----------|-----------|
| System Information | 7 |
| Environmental Sensors | 9 |
| EEV Driver Circuit 1 | 5 |
| EEV Driver Circuit 2 | 5 |
| Control Setpoints | 2 |
| Analog Outputs | 4 |
| Digital Outputs | 13 |
| Digital Inputs | 11 |
| Alarm Conditions | 30 |
| Unit Control Status | 5 |
| Network Interface (eth0) | 5 |
| Memory (HOST-MIB) | 2 |
| **Total static items** | **108** |
| pCO Discovery item prototypes | 2 per discovered pCO |
| pCOWeb Process Discovery item prototypes | 1 per discovered process (up to 7) |
| **Total UUIDs** | **166** |

## Triggers Summary

| Count | Priority | Description |
|-------|----------|-------------|
| 2 | DISASTER | Fire/smoke, flood |
| 14 | HIGH | Compressor, pressure, fan, heater, water, humidifier faults |
| 1 | HIGH | eth0 interface not up |
| 8 | AVERAGE | Temperature/humidity alarms, probe faults, auxiliary |
| 12 | AVERAGE | All remaining probe faults |
| 1 | AVERAGE | High memory usage (>90%) |
| 4 | WARNING | Maintenance (hours thresholds, dirty filter, clock fault) |
| 1 | WARNING | pCOWeb restart |
| 1 per pCO | HIGH | pCO not online (discovery) |
| 1 per pCO | WARNING | pCO communication errors (discovery) |
| 1 per process | HIGH | pCOWeb critical process not running (discovery) |

## Troubleshooting

### No Data Collected

- Verify SNMP is enabled on the pCOWeb device
- Test SNMP connectivity from the Zabbix server:
  ```bash
  snmpwalk -v2c -c <community> <device_ip> 1.3.6.1.4.1.9839
  ```
- Confirm the community string matches the value set in `{$SNMP_COMMUNITY}`
- Ensure UDP port 161 is reachable from the Zabbix server/proxy (check firewall rules)

### Community String Is Not "public"

Many pCOWeb devices ship with the community string set to something other than `public` (e.g., `carel`). If standard MIB-2 items (sysName, sysUpTime) work but Carel enterprise OIDs return no data, the community strings may differ per SNMP view. Check the device's web interface under **SNMP configuration** and override `{$SNMP_COMMUNITY}` at the host level in Zabbix.

### Carel Enterprise OIDs Not Visible in snmpwalk

Some pCOWeb firmware versions restrict the Carel enterprise OIDs (1.3.6.1.4.1.9839) to a specific SNMP view or community. A full `snmpwalk` may return all standard MIBs but stop before reaching the Carel subtree.

1. Walk the Carel subtree directly to confirm access:
   ```bash
   snmpwalk -v2c -c <community> <device_ip> 1.3.6.1.4.1.9839
   ```
2. If no results, check the pCOWeb SNMP view and community configuration
3. Ensure the pCO controller application is loaded and communicating with the pCOWeb card (the enterprise OIDs are only populated while the pCO controller link is active)

### Sensor Values Show Incorrect Scale

All analog sensor values use a `×0.1` preprocessing multiplier because the pCOWeb returns integer values that are 10× the actual reading (e.g., 235 = 23.5 °C). If values appear 10× too high, verify that preprocessing is applied correctly in the item configuration.

### pCO Units Not Discovered

- Verify the pCOWeb has pCO units connected and powered on
- Check the pLAN cable between the pCOWeb card and the pCO controller
- Walk the pCO status tree manually:
  ```bash
  snmpwalk -v2c -c <community> <device_ip> 1.3.6.1.4.1.9839.2.0.10
  ```
- Wait for the discovery rule interval (default 1 h) or trigger it manually

### Temperature Readings Show Wrong Units (Fahrenheit)

The pCOWeb can be configured to report temperatures in Fahrenheit (×10). If your controller is set to Fahrenheit mode, temperature items will display values in °F rather than °C. Check the controller's `celsius-fahr` parameter (digitalObjects.114).

### Alarms Always Active After Import

Some alarm bits reflect the current fault state of the controller at the time of import. Active alarms in Zabbix indicate genuine faults reported by the pCO controller. Acknowledge or resolve the underlying HVAC fault to clear the trigger.

## Notes on Variable Assignments

The CAREL pCOWeb maps pCO application variables to SNMP OIDs in a fixed layout defined by the application software:

- **digitalObjects (.2.1.1.X):** Boolean (0/1) — digital inputs, digital outputs, alarm flags, configuration parameters
- **analogObjects (.2.1.2.X):** Integer×10 — temperature, humidity, pressure measurements and setpoints
- **integerObjects (.2.1.3.X):** Integer — analog output positions, clock, timer values, count-type parameters

The OID-to-variable mapping used in this template corresponds to the CAREL standard air-conditioning application. If a custom application is loaded on the pCO controller, the OID assignments will differ and the MIB must be regenerated using the pCOWeb MIB generation tool.

## Version History

- **v1.0** (2026-04-14): Initial release
  - 108 static monitoring items across all categories
  - 30+ alarm triggers with appropriate Zabbix priorities
  - pCO unit auto-discovery with status and error monitoring
  - eth0 network interface monitoring (IF-MIB)
  - Physical memory monitoring (HOST-MIB hrStorage)
  - pCOWeb critical process auto-discovery (pcod, tcpmodbus, pcotrapd, pcomaild, pcoftppushd, webud, nginx)
  - Full UUIDv4 compliance (166 UUIDs, all validated)
  - Compatible with Zabbix 6.0+

> **Note:** Do not commit `snmwalk.log` or similar device-specific files to public repositories — they may contain device IP addresses, community strings, and other sensitive network information.

## Related Documentation

- [Zabbix SNMP Monitoring](https://www.zabbix.com/documentation/current/en/manual/config/items/itemtypes/snmp) — Zabbix SNMP item and discovery documentation
- [CAREL Industries](https://www.carel.com) — manufacturer website and product support

## Support

For issues with this template:
- Check the [Troubleshooting](#troubleshooting) section above
- Verify SNMP reachability and confirm the correct community string
- Confirm the pCO controller application matches the CAREL standard air-conditioning variable layout

For pCOWeb device issues, contact CAREL technical support or your local CAREL distributor.
