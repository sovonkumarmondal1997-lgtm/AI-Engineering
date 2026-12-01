# 12 — Power Supply, Cooling, Thermal Throttling and Power States

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `07-Motherboard-Buses-Devices-and-System-Boot/`  
**File:** `12-power-supply-cooling-thermal-throttling-and-power-states.md`  
**Version:** 1.0 — qualified instructional release  
**Suggested focused study:** 2–3 hours for the core lesson, plus independent practice and remediation as needed.

## 1. Introduction: why computation requires energy and thermal management

A computer can have a correctly connected processor, memory, GPU and storage device, a working operating system and a verified startup path, yet still fail to deliver its intended performance. All those components require energy and generate heat. The rate at which the system consumes energy, the ability to deliver that energy and the ability to remove heat constrain how much computation can be sustained.

Imagine a fictional workstation running a machine learning workload. During one interval it uses more power and completes more work per second. Later it runs at a lower frequency. Is it broken? Not necessarily. The workload might be waiting for data, the CPU might be idle, a power policy might limit performance, or a temperature-related controller might reduce power. To decide which explanation is supported, an engineer needs evidence about the specific component, operating interval and reason for the limitation.

A **power supply unit (PSU)** converts electrical input into suitable electrical output for components. A **voltage regulator** provides an appropriate controlled voltage for a load. A **cooling system** transports heat away from components. **Thermal throttling** is a protective limit on performance or power in response to thermal conditions. **Power management** controls activity and performance to balance responsiveness, energy consumption and other constraints. These functions interact but are not interchangeable.

This lesson completes the theory block of module 07. The intended outcome is architectural and numerical reasoning, not designing a power supply, setting up a cooling system, testing the limits of a computer or changing its configuration. All electrical examples use assigned fictional values.

## 2. Prerequisites, learning outcomes and scope

### 2.1 Entry diagnostic

Recall voltage and digital signals from module 03, CPU cycles and frequency from module 04, memory and storage roles from modules 05–06, and the previous lessons in this module. Use [lesson 01](01-motherboard-chipset-soc-and-component-connectivity.md) for board topology, [lesson 04](04-usb-and-device-interface-basics.md) for a DC power-contract example, [lesson 08](08-device-drivers-and-device-discovery.md) for device lifecycle, and [lesson 10](10-bootloader-kernel-initialization-and-system-startup.md) for startup versus service readiness.

| Check | Retrieve without looking at the answer |
|---|---|
| Arithmetic | Convert 80% to a fraction; divide 180 by that fraction. |
| Units | How many seconds are in one hour? How many hertz are in 1 GHz? |
| CPU | Is a clock cycle necessarily a completed instruction? |
| Architecture | Where does a CPU obtain data? Is a data path the same as a power path? |
| USB | Does a 60 W maximum contract imply a constant 60 W load? |
| Evidence | Does a published maximum frequency establish the frequency of a running workload? |

Check: 80% = 0.8 = 4/5; 180/0.8 = 225. One hour = 3,600 s; 1 GHz = 1,000,000,000 Hz. A cycle need not equal an instruction. CPU data can come from cache, memory or an appropriate I/O path; electrical supply is a separate relationship. A contract is a limit, not constant consumption. Maximum capability is not a measured state. Revisit the corresponding foundations if any answer is unclear.

### 2.2 Required depth

| Level | Scope |
|---|---|
| M — master now | Calculate DC power, energy, input/output efficiency, loss and output load fraction; explain heat transfer and thermal-limit evidence; distinguish system, CPU, device and active performance states; respect every safety requirement. |
| I — introductory | PSU rails, VRMs, transient demands, TDP, thermal sensors, cooling mechanisms and ACPI terminology; understand purpose and limits without designing or configuring hardware. |
| D — defer | Mains electrical work, power-supply electronics, detailed electrical and thermal design, fan curves, overclocking, undervolting, power caps, server sizing and actual power provisioning. |

By the end, independently solve three distinct power/energy/efficiency problems with units and assumptions, explain why rated capacity does not establish consumption, draw the heat path and feedback loop, distinguish all four state families, interpret explicit thermal evidence versus an unsupported inference, and select a safe observation or equivalent paper case. Use the notebook for evidence; do not mark competency as mastered until independently demonstrated.

## 3. Mandatory safety and evidence conventions

All examples involving device registers, addresses, firmware variables, interrupt handlers, DMA mapping, power or boot changes are **paper-only**. Do not open or disassemble a computer or PSU, touch energized parts, rewire hardware, flash firmware, enter setup to change any value, change boot order, mount/edit EFI partitions, alter bootloaders or kernel parameters, clear TPM, change keys, suspend encryption, disable Secure Boot, install drivers or kernel modules, write to sysfs, use raw MMIO or physical memory access, force link speeds, change cooling/power limits, overclock, undervolt, reboot for this exercise, run stress tests, or perform privileged operations. Do not connect unfamiliar peripherals. No live experiments with power rails; DC examples are arithmetic only.

Use only approved existing utilities in normal user mode, or synthetic fixtures. No downloads or installations are necessary. Read only selected fields; do not save a full machine report. Do not expose serial numbers, unique device paths, usernames, MAC addresses, service tags, recovery keys, TPM identities, network details or proprietary firmware settings. Stop on permission error, abnormal heat, smell, noise, instability, security warning or unexpected prompt. Do not attempt to repair; save work if safe, follow device owner/IT guidance, contact qualified support for electrical or hardware problems. If live observation is unsuitable, complete the equivalent paper case without penalty. The learner must not claim a paper case is live evidence.

Limits: at most one inventory pass per tool and one repeat to confirm a non-sensitive field; optional passive temperature reading at ordinary idle/use, no load generation; each inspection attempt under 2 minutes, overall optional live work under 15 minutes, stop instead of forcing unavailable fields. No measurements of electrical current or mains wiring; no administrator elevation. Store only small text/diagram notes in the existing Stage 0 learning workspace (suggested total under 5 MiB). All examples and acceptance criteria are compatible with the paper fallback.

Lesson-specific boundary: no mains or battery-terminal probing, current meters, plug-in energy-meter installation, PSU opening, electrical measurements, cooling-system removal, changes to fan settings, touching components to estimate temperature, forced sleep/hibernate transitions, or load generation. Do not deliberately induce overheating or shutdown. If there is an abnormal heat, odor, noise, instability or electrical warning, end the activity; save work only if safe and follow authorized support procedures. No repair, disassembly or modification is needed for learning. A powered-off or unplugged machine is not permission to handle its internals.

