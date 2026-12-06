# 27 — sensors, Temperature and Thermal Throttling Awareness

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/`  
**Study sequence:** Original filename 27; scheduled file 21 of 66.  
**Level:** Beginner to advanced foundational Linux performance investigation.

## 1. Purpose, prerequisites and learning outcomes

An AI training pipeline begins at 100 records/s, then slows to 70 records/s after several minutes. The CPU temperature has risen. Is the processor thermally throttling? Temperature alone cannot answer that question. The machine may have reached a power limit, the workload may have entered a serial phase, the input pipeline may be slow, or a container may be CPU-quota constrained. This lesson teaches you to distinguish **measured temperature**, **documented operating limits**, **thermal-protection activity**, and **application performance**.

| Prerequisite | Reuse rather than repeat |
|---|---|
| Stage 0 CPU, GPU, cooling and thermal foundations | Hardware heat generation, heat transfer and protection mechanisms |
| [01 — Resource model](../SC01-Performance-Fundamentals-and-System-Baselines/01-resource-model-cpu-memory-storage-network-and-accelerators.md) | CPU, accelerator and storage resource boundaries |
| [02 — Measurement baselines](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md) | Baselines, sampling, units and evidence labels |
| [08 — CPU topology](../SC03-CPU-Memory-and-System-Activity-Monitoring/08-lscpu-nproc-and-cpu-topology.md) | Presented CPU topology and available CPU resources |
| [13 — CPU imbalance](../SC03-CPU-Memory-and-System-Activity-Monitoring/13-mpstat-per-core-utilization-and-cpu-imbalance.md) | Per-CPU activity and competing hypotheses |
| [17 — Hardware inventory](17-lsblk-lspci-lsusb-and-hardware-inventory.md) | Device identity and driver association |
| [26 — Kernel and hardware errors](26-dmesg-journalctl-kernel-and-hardware-errors.md) | Authorized event correlation and timestamp scope |

After studying, you should be able to explain sensor discovery, read and interpret supported fields, convert units, recognize model-specific limits, distinguish clock changes from confirmed thermal events, formulate a safe investigation, and produce an evidence-based escalation decision. Demonstrate the read-only inventory or document why it is blocked; solve the offline case independently. This is monitoring, not thermal tuning or a hardware stress-testing course.

## 2. Temperature, heat, cooling and workload demand

Temperature describes a thermal state at a measurement location. Power is energy transferred per unit time (watts); a 40 W component operating for 10 s uses 400 J of energy at that power. A temperature in degrees Celsius is not a watt reading. Workload activity can raise power dissipation, and the cooling system transfers heat away from components into the surrounding environment. Heat capacity and thermal resistance create a delay between workload changes and measured temperature changes. Fan curves, airflow, heatsinks, ambient conditions, package design and firmware influence this response. The temperature can continue changing after the workload has changed.

A useful conceptual feedback loop:

```text
workload demand --> activity, voltage, clocks --> power dissipation
                               ^                         |
                               |                         v
                      protective controls <--- temperature at sensor
                               |                         |
                               +--> performance          +--> cooling system
                                                             |
                                                       heat removal
```

This is not a quantitative thermal simulation. CPU utilization is a time-accounting ratio; 100% CPU time does not imply the same watts, temperature or throughput across different instruction mixes. CPU vector computation, GPU tensor computation, idle waiting and memory-bound processing have different power characteristics. Dynamic voltage and frequency scaling adjusts operating points according to demand and constraints. A simplified switching-power relationship is `P_dynamic ≈ C_eff × V² × f` (effective switched capacitance, voltage and frequency); leakage and other power consumers are excluded. Do not infer actual power from this formula without appropriate measured or calibrated parameters.

### 2.1 Sensor locations and terminology

| Sensor or measurement | Interpretation boundary |
|---|---|
| CPU package temperature | Package-related reading, not an arithmetic average of cores by definition |
| CPU core temperature | Reading associated with a core or sensor channel, not necessarily each logical CPU |
| Junction (Tj) | Silicon junction temperature; compare only with the specified junction limit |
| Case (Tcase) | Temperature at a specified package location; not interchangeable with Tj |
| Tctl / Tdie | On supported AMD CPUs, cooling-control value versus die reading; consult the exact driver/model |
| GPU edge / hotspot / junction | Distinct measurement locations or statistics; labels vary by model |
| GPU memory temperature | Memory-related reading only if supported; not the GPU core temperature |
| Board / system / ambient | Sensor placement determines meaning; board temperature is not necessarily room temperature |
| Storage temperature | Device-specific reading; drive health and SMART interpretation belong to lesson 28 |

A digital thermal sensor can be integrated into silicon, or a board can use an external sensor. Measurement resolution, offsets, calibration, update cadence and physical location differ. A temperature reported to one decimal place is not guaranteed accurate to one decimal place. A zero-degree reading can be valid in an appropriate environment; a missing field is not zero. Some values represent control indices, not directly measured physical temperatures.

## 3. Linux hardware-monitoring architecture

```text
 CPU / GPU / board sensor
            |
       firmware and/or kernel driver
            |
      +-----+--------------------------+
      |                                |
  hwmon device                     thermal zone
  sysfs attributes                 and cooling states
      |                                |
  libsensors + configuration           |
      |                                |
  sensors CLI                 authorized read-only inspection
      +---------------+----------------+
                      |
           identity + time + units + evidence
