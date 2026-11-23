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
5. **Heat is part of the test.** A setting that passes on cold water can fail an hour later on warm water. A RAM setting that passes at 52 C can fail at 60 C. Test at the temperature real use reaches, and keep the CPU cool while you test the RAM.
6. **Check your files after crashes.** `chkdsk /scan` and `sfc /scannow` after any session with a crash. Unstable RAM can corrupt data silently.
7. **Distrust your own tooling.** Many of our "failures" were bugs in our scripts, and some of our "facts" were wrong. See [fafo-log.md](fafo-log.md).
8. **Voltage is a one-way street.** Raptor Lake degrades with voltage and heat (Intel's own statement). Lower clocks are free to undo. Lost silicon is not.
9. **A prediction is a guide, not a verdict.** Research told us five steps would fail. All five passed the short runs. Four still hold; the fifth (tREFI 65535) failed only in long runs with the hotter stick near 60 C. Nothing warned us about the one step that stopped the PC from showing a picture. See [ram/predictions.md](ram/predictions.md).
10. **Short runs to search, long runs at checkpoints.** We once stacked about 25 changes on 16-minute tests. The first long run then implicated all of them at once.

Nothing here is a recommendation to run any setting. Direct-die cooling, liquid metal, fixed voltages and memory overclocks all carry real risk of damage and data loss. You own the outcome.

## Status: 23 November 2026

**The RAM is being retuned on a DIMM water block (fitted 22 November). The new set is provisional**: every step below passed its own search test, but the long checkpoint (at-rest test, y-cruncher and TestMem5, an hour each) and a hold with warm water are still owed.
Until they pass, the validated RAM set is the 15 November one in the next table. The CPU set is unchanged since 15 November.

### RAM on the DIMM water block (provisional, 22 to 23 November)

An IceMan direct-touch DIMM water block replaced the fan under the sticks. Measured: sticks 26 C at idle (water 25.5 C), 33 to 36 C under TestMem5 and y-cruncher, about 4 C over the water (highest 4.3 C).
Before: 62 C on the hotter stick in TestMem5 with the fan, 70.5 / 73.25 C after 15 minutes of TestMem5 with the fan unplugged.
Then the retune, one step at a time, at DIMM VDD 1.55 V / VDDQ 1.50 V (the owner raised his daily cap from 1.50 to 1.55 V after a voltage research pass; see [ram/research.md](ram/research.md#11-daily-dimm-voltage-third-round-22-to-23-november)).

| Setting | Validated 15 Nov | On the block, provisional | What failed |
|---|---|---|---|
| tCL | 38 | **36** | 36 had corrupted memory at boot at 1.50 V; at 1.55 V it passed the full test |
| tCWL | 34 | **28** | 26: y-cruncher error at once |
| tRP | 46 | **42** | 41: y-cruncher error at once |
| tRAS | 64 | 44 entered | Not binding: see below |
| tWR | 12 | **10** | 8: failed in a batch, by elimination |
| tRFC / tRFC2 | 660 | **650** | 640: under test |
| tRFCpb | 420 | 420 | 410: HYPERVISOR_ERROR bugcheck at boot |
| tREFI | 32767 | **131071** | 262143: TestMem5 error |
| tWRRD_sg | 64 | **60** | lowest tried (60 with tRFC 640 failed as a pair) |
| tRDWR_dg / _sg | 19 / 19 | 19 / 19 | 18: still does not train |
| DIMM VDD / VDDQ | 1.50 / 1.48 V | **1.55 / 1.50 V** | |

Everything else as in the validated table. tRAS 56, 52, 48 and 44 broke nothing, but on this platform tRAS is not binding below tRCD + tRTP (49 + 12 = 61 here): after a read the controller cannot precharge earlier than that anyway. So the effective value is bounded by tRCD + tRTP, and tRAS 44 is not a working timing to copy.

What tCL 36 bought, measured in repeated samples on the same evening: latency 70.90 to 70.30 ns (median of 10 each, ranges 70.6 to 71.2 and 69.8 to 70.4, so they do not overlap), y-cruncher 2.5b about 1.4% faster (116.8 to 116.9 s against 117.9 to 119.4 s), read bandwidth unchanged.
Windows virtualization-based security (Credential Guard, memory integrity) was running during all these measurements, so absolute CPU-side numbers are lower than on an unencumbered system and do not compare with the 15 November figures. Details: [ram/results.md](ram/results.md#22-to-23-november-on-the-dimm-water-block).

### Validated set, 15 November

The sections below describe the validated set. The RAM set passed a three-hour memory validation on 15 November. The CPU set was found and confirmed the same day, after the liquid-metal repaste.

#### Final set

| Part | Setting |
|---|---|
| P-cores | 57x all cores |
| E-cores | 46x |
| Ring | 50x |
| Vcore | fixed 1.320 V, LLC Level 1 |
| RAM | DDR5-8400, the timings in the table below |
| Other | AC/DC load line 0.50 / 0.50, SA 1.25 V, core C-states on, package C-state off, Tj Max 115, iGPU disabled (all monitors on the graphics card) |

#### RAM: final set (validated)

Validation (Measured, DIMM fan on, no GPU heat): an at-rest test with 30 GiB held and checked every 2 minutes for 45 minutes (0 flips),
60 minutes of y-cruncher (30 sections, WHEA 0), and 60 minutes of TestMem5 0.13.1 with the anta777 config (81% of memory, hotter stick up to 62.0 C).

| Setting | XMP | Final | First value that failed |
|---|---|---|---|
| Speed | DDR5-8400, Gear 2 | same | 8600 not tried (no gain expected) |
| tCL | 40 | 38 | 36: corrupts memory at boot (waits for the DIMM water block) |
| tCWL | 40 | 34 | lowest tried |
| tRCD | 52 | 49 | 48: startup crash loop |
| tRCDW | 52 | 32 | lowest tried |
| tRP | 52 | 46 | lowest tried (the floor of the ladder) |
| tRAS | 132 | 64 | not binding below tRCD + tRTP |
| tRTP | 23 | 12 (entered 13) | 12 is the chip minimum. The BIOS shows the entered value minus 1 |
| tWR | 48 | 12 | lowest tried |
| tRRD_L | 12 | 11 | 10: startup crash loop |
| tRFC / tRFC2 | 922 | 660 | 650: test error when warm |
| tRFCpb | 796 | 420 | 400: blue screen at startup |
| tREFI | 32767 | 32767 | 49151 and 65535: TestMem5 errors at about 60 C on the hotter stick |
| tWRRD_dg / tWRRD_sg | 62 / 94 | 46 / 64 | 44: no train / 62: test error at once |
| tRDWR_dg / tRDWR_sg | 22 / 22 | 19 / 19 | 18: no train (each alone and as a pair) |
| tRDRD_sg | 16 (trained) | 15 | 14: no POST |
| tWRWR_sg | 16 (trained) | 15 | lowest tried |
| Command Rate | 2N | 2N | 1N: no train |
| TX (ASRock VDD_IMC) | 1.45 V | 1.35 V | |
| VDD2 (ASRock VDD_CPU) | 1.45 V | 1.45 V | 1.42 V: test error |
| VCCSA | 1.25 V | 1.25 V | not moved |
| DIMM VDD / VDDQ | 1.45 / 1.45 V | 1.50 / 1.48 V | needed for tCL 38 |

The biggest lesson of the RAM work: **the faults that were left were heat-bound.** tREFI 65535 passed every short run and both long y-cruncher runs,
then failed TestMem5 after 16 to 50 minutes with the hotter stick near 60 C. Looser refresh times (tRFC 688, tRFCpb 460) did not fix it. A shorter refresh interval did.
The two sticks run 6 to 9 C apart. See [ram/results.md](ram/results.md).

#### CPU: final set (validated)

Every CPU step after the repaste ran the memory runs and then Cinebench 2026 with the GPU heating the loop: 10 minutes to search, 30 minutes for the voltage steps.

- **57x all-core at 1.320 V** passed 30 minutes of Cinebench with GPU heat twice (10,151.53 and 10,179.94; hottest core P3 94 to 96 C, about 401 W, water up to 40.1 C, WHEA 0).
  1.310 V finished but logged 2 corrected errors on P2. So the margin is 10 mV above a failure in the hardest test we run. 1.330 V also passed 30 minutes, if you want margin.
- **Before the repaste**, 1.330 V failed at 15 minutes and 1.320 V at 26 minutes, with cores near 100 C or above. After it the same voltages pass with cores about 10 C cooler.
  Cooler silicon lowered the voltage floor by about 20 mV (the owner's guess before the runs; the runs confirmed it).
- **58x all-core is a silicon limit**: it failed at 1.340, 1.350 and 1.360 V (the owner's ceiling). More voltage only delayed the crash (2:11, 4:00, 6:48).
- **Per-core 58x mixes failed** in 30-minute runs at ring 50 / 1.340 V, although one of them had passed 10 minutes. **Ring 51** needs 1.360 V; it passed 30 minutes there but was not kept (no measurable latency gain, about 0.9% in Cinebench, at the voltage ceiling).
- **Repaste, 14 November:** the liquid metal on the die, only 3 to 4 days old, had turned to a matt crust over the P-core area. A fresh syringe fixed it.
  Same 30-minute test at 57x / 1.340 V: 421 W, hottest core 106 C before; 411 W, 96 C after. See [cpu/thermals.md](cpu/thermals.md) and [cpu/results.md](cpu/results.md).

#### Before and after (Measured, 15 November)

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

### Printer

- Memory, same tool: 103 to 106 ns idle, about 111 ns under light load, about 92 GB/s (DDR5-6600), against about 71 ns on Projector.
- Repaste on 14 to 15 November: hottest core from 14.0 to 12.7 C per 100 W above water, and a P7 hot spot gone.
- Printer tuning is next.

### Still to come

1. **Finish the RAM stage on the water block** (fitted 22 November; the re-runs of tREFI and tCL 36 are done, see above): the result of tRFC 640, then the long checkpoint on the final combination (at-rest test, y-cruncher and TestMem5, an hour each) and a hold with warm water (GPU heat on), then the combined CPU and RAM sign-off, moved here by the owner.
   If the checkpoint fails, the fallback is the set from before the quick steps: tCL 36 at 1.55 V and tREFI 131071, everything else as on 15 November.
2. Printer: the same RAM and CPU method.

## Top quirks at a glance

The full list, with public sources, is in [quirks.md](quirks.md). The ones that cost us the most time:

| Quirk | Remedy |
|---|---|
| tREFI above 32767 passed every short test and failed TestMem5 with the hotter stick near 60 C | Test RAM hot, with TestMem5 as well as y-cruncher. Looser tRFC does not fix it |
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