| Evidence label | What it means here |
|---|---|
| SYN | Fictional platform, report, load or assigned temperature/clock value |
| CALC | Result derived from declared assumptions, units and formula |
| DOC | Reference-supported general mechanism |
| VENDOR | Published capability for an exact product/model and documented conditions |
| OBS | Genuine, permitted, sanitized observation of an already exposed field |
| UNKNOWN | Missing, unreported, unsupported or unverified information |

A temperature in a paper case is SYN; its frequency ratio is CALC. A vendor thermal limit is not the observed temperature of your machine. A reported state capability is not the current state. Record the component/sensor identity in a non-sensitive form, unit, context and time if known; do not invent a measurement or force a field to become available. All practical requirements have a paper-only alternative.

## 4. Electrical foundations: voltage, current, power and energy

### 4.1 What voltage and current represent

Electric charge is measured in coulombs (C). Voltage is electric potential difference, meaning energy per unit charge between two points. One volt (V) is one joule per coulomb (J/C). Current is the rate of charge flow; one ampere (A) equals one coulomb per second (C/s). These are different physical quantities. A supply can have a specified voltage without the load continuously drawing its maximum allowed current.

Direct current (DC) describes a current with one direction, although its magnitude can vary. A constant DC example in this lesson assumes voltage and current are constant for the stated interval. Alternating current (AC) changes direction periodically; real AC power also depends on waveform and phase relationships. Do not use a DC rail calculation to infer input watts from an AC supply label. No calculation here is an instruction to handle electrical equipment.

| Quantity | Symbol | Unit | Meaning |
|---|---|---|---|
| Charge | Q | coulomb (C) | Amount of electric charge |
| Voltage | V | volt (V) | Energy per charge |
| Current | I | ampere (A) | Charge per time |
| Power | P | watt (W) | Energy per second |
| Energy | E | joule (J), watt-hour (Wh), kilowatt-hour (kWh) | Accumulated energy transfer |
| Time | t | second (s), hour (h) | Duration of interval |
| Efficiency | η (eta) | dimensionless fraction or % | Output power relative to input power |
| Frequency | f | hertz (Hz) | Cycles per second |

Do not confuse the C symbol for coulomb with an ACPI processor C-state, or W with Wh. Context and units determine meaning. V is voltage in formulas; V after a numeric value denotes volts.

### 4.2 Deriving constant DC power

If charge Q passes through potential difference V, the energy transferred in this simplified model is E = V × Q. If that happens in time t, current I = Q/t. Power is E/t. Substituting gives:

$$
P = \frac{E}{t} = V\frac{Q}{t} = VI
$$

Dimensional check: (J/C) × (C/s) = J/s = W. For a load consuming electrical energy, use the positive power magnitude in this lesson. Power describes how quickly energy is transferred, not how much has accumulated during a long period. A component consuming 60 W receives 60 joules each second under the constant model.

Worked example A, first part (SYN → CALC): a fictional DC rail supplies 12 V and 5 A. Multiply voltage by current: 12 × 5 = 60 W. This calculation describes the assigned load, not the maximum rating of a rail, the actual draw of your computer or a test procedure.

A second paper example: 5 V × 2 A = 10 W. A 5 V rail with a stated 2 A limit can supply at most 10 W within that idealized limit, but actual current must be supplied separately to calculate actual consumption. The USB lesson likewise distinguished 20 V × 3 A maximum (60 W) from 20 V × 1.5 A modeled load (30 W).

### 4.3 Power versus energy

For constant power, energy is accumulated by multiplying power by duration.

$$
E_{\mathrm{J}}=P_{\mathrm{W}}t_{\mathrm{s}},\qquad E_{\mathrm{Wh}}=P_{\mathrm{W}}t_{\mathrm{h}},\qquad E_{\mathrm{kWh}}=\frac{P_{\mathrm{W}}t_{\mathrm{h}}}{1000}
$$

The suffix on each symbol identifies the unit to use. The subscript J means joules, W means watts, s means seconds, Wh means watt-hours and h means hours. 1 Wh = 3,600 J and 1 kWh = 1,000 Wh = 3,600,000 J. A watt-hour is multiplication, not watts per hour. An energy tariff expressed in currency per kWh multiplies energy, not watts.

Complete worked example A, first part: the 60 W load is constant for 2 h. E = 60 × 2 = 120 Wh. Divide by 1,000: 0.12 kWh. Convert hours into seconds: 2 × 3,600 = 7,200 s, then E = 60 × 7,200 = 432,000 J. The two conversion routes agree: 120 × 3,600 = 432,000 J. For the 10 W supplementary load above, 4 hours gives 40 Wh = 0.04 kWh = 144,000 J.

| Constant input power | Time | Energy (Wh) | Energy (kWh) |
|---:|---:|---:|---:|
| 60 W | 2 h | 120 | 0.12 |
| 10 W | 4 h | 40 | 0.04 |
| 200 W | 2 h | 400 | 0.4 |
| 100 W | 4 h | 400 | 0.4 |

The final two cases show why a lower-wattage operating mode is not necessarily lower-energy for the same work: elapsed time also matters. The table does not assert the two workloads accomplish equal useful computation unless that equality is separately stipulated.

### 4.4 Variable workloads: a piecewise-constant model

Real computers change power as workload, device state and policies change. Rather than pretending a single snapshot describes an entire day, partition an illustrative time interval into periods with assigned constant input power. Add the energy of each. The weighted average power is total energy divided by total time.

$$
E_{\mathrm{Wh}}=\sum_{i=1}^{n}P_i t_i,\qquad \overline{P}=\frac{\sum_{i=1}^{n}P_i t_i}{\sum_{i=1}^{n}t_i}
$$

Here i indexes each period, n is the number of periods, P_i is input watts, t_i is duration in hours, and the bar denotes the average. For example, a fictional workstation consumes 180 W for 2 h and 60 W for 3 h. Energy = 180 × 2 + 60 × 3 = 360 + 180 = 540 Wh = 0.54 kWh. Over 5 h, average power = 540/5 = 108 W. The simple unweighted mean of 180 and 60 (120 W) is incorrect because durations differ. No idle power is inferred for periods not supplied.