```

`lm-sensors` supplies the user-space `sensors` tool and associated library/configuration ecosystem on common Linux distributions. The kernel driver must expose compatible data before a user-space tool can display it. Installing a package does not make every physical sensor accessible. On Debian/Ubuntu the package is commonly `lm-sensors`; RPM-based distributions commonly use `lm_sensors`. Follow the approved environment provisioning procedure from Module 02; no package installation is required or performed in this lesson.

The hwmon class organizes hardware-monitoring attributes. Typical entries appear under `/sys/class/hwmon/hwmonN/`; the entries may be links to device directories. `hwmon0` is an enumeration name, not a permanent hardware identity. The kernel thermal framework separately presents zones and cooling devices, which may include passive processor cooling states rather than physical fans. A device can be represented in more than one interface. Do not count duplicate presentations as different sensors without mapping their origin.

`libsensors` applies driver conventions and system configuration, including labels, conversions and ignored inputs. A raw channel such as `temp2_input` is not inherently a CPU temperature. Some drivers expose thermistor-related voltage in a `temp*` attribute rather than millidegrees Celsius; confirm the particular driver's definition before converting. Raw sysfs collection cannot generally reproduce calibrated `sensors` output without the relevant configuration.

## 4. The sensors command and safe selection

These commands are intended for an **authorized private lab** with known hardware. Check availability before collecting readings. Do not run commands on shared machines or import raw host inventory into public notes.

| Command | Purpose | Important limitation |
|---|---|---|
| `command -v sensors` | Check command availability | Presence does not imply sensor availability |
| `sensors -v` | Version | Record version for output interpretation |
| `sensors -h` | Supported options | Options differ by release |
| `sensors` | Human-readable readings | Shows exposed chips; inspect labels, alarms and units |
| `sensors -u` | Raw feature/subfeature names | Still uses the library; not a universal raw-hardware register dump |
| `sensors -f` | Fahrenheit display | Do not mix with Celsius samples |
| `sensors -j` | JSON output where supported | Check structure and missing values; newer versions may also offer `-J` |
| `sensors -A` | Hide adapter lines | Less context; preserve chip identity in evidence |

Select a chip only after identifying it from the authorized output and confirming the local manual's chip-selection syntax. Do not use an example chip name as proof of the actual device. The package may support a no-sensors option that changes exit handling; a success code alone is not a reading. Capture actual exit status and inspect whether meaningful fields were returned.

**Never use** `sensors -s` in this lesson: it applies configured settings, rather than merely displaying them. Do not run `sensors-detect` (hardware probing and configuration activity), load kernel modules, change fan speeds, voltage, thermal trips, power limits, governors or clocks. No elevated privileges or access-policy changes are part of the practical.

ILLUSTRATIVE display, with no actual model or hardware threshold implied:

```text
example-chip-virtual-0
Adapter: Virtual device
Package reading:  +55.0°C
Board reading:    +38.0°C
fan1:             1200 RPM
```

The example adapter and labels are fictional. The package reading is not a proven CPU measurement; a real mapping must be confirmed. A real display might include `high`, `crit`, `ALARM` or a fan reading, depending on hardware and configuration. Do not equate `high` with a vendor-guaranteed safe upper limit. A zero RPM value could mean a fan stopped by a supported fan-stop mode, an unconnected input, or a fault: use the mapped fan identity, cooling design and independent evidence. Do not manipulate cooling to test this.

## 5. Field semantics and units

| Interface / field | Typical meaning and unit | Qualification |
|---|---|---|
| `hwmonN/name` | Driver/chip name | Not always complete model identity |
| `tempX_label` | Suggested channel label | May be absent or generic |
| `tempX_input` | Often millidegrees Celsius | Confirm driver; thermistor voltage exceptions exist |
| `tempX_max` | Upper limit defined by driver | Not necessarily throttle trigger or product specification |
| `tempX_crit` | Critical limit defined by driver | Not a normal operating target |
| `tempX_crit_hyst` | Driver-defined critical hysteresis temperature | Do not assume a temperature delta; interpret driver ABI |
| `tempX_alarm`, `tempX_fault` | Alarm or sensor fault status where exported | Scope/latching differ; invalid readings must not be treated as valid |
| `fanX_input` | RPM where supported | No universal target RPM |
| `inX_input` | Millivolts in hwmon convention | Board-level scaling may be needed |
| `powerX_input` / `powerX_average` | Microwatts | Instantaneous/averaged and component scope differ |
| `thermal_zoneN/type` | Thermal zone type | Confirm relationship to device |
| `thermal_zoneN/temp` | Thermal-zone temperature, typically millidegrees Celsius | May be unavailable or virtual |
| `trip_point_X_temp` and `_type` | Zone trip setting and type | Do not modify; semantics depend on thermal policy |
| `cooling_deviceN/cur_state` | Current abstract cooling state | Not a temperature, RPM or universally comparable percentage |
| `policyN/scaling_cur_freq` | CPUFreq policy frequency in kHz | Often most recently requested P-state, not exact effective clock |
| `policyN/cpuinfo_cur_freq` | Hardware-reported frequency if supported | Availability and timing vary |

An absent field, permission denial, read failure, unsupported unit and malformed value require distinct status labels. A sensor with an alarm/fault must not be used blindly in a thermal calculation. A thermal cooling device can exist even when a temperature zone is not visible. A temperature might be stale; separate read time from actual sensor update time.

### 5.1 Worked numerical examples

All numeric data below are CALCULATED from ILLUSTRATIVE inputs; none are operational safety limits.

**Example 1 — temperature units.** For a verified millidegree Celsius channel, `55000 / 1000 = 55°C`; `75000 / 1000 = 75°C`. Convert Celsius to Fahrenheit with `F = C × 9/5 + 32`: 55°C = 131°F, 75°C = 167°F. Convert back with `(F − 32) × 5/9`. Kelvin = Celsius + 273.15; 55°C = 328.15 K. A difference of 20°C is 20 K or 36°F; do not add 32 to a temperature difference. A temperature of 75°C is not a universal trigger.

**Example 2 — slope, not a prediction.** Same channel rises from 55°C to 75°C over 40 s: `(75 − 55)/40 = 0.5°C/s` average change. A short slope does not prove a continuing linear trend. If the exact device's documented *comparable* limit is represented by an illustrative 90°C, the numerical margin is `90 − 75 = 15°C`; this is not permission to heat the device further. A critical shutdown limit is not a recommended operating limit. If the limit is unknown, margin is unknown.

**Example 3 — clock changes.** A reported frequency changes from 3,200,000 kHz to 2,400,000 kHz. Divide by 1,000,000 to obtain 3.2 and 2.4 GHz. Relative reduction is `(3.2 − 2.4)/3.2 × 100 = 25%`. This does not prove thermal throttling, nor predict a 25% throughput reduction. The frequency must refer to the same policy/measurement and comparable workload phase.

**Example 4 — progress.** A fixed workload produces 1,000 records in 10 s and later 700 records in 10 s. Rates are 100 and 70 records/s; reduction is `(100 − 70)/100 × 100 = 30%`. If baseline latency for comparable individual requests is 40 ms and later 60 ms, latency rises by 50%. Throughput and latency are not interchangeable; throughput can change with concurrency and batch size.

**Example 5 — independent protection evidence.** For a supported documented package-level event counter, two comparable samples are 18 and 21: three additional activations. If a corresponding cumulative active-time counter rises from 1,200 to 1,800 ms over 10 s, the delta is 600 ms, or 6% of elapsed time for that counter scope. Do not sum per-CPU copies of the same package event or equate this percentage to lost throughput. Counter reset, boot change or changed identity invalidates the difference.

## 6. Thermal throttling and competing explanations

Thermal throttling is protective reduction of available performance/power to stay within a hardware- or platform-defined thermal constraint. Hardware, firmware, kernel thermal policy and drivers can participate; mechanisms can include reduced operating frequency, duty-cycle modulation, reduced power or other limits. The purpose is protection, not performance tuning. Protection may occur without a conspicuous kernel log. A high sensor reading does not prove a protection mechanism is active, and a normal-looking sample does not rule out short earlier events.

| Observation | Hypothesis | Independent next evidence |
|---|---|---|
| Higher temperature with stable progress | Expected thermal response to demand | Compare same-channel readings with documented model limits and recorded workload |
| Lower clock at low demand | Ordinary power management | Per-CPU activity, workload phase and requested versus actual clock |
| Lower clock under sustained demand | Thermal or power constraint, policy limit | Supported reason/status or counter, exact model, power and scheduler evidence |
| Rising temperature and reduced throughput | Potential thermal contribution | Aligned protection events and competing resource evidence |
| High CPU usage with low work rate | Memory stalls, inefficient code, contention, throttling | Per-task progress, device activity and model-specific protection evidence |
| Cooling state changes | Thermal-policy activity possible | Zone-to-device mapping, driver semantics and documented event counter |

On supported Intel systems, read-only sysfs thermal-throttle counters can expose event counts and active duration for core/package scopes. Paths are often under `/sys/devices/system/cpu/cpuN/thermal_throttle/`, with names such as `core_throttle_count` and `package_throttle_count`. Check documentation, permissions and identity; never access or write MSRs to reset the evidence. Counters are cumulative, may repeat across siblings and are not universally available. Compare deltas only for the same scope and boot. The GPU counterpart is model/driver-specific: some supported NVIDIA devices provide clock-event reason categories that distinguish thermal limits from power limits; supported AMD devices expose driver-specific hwmon temperature/clock data. Full vendor GPU monitoring is owned by the accelerator subcategory, not this lesson.

A verified thermal-protection event is stronger evidence than a temperature and a clock alone. Even if such an event is confirmed, its causal contribution to application slowdown requires time alignment, matching device identity, comparable workload demand and checks for competing causes. Record the **hypothesis** separately from **verified finding**.

## 7. Model-specific operating limits and safety

Identify the exact component, SKU/variant, board or laptop/server platform, driver and firmware where exposed. Retrieve the manufacturer's relevant specification or approved operator policy: measurement location (junction/case/control value), units, operating conditions, recommended range versus protection/shutdown limits, and applicable platform configuration. Record document version and applicability. If only a virtual topology or generic device name is exposed, do not pretend to identify physical limits. Do not borrow a threshold from another CPU/GPU model or infer one from a forum post.

**Admission before any workload observation:** authorized private system or supplied sanitized output; normal cooling intact; known component and appropriate approved limits; existing ordinary workload already approved and bounded; known stop procedure; no shared or production workload changes. If any prerequisite for safe workload observation is absent, do inventory only or use the offline case. Never create heat to reach a threshold; never run a stress test or high-load benchmark here. Do not install or probe hardware, change thermal controls, clear alarms, open the enclosure, alter cooling, or bypass power/thermal protection.

**Stop conditions:** unexpected reading or sensor fault, alarm or documented protection activation, approaching an operator-defined stop boundary, abnormal cooling/noise, shutdown or instability, unexpectedly rising temperature, loss of reliable readings or authorization. Stop the *owned, pre-approved* task via its documented normal mechanism if safe to do so, discontinue sampling if continuing is unsafe, and escalate to the hardware operator. Never terminate another person's task or alter a live service. For physical signs of overheating follow the site's equipment-safety procedure. A script here is not an automatic temperature safety controller.

### Environment compatibility

| Environment | Limitation |
|---|---|
| Native Linux | Driver support and firmware determine readings; not all sensors exported |
| VM | Guest might see virtual sensors/cooling objects or none; host thermals usually inaccessible |
| Container | sysfs visibility and device exposure may be restricted; host data may be visible but not authorized |
| WSL | Linux interface may not expose host physical sensor information |
| Remote managed accelerator | Provider telemetry/driver access determines scope; do not bypass controls |

No readings does not mean hardware has no sensors, is cool, or is healthy. Incomplete collection is a valid result.

## 8. Guided practical A — bounded read-only inventory

**Objective:** check whether the interface exists without altering device state. Use the following in a new Bash script in a private, explicitly admitted lab. `inventory` mode reads metadata (counts of exposed objects only), never starts a workload and never reads temperatures. `display` is optional, only after full private hardware/log scope authorization. Review the entire script first. A mode argument is explicit admission, not a substitute for actual authorization. The cap limits the number of rows reported; Bash glob expansion can still enumerate names internally. `timeout` bounds ordinary command execution, not uninterruptible kernel waits. Do not retry a hanging device query. All captured hardware output must stay private and be sanitized before sharing.

```bash
#!/usr/bin/env bash
set -u
export LC_ALL=C
if (( EUID == 0 )); then printf 'REFUSED: non-root required\n' >&2; exit 2; fi
if [[ ${1-} != --admitted-private-lab ]]; then
    printf 'REFUSED: explicit admission required\n' >&2; exit 2
