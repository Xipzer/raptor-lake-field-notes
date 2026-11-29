# Raptor Lake field notes

Field notes from tuning two i9-14900KS machines on the same small-form-factor Z790 board.
Written like a small encyclopedia: what we tried, what broke, what the numbers were, and what we learned.

The spirit is FAFO: fuck around and find out. Test your own system. Do not copy our numbers.
Every chip, board, kit and loop is different, and the only proof that counts is a test on your own hardware.

## The two machines

| | Projector | Printer |
|---|---|---|
| CPU | i9-14900KS, SP 101 (P-core 101, E-core 86) | i9-14900KS, SP 110 |
| Board | ASRock Z790I Lightning WiFi, BIOS 10.01, microcode 0x12F | same model, same microcode |
| Cooling | SuperCool direct-die hybrid frame, liquid metal, custom loop shared with the GPU | SuperCool direct-die frame, liquid metal, custom loop |
| RAM | Kingston FURY Renegade 2x24 GB DDR5-8400 CL40 (SK hynix 24 Gb M-die, CUDIMM) | 2x48 GB DDR5-6600 |
| GPU | RTX 5090 in the same loop | RTX 4070 SUPER |
| Role | everyday desktop, games, local AI | 24/7 home server |

Almost all measurements here are from Projector. Printer is the comparison point. See [hardware.md](hardware.md).

## How to read this

| File | What it covers |
|---|---|
| [quirks.md](quirks.md) | **Start here.** Every quirk in one index: symptom, remedy, public reports, link to the details |
| [validation.md](validation.md) | How to know a setting is stable: run lengths, run counts, controls, y-cruncher and TestMem5 pitfalls, WHEA accounting, crash dumps, 0x9F |
| [scewin.md](scewin.md) | Writing BIOS settings from Windows with SCEWIN: every quirk, the token map, the startup failsafe and its limits |
| [windows.md](windows.md) | Storage clean-up lessons, driver clean-up, the iGPU findings, WSL |
| [hardware.md](hardware.md) | The platform, cooling, loop order, sensors, BIOS baseline, verified voltages |
| [cpu/method.md](cpu/method.md) | How CPU stability was tested and why |
| [cpu/results.md](cpu/results.md) | Every CPU run, per-core failure maps, voltage floors, E-core and ring tests |
| [cpu/thermals.md](cpu/thermals.md) | Core-to-water figures, GPU heat, loop plateau |
| [cpu/quirks.md](cpu/quirks.md) | Board and tooling surprises on the CPU side, load-line research |
| [ram/research.md](ram/research.md) | DDR5 tuning research, with sources |
| [ram/method.md](ram/method.md) | The unattended RAM sweep, plan v2, and what unattended operation cannot do |
| [ram/results.md](ram/results.md) | Every RAM step and its outcome, and the kept set |
| [ram/predictions.md](ram/predictions.md) | What the research predicted for each risky step, and what happened |
| [ram/quirks.md](ram/quirks.md) | DDR5 and BIOS surprises on the RAM side |
| [fafo-log.md](fafo-log.md) | Chronological log, including our own mistakes and corrections |
| [tools.md](tools.md) | The tools we built and how to reproduce the method |

Labels used throughout:

- **Measured**: read from a log on the machine.
- **Source**: a public source says so (link given).
- **Estimate**: our own arithmetic or reasoning.

## The FAFO principle, with safety rails

Fuck around: change one thing, test it hard, write down what happened.
Find out: believe the test, not the forum post, and not the first pass.

Rails we kept, and you should too:

1. **One change at a time.** Two changes and a pass tells you nothing about either.
2. **Know your way back before you start.** Save the working BIOS profile to a slot. Know where your Clear CMOS jumper is. Have a failsafe that restores the last good settings without you, and know what it cannot do: a no-POST or a hard freeze needs hands.
3. **Set hard stop limits before the run, not during it.** Ours: Vcore never above 1.360 V, coolant 45 C, and a stop on any error.
4. **A single pass is not stability.** Run it twice. Run it long. Run it hot. Run a control with nothing changed.
5. **Heat is part of the test.** A setting that passes on cold water can fail an hour later on warm water. A RAM setting that passes at 52 C can fail at 60 C. Test at the temperature real use reaches, and keep the CPU cool while you test the RAM. On a shared loop, load the GPU at the settings you use every day: a GPU memory overclock made our system RAM fail.
6. **Check your files after crashes.** `chkdsk /scan` and `sfc /scannow` after any session with a crash. Unstable RAM can corrupt data silently.
7. **Distrust your own tooling.** Many of our "failures" were bugs in our scripts, and some of our "facts" were wrong. See [fafo-log.md](fafo-log.md).
8. **Voltage is a one-way street.** Raptor Lake degrades with voltage and heat (Intel's own statement). Lower clocks are free to undo. Lost silicon is not.
9. **A prediction is a guide, not a verdict.** Research told us five steps would fail. All five passed the short runs. Four still hold; the fifth (tREFI 65535) failed only in long runs with the hotter stick near 60 C. Nothing warned us about the one step that stopped the PC from showing a picture. See [ram/predictions.md](ram/predictions.md).
10. **Short runs to search, long runs at checkpoints.** We once stacked about 25 changes on 16-minute tests. The first long run then implicated all of them at once.

Nothing here is a recommendation to run any setting. Direct-die cooling, liquid metal, fixed voltages and memory overclocks all carry real risk of damage and data loss. You own the outcome.

## Status: 29 November 2026

**The tuning is finished.** The RAM was retuned on a DIMM water block (fitted 22 November) and validated on 28 November with the GPU loaded; a lower-frequency summer set followed on 29 November. The CPU set is unchanged since 15 November.

### Final set

| Part | Setting |
|---|---|
| P-cores | 57x all cores |
| E-cores | 46x |
| Ring | 50x |
| Vcore | fixed 1.320 V, LLC Level 1 |
| RAM, daily | DDR5-8400 Gear 2, the timings in the table below |
| RAM, summer | the same timings and voltages at DDR5-8000 |
| Other | AC/DC load line 0.50 / 0.50, SA 1.25 V, core C-states on, package C-state off, Tj Max 115, iGPU disabled (all monitors on the graphics card) |

### RAM: daily set (validated 28 November)

2x24 GB SK hynix 24 Gb M-die on an IceMan direct-touch DIMM water block, in the same loop as the CPU and the RTX 5090.

| Setting | XMP | 15 Nov (DIMM fan) | Daily | What failed one step tighter |
|---|---|---|---|---|
| tCL | 40 | 38 | **36** | 34: Windows froze (1.55 V) or froze at boot (1.60 V) |
| tRCD | 52 | 49 | **49** | 48: TestMem5 error within 4 s, at 1.55 and 1.60 V |
| tRP | 52 | 46 | **43** | 42: TestMem5 error warm; it passes 25-minute steps on cold sticks, not an hour |
| tRAS | 132 | 64 | **59** | Binding floor: tRCD + tRTP = 49 + 10 |
| tCWL | 40 | 34 | **30** | 28: TestMem5 error |
| tRCDW | 52 | 32 | **30** | 28 (paired with tRTP 11, which passed alone): TestMem5 error |
| tRTP | 23 | 12 (entered 13) | **10 (entered 11)** | 9: TestMem5 error warm; 8: froze Windows. The board runs the entered value minus 1 |
| tWR | 48 | 12 | **10** | 8: TestMem5 error |
| tRRD_L | 12 | 11 | **11** | 10: TestMem5 error within seconds |
| tRRD_S / tFAW | 8 / 32 | 8 / 32 | **8 / 32** | 6 / 24 and 4 / 16 passed alone; no measurable gain, so not kept |
| tRFC / tRFC2 | 922 | 660 | **660** | 650: TestMem5 error at 0:39 |
| tRFCpb | 796 | 420 | **420** | 410: HYPERVISOR_ERROR bugcheck at boot |
| tREFI | 32767 | 32767 | **32767** | 65535 passed warm on 26 Nov and lost it after the PC was moved; 131071 failed warm |
| tRDRD_sg | 16 (trained) | 15 | **15** | 14: no POST (six times) |
| tWRWR_sg | 16 (trained) | 15 | **12** | 10: no boot |
| tWRRD_sg / tWRRD_dg | 94 / 62 | 64 / 46 | **63 / 44** | 62: TestMem5 error warm / 42: no boot |
| tRDWR_sg / tRDWR_dg | 22 / 22 | 19 / 19 | **19 / 19** | 18: no train |
| tRDRD_dg / tWRWR_dg | Auto | Auto | **Auto** | 8 and 9: TestMem5 errors |
| DIMM VDD / VDDQ | 1.45 / 1.45 V | 1.50 / 1.48 V | **1.55 / 1.50 V** | 1.50 / 1.45 V failed in 42 s. 1.60 V bought nothing measurable |
| TX (ASRock VDD_IMC) | 1.45 V | 1.35 V | **1.35 V** | 1.30 V passed, given back for margin |
| VDD2 (ASRock VDD_CPU) | 1.45 V | 1.45 V (Auto) | **1.45 V, pinned** | |
| VCCSA | 1.25 V | 1.25 V | **1.25 V** | 1.20 and 1.30 V both failed |

Validation (Measured, normal fans, the GPU heating the loop at the GPU settings used every day): the at-rest test (24 GiB held and checked every 2 minutes) and TestMem5 together for 60 minutes, y-cruncher 60 minutes, then the at-rest test and TestMem5 again for 30 minutes. All clean, hotter stick up to 40.75 C (45.2 C in the y-cruncher phase), water up to 36.5 C.
Measured: **71.75 ns** latency (our meter, median of 10), **123.8 GB/s** read, **y-cruncher 2.5b 116.7 s** (median of 3).

### RAM: summer set (validated 29 November)

The same timings and voltages at DDR5-8000. It passed the same checkpoint hot: case fans at 20%, water up to 43.2 C, hotter stick up to **47.25 C**.
Measured: 72.90 ns, 121.2 GB/s, y-cruncher 2.5b 116.5 s. Dropping to 8000 costs about 1.2 ns and 2% of bandwidth, and nothing in y-cruncher.
At 8400 every hot run failed once the sticks passed about 43 to 44 C, even at XMP (with a caveat: see [ram/results.md](ram/results.md#the-hot-limit-of-8400)).

### What the last week taught us

- **The provisional set of 22 November collapsed.** Values kept on 7-minute y-cruncher runs failed together, froze Windows three times and left file-system damage that needed an offline repair.
- **25-minute step passes overstate margin.** Four "winter" values (tRP 42, tRTP 8 / tRAS 57, tWRRD_sg 60, tRRD_S 4 / tFAW 16) each passed 25 minutes. Their combinations failed one-hour checkpoints with the sticks at only 32 to 36 C. Validate the combination for an hour.
- **The GPU's memory overclock made the system RAM fail.** With a +3000 MHz graphics memory offset on the RTX 5090, TestMem5 failed under GPU load three times out of three (at 6:26, 24:40 and 17:03), while stock and +2000 passed the full 2.5-hour checkpoint at the same temperatures. Mechanism unproven (power or electrical noise suspected). Validate the RAM with the GPU loaded at the GPU settings you will actually use.
- **Moving the PC cost margin.** After a house move the 26 November set (tREFI 65535) failed within minutes under GPU load; XMP passed. tREFI 32767 gave the margin back.
- **Voltage does not buy heat tolerance here.** With hot sticks, VDD 1.60 V failed sooner, TX 1.40 V and VDDQ 1.55 V changed nothing, SA 1.30 V failed even cold. Lowering to VDD 1.50 / VDDQ 1.45 V failed within a minute, cold.
- **SMBus polling coincided with memory errors.** A set that failed in minutes passed an hour twice once our tray app stopped reading DIMM temperatures over the SMBus. No other tool polls the DIMMs now (our own read-only logger ran through every pass too); BIOS "SPD Write Disable" is the research recommendation.
- **An unattributed freeze gets one retest.** A freeze with no memory error is not a verdict. The summer set froze Windows once in y-cruncher and passed the retest.

Details: [ram/results.md](ram/results.md#23-to-29-november-long-checkpoints-and-what-they-overturned). The earlier lesson still stands: **the faults that are left are heat-bound**, and the hotter stick sets the limit. The new one: the GPU load is part of the RAM test too.

### CPU: final set (validated 15 November)

Every CPU step after the repaste ran the memory runs and then Cinebench 2026 with the GPU heating the loop: 10 minutes to search, 30 minutes for the voltage steps.

- **57x all-core at 1.320 V** passed 30 minutes of Cinebench with GPU heat twice (10,151.53 and 10,179.94; hottest core P3 94 to 96 C, about 401 W, water up to 40.1 C, WHEA 0).
  1.310 V finished but logged 2 corrected errors on P2. So the margin is 10 mV above a failure in the hardest test we run. 1.330 V also passed 30 minutes, if you want margin.
- **Before the repaste**, 1.330 V failed at 15 minutes and 1.320 V at 26 minutes, with cores near 100 C or above. After it the same voltages pass with cores about 10 C cooler.
  Cooler silicon lowered the voltage floor by about 20 mV (the owner's guess before the runs; the runs confirmed it).
- **58x all-core is a silicon limit**: it failed at 1.340, 1.350 and 1.360 V (the owner's ceiling). More voltage only delayed the crash (2:11, 4:00, 6:48).
- **Per-core 58x mixes failed** in 30-minute runs at ring 50 / 1.340 V, although one of them had passed 10 minutes. **Ring 51** needs 1.360 V; it passed 30 minutes there but was not kept (no measurable latency gain, about 0.9% in Cinebench, at the voltage ceiling).
- **Repaste, 14 November:** the liquid metal on the die, only 3 to 4 days old, had turned to a matt crust over the P-core area. A fresh syringe fixed it.
  Same 30-minute test at 57x / 1.340 V: 421 W, hottest core 106 C before; 411 W, 96 C after. See [cpu/thermals.md](cpu/thermals.md) and [cpu/results.md](cpu/results.md).

### Before and after (Measured, 15 November)

Same suite on each profile: our latency meter three times (best kept), y-cruncher bench 2.5b, one run each of Cinebench 2026 multi and single. Water about 28 C at the start of each.

| | Original profile | Final set |
|---|---|---|
| Settings | 59x all P-cores, 1.360 V, E-cores 45x, ring 50x, XMP with Auto timings | 57x, 1.320 V, E-cores 46x, ring 50x, tuned RAM |
| Memory latency, our meter | 74.1 ns | 71.2 ns |
| Read bandwidth, same tool | 126.4 GB/s | 128.1 GB/s |
| y-cruncher 2.5b | 117.75 s | 114.72 s |
| Cinebench 2026 multi | did not finish (stalled twice: 30 minutes, then 6 minutes, no result) | 10,215.28 |
| Cinebench 2026 single | 553.7 | 540.04 |
| Corrected CPU errors | two (P3 and P4) within seconds of booting into it | none on the final set |

How to read it:

- Memory-heavy work got faster, despite lower core clocks.
- Single-core is 2.5% slower: 57x against 59x.
- The original profile was not stable. It logged two corrected errors right after boot and could not finish an all-core Cinebench run.

The latency meter is ours. It is not AIDA64 and the numbers do not compare with AIDA64 numbers.
The 28 November RAM figures above were taken with virtualization-based security running (found on 22 November) and do not compare with this table; see [ram/results.md](ram/results.md#what-the-retune-bought) for a same-state comparison.

### Printer

- Memory, same tool: 103 to 106 ns idle, about 111 ns under light load, about 92 GB/s (DDR5-6600), against about 71 ns on Projector.
- Repaste on 14 to 15 November: hottest core from 14.0 to 12.7 C per 100 W above water, and a P7 hot spot gone.
- Printer tuning is next.

### Still to come

1. Printer: the same RAM and CPU method.
2. Projector, optional: 8400 hot again now that tREFI is 32767 and the graphics memory offset is +2000, to see how much of the 43 to 44 C limit was the GPU offset.
3. BIOS "SPD Write Disable", recommended by the research and not yet set.

## Top quirks at a glance

The full list, with public sources, is in [quirks.md](quirks.md). The ones that cost us the most time:

| Quirk | Remedy |
|---|---|
| tREFI above 32767 passed every short test and failed TestMem5 with the hotter stick near 60 C (and, on the water block, near 41 C) | Test RAM hot, with TestMem5 as well as y-cruncher. Looser tRFC does not fix it |
| A +3000 MHz graphics memory offset made the system RAM fail TestMem5 under GPU load, 3 of 3 times | Validate the RAM with the GPU loaded at your daily GPU settings |
| Four values that each passed 25 minutes failed together within an hour | Validate every combination for an hour before keeping it |
| A tool polling the DIMMs over the SMBus coincided with memory errors | One read-only logger at most on the DIMM SMBus; consider BIOS "SPD Write Disable" |
| A force-stopped TestMem5 logs "An error 10 occurred in the program", which looks like a memory failure | Read the TestMem5 log before you stop it; an error at the scripted stop time is not a result |
| A 10-minute Vcore floor was 30 mV too low | Search with 10 minutes, confirm with 30 minutes, twice |
| A marginal tCL 38 made three innocent steps fail | Run the unchanged base (a control) whenever failures cluster |
| SCEWIN silently skipped changes | Prompts embed the live value: build every import from a fresh export, write the full set, read it back |
| ASRock blocks SCEWIN import | Set a BIOS administrator password and import with `/cpwd` |
| A startup failsafe did nothing on fallback timings | Take a fresh export at restore time; and know it cannot fix a no-POST or a freeze |
| "Slow memory training" boots of 5 to 6 minutes | They were 0x9F shutdown hangs in the GPU driver. Keep small crash dumps on and read the stop code |
| A blue screen froze for an hour on unstable RAM | Crash dumps off only while an unattended sweep runs |
| "0 WHEA" said from short windows | Count over the whole period and map each record to a core and a test window |
| HWiNFO hung at GPU detection | An old board-specific iGPU driver, reinstalled by Windows Update. Remove it and block driver delivery |
| A monitor on the iGPU cost about 5.5% GPU performance | All monitors on the graphics card. The idle iGPU drew 0.008 W, so disabling it frees no CPU power |
| A Temp clean-up hit the live WSL swap file | WSL keeps `swap.vhdx` in `%LOCALAPPDATA%\Temp`. Exclude it |

## Suite

| Repo | What it is |
|---|---|
| [overclock-autopilot](https://github.com/Xipzer/overclock-autopilot) | Generic core: test engine, safety rails, run ledger |
| [raptor-lake-overclock-autopilot](https://github.com/Xipzer/raptor-lake-overclock-autopilot) | Intel 13th and 14th gen CPU and DDR5 edition, built from these notes |
| [blackwell-overclock-autopilot](https://github.com/Xipzer/blackwell-overclock-autopilot) | NVIDIA RTX 50 edition: per-voltage GPU clock search |
| [blackwell-field-notes](https://github.com/Xipzer/blackwell-field-notes) | The GPU side of the same machine: RTX 5090 data and lessons |
| [blackout-tray](https://github.com/Xipzer/blackout-tray) | Tray app for fans, RGB and screens |

## Licence

The text in this repository is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [LICENSE.md](LICENSE.md).
Linked sources belong to their authors.