## 5. Power-supply architecture and distribution

### 5.1 Conversion versus regulation versus consumption

Recall the motherboard diagram in lesson 01. A conventional desktop PC may receive power from an AC-to-DC PSU. A laptop may receive energy from a battery or external adapter and use further conversion inside the machine. These are example architectures, not universal wiring specifications. A PSU provides regulated outputs to defined resources; board- or device-level regulators further convert and control voltages as needed. A voltage regulator module (VRM) commonly provides controlled supply voltages appropriate to the CPU or other loads. Changes in workload can change current demand rapidly. Regulators and the supply must operate within their designed limits.

| Functional block | Purpose | Boundary |
|---|---|---|
| AC source or battery | Provides input energy | Not a measurement target |
| PSU or power conversion | Converts source energy to usable output | Rated output and actual input differ |
| Rail | A supply-voltage domain with specified limits | Nominal voltage alone does not give available total power |
| Board/device VRM | Converts/regulates voltage for local components | Conversion incurs losses; implementation varies |
| CPU/GPU/RAM/controllers | Consume energy to operate | Demand varies by activity and policy |
| Other devices | Storage, fans, interfaces and peripherals also consume energy | May use their own regulator or supply path |

A PSU can have combined limits, individual rail and connector constraints, environmental constraints and transient-response requirements. A transient is a short-lived change in demand, not necessarily a sustained average. A total wattage rating does not establish compatibility with a given connector, a short peak demand or any particular power-distribution topology. The calculations below do not select equipment or recommend modifications. Product-specific analysis belongs to later hardware engineering and authorized procurement.

### 5.2 Preserve the original module power and heat illustration

```text
Power path (conceptual)                  Heat path
AC source / battery                     chip activity -> heat
         ↓                                 ↓
  PSU or power conversion                 package + thermal interface
         ↓                                 ↓
    board regulators -> CPU/GPU            heatsink -> air/liquid -> ambient
         ↓                                 ↑
   other components                    thermal sensors -> policy -> frequency/power
```

Read the left column as a functional distribution example, not a literal series circuit connecting CPU then all other devices. The right column combines heat transfer with a conceptual feedback arrow; sensors do not carry the heat away. Some packages have no separate heat spreader, and different devices have different thermal paths. The following supplementary drawing separates those relationships more explicitly.

```text
POWER: source --> conversion --> regulated power domains
                                |--> CPU / GPU
                                |--> RAM / chipset
                                +--> storage / other loads
HEAT:  chip/package --> thermal interface --> heat spreader/heatsink
                                            --> air or coolant
                                            --> room/environment
CONTROL: sensor information --> hardware/firmware/OS policy
                                --> change activity or performance
                                --> changes heat-generation rate
```

The data paths of previous lessons remain separate: the RAM memory controller and PCIe links transport data or transactions; the electrical supply allows those devices to operate. A connection in a functional diagram does not specify exact board traces, voltage, current or safe handling procedures.

### 5.3 Efficiency, input, output and losses

The PSU's output power P_out is the electrical power delivered at its specified DC output boundary. P_in is the electrical input power at the corresponding input boundary; for a desktop AC supply use real input power, not apparent power. In a steady modeled operating condition with no net energy storage, the difference is conversion loss, which is generally dissipated as heat in and around the supply. The PSU rating P_rated is the rated output capacity, not an input draw. Define η as the output/input efficiency fraction, with 0 < η ≤ 1 for the idealized positive-load model.

$$
\eta=\frac{P_{\mathrm{out}}}{P_{\mathrm{in}}},\qquad P_{\mathrm{in}}=\frac{P_{\mathrm{out}}}{\eta},\qquad P_{\mathrm{loss}}=P_{\mathrm{in}}-P_{\mathrm{out}}
$$

Convert percentage to a fraction first: 90% = 0.90 = 9/10. Dividing rather than multiplying output by efficiency gives the necessary input. Multiplying input by efficiency gives output if input is the supplied quantity. At fixed positive output, a lower efficiency requires a higher input. A zero efficiency or zero-load efficiency extrapolation cannot be handled by arbitrarily dividing by zero; use stated valid conditions only.

Example: a fictional supply delivering 300 W at 90% efficiency receives 300/(9/10) = 1,000/3 W = 333.333… W. Loss = 1,000/3 − 300 = 100/3 W = 33.333… W. Check output + loss = input and output/input = 300/(1,000/3) = 0.9. Do not round before calculating energy.

The output load fraction is a different quantity:

$$
L=\frac{P_{\mathrm{out}}}{P_{\mathrm{rated}}},\qquad L_{\%}=100L
$$

For a 650 W rated output and 300 W actual modeled output, L = 300/650 = 6/13 ≈ 0.461538; L% ≈ 46.15%. This is not 46.15% efficiency, nor does it certify that all rails/connectors/transient conditions are acceptable. The numerical difference between rated and delivered output is 350 W, but it is not guaranteed usable headroom in every distribution or operating condition.

### 5.4 Worked example A, second part — whole-PC energy and cost (Case G)

Use the original guided fixture's power row:

| Field | Supplied model assumption |
|---|---|
| Power | 300 W modeled DC output, 90% efficiency, 650 W rated output, 3 h constant load; thermal condition unknown; ACPI S0 active |

Under this explicitly constant-load model, input energy for 3 h is (1,000/3) × 3 = 1,000 Wh = 1 kWh; output energy is 300 × 3 = 900 Wh = 0.9 kWh; conversion-loss energy is (100/3) × 3 = 100 Wh = 0.1 kWh. The balance is 900 + 100 = 1,000 Wh. At the hypothetical teaching tariff ₹8 per kWh, the modeled input energy charge is 1 × ₹8 = ₹8, excluding other charges. This tariff is an assigned arithmetic value, not a current rate or bill.

| Parameter | Result | Meaning |
|---|---:|---|
| Rated output | 650 W | Capacity under rating conditions (SYN) |
| Delivered DC output | 300 W | Assigned load (SYN) |
| Efficiency | 90% | Assigned at this load (SYN) |
| Input power | 333.333… W | CALC |
| PSU conversion loss | 33.333… W | CALC |
| Output load fraction | 46.15% | CALC, not efficiency |
| Input energy over 3 h | 1.0 kWh | CALC |
| Output energy | 0.9 kWh | CALC |
| Conversion-loss energy | 0.1 kWh | CALC |
| Thermal condition | UNKNOWN | No thermal report stipulated |
| System state | S0 active | SYN, not measured |