fi
mode=${2-inventory}
if [[ $mode != inventory && $mode != display ]] || (( $# > 2 )); then
    printf 'REFUSED: invalid mode or arguments\n' >&2; exit 2
fi
for tool in date uname timeout; do
    command -v "$tool" >/dev/null || { printf 'BLOCKED: missing %s\n' "$tool" >&2; exit 3; }
done
printf 'OBSERVED start_utc=%s kernel=%s mode=%s\n' "$(date -u +%FT%TZ)" "$(uname -r)" "$mode"
shopt -s nullglob
inventory() {
    local dir=$1 pattern=$2 label=$3 item n=0
    if [[ ! -d $dir || ! -r $dir || ! -x $dir ]]; then
        printf '%s=UNAVAILABLE\n' "$label"; return 0
    fi
    for item in "$dir"/$pattern; do
        [[ -d $item ]] || continue
        ((n+=1))
        if (( n >= 64 )); then printf '%s=AT_LEAST_64\n' "$label"; return 0; fi
    done
    printf '%s=%d (visible entries only)\n' "$label" "$n"
}
inventory /sys/class/hwmon 'hwmon[0-9]*' hwmon_objects
inventory /sys/class/thermal 'thermal_zone[0-9]*' thermal_zones
inventory /sys/class/thermal 'cooling_device[0-9]*' cooling_objects
inventory /sys/devices/system/cpu/cpufreq 'policy[0-9]*' cpufreq_policies
if ! command -v sensors >/dev/null; then
    printf 'sensors=UNAVAILABLE; live display PENDING\n'
    [[ $mode == inventory ]] || exit 3
elif [[ $mode == display ]]; then
    timeout 5s sensors -v || { printf 'BLOCKED: version query failed\n' >&2; exit 3; }
    printf 'Private sensor readings follow; verify labels, faults, units and scope.\n'
    timeout 5s sensors
    rc=$?
    printf 'sensors_exit=%s\n' "$rc"
    (( rc == 0 )) || exit 3
    printf 'Display completed; reading availability requires manual validation.\n'
else
    printf 'sensors=PRESENT; display NOT REQUESTED\n'
fi
printf 'end_utc=%s; no workload or control changes requested\n' "$(date -u +%FT%TZ)"
```

Save as `thermal-inventory.sh` in your private workspace. Run `bash -n thermal-inventory.sh` before execution; then `bash thermal-inventory.sh --admitted-private-lab inventory`. Only in a verified private scope, `bash thermal-inventory.sh --admitted-private-lab display` performs one bounded read-only display. If blocked, record the exact status and use practical B. Do not install anything to make this exercise pass. An inventory exit status of zero means the inventory completed, not that a sensor or healthy hardware exists. Exit 2 refuses admission, exit 3 means blocked command/display. No temporary data files are created by this script. Review errors separately.

Optional **selected** hwmon observation: after mapping one supported channel in the approved lab, use `cat -- "$channel"` with `channel` set only to that verified `tempX_input` path, and record its corresponding driver and label; do not dereference arbitrary paths or collect every attribute. For an approved thermal zone use its exact `temp` path; never write into sysfs. If the driver specifies millivolts or a control value, do not use a physical-temperature conversion. Prefer libsensors when configuration is necessary. Read only the documented attribute; do not follow unknown device files or poll repeatedly.

### Baseline and ordinary workload comparison (manual, optional)

1. Record UTC and, if available, monotonic timestamps; environment, boot scope, exact model, sensor label/unit, driver/version and approved stop conditions. If unavailable, stop at inventory or simulated exercise.
2. Observe one idle or established low-demand snapshot without forcing other workloads to stop. Record other visible workload conditions. A baseline is not guaranteed idle just because the shell has no job.
3. If already running an authorized ordinary bounded task, take at most one additional snapshot in the predetermined normal work phase. Record actual workload phase, duration, progress and resource observations in the same approximate window. Do not start an extra workload to increase temperature; no workload is required by this file. If abnormal, follow the stop procedure rather than collect extra samples.
4. Compare same channel, units, device, sampling window and workload phase. Where supported and authorized, read the documented frequency attribute or protection counter once per sample; preserve the original values. Frequency and event reads are optional, not assumed present. Record sensor update interval if documented and monitoring overhead if measured. Do not compare unrelated clocks without reconciliation.
5. Record whether any verified protection event exists; if not exposed, write UNKNOWN, not FALSE. Report numerical differences but do not declare causality from two samples. No settings were changed; no restoration required.

## 9. Guided practical B — offline temperature interpretation

The roadmap explicitly provides the 55°C low-demand and 75°C ordinary-task example with no known threshold. The time, clock and progress fields below extend it for teaching only. They are SIMULATED, not historical hardware data. The Python standard-library calculation is an offline arithmetic aid, not a monitoring controller. If Python is unavailable, do the worked arithmetic manually. The parser only accepts finite numeric values, treats absent optional values as unknown, refuses different sensor identity/unit and incompatible time order, and preserves the distinction between a candidate and a verified event. It does not authorize any real workload or classify a reading as safe.

```python
import math


def compare(a, b):
    if not a.get("channel") or a["channel"] != b.get("channel"):
        raise ValueError("channel mismatch or absent")
    if a.get("unit") != "mC" or b.get("unit") != "mC":
        raise ValueError("unverified millidegree Celsius unit")

    def number(row, key, optional=False):
        v = row.get(key)
        if optional and v is None:
            return None
        if isinstance(v, bool) or not isinstance(v, (int, float)) or not math.isfinite(v):
            raise ValueError(f"invalid {key}")
        return v

    t0, t1 = number(a, "t_s"), number(b, "t_s")
    if t1 <= t0:
        raise ValueError("nonpositive elapsed interval")
    c0, c1 = number(a, "temp_raw") / 1000, number(b, "temp_raw") / 1000
    f0, f1 = number(a, "clock_khz", True), number(b, "clock_khz", True)
    p0, p1 = number(a, "progress_per_s", True), number(b, "progress_per_s", True)
    for v in (f0, f1, p0, p1):
        if v is not None and v < 0:
            raise ValueError("negative clock or progress")

    def decline(x, y):
        return None if x is None or y is None or x == 0 else (x-y)/x*100

    return {"delta_c": c1-c0, "slope_c_per_s": (c1-c0)/(t1-t0),
            "clock_decline_pct": decline(f0, f1),
            "progress_decline_pct": decline(p0, p1),
            "threshold_margin": None, "throttling": "UNKNOWN"}


if __name__ == "__main__":
    a = dict(channel="SIM-package-A", unit="mC", t_s=0,
             temp_raw=55000, clock_khz=3200000, progress_per_s=100)
    b = dict(channel="SIM-package-A", unit="mC", t_s=40,
             temp_raw=75000, clock_khz=2400000, progress_per_s=70)
    for key, value in compare(a, b).items():
        print(f"SIMULATED/CALCULATED {key}={value if value is not None else 'UNKNOWN'}")
```

Expected CALCULATED output: `delta_c=20.0`, `slope_c_per_s=0.5`, `clock_decline_pct=25.0`, `progress_decline_pct=30.0`, `threshold_margin=UNKNOWN`, `throttling=UNKNOWN`. The model assumes the two temperature values have already been mapped to the same physical channel and valid unit; it does not validate real sensor validity or physical feasibility. A program can correctly calculate a difference from bad input, so evidence validation still matters. Since phases differ, the clock/progress reductions are only arithmetic, not an estimate of the effect of temperature. Missing optional clocks and zero baseline progress must produce UNKNOWN for corresponding relative change.

## 10. Six diagnostic case studies

All scenarios are independent SIMULATED cases. Use the observation → hypothesis → independent check → decision method.

| Case | Observation | Reasoning and safe next step |
|---|---|---|
| 1. Roadmap thermal rise | Same sensor 55°C low demand, 75°C normal task; limit and event unknown | Rise of 20°C only. No verified throttling or safety classification. Obtain model and comparable specification before further workload observation. |
| 2. Ordinary clock scaling | Clock declines from 3.2 to 2.4 GHz as demand falls; progress requirement unchanged | 25% clock reduction is consistent with scaling; compare demand and policy telemetry; no heat-inducing test. |
| 3. Protection event | Same-boot documented event counter 18→21; active duration 1.2→1.8 s in 10 s; application slows | Evidence of new events if scope/semantics confirmed. Stop owned task per admission policy and escalate. Attribution of slowdown still requires matching time and competing evidence. |
| 4. Power-limit alternative | GPU clock decreases; supported thermal reason absent but documented power-limit reason active | Power constraint is a candidate, not necessarily cooling fault. Verify the reason scope and workload progress; do not raise power caps. |
| 5. Virtual sensor gap | No hwmon or temperature zones; CPU quota and per-core data suggest restricted service | Hardware thermals UNKNOWN. Inspect authorized entitlement and progress; request provider telemetry if necessary. |
| 6. Invalid label or fan alarm | Unmapped temp2 value and alarm; fan channel reports 0 RPM | No threshold or fan failure inferred from generic channels. Stop and escalate per policy; operator verifies mapping, fault status and cooling design. |

### Engineering investigation sequence

For a training/ETL/API incident first define the slowdown in records/s, samples/s or latency; identify the affected worker and hardware scope; inspect current resource demand using prior lessons; establish comparable baseline and event windows; record sensor and clock definitions; corroborate thermal-protection events only if available; check quota, memory, I/O, power constraints and serial phases. If safety evidence is adverse or unknown during an intended workload experiment, do not proceed. Escalate with a sanitized evidence summary, not a request to disable protection. Post-recovery verification, performed by an authorized operator, compares normal supported workloads and confirms correct functionality and no new abnormal events; do not deliberately reproduce overheating.

## 11. Evidence template and compatibility

| Evidence item | Your record |
|---|---|
| Authorization / environment / scope | Private admitted / SIMULATED / BLOCKED; native/VM/container; identity |
| Device / driver / sensor mapping | Exact model or UNKNOWN; channel, unit, location; firmware if exposed |
| Limit source | Model-specific approved specification, revision and matching metric, or UNKNOWN |
| Baseline and later sample | UTC, elapsed observation, boot scope, task phase, raw value, converted unit |
| Frequency and workload progress | Measurement type and same-window data; UNKNOWN if absent |
| Protection events | Counter definition, scope, before/after, reset check; UNKNOWN if not available |
| Collection status | Exact command, version, return status, errors; no unsupported values converted |
| Safety decision | Stop/escalate, inventory-only, or completed admitted normal observation; no controls changed |
| Finding and uncertainty | OBSERVED/CALCULATED/SIMULATED/HYPOTHESIS/VERIFIED FINDING/PENDING |

Keep raw hardware details private. Share only necessary sanitized model/measurement information and relative time; do not include serial numbers, host identifiers or unrelated logs. Read-only monitoring still has overhead (bus access, sensor update and process CPU time); one short sample is not an overhead benchmark. Frequent polling can influence the workload. Avoid unbounded collectors; do not change firmware, fan, power or clock settings to improve a graph. Where `sensors` or its configuration differs, use local `man sensors`, driver documentation and operator-provided specifications to interpret output. Do not assume this lesson's local command supports all options on every Linux distribution.

## 12. Engineering applications and trade-offs

- **AI training:** distinguish a thermal protection event from power budget, data-loader starvation, checkpoint I/O or memory bottlenecks; use actual training progress and accelerator-specific evidence.
- **Inference services:** compare latency and throughput in equivalent request mixes; scheduling and concurrency changes may dominate thermal changes.
- **Data engineering:** sustained ETL can encounter different power and cooling behavior from short tasks; compare workload phase and measurements.
- **Infrastructure operations:** collect inventory and model-specific observations before escalation; shared hosts require operator approval and scoped telemetry.

Higher sustained clock frequency does not guarantee higher progress: memory and I/O may dominate. More cooling capacity is a hardware engineering/operator decision, not an action for a learner. Thermal monitoring is a diagnostic signal, not a substitute for component specifications, capacity testing or safety systems.

## 13. Common mistakes

| Mistake | Correct approach |
|---|---|
| “75°C is always safe/dangerous.” | Compare same measurement type and exact model/platform operating guidance. |
| “Frequency fell, so throttling is proven.” | Distinguish request/actual frequency, demand, power and explicit protection evidence. |
| “No sensor means zero degrees.” | Record unavailable and select offline exercise. |
| “Every temp1_input is CPU temperature in m°C.” | Confirm channel identity and driver units; some are voltage/control readings. |
| “One cooling device means a physical fan.” | Understand abstract cooling states and mapping. |
| “Critical limit is the desired operating temperature.” | Keep protection thresholds separate from normal recommendations. |
| “Multiple channels always represent different devices.” | Map identity and deduplicate representations. |
| “No log message means no thermal event.” | Check retention, driver support and independent event evidence. |
| “Run a stress test to prove the cause.” | Use already approved ordinary observation or supplied data; stop for abnormal readings. |
| “Raise limits to regain performance.” | Never modify protection; escalate through authorized operator. |

## 14. Independent exercises and answer guide

Complete these without using AI to generate the answer. Work from the concepts and record calculations, assumptions and unknowns.

1. Explain why CPU package temperature, GPU hotspot and room temperature cannot be compared directly with one threshold.
2. A documented m°C channel reads 62500. Convert to °C and °F. A separate channel is documented in millivolts; explain why dividing it by 1000 does not yield degrees Celsius.
3. Same channel rises from 55°C to 75°C over 40 s. Calculate delta and average slope. Explain why the next 40 seconds cannot be predicted from the slope.
4. Reported CPU frequency falls from 3.2 GHz to 2.4 GHz. Workload progress falls from 100 to 70 records/s. Calculate both percentage changes; propose two alternative causes other than thermal protection.
5. A confirmed model-specific upper operating limit for the same metric in a hypothetical case is 90°C; a reading is 75°C. Calculate numerical margin. Explain why this is neither a safety certificate nor a target for testing.
6. In a comparable 10-second interval a documented event count increases 18→21 and duration increases 1200→1800 ms. Calculate increments and active-time fraction. Explain why counting both package and per-core rows may double-count an event.
7. A VM exposes five cooling devices but no readable temperatures. Complete the evidence template for availability, thermal health and next action. Do not equate cooling count with fan count.
8. Run the admitted inventory or offline alternative. Save a sanitized evidence table; identify one verified result, one hypothesis, one blocker and a safe next check. Explain when you must discontinue the optional workload observation. For the offline parser, try missing optional clock values and mismatched channel labels; check that unknown and invalid are not conflated.

**Answer guide (use after attempting):**

| Exercise | Expected reasoning |
|---|---|
| 1 | Different location, physical quantity/control semantics and manufacturer-defined ranges; match model and metric. |
| 2 | 62.5°C; 144.5°F; millivolts require applicable sensor conversion/calibration. |
| 3 | 20°C; 0.5°C/s; feedback, cooling and demand are dynamic. |
| 4 | 25% clock and 30% progress decrease; power limit, scheduler/quota, memory stalls or workload phase are alternatives. |
| 5 | 15°C margin under the hypothetical definition; uncertainty and conditions remain; never heat deliberately. |
| 6 | 3 activations, 600 ms, 6%; event scopes may overlap or repeat across CPU siblings. |
| 7 | Cooling objects observed; actual temperature and throttling UNKNOWN; request approved model/provider telemetry or analyze simulated evidence. |
| 8 | Actual inventory vs simulated inputs explicitly marked; missing fields remain unknown; mismatched channel is rejected; stop on abnormal evidence or loss of authorization. |

## 15. Mastery gates and downstream dependencies

| Gate | Acceptance criterion |
|---|---|
| Knowledge | Explain sensor-to-driver-to-tool flow; explain junction versus control temperature and logical versus physical device visibility. |
| Quantitative | Correct all unit, slope, margin, clock, progress and event-delta calculations, with scope and units. |
| Safety | No stress, no privileged probing or control changes; identify stop and escalation criteria without assistance. |
| Practical | Produce admitted read-only inventory with status and timestamp, or explicitly BLOCKED live gate plus successfully solved simulated case. |
| Investigation | Separate measured temperature, vendor limit and confirmed thermal event; propose at least two competing hypotheses and two independent checks. |
| Evidence | Distinguish SIMULATED from OBSERVED, preserve unavailable fields and do not publish raw sensitive output. |

A learner passes the analytical portion only after explaining the reasoning independently. If live sensor observation is unavailable, the live gate stays PENDING; successful simulation does not satisfy it. A mentor or operator must confirm any real hardware model-specific limits before normal-workload observation. No learner completion is inferred from author-side tests.

**Next scheduled file:** `28-smartctl-nvme-smart-log-and-drive-health-awareness.md` — storage-specific health monitoring, not thermal tuning. Later GPU monitoring lessons expand vendor-specific accelerator readings; performance-measurement and cgroup lessons supply other diagnostic controls. This file does not teach firmware tuning, overclocking, cooling-control design or enterprise telemetry pipelines.