The 33.333 W PSU loss is not total workstation heat: components consuming output power can also dissipate heat. Under a broader steady system/room boundary, most consumed electrical energy in a computer eventually becomes heat, but exported energy, energy storage and other equipment can change accounting. Keep the PSU and room boundaries separate. Do not add input watts and output watts as if they were independent loads.

### 5.5 Independent fixture I and comparison of efficiencies

The roadmap's independent Case I assigns 180 W DC output, 80% efficiency, 300 W rated output and a constant 2 h period, with no thermal flag. Predict before reading: input = 180/0.8 = 225 W, loss = 225 − 180 = 45 W, input energy = 225 × 2 = 450 Wh = 0.45 kWh, output fraction = 180/300 = 60%. Output energy is 360 Wh, loss energy 90 Wh. A frequency change with no reported thermal flag does not establish a thermal cause. The absence of a field is not a negative thermal test.

For an additional comparison at the *same 240 W DC load*, a modeled supply at 80% efficiency receives 300 W, losing 60 W; one at 96% receives 250 W, losing 10 W. Over 4 hours the input energy is 1.2 kWh versus 1.0 kWh. The difference is 0.2 kWh, or 50 W × 4 h. This illustrates why efficiency matters at comparable output conditions. Actual efficiency depends on load, input conditions, temperature, model and design; never infer a complete efficiency curve from one point or treat these values as product claims.

## 6. Cooling: where the heat goes

### 6.1 Temperature is not heat or power

Temperature describes thermal condition at a point or region. Heat is energy transferred because of a temperature difference; thermal power is a rate of energy transfer. Degrees Celsius (°C) are not watts. A sensor reading of 80°C is not 80 W. The ambient temperature is the surrounding environmental temperature; it is not the chip junction, package or heatsink temperature. A temperature difference of 10°C has the same magnitude as a difference of 10 kelvin, but absolute Celsius and kelvin scales have different zeros. Detailed thermal calculations are deferred.

During operation, electrical activity generates heat in the chip and other components. A cooling solution moves heat toward the surroundings. If heat generation exceeds heat removal for a period, stored thermal energy may rise and temperature can increase. If heat removal balances heat generation, a steady temperature can be reached under unchanged conditions. This intuitive energy balance does not specify temperature without thermal properties, geometry, ambient conditions and time. Do not predict a temperature from wattage alone.

### 6.2 Heat-transfer path and cooling mechanisms

| Element | Mechanism or role | Limitation |
|---|---|---|
| Chip/package | Heat generated within active electronic regions | Sensor may not represent every hotspot |
| Heat spreader, if present | Spreads heat toward cooling interface | Not universal to all packages |
| Thermal interface material (TIM) | Improves thermal contact across a joined surface | Study concept only; no handling or replacement |
| Heatsink | Conducts heat and provides a larger surface for transfer | Heat must eventually reach environment |
| Air cooling | Air transports heat away, with natural or forced convection | Depends on ambient conditions and airflow |
| Liquid cooling | Fluid transports heat to another heat exchanger | Still requires heat rejection to environment |
| Sensor | Supplies a measurement of a specified thermal quantity | Location, sampling and semantics differ |

Conduction transfers heat through material or contact; convection transfers heat between a surface and moving fluid (air or liquid). Thermal radiation may also contribute. A fan moves air; a pump circulates liquid; neither makes energy disappear. Many computers have multiple cooling paths, such as separate CPU, GPU and PSU thermal paths. The environment receives rejected heat, and a facility may need additional cooling to maintain its operating conditions. These are architectural relationships, not assembly instructions.

### 6.3 Feedback loop and stability

A control loop uses information about a system to influence its subsequent operation. In a thermal-management loop, hardware sensors can report temperature or an associated limit event; policy logic determines whether intervention is needed; an actuator or control mechanism can change cooling behavior, voltage/frequency or allowable activity. The resulting heat generation or heat removal affects later temperature readings. Some actions are hardware autonomous; some involve firmware or the OS. Exact thresholds, time constants and policies are vendor-specific. Multiple protective conditions may be active at the same time.

```text
[Workload and device activity] --> [Electrical energy / heat generation]
                                            |
                                            v
[Ambient + cooling capacity] ----> [Component thermal condition]
                                            |
                                            v
                                  [Named thermal sensor / limit]
                                            |
                                            v
                                  [Applicable control policy]
                                            |
                          change permitted power/performance
                                            |
                                            +--> influences later activity
```

A cooler component is not proof of correct configuration, and a hot component is not proof of a particular fault. Sustained conditions and supported diagnostic context matter. Real failure modes can involve electrical, environmental, mechanical, firmware or software causes. This lesson does not determine repair actions from observations.

### 6.4 TDP, power limits and actual power

Thermal design power (TDP) is a vendor-defined thermal-design specification. It can describe a reference sustained design condition, but product definitions and conditions differ. Some Intel products use Processor Base Power terminology in connection with TDP. Turbo or boost behavior can involve other power limits, and peak power, sustained power, device board power and measured package power are different quantities. A value for one boundary cannot be substituted for another without a documented relationship.

| Metric | What it describes | Does not establish |
|---|---|---|
| PSU rated output | Supply capacity under specified conditions | Actual wall draw |
| TDP / vendor thermal-design metric | Design condition for a thermal solution | Universal maximum electrical power |
| Configured power limit | Permitted policy constraint at a defined boundary | Actual instantaneous draw |
| Reported package power | A model-specific sensor or estimate | Entire system wall input |
| Reported board power | Defined device/board boundary | Facility energy or all attached loads |
| Reported temperature | Named sensor reading | Cause of throttling without context |

Read exact specification meanings before comparing models. Do not select a power supply from TDP alone, compare package power directly with facility power, or assume all systems publish equivalent fields.

## 7. Thermal throttling and performance reasoning

### 7.1 Why and how throttling occurs

Thermal throttling is a protective limitation of performance or power in response to thermal conditions. A processor or accelerator may reduce its operating clock or allowable power to reduce heat generation. If supported protection cannot maintain operation within limits, an automatic protective shutdown may occur. Different mechanisms and thresholds exist across processors, GPUs and systems. A limit event is evidence of a protective condition, not proof that a fan is broken or that a specific repair is necessary. No protective mechanism is an assurance of safety during physical handling.

A clock decrease can also reflect a normal idle transition, reduced workload, an electrical/current constraint, a power cap, software policy or a frequency/performance selection. A memory-bound workload may have low utilization despite a high clock. Multiple limitations can coexist. Therefore identify the reported reason or limit, the workload and the sensor scope before attributing cause. Temperature alone cannot establish a thermal-limit event. A negative or missing thermal field is not universal proof that no thermal limit exists.

### 7.2 Worked example B — same-cycle computation

Frequency f in hertz denotes cycles per second. If a fictional task needs exactly N cycles at a constant frequency f, with no other overhead or changes in required cycles, time is N/f. Here GHz means 10^9 Hz. The assumption is narrower than an actual program model: instructions per cycle, stalls, memory access, parallelism, accelerator work and frequency variation can all change elapsed time.

$$
t=\frac{N}{f},\qquad \frac{t_{\mathrm{slow}}}{t_{\mathrm{fast}}}=\frac{f_{\mathrm{fast}}}{f_{\mathrm{slow}}}\quad\text{(equal cycle count)}
$$

Original example: N = 2 × 10^9 cycles. At 2 GHz, t = (2 × 10^9)/(2 × 10^9) = 1 s. At 1 GHz, t = (2 × 10^9)/(1 × 10^9) = 2 s. In this restricted model the second duration doubles. This is not a statement that every real workload takes twice as long or that the frequency was reduced by thermal conditions. The clock alone does not identify cause.

### 7.3 Original synthetic sensor timeline (SYN)

| Checkpoint | Temperature | Clock | Workload context | Thermal evidence |
|---|---:|---:|---|---|
| t0 | 45°C | 1.2 GHz | Idle | Not specified |
| t1 | 80°C | 2.8 GHz | Work | Not specified |
| t2 | 85°C | 2.0 GHz | Work | Explicit thermal limit asserted |

The transition from t0 to t1 is compatible with increased activity; no causal diagnosis follows from the two readings alone. At t2 the explicit flag supports thermal throttling in the fictional model. The 85°C value alone would not establish it. The timestamps are ordered checkpoints, not specified durations; no heating rate, average temperature or energy consumption can be calculated from them. No universal safe temperature is derived. The flag is not a claim about the reader's computer.

For a same-cycle comparison of t1 and t2 only, a frequency ratio of 2.8/2.0 = 1.4 means the modeled task duration at the lower clock is 40% longer, if all the restricted assumptions hold. It is not an observed workload slowdown. The clock decline itself is (2.8−2.0)/2.8 ≈ 28.57%; percentage decrease in frequency and increase in time use different denominators.

### 7.4 Project fixture P — preserve its power and thermal assumptions

| Input | Synthetic data, not vendor specs |
|---|---|
| Power | Supply rated 750 W output; modeled 450 W output at 90% efficiency for 4 h constant. Synthetic thermal report 70°C/2.7 GHz normal; later 86°C/1.9 GHz with explicit thermal-limit indicator. No universal thresholds. |

The correct workflow is to copy the given data as SYN, calculate input and energy, then identify the thermal-limit indicator as the reason the *model* supports throttling. Use this as a worked theoretical preview, not a substitute for independently completing the assessed project. Verify the result after your own calculation: 450/0.90 = 500 W input, loss = 50 W, input energy = 500 × 4 = 2,000 Wh = 2 kWh, and output fraction 450/750 = 60%. Same-cycle time ratio at 1.9 GHz versus 2.7 GHz = 2.7/1.9 = 27/19 ≈ 1.421. Actual performance and root cause of the thermal limit are not specified. The 86°C value is not a universal limit. Case M is reserved for the final fresh module assessment.

### 7.5 Interpret telemetry before diagnosing

| Reported evidence (SYN) | Supported reasoning | Unsupported claim |
|---|---|---|
| Clock falls while processor is idle | Lower reported clock during idle context | Definitely thermal throttling |
| Temperature reported; no other fields | Temperature at the named sensor | Exact power draw or limit state |
| Thermal-limit flag asserted with clock decrease | Thermal limitation supported within stated flag semantics | Broken cooler or universal threshold |
| Power-limit flag asserted | A reported power constraint | Necessarily overheating |
| No thermal field | Thermal condition UNKNOWN | Thermal limit absent or hardware safe |
| Shutdown with no reliable reason | Shutdown symptom | A particular electrical or cooling fault |

A meaningful engineering conclusion states what is known and what is unknown. If a real system is unexpectedly hot or unstable, stop the inspection rather than gathering extra evidence by generating load. Qualified owner/IT support should determine the next diagnostic step. This lesson supplies no tuning or repair procedures.

## 8. Power management and ACPI state families

### 8.1 Why multiple state categories exist

A computer need not keep every component active at maximum performance whenever it is switched on. OS and platform firmware can coordinate transitions into supported low-power modes, while hardware may independently adjust performance. ACPI (Advanced Configuration and Power Interface) specifies interfaces and concepts for OS-directed platform configuration and power management. Operating System-directed configuration and Power Management (OSPM) is the ACPI concept of software participating in the management of platform resources. Not all platforms implement every state, and some architectures manage power differently. A state family is defined for a particular scope. It is not a universal performance or power scale shared by all components.

```text
Separate axes, not one ordered scale:
System: S0 working <-> supported sleep/hibernate states -> soft off
CPU:    C0 active <-> supported idle C states (during working state)
Device: D0 on <-> supported lower-power D states
Active performance level may vary independently of these idle states.
```

For example, the system can be in S0 while one CPU context executes and another is idle. A storage or network device may independently enter an allowed lower-power D-state. Active performance can vary without moving the whole system into sleep. None of these labels is an exact wattage measurement. A CPU C-state, system S-state, device D-state and performance P-state describe distinct aspects of activity.

### 8.2 Global and system sleeping states (G and S)

| State family | Meaning in ACPI conceptual model | Important qualification |
|---|---|---|
| G0 / S0 | Working system | Some implementations support S0 low-power idle; working does not mean all devices active |
| G1 / S1–S4 | Supported sleeping states | Context retention and wake paths vary; S4 is commonly hibernation |
| G2 / S5 | Soft-off | Typical new startup needed rather than restoring full prior OS context; standby circuits may remain powered |
| G3 | Mechanical off global state | Defined architectural state, never a permission for physical electrical work |

S1–S3 are distinct sleeping models typically retaining volatile system context on supported systems. S4 typically saves context to nonvolatile storage and restores it on resume; it is not the same as S5 soft-off. Platform support varies. S0 low-power idle, including Windows Modern Standby on applicable platforms, can reduce activity without leaving S0. A dark screen is not sufficient evidence of an S-state. A report listing supported sleep states is not a current-state trace. Do not induce or test transitions for learning.

### 8.3 CPU C-states: activity and idle

C0 denotes processor active/executing operation in the ACPI model; C1 and deeper supported idle states represent differing mechanisms for reducing power while a processor is not required to execute instructions. An idle state generally trades lower consumption for entry/exit costs or wake latency; exact residency, latency and power are implementation-dependent. Modern processors can have per-core, package and hardware-managed states, with additional vendor labels. C0 does not mean maximum frequency. A low clock while executing is not automatically a C-state transition. A single CPU's idle status does not mean the whole system is asleep.

### 8.4 Device D-states: device availability and consumption

D0 is the fully-on device state. D1 and D2 are intermediate states when supported and depend on device class. D3 represents lower-power states; D3hot and D3cold describe different device power conditions. For PCIe devices, D3hot retains access to configuration space while normal operation is suspended; in D3cold the device loses its main supply and ordinary configuration-space access is unavailable until power is restored. Other device buses have their own applicable definitions. Auxiliary power or wake mechanisms can exist; no D-state is a guarantee of electrical isolation for handling. A driver and OS may coordinate device power transitions with pending work, wake requirements and system policy. Device suspension is not the same as driver unbinding, permanent removal or physical absence. A device power state does not by itself determine a system state.

### 8.5 P-states and active performance selection

ACPI performance states describe power/performance capability within active contexts (such as processor C0 or device D0, when supported). In a conventional ordered P-state model, P0 represents highest performance among the described states and lower performance levels have larger numbers; implementations can use autonomous or continuous performance controls rather than expose discrete P-state labels. Voltage and frequency may change as part of dynamic performance management. A requested level does not necessarily equal a measured clock or power value because limits and workload influence actual behavior. Never treat P2, C2, S2 and D2 as the same operating mode. Vendor GPU P-state terminology need not map directly to ACPI CPU states.

| Family | Applies to | Example | Not equivalent to |
|---|---|---|---|
| G/S | Whole system | S0 working; supported S4 hibernation | A single CPU sleeping |
| C | Processor active/idle | C0 executing; supported deeper idle | A particular system S-state |
| D | Individual device | D0 on; supported lower-power state | Driver failure or device removal |
| P | Active performance capability | A supported lower active performance level | Idle state or sleep state |

### 8.6 Latency versus energy trade-off

Consider a paper-only idle interval of 0.1 s. A fictional shallow mode consumes 10 W for that time. A hypothetical deeper mode consumes 2 W, ignoring transition overhead. Energy at the modeled boundary would be 1 J versus 0.2 J; ideal difference 0.8 J. If the deeper mode adds 0.5 J combined transition energy under the same interval accounting, the modeled net saving is 0.3 J. The comparison assumes these energies do not double-count transitions and the required wake latency is satisfied. Real systems have minimum useful residency, varying transition costs and policies; a deeper mode may be unsuitable for a latency-sensitive service. This example is arithmetic only, not a proposed power setting or state-transition test.

## 9. Engineering trade-offs and downstream relevance

Power, temperature, performance and reliability are related, not interchangeable. Higher activity can require more electrical power and cooling capacity. A component at a protective limit may not sustain its advertised peak throughput. Conversely, choosing lower power does not guarantee lower total energy if work takes much longer. Adequate cooling and power provisioning are necessary constraints but not guarantees of service reliability: memory, storage, networking, software and operational practices also matter.

| Discipline | Relevance of this lesson |
|---|---|
| Software engineering | Distinguish computation time from idle, I/O waits and resource limits. |
| Data engineering | Understand how storage and CPU/GPU transfer pipelines can be constrained by platform power or heat. |
| Backend/distributed systems | Compare service readiness, latency and energy across workload intervals. |
| DevOps/SRE/platform engineering | Interpret categorical limit indicators and avoid unsupported incident diagnoses. |
| ML/deep learning | Understand why sustained accelerator throughput is not identical to peak capability. |
| MLOps/AI infrastructure | Compare energy per useful work and monitor power/thermal constraints alongside latency and quality. |

For a restricted synthetic inference-cost example, machine A consumes a constant 200 W input over 2 hours to process 10,000 successful requests. Machine B consumes 100 W input over 4 hours for the same 10,000 requests with equal quality. Both consume 0.4 kWh = 1,440,000 J; energy per successful request is 144 J. At the illustrative ₹8/kWh tariff, both consume ₹3.20 of input energy, or ₹0.00032 per successful request, excluding everything else. B is slower despite its lower wattage. This does not include facility cooling, network energy, idle periods outside the window, equipment, rental, token costs, failures or personnel. A fair comparison uses the same accounting boundary and useful-work definition; no actual model-performance estimate is implied.

A server or GPU procurement decision additionally requires model-specific component limits, transient conditions, rail and connector support, environmental requirements, redundancy policies and qualified engineering. Future topics develop hardware selection, accelerators, performance bottlenecks and cloud deployment. Do not attempt server power design or optimization at this foundational stage.

## 10. Guided practical activities

Use paper, a blank Markdown document in the existing learning workspace or an ordinary calculator. No code needs to access hardware. Predict first; write assumptions, formula, units, intermediate results, and a CALC label. Check against the keys only after attempting. For each activity write a short explanation in your own words and a discrepancy record in [learning-notes.md](learning-notes.md).

### Activity A — DC and energy worksheet (paper only)

1. A synthetic load receives 12 V at 3 A for 2.5 h. Calculate power, energy in Wh, kWh and joules. Show the unit cancellation.
2. Another synthetic load uses 90 W for 1 h then 30 W for 3 h. Calculate total energy and average power over those four hours.
3. Explain why summing two power values without considering their intervals is not an energy calculation.

Check: 36 W; 90 Wh = 0.09 kWh = 324,000 J. Second load: 90 + 90 = 180 Wh = 0.18 kWh; 45 W average. Do not treat either as measured electrical consumption.

### Activity B — PSU balance and comparison (paper only)

1. A fictional 500 W rated PSU supplies 200 W at 80% efficiency for 3 h. Calculate input, loss, output fraction and all three energies.
2. Repeat at 100% ideal efficiency, with the same output. Explain why the second case is a limiting ideal, not a promise of real hardware.
3. Sketch input branching into conversion loss and DC output. Show that input energy equals output energy plus loss energy under the steady model. Write one reason rating alone cannot establish safe compatibility.

Check: 250 W input, 50 W loss, 40% output fraction, 750 Wh input, 600 Wh output, 150 Wh loss. Ideal comparison: 200 W input, 0 W loss, 600 Wh input; output fraction remains 40%. Energy difference 150 Wh. No real equipment is selected.

### Activity C — architecture and thermal interpretation (paper only)

1. Reconstruct power and heat paths from a blank page, separating the feedback loop. Label chip, interface, heat spreader if present, cooling medium and surroundings.
2. A fictional task needs 3 × 10^9 cycles. Compare 3 GHz and 2 GHz under equal-cycle assumptions. Compute the time ratio, and state why it is not a measured performance comparison.
3. Consider two reports: A shows 75°C and a lower clock with no thermal indicator; B shows a lower clock and explicit thermal-limit assertion. Classify the supported thermal conclusion, and one unknown in each.

Check: 1 s and 1.5 s, ratio 1.5. A: temperature/clock reported, thermal cause UNKNOWN. B: thermal-limit assertion supports modeled thermal limitation, underlying cause and actual workload throughput unknown. No threshold is learned from either.

### Activity D — state categories and optional passive observation

**Paper route (fully sufficient):** use a fictional report that states S0, one executing CPU context, another idle context in a supported C-state, storage in D0, and a reduced active processor performance level. Draw four separate axes and explain why the report is not contradictory. A second paper report lists supported S4 and S0 low-power idle; classify it as a capability report, not proof of a current state. Mark all unrelated fields UNKNOWN.

**Optional already-running Windows route:** if authorized and comfortable with an ordinary shell, use only the documented support query `powercfg /a` in normal user mode. It reports available sleep states and may explain unavailable ones. Do not export the full output, use any other options, change plans, put the device to sleep or resume it for this activity. If it is unavailable, asks for elevated permission or exposes sensitive fields, stop and use the paper route. A supported mode is not the currently occupied mode. Other OS families may expose different information; use paper rather than inventing an equivalent command.

An optional passive temperature snapshot may be recorded from an existing already visible health UI during ordinary idle/use, without installing tools, generating load or modifying settings. Record only a named sensor's reading/unit, ordinary context and time if available. Do not touch components or use an actual reading to diagnose a fault. One pass per tool and at most one repeat, under two minutes each, total optional live work under fifteen minutes. Stop if anything is unexpected. No real observation is required.

| Evidence field | Learner entry (blank until done) |
|---|---|
| Activity/date/mode | ___ |
| Given facts and provenance | ___ |
| Prediction and assumptions | ___ |
| Calculation or diagram | ___ |
| Evidence label and selected field | ___ |
| Missing information/UNKNOWN | ___ |
| First discrepancy and correction | ___ |
| Safety limits respected | ___ |
| Independent score (0–2 or Pending) | ___ |

## 11. Common mistakes and corrections

| Misconception | Correction |
|---|---|
| Watts and watt-hours are the same. | W is rate; Wh is energy accumulated over time. |
| A 650 W PSU continuously draws 650 W. | Rated output capacity is not actual input or output. |
| 90% efficiency means input equals output × 0.90. | For known output, divide by efficiency; multiply known input by efficiency to obtain output. |
| Conversion loss is all system heat. | The PSU loss is one boundary; downstream loads dissipate energy too. |
| A label wattage proves every rail/connector is suitable. | Combined and individual limits, transient requirements and other conditions matter. |
| AC input watts always equal AC volts × amps. | Real AC power depends on waveform and power factor; no mains calculation or testing here. |
| TDP is universal measured power or maximum power. | It is a vendor thermal-design metric under defined conditions. |
| More watts always means more energy for a task. | Compare energy over time for equivalent useful work. |
| °C is a measure of power. | Temperature, energy and power are separate quantities. |
| A lower clock always proves thermal throttling. | Idle, policy, electrical/power constraints and workload also influence clocks. |
| One temperature is a universal fault threshold. | Sensor semantics and model-specific limits matter. |
| A thermal-limit flag proves a broken fan. | It supports a limit condition, not a particular root cause. |
| C3 and S3 are equivalent. | C-states describe processor idle; S-states describe system conditions. |
| P0 means highest measured clock at all times. | Active performance capabilities and actual behavior differ. |
| S0 means every component runs at maximum power. | Components may independently idle or reduce performance. |
| Every platform supports every ACPI state. | Support varies; some use S0 low-power idle or other mechanisms. |
| A supported-state listing proves current state. | Capability is not current-state observation. |
| Soft-off means safe to touch or open hardware. | Never infer electrical safety from a state label. |

## 12. Independent knowledge and reasoning assessment

Attempt without looking at the key. Use units, label fictional inputs and calculated results, and explain your assumptions. No real observations are required. These lesson-level questions do not replace the separate practice bank or reserved fresh module assessment.

| ID | Question |
|---|---|
| Q01 | Explain voltage, current, power and energy, and why W differs from Wh. |
| Q02 | A 9 V, 2 A constant load runs for 1.5 h. Find W, Wh, kWh and J. |
| Q03 | A supply delivers 320 W at 80% efficiency for 2 h, rated 800 W. Find input, loss, energy and output fraction. |
| Q04 | An input meter value is given in a fictional report as 250 W and output as 225 W. Find efficiency and loss. Explain the boundary. |
| Q05 | Two comparable workloads use 120 W for 3 h and 180 W for 2 h. Compare energy and state what cannot be inferred without equal useful-work evidence. |
| Q06 | Draw conversion and regulation paths separately from the heat path and thermal feedback; explain one VRM responsibility. |
| Q07 | For a fictional 4 × 10^9-cycle task, compare 4 GHz and 2.5 GHz, and calculate the lower-frequency time ratio. |
| Q08 | Report X shows 84°C and a lower clock; limit reason not exposed. Report Y explicitly says thermal limit asserted. What can each establish? |
| Q09 | Explain why TDP, measured package power, rated PSU output and wall input must not be interchanged. |
| Q10 | Classify S4, C0, D0 and a reduced active P-state; explain why S0 can coexist with an idle CPU. |
| Q11 | A paper report lists S0 low-power idle and S4 as supported. Is the device currently in S4? Does soft-off authorize opening the machine? |
| Q12 | A real permitted passive observation reveals unexpectedly high heat or instability. Explain the safe response and what evidence you must not invent. |

### 12.1 Answer key (open only after first attempt)

| ID | Expected reasoning or result |
|---|---|
| Q01 | Voltage is energy per charge; current charge per second; power energy per second; energy is accumulated transfer. W is J/s, Wh is W × h. |
| Q02 | 18 W; 27 Wh; 0.027 kWh; 97,200 J. Constant DC assumption. |
| Q03 | 400 W input, 80 W loss, 800 Wh = 0.8 kWh input, 40% rated output. Energy loss 160 Wh, output energy 640 Wh. |
| Q04 | η=225/250=0.90=90%; loss=25 W, corresponding defined input and output boundaries at same condition. |
| Q05 | Both 360 Wh = 0.36 kWh. Without equal output/quality cannot infer relative energy efficiency per task or performance. |
| Q06 | Source→conversion→regulation→loads; heat generated in components→package/interface→heatsink/medium→ambient; sensors→policy→activity/cooling. VRM provides controlled voltage for load; no physical wiring inference. |
| Q07 | 1 s and 1.6 s; ratio 1.6. Fixed cycles and clocks, no other bottlenecks; no measured performance implied. |
| Q08 | X establishes assigned sensor/clock fields, thermal cause UNKNOWN; Y supports thermal limitation under specified flag semantics, not a root cause. No universal temperature threshold. |
| Q09 | Distinct design specification, sensor boundary, output capacity and input consumption. Actual values require matching conditions and definitions. |
| Q10 | S4 system hibernation on supported systems; C0 processor executing; D0 device fully on; P-state active performance capability. State axes are separate; S0 can include idle CPUs. |
| Q11 | Capability listing is not a current-state report; current state UNKNOWN. No permission for opening hardware from soft-off or any state label. |
| Q12 | End inspection, save if safe, follow owner/IT/qualified support guidance, no tuning/testing/repair; record selected real evidence only if safe and mark unknowns. |

## 13. Mastery, remediation and final theory handoff

### 13.1 Independent mastery gate

Score each row 0 (unable/incorrect), 1 (guided or incomplete), or 2 (independent, correct and explained). Leave unattempted items Pending rather than recording a numeric result. All five must be independently correct; safety and evidence integrity are separate vetoes that cannot be averaged away.

| Competency | Independent evidence required | Status |
|---|---|---|
| M12-A — DC power and energy | Solve a constant DC case with W, Wh, kWh and J; explain assumptions and units. | Pending |
| M12-B — PSU efficiency and energy | Solve input/loss/output fraction/energy case and explain why rated capacity is not measured consumption. | Pending |
| M12-C — Thermal architecture | Draw source-to-load, heat-removal and feedback paths, correctly distinguishing sensors from heat transport. | Pending |
| M12-D — Thermal-limit evidence | Interpret thermal flag versus clock/temperature alone; compute a same-cycle frequency time ratio; no unsupported diagnosis. | Pending |
| M12-E — Power-state families | Distinguish G/S, C, D and P categories and safe status-only evidence versus unsupported current-state inference. | Pending |

### 13.2 Fresh assessment A (do not reuse guided operands)

A fictional 15 V DC load draws 4 A for 1.5 h. Separately, a modeled 560 W rated supply delivers 280 W at 87.5% efficiency for 2.5 h. Determine DC load power and energy in Wh/kWh/J; supply input, loss, output fraction and input energy. Draw cooling and feedback paths. Explain whether a lone reading of 79°C proves throttling. Classify S0, an idle C-state, a lower-power D-state and reduced active performance. State the safety boundary.

Check after independent attempt: 60 W, 90 Wh = 0.09 kWh = 324,000 J. Input = 280/(7/8) = 320 W; loss 40 W; output fraction 50%; input energy 800 Wh = 0.8 kWh. Heat path must reach surroundings and feedback must be a separate signal path. Temperature alone leaves cause unknown; state labels address different scopes. No real test or modification allowed.

### 13.3 Remediation retest B (use if A not independently correct)

A new fictional 8 V load draws 2.5 A for 3 h. A separate 400 W rated supply delivers 150 W at 75% efficiency over 4 h. Calculate corresponding DC energy and supply input, loss, output fraction and input energy. A processor executing an unchanged 6 × 10^9-cycle task moves from 3 GHz to 2 GHz; compare times. One report explicitly indicates a thermal limit, another omits all reasons. Explain supported conclusions, draw heat flow and classify the four state families without looking at prior diagrams. Identify one safe fallback.

Check after independent attempt: 20 W, 60 Wh = 0.06 kWh = 216,000 J. Input 200 W, loss 50 W, output fraction 37.5%, input energy 800 Wh = 0.8 kWh. Times 2 s and 3 s, ratio 1.5 under equal-cycle assumption. Explicit flag supports thermal limitation within reported semantics; omitted reason is UNKNOWN. Explain no repair or real experiment. If still not independent, change values and scenario with a reviewer, redo the reasoning, and record the correction before advancing.

### 13.4 Summary and handoff

- Power is energy per time; energy is integrated over the time interval. The simple DC load calculation assumes given voltage and current.
- PSU input, output, conversion loss, efficiency and rated output are different quantities and boundaries.
- Cooling transports heat; sensors report thermal information and policy can limit activity/performance. A temperature or frequency alone is insufficient to establish throttling.
- The system, processor, device and active performance state families describe different scopes. Availability of a mode does not establish its current state or physical safety.
- For meaningful comparisons, match measurement boundaries, workload, useful work, units and time. Keep SYN/CALC distinct from OBS and UNKNOWN.

Update the notebook with your own explanation, diagrams, calculations, first attempt, correction and pending or demonstrated scores. Revisit unresolved foundations rather than advancing automatically. Lesson-level mastery does not complete module 07: the guided and independent laboratories, assessed project, practice bank and final fresh mastery check remain required. Follow [module navigation](README.md) and begin [Labs/README.md](Labs/README.md) only when instructed and after the relevant theory competencies are ready. No actual hardware work is needed to satisfy the learning requirements.
