# RAM results

Projector, Kingston FURY Renegade 2x24 GB DDR5-8400, SK hynix 24 Gb M-die. CPU at 57x / 1.340 V throughout the RAM work (1.320 V since the CPU re-tests on 15 November).
Latency is our own pointer-chase figure (lower is better). It is not AIDA64 and does not compare with AIDA64 numbers.
DIMM temperatures are peaks during the test, cooler stick / hotter stick.

**Status: 29 November 2026. The retune on the DIMM water block is finished.** The daily set is in [Daily set](#daily-set-validated-28-november), the hot-weather set in [Summer set](#summer-set-ddr5-8000-validated-29-november).
How we got there, including a provisional set that collapsed, is in [22 to 23 November](#22-to-23-november-on-the-dimm-water-block) and [23 to 29 November](#23-to-29-november-long-checkpoints-and-what-they-overturned).
The 15 November set further down was the fan-cooled result; it is history now.

Test per step in the sweep: y-cruncher FFTv4 + N63 + VT3, 7 minutes, 30 GB, plus WHEA check. Since 14 November the long checks add TestMem5 and an at-rest test. Since 24 November every step runs the at-rest test and TestMem5 together for 25 minutes. See [method.md](method.md).

## Daily set (validated 28 November)

DDR5-8400, Gear 2, on the DIMM water block. CPU unchanged: 57x all P-cores, E-cores 46x, ring 50x, fixed Vcore 1.320 V.

| Setting | XMP | Daily | Note |
|---|---|---|---|
| tCL / tRCD / tRP / tRAS | 40 / 52 / 52 / 132 | **36 / 49 / 43 / 59** | tRAS 59 = tRCD + tRTP, its binding floor |
| tCWL / tRCDW | 40 / 52 | **30 / 30** | |
| tRTP | 23 | **10** (entered 11) | The BIOS runs the entered value minus 1 |
| tWR | 48 | **10** | |
| tRRD_L / tRRD_S / tFAW | 12 / 8 / 32 | **11 / 8 / 32** | |
| tRFC / tRFC2 / tRFCpb | 922 / 922 / 796 | **660 / 660 / 420** | |
| tREFI | 32767 | **32767** | See [after the move](#27-to-28-november-after-the-move) |
| tRDRD_sg / tWRWR_sg | 16 / 16 (trained) | **15 / 12** | |
| tWRRD_sg / tWRRD_dg | 94 / 62 | **63 / 44** | |
| tRDWR_sg / tRDWR_dg | 22 / 22 | **19 / 19** | |
| tRDRD_dg / tWRWR_dg | Auto | Auto | 8 and 9 failed |
| DIMM VDD / VDDQ | 1.45 / 1.45 V | **1.55 / 1.50 V** | |
| TX (VDD_IMC) / VDD2 (VDD_CPU) / VCCSA | 1.45 / 1.45 / 1.25 V | **1.35 / 1.45 / 1.25 V** | VDD2 pinned, not Auto |

Validation (Measured, 28 November, normal fan curve, the GPU heating the loop at the GPU settings used every day):

| Phase | Result | Hotter stick peak | Water peak |
|---|---|---|---|
| At-rest test 24 GiB and TestMem5 together, 60 minutes | 30 checks, 0 flips; TestMem5 clean | 40.75 C | 36.5 C |
| y-cruncher VT3 / FFTv4 / N63, 60 minutes | 30 sections passed, WHEA 0 | 45.2 C | 36.4 C at start |
| At-rest test and TestMem5 again, 30 minutes | 15 checks, 0 flips; TestMem5 clean | 40.5 C | 36.4 C |

The same set had passed the same checkpoint that morning with the graphics memory at stock. With a +3000 MHz graphics memory offset it failed twice (see [the GPU finding](#the-gpu-memory-offset-made-the-system-ram-fail)).

Measured after it, median of 10 latency samples and 3 y-cruncher runs: **71.75 ns** (70.8 to 73.0), **123.8 GB/s** read (119.9 to 126.4), **y-cruncher 2.5b 116.6, 116.7, 116.7 s**, sticks 30.0 / 30.5 C.

## Summer set (DDR5-8000, validated 29 November)

The daily timings and voltages unchanged, at DDR5-8000. The same clock counts are longer in nanoseconds, so this is the daily set loosened by about 5%.

| Phase | Result | Hotter stick peak | Water peak |
|---|---|---|---|
| At-rest test and TestMem5 together, 60 minutes, fans at 20%, GPU heat on | 30 checks, 0 flips; TestMem5 clean | **47.25 C** | **43.2 C** |
| y-cruncher, 60 minutes | 30 sections passed, WHEA 0 (a retest, see below) | 45.2 C | |
| At-rest test and TestMem5, 30 minutes, hot again | 15 checks, 0 flips; TestMem5 clean | 46.5 C | 42.3 C |

Windows froze 4 minutes into the first y-cruncher run, with no memory error and no WHEA record. The GPU heat had already stopped, but the GPU had logged a driver reset earlier in the run, so the freeze is unattributed. Our rule: an unattributed freeze gets one retest. The retest passed.

Measured: **72.90 ns** (72.6 to 73.4), **121.2 GB/s**, **y-cruncher 2.5b 116.4, 116.5, 116.6 s**.
So 8000 costs about 1.2 ns and 2% of read bandwidth, and nothing in y-cruncher. At 8400 the same hot test failed every time once the sticks passed about 43 to 44 C, XMP included (see [hot limit](#the-hot-limit-of-8400)).

## What the retune bought

Same suite, same system state (virtualization-based security on, see [below](#system-state-during-these-measurements)). Medians; latency is our own meter.

| Set | Latency | Read | y-cruncher 2.5b |
|---|---|---|---|
| 15 Nov set with tCL 38, tREFI 131071, measured 22 Nov | 70.90 ns | 129.2 GB/s | 117.9 to 119.4 s |
| 1.55 V set with tREFI 65535, 26 Nov (before the move) | 71.15 ns | 127.5 GB/s | 116.5 to 116.6 s |
| 1.60 V set with tREFI 65535, 26 Nov | 70.35 ns | 126.9 GB/s | 116.5 to 116.7 s |
| **Daily set, tREFI 32767, 28 Nov** | **71.75 ns** | **123.8 GB/s** | **116.6 to 116.7 s** |
| Summer set, DDR5-8000, 29 Nov | 72.90 ns | 121.2 GB/s | 116.4 to 116.6 s |

The tighter timings buy about 1.5% in y-cruncher over tCL 38. Latency and bandwidth do not improve on the older set measured with a longer refresh interval; the bandwidth ranges are wide (one summer sample read 93.7 GB/s), so read those two columns as "about the same". 1.60 V bought nothing measurable over 1.55 V.

## Starting point (XMP Profile 1)

DDR5-8400 (8380 effective), Gear 2, CL40-52-52-132, tRFC/tRFC2 922, tRFCpb 796, tWR 48, tRTP 23, tRRD_L 12, tRRD_S 8, tFAW 32, tCWL 40,
tWRRD_dg/sg 62/94 (so tWTR_S/L 16/48), tRDWR_dg/sg 22/22, tRDRD_sg/dg 16/8, tWRWR_sg/dg 16/8, tREFI 32767.
DIMM VDD/VDDQ 1.45 V, VDD2 (VDD_CPU) 1.45 V, TX (VDD_IMC) 1.45 V, VCCSA 1.25 V.

## The 15 November set (fan-cooled, superseded)

Validated 15 November 04:06 to 06:55 (Measured, DIMM fan on, no GPU heat, CPU load kept cool):

| Check | Result |
|---|---|
| At-rest test: 30 GiB filled, locked in memory, checked every 2 minutes for 45 minutes, y-cruncher in 8 GB beside it | 23 checks, 0 flips. DIMMs up to 48.0 / 53.0 C |
| y-cruncher VT3 / FFTv4 / N63, 60 minutes | 30 sections passed, WHEA 0. DIMMs up to 49.0 / 54.8 C |
| TestMem5 0.13.1, anta777 config, 60 minutes | "Testing completed", 81% of memory. DIMMs up to 54.2 / **62.0 C** |

| Setting | XMP | Final | Survived / failed | Note |
|---|---|---|---|---|
| tCL | 40 | **38** | 38 / 36 | 36 trains at 1.50 V but corrupts memory at boot. 38 needs DIMM 1.50 / 1.48 V. Waits for the water block |
| tCWL | 40 | **34** | 34 / not tried lower | Tried alone at tCL 38 on 15 Nov |
| tRCD | 52 | **49** | 49 / 48 | 48 (with tRP 48) crash-looped at startup twice |
| tRCDW | 52 | **32** | 32 / not tried lower | 44, 40, 36, 32 all passed |
| tRP | 52 | **46** | 46 / not tried lower | 46 was the floor of the ladder. 45 not tried |
| tRAS | 132 | **64** | | Below tRCD + tRTP it stops being the binding limit. No gain lower |
| tRTP | 23 | **12** (entered 13) | | 12 is the DRAM minimum. The BIOS shows entered minus 1 |
| tWR | 48 | **12** | 12 / not tried lower | |
| tRRD_L | 12 | **11** | 11 / 10 | 10 crash-looped at startup twice |
| tRFC / tRFC2 | 922 | **660** | 660 / 650 | 650 failed run 2 when warm. 630 did not train |
| tRFCpb | 796 | **420** | 420 / 400 | 400: blue screen (MEMORY_MANAGEMENT) at startup, then no train |
| tREFI | 32767 | **32767** | 32767 / 49151 | 65535 and 49151 fail TestMem5 with the hotter stick near 60 C. See below |
| tWRRD_dg | 62 | **46** | 46 / 44 | 44: no train |
| tWRRD_sg | 94 | **64** | 64 / 62 | 62: y-cruncher failed at once, with cool sticks |
| tWTR_S / tWTR_L | 16 / 48 | 6 / 24 (follows) | | Estimate from tWRRD - tCWL - 6. Not set directly |
| tRDWR_dg / tRDWR_sg | 22 / 22 | **19 / 19** | 19 / 18 | 18: no train, as a pair and each alone |
| tRDRD_sg | 16 (trained) | **15** | 15 / 14 | 14: no POST |
| tWRWR_sg | 16 (trained) | **15** | 15 / not tried lower | |
| Command Rate | 2N | 2N | 2N / 1N | 1N: no train |
| TX (VDD_IMC) | 1.45 V | **1.35 V** | | 1.30 V passed short runs. 1.35 V kept for training margin |
| VDD2 (VDD_CPU) | 1.45 V | 1.45 V | 1.45 / 1.42 V | 1.42 V: test error in 3 minutes |
| VCCSA | 1.25 V | 1.25 V | | Not moved. No speed in it at 8400 |
| DIMM VDD / VDDQ | 1.45 / 1.45 V | **1.50 / 1.48 V** | | Only for tCL 38. Delivery verified: 1.500 / 1.485 V |
| CPU E-cores | 45x | **46x** | 46 / 47 | 47: hard freeze. See [../cpu/results.md](../cpu/results.md) |
| CPU ring | 50x | 50x | 50 / 51 | 51 fails Cinebench with GPU heat at 1.340, 1.350 and 1.360 V |

Ruled out on purpose: 8600 (timings are fixed in nanoseconds, so tCL would likely round up to 40 and latency would not improve),
lower frequency with tighter timings (same nanoseconds, less bandwidth). MRC Fast Boot stays off: full training at every start.

## The heat-bound fault (tREFI)

This was the main finding of 14 November. The facts, in order (all Measured):

| tREFI | tRFC / tRFCpb | Test | Hotter stick | Result |
|---|---|---|---|---|
| 65535 | 660 / 420 | at-rest 45 min, y-cruncher 60 min | up to 52 C | PASS, both |
| 65535 | 660 / 420 | TestMem5, DIMM fan unplugged | 60.2 C | "Error in test 0" at 50 min |
| 65535 | 688 / 460 | TestMem5 | 58.8 C | "An error 510173 occurred in the program" at 9 min |
| 65535 | 688 / 460 | TestMem5, fan on, GPU heat on | 61.5 C | "Error in test 0" at 16 min |
| 32767 | 688 / 460 | TestMem5, fan on, no GPU heat | 59.8 C | PASS, 60 min |
| 32767 | 660 / 460 | TestMem5 | 58.0 C | PASS, 60 min |
| 32767 | 660 / 420 | TestMem5 | 61.5 C | PASS, 60 min |
| 49151 | 660 / 420 | TestMem5 | 61.5 C | "An error -5837 occurred in the program" at 14 min |
| 32767 | final set | TestMem5 | 62.0 C | PASS, 60 min |

What it shows:

- **Looser refresh times did not fix it. The refresh interval did.** tRFC 688 / tRFCpb 460 still failed at 65535. tREFI 32767 passed at the same heat, and then tRFC 660 and tRFCpb 420 passed again on top of it.
- **Short runs and y-cruncher missed it.** tREFI 65535 had passed about 60 short y-cruncher runs and both 60-minute runs. TestMem5 at about 60 C on the hotter stick found it in 16 to 50 minutes.
- **The two sticks differ by 6 to 9 C.** The hotter one sets the limit.
- Earlier on 14 November tREFI 98304 and 131071 had looked fine in short runs. 131071 then blue-screened (BAD_POOL_CALLER) in its second run. Both are above 32767 and out.

What it means for daily use (Estimate): gaming barely loads the RAM. Running a large AI model from system RAM is the realistic hot case.
A DIMM water block is coming. After it, tREFI above 32767 and tCL 36 get a re-run.

## What it measures

| | XMP | Stable base of plan v1 | Final set |
|---|---|---|---|
| Latency, ns | 75.2 | 74.1 to 74.5 | about 70.5 to 71 |
| Read bandwidth, GB/s | 127.9 | 125 to 127 | about 124 to 130 |
| Cinebench 2026 multi, 10 min with GPU heat | 9,885 (E 45x) | | 10,059.55 (E 46x, 13 Nov set) |
| Cinebench 2026 multi, 30 min with GPU heat | 9,875 to 9,880 (E 45x) | | 10,028.45 (E 46x, 14 Nov set) |

Latency is our own pointer-chase figure. It is not AIDA64. Bandwidth moves 2 to 4 GB/s between runs, so read that row as "no worse".
All sweep figures were taken with a local model server holding most of the GPU memory and 5 to 9 GB of system RAM. Step-to-step comparisons stay fair.
Before and after (Measured, 15 November, final CPU set against the original 59x profile with XMP):
latency 71.2 against 74.1 ns, read 128.1 against 126.4 GB/s, y-cruncher bench 2.5b 114.72 against 117.75 s. See the [README](../README.md).

Where the latency came from, roughly (run pairs before and after each change):

| Change | Latency moved by about |
|---|---|
| tRFC 922 to 680, tWR 48 to 24, tRCD/tRP 52 to 50, tRAS 132 to 96 | 1 ns |
| TX down, tWRRD, tRDWR | nothing we could see |
| tRFCpb 796 to 560 | 1.5 ns |
| tRFCpb 560 to 420, tRAS 96 to 76, tCWL 40 to 38 | 0.5 ns |
| tREFI 32767 to 65535 | 0.5 ns |
| tCL 40 to 38 with tCWL 36 | 0.5 ns |
| tRFC 680 to 660, tRCD/tRP 49, tRRD_L 11, tWR 20 | nothing we could see |
| Everything after 13 Nov evening (tRTP, tWR 12, tRP 46, tRCDW, tCWL 34, tRDRD_sg / tWRWR_sg 15), and tREFI back to 32767 | nothing we could see |

Run-to-run spread is about 0.5 to 1 ns, so read this table as a sketch.
Giving tREFI back from 65535 to 32767 cost no latency we could measure. The cost is in refresh time (about 2.0% against 1.0%, Estimate), not in the pointer chase.
The tRFCpb step is the surprise: research doubted the board even uses that timing. The drop from about 74.5 to about 72.6 ns suggests it does.
One caution: that step came right after the no-POST recovery and a full retrain, so a different training result may be part of the drop.

## Every step, in order

Outcome types are defined in [method.md](method.md): PASS, FAIL (test), CRASH, NO TRAIN, NOT APPLIED, NO POST, FREEZE.

### Plan v1 (12 to 13 November, one run per step, XMP voltages)

| # | Step | Outcome | Latency ns | Bandwidth GB/s | DIMM peak C | Notes |
|---|---|---|---|---|---|---|
| 0 | XMP baseline | PASS | 75.2 | 127.9 | 53 to 57 | First logged as FAIL by a tooling bug |
| 1 | tRFC 820 | PASS | 74.5 | 125.8 | not recorded | DIMM sensors read 0 after a cold boot |
| 2 | tRFC 740 | (write skipped) | | | | SCEWIN ignored the question: script built from a stale export |
| 3 | tRFC 740 | PASS | 74.7 | 128.3 | 62.8 / 64.8 | |
| 4 | tRFC 680 | PASS | 74.7 | 127.9 | 63.5 / 65.5 | |
| 5 | tRFC 630 | NO TRAIN | | | | Boot 282 s, BIOS ended at tRFC 395 |
| 6 | tWR 40 + tRTP 20 | NOT APPLIED | | | | tRTP read back 19. We misread this as "tRTP follows tWR". It does not: see [quirks.md](quirks.md) |
| 7 | tWR 40 | PASS | 75.0 | 126.1 | 61.0 / 62.5 | |
| 8 | tWR 36 | PASS | 74.7 | 126.7 | 63.2 / 65.2 | |
| 9 | tWR 30 | PASS | 74.8 | 125.2 | 63.5 / 65.5 | |
| 10 | tWR 24 | PASS | 75.0 | 125.5 | 63.5 / 65.8 | |
| 11 | tRRD_L 10 | CRASH | | | | Bugcheck 0x80 NMI at boot, frozen for about an hour until a manual reset. Next boot: 0xA at the Welcome screen. The BIOS had reverted the pending value to Auto by itself |
| 12 | tWTR_L 36, tWTR_S 12 | NOT APPLIED | | | | Read back 42 / 18, boot 44 s. tWTR is set through tWRRD |
| 13 | tRCD/tRP 50 | PASS | 74.3 | 125.9 | 60.8 / 62.8 | |
| 14 | tRCD/tRP 48 | CRASH | | | | Repeated crashes during startup, then Windows Recovery. No bugcheck code (dumps off), no WHEA |
| | failsafe test | | | | | Armed with unchanged settings. Fired at boot 2 and restored as designed |
| 15 | tCL 38 | PASS (once) | 73.6 | 126.8 | 45.2 / 50.5 | First step with the DIMM fan, from a cold start. Later shown marginal |
| 16 | tCL 36 | NO TRAIN | | | | Boot 135 s. Fallback tRFC 395, tWR 54, tCL/tRCD/tRP 29. Recovered unattended |
| 17 | tRAS 96 | PASS | 73.4 | 125.0 | 49.5 / 54.2 | |
| 18 | tRAS 76 | PASS | 73.5 | 125.8 | 49.8 / 54.8 | |
| 19 | tRAS 64 | FAIL | 73.4 | 125.8 | 50.8 / 55.5 | 6 of 7 sections. On a marginal base. Passed later (step 72) |
| 20 | tREFI 65535 | FAIL | 71.7 | 124.2 | 49.2 / 53.8 | 3 of 7 sections. On a marginal base. Passed later (step 56) |
| 21 | tRFC 670 | FAIL | 73.2 | 126.4 | 50.5 / 55.2 | 6 of 7 sections. On a marginal base. Passed later (step 59) |
| 22 | Control A: kept settings (tCL 38, tRAS 76), no change | FAIL | 73.4 | 125.3 | 49.2 / 53.2 | The base itself is marginal. Steps 19 to 21 are not proven fails |
| 23 | Control A, run 2 | (did not run) | | | | Script tripped on a locked log file |
| 24 | Control B: tRAS back to 96 | FAIL | 73.2 | 125.5 | 50.0 / 54.5 | FFTv4 checksum mismatch at 6:18, reported on an E-core. An in-cache y-cruncher run passed 8 min, so the error needs memory traffic |
| 25 | Control C: tCL back to 40, tRAS 96 | PASS | 74.1 | 126.8 | 49.8 / 54.8 | |
| 26 | Control C, run 2 | PASS | 74.5 | 125.2 | 50.2 / 55.8 | **Stable base found** |

Stable base after step 26: tRFC/tRFC2 680, tWR 24, tRCD/tRP 50, tCL 40, tRAS 96, everything else XMP.

### Plan v2 (13 November, two runs per step)

Latency and bandwidth are run 1 / run 2. DIMM peak is from run 2, which is the warmer one.

| # | Step | Outcome | Latency ns | Bandwidth GB/s | DIMM peak C | Notes |
|---|---|---|---|---|---|---|
| 27 | TX 1.400 V | PASS | 73.6 / 74.5 | 125.7 / 123.3 | 50.5 / 55.8 | |
| 28 | TX 1.350 V | PASS | 74.4 / 74.3 | 123.0 / 126.5 | 50.8 / 56.0 | |
| 29 | TX 1.300 V | PASS | 73.9 / 74.5 | 125.4 / 125.2 | 50.5 / 56.0 | |
| 30 | VDD2 1.420 V | FAIL | 73.7 | 124.6 | 43.8 / 47.8 | 1 of 7 sections passed, then ConvolutionFailedException, within 3 minutes. VDD2 stays 1.45 V |
| 31 | tWRRD_dg 56 | PASS | 73.9 / 75.3 | 124.5 / 126.0 | 51.5 / 56.8 | |
| 32 | tWRRD_dg 52 | PASS | 73.8 / 74.4 | 125.6 / 125.5 | 51.8 / 57.0 | |
| 33 | tWRRD_dg 48 | PASS | 74.5 / 74.9 | 124.9 / 125.7 | 52.0 / 57.5 | |
| 34 | tWRRD_sg 80 | PASS | 74.0 / 74.4 | 125.0 / 125.5 | 52.0 / 57.2 | |
| 35 | tWRRD_sg 70 | PASS | 73.7 / 74.8 | 126.6 / 125.2 | 51.8 / 57.5 | |
| 36 | tWRRD_sg 64 | NO TRAIN | | | | Boot 153 s. Fallback: tRFC 395, tWR 54, tCL/tRCD/tRP 29, tRAS 57, TX 1.100 V. Recovered unattended. Passed on 13 and 14 Nov, on a different base |
| 37 | tRDWR_dg 20 | PASS | 74.2 / 74.9 | 126.7 / 124.7 | 52.0 / 57.2 | |
| 38 | tRDWR_dg 19 | PASS | 74.1 / 74.6 | 126.1 / 125.7 | 52.0 / 57.2 | |
| 39 | tRDWR_sg 20 | PASS | 73.8 / 74.7 | 124.4 / 126.7 | 52.0 / 57.2 | |
| 40 | tRDWR_sg 19 | PASS | 73.9 / 74.7 | 124.5 / 125.2 | 52.0 / 57.2 | |
| 41 | tRDRD_sg 15 | PASS | 73.8 / 74.5 | 126.7 / 125.5 | 52.0 / 57.2 | Reverted after step 42, then re-tested and kept on 14 Nov |
| 42 | tRDRD_sg 14 | **NO POST** | | | | No picture. Five manual power cycles. Memory came up at DDR5-3600 fail-safe with NVRAM intact. See [method.md](method.md) section 8 |
| | plan change | | | | | tRDRD_sg back to trained 16, tWRWR_sg dropped for then, TX 1.30 to 1.35 V for training margin |
| 43 | tRFCpb 560 | PASS | 72.5 / 72.8 | 125.3 / 124.0 | 51.2 / 56.5 | |
| 44 | tRFCpb 460 | PASS | 76.6 / 72.0 | 124.5 / 127.5 | 51.8 / 57.0 | The 76.6 is an outlier reading |
| 45 | tRAS 84 | PASS | 71.8 / 72.3 | 126.9 / 126.9 | no readings | |
| 46 | tRAS 76 | PASS | 71.8 / 72.4 | 124.6 / 125.8 | 52.0 / 57.2 | |
| 47 | tCWL 38 (at tCL 40) | PASS | 72.1 / 72.2 | 125.7 / 127.8 | 52.2 / 57.5 | |
| 48 | tREFI 40960 | PASS | 71.3 / 71.9 | 123.0 / 125.9 | 52.5 / 57.8 | |
| 49 | tREFI 49152 | PASS | 71.4 / 72.0 | 124.4 / 126.7 | 52.0 / 57.8 | |
| 50 | CPU ring 51x | FAIL | 71.1 / 71.7 | 125.7 / 127.4 | 51.2 / 56.8 | Both memory runs passed. Cinebench with GPU heat crashed at 2:24 |
| 51 | CPU E-cores 46x | PASS | 71.8 / 72.1 | 127.6 / 126.2 | 51.8 / 57.0 | Cinebench 10 min with GPU heat: 10,059.55 |
| | "discovery done" | | | | | Final validation started and was stopped 4 minutes in: the owner asked for an extras pass first |
| 52 | tRFCpb 440 | PASS | 71.6 / 71.9 | 126.2 / 125.7 | 52.0 / 57.5 | |
| 53 | tRFCpb 420 | PASS | 71.2 / 71.5 | 125.0 / 126.8 | 52.0 / 57.2 | |
| 54 | tREFI 57344 | PASS | 71.1 / 71.6 | 128.3 / 126.0 | 52.2 / 57.5 | |
| 55 | tREFI 65535 | PASS | 70.9 / 71.5 | 125.3 / 125.9 | 52.0 / 57.5 | |
| 56 | tCL 38 + tCWL 36, DIMM 1.45 V | FAIL | 70.3 | 126.4 | 50.2 / 54.8 | 6 of 7 sections. Same late error as the controls: tCL 38 at 1.45 V is marginal |
| 57 | tCL 38 + tCWL 36, DIMM VDD/VDDQ 1.50/1.48 V | PASS | 70.3 / 71.1 | 126.7 / 127.8 | 53.0 / 58.8 | |
| 58 | tRFC 670 | PASS | 70.3 / 70.8 | 127.5 / 126.7 | 53.2 / 59.0 | |
| 59 | tRFC 660 | PASS | 70.1 / 70.8 | 124.8 / 126.7 | 52.8 / 58.8 | |
| | E-cores 47x, first try | (nothing written) | | | | Tooling fault: the BIOS read raced its helper |
| 60 | CPU E-cores 47x | **FREEZE** | | | | Hard freeze about 3 minutes into run 1. Power button. First logged as CRASH |
| | ring 51x + Vcore 1.350 V, first try | (not tested) | | | | Logged as CRASH by mistake: the crash check picked up the freeze before it |
| 61 | CPU ring 51x + Vcore 1.350 V | FAIL | 70.3 / 70.6 | 125.6 / 126.2 | 53.0 / 58.8 | Both memory runs passed. Cinebench with GPU heat crashed at 4:13, P7 at 106 C |
| 62 | tRCD/tRP 49 | PASS | 70.6 / 71.0 | 127.6 / 129.2 | 53.8 / 59.2 | The boot before this test took about 7 minutes instead of 2. Most likely a 0x9F shutdown hang, not training (see [quirks.md](quirks.md)) |
| 63 | tRRD_L 11 | PASS | 70.5 / 71.2 | 130.4 / 129.5 | 53.5 / 59.2 | |
| 64 | tWR 22 | PASS | 70.5 / 71.1 | 129.0 / 129.1 | 53.0 / 58.8 | |
| 65 | tWR 20 | PASS | 70.5 / 71.1 | 127.8 / 127.9 | 52.8 / 58.8 | tRTP still reads 23 with tWR at 20 |
| 66 | tRTP 19 | NOT APPLIED | | | | The BIOS read back 18, boot 42 s. No test ran |
| 67 | tRAS 72 | PASS | 70.4 / 70.8 | 130.4 / 128.0 | 52.8 / 58.2 | |
| 68 | tRAS 68 | PASS | 70.4 / 71.2 | 127.7 / 128.3 | 52.8 / 58.5 | Below tRCD + tRTP = 72, the "floor" we expected it to fail at |
| 69 | tRTP 20 entered (reads 19) | PASS | 70.4 / 71.0 | 126.0 / 129.1 | 53.0 / 58.8 | Checker now expects entered minus 1 |
| 70 | tRTP 16 entered (reads 15) | PASS | 70.5 / 71.1 | 126.3 / 127.1 | 52.8 / 58.5 | |
| 71 | tRTP 13 entered (reads 12) | PASS | 70.3 / 71.1 | 127.7 / 130.2 | 53.0 / 58.5 | DRAM minimum |
| 72 | tRAS 64 | PASS | 70.6 / 70.9 | 129.9 / 129.9 | 52.8 / 58.5 | |
| 73 | tRCD/tRP 48 (retry) | CRASH | | | | Startup crash loop again, three blue screens. The failsafe never ran. The owner set 49 in the BIOS |
| 74 | tRRD_L 10 (retry) | CRASH | | | | Startup crash loop. This time the failsafe recovered it unattended |

Count for plan v2 (steps 27 to 74): 38 PASS, 4 FAIL (two of them the ring), 2 CRASH, 1 NO TRAIN, 1 NOT APPLIED, 1 NO POST, 1 FREEZE.

### Coverage audit and the night of 13 to 14 November

After the first "discovery done" a coverage audit listed every setting not yet tested to its limit. The queue ran one step per boot.
Since 13 November 23:00 a step that fails is always restored, rebooted and confirmed by export before the next one is written.

| Step | Outcome | Notes |
|---|---|---|
| tWR 18, 16 | PASS | |
| tWRRD_dg 46 | PASS | |
| tWRRD_dg 44 | NO TRAIN | Recovered unattended |
| tWRRD_sg 68, 66, 64 | PASS | Re-tested later on a clean base: pass again |
| tWRRD_sg 62 | FAIL | y-cruncher failed at once, DIMMs 35 / 37 C. Not heat |
| tCL 36 + tCWL 34 at DIMM 1.50 / 1.48 V | **UNSTABLE BOOT** | Trained and booted, but corrupted memory: boot files failed their checksum while loading, Windows Recovery twice, a blue screen. The files on disk were intact. The owner set all timings to Auto in the BIOS |
| tRP 48 alone | PASS | On a clean re-test. So of the 48 / 48 pair, tRCD is the weak one |
| tRDWR_dg + _sg 18 | NO TRAIN | Recovered unattended. Later each field alone: NO TRAIN too |
| Command Rate 1N | NO TRAIN | Recovered unattended |
| tRCDW 44, 40 | PASS | |
| tRDRD_sg 15 | PASS | Kept this time. Its slow first boot was a shutdown hang, not training |
| Ring 51x at 1.360 V | FAIL | Cinebench with GPU heat crashed at 3:35, P7 105 C, 428 W |
| tREFI 98304 | PASS | Two runs, twice |
| tREFI 131071 | CRASH | BAD_POOL_CALLER blue screen 10 to 25 s into run 2, DIMMs 52 / 57 C |
| tRFC 650 | FAIL | Run 2: test error at 52 / 58 C. A control of the base passed |
| tRFCpb 400 | CRASH | MEMORY_MANAGEMENT blue screen at startup, then two fallback boots |

### 14 November: first long validations

| What | Outcome | Notes |
|---|---|---|
| y-cruncher 60 min, tREFI 98304 | CRASH | Reset about 25 minutes in, no WHEA record, no stop code (dumps off). Our script restarted the 60 minutes blind. tREFI given back to 65535 |
| y-cruncher 60 min, tREFI 65535 | PASS | 30 sections |
| Cinebench 30 min with GPU heat | PASS | 10,028.45, 421 W, P7 106 C, water to 36.6 C |
| Five hot reboots | PASS | Boots 19, 323, 21, 20, 21 s. The 323 s one was a 0x9F shutdown hang |
| At-rest test with y-cruncher and GPU heat beside it | **hard reset** | 5 minutes in, 459 W, P6 107 C. Two clean memory checks before it. No stop code with dumps on: a CPU or platform fault under heat, not memory. Our error: GPU heat on top of an all-thread memory test made it the heaviest CPU load of the whole campaign |

After the hard reset the owner set the rules for every later test: no GPU heat, the CPU load kept cool, and a stop if the hottest core reaches 100 C.

### 14 to 15 November: the memory track

Memory tests with the CPU kept cool (y-cruncher confined to the E-cores and the cooler P-cores, later all cores once the repaste brought temperatures down), no GPU heat, no reboots inside a check.

| Step | Outcome | Notes |
|---|---|---|
| At-rest 45 min, y-cruncher 60 min (tREFI 65535) | PASS | Hotter stick up to 52 C |
| TestMem5 60 min (tREFI 65535) | FAIL | See the tREFI table above. Then tRFC 688 / tRFCpb 460, still FAIL |
| (CPU repaste, 14 Nov 21:00 to 22:12) | | Planned power-off |
| tREFI 32767, then tRFC 660, then tRFCpb 420 | PASS each | TestMem5 60 min each |
| tREFI 49151 | FAIL | TestMem5 program error at 14 min, hotter stick 61.5 C |
| tRP 47, 46 | PASS | One y-cruncher run each |
| tRCDW 36, 32 | PASS | |
| tWR 14, 12 | PASS | |
| tCWL 34 alone | PASS | |
| tWRWR_sg 15 | PASS | |
| Final validation | **PASS** | At-rest 45 min, y-cruncher 60 min, TestMem5 60 min. See the 15 November set above |

## 22 to 23 November: on the DIMM water block

**This set did not survive.** Every value below passed its own search test with the sticks at 26 to 36 C, most of them on y-cruncher alone. On the morning of 23 November the stack failed, froze Windows three times and damaged the file system. What happened next is in [23 to 29 November](#23-to-29-november-long-checkpoints-and-what-they-overturned). The table is kept as a record of what short y-cruncher tests accept: several of its passes (tCWL 28, tRP 42, tRFC 650) failed later under TestMem5.

### The block

The fan under the DIMMs was disconnected for good on 20 November. On 22 November an IceMan direct-touch DIMM water block went on, in the same loop as the CPU and GPU (Measured, SPD hub sensors):

| Condition | Sticks, cooler / hotter |
|---|---|
| Idle, water 25.5 C | 26.00 / 26.25 C |
| TestMem5 at the unchanged 15 November set, 16 minutes in, water 31.1 C | hotter stick 35.0 C; at most 4.3 C over the water |
| Every search test of the retune, at DIMM 1.50 to 1.55 V | peaks 32 to 36 C |
| Before, with the fan, TestMem5 (15 November) | up to 54.2 / 62.0 C |
| Before, fan unplugged, 15 minutes of TestMem5 (20 November) | 70.5 / 73.25 C |

A control first: TestMem5 on the unchanged 15 November set ran 34 minutes with no error (stopped by decision, so not the full hour).

### System state during these measurements

- **Windows virtualization-based security was running** (Credential Guard, memory integrity), found running on 22 November. Whether it also ran during the 15 November measurements is not on record. It is a known CPU and memory cost.
  The first bench on the block, with the 15 November set unchanged, read 71.1 ns, 123.5 GB/s, Cinebench 2026 multi 10,001.8 and y-cruncher 2.5b 129.5 s, then 125.2 s in a repeat (15 November: 71.2 ns, 128.1 GB/s, 10,215.28, 114.72 s). Defender scans were also running during that first bench.
  CPU cooling was fine (Cinebench multi: hottest core 12.6 C per 100 W over water), so the slower y-cruncher is not thermal.
- So absolute CPU-side numbers from these days are lower than an unencumbered system would give, and do not compare with the 15 November figures. Steps were judged against each other, in the same state, on the same evenings.

### Test per step

| Name | What it runs |
|---|---|
| full | at-rest test with 24 GiB for 14 minutes, TestMem5 15 minutes beside it, then latency, bandwidth and y-cruncher VT3 / FFTv4 / N63 (7 minutes) |
| fast | TestMem5 8 minutes, then latency, bandwidth and y-cruncher |
| quick | latency, bandwidth and y-cruncher only (minor timings; the long checkpoint is the safety net) |

Risky values (tREFI, tCL) got the full test. Steps that had failed before got a single step; never-tried ones went in batches and were split only when a batch failed.

### Every step, in order

| Step | Test | Outcome | Latency ns | Bandwidth GB/s | DIMM peak C | Notes |
|---|---|---|---|---|---|---|
| tREFI 65535 | full | PASS | 71.3 | 127.4 | 33.5 / 34.8 | Failed TestMem5 at about 60 C on 14 Nov |
| tREFI 131071 | full | PASS | 71.0 | 129.2 | 33.5 / 34.8 | Blue-screened at about 55 C on 14 Nov. Refresh overhead 0.5% (2.0% at 32767, Estimate) |
| tCL 36, DIMM VDD / VDDQ 1.55 / 1.50 V | full, two y-cruncher runs | PASS | 69.9 / 74.3 | 129.6 / 129.9 | 35.0 / 36.2 | Corrupted memory at boot at 1.50 / 1.48 V on 13 Nov. tCWL stayed 34 |
| tRP 45 | fast | PASS | 70.3 | 119.3 | 34.2 / 35.5 | |
| tRP 44, tRAS 56, tCWL 32, tWR 10 (batch) | quick | PASS | 69.7 | 129.2 | 34.0 / 35.2 | First logged as FAIL by our tooling: it counted an informational WHEA record written at every boot |
| tRP 43, tRAS 52, tCWL 30, tWR 8 (batch) | quick | FAIL (test) | 69.8 | 127.4 | 32.5 / 33.2 | y-cruncher ConvolutionFailedException after 2 sections |
| tRP 43 + tRAS 52 | quick | PASS | 69.8 | 126.0 | 34.5 / 35.8 | Split of the failed batch |
| tCWL 30 | quick | PASS | 69.7 | 124.8 | 34.5 / 35.8 | So tWR 8 broke the batch, by elimination (not tested alone). tWR stays 10 |
| tRFC / tRFC2 650 | quick, two y-cruncher runs | PASS | 69.9 / 69.6 | 126.3 / 126.2 | 34.8 / 36.0 | Failed run 2 at 52 / 58 C on 14 Nov |
| tRFCpb 410 | | **CRASH** | | | | HYPERVISOR_ERROR bugcheck (0x20001) 14 s into the first boot, WHEA id 1 fatal. Windows restarted by itself with 410 still set. Last good set written back; disk checks clean |
| tWRRD_sg 62 | quick | PASS | 70.0 | 126.0 | 34.2 / 35.5 | Failed at once with 35 / 37 C sticks on 13 Nov, so not heat; the likely difference is the new voltages (Estimate) |
| tRP 42, tRAS 48, tCWL 28 (batch) | quick | PASS | 69.8 | 127.6 | 34.5 / 35.8 | |
| tREFI 262143 | full | FAIL (test) | | | 32.25 / 33.75 | TestMem5 "Error in test 4" at 11:05. The at-rest test beside it was clean (7 checks, 0 flips) |
| Control: kept set at tREFI 131071 | TestMem5 21 minutes | PASS | | | 32.25 / 33.75 | 71% coverage. So the error belonged to 262143, and the quick keeps above have had 21 minutes of TestMem5 |
| tRP 41, tRAS 44, tCWL 26 (batch) | quick | FAIL (test) | 69.8 | 125.9 | | y-cruncher AlgorithmFailedException at once |
| tRP 41 | quick | FAIL (test) | 70.1 | 130.0 | | Same error at once. tRP floor 42 |
| tCWL 26 | quick | FAIL (test) | 69.8 | 127.4 | | Same error at once. tCWL floor 28 |
| tRAS 44 | quick | PASS | 70.1 | 125.5 | 33.2 / 34.5 | Not binding, see below |
| tWRRD_sg 60 + tRFC 640 | quick, two y-cruncher runs | FAIL (test) | 69.7 | 126.1 | 32.5 / 34.0 | y-cruncher ConvolutionFailedException after 5 sections |
| tRDWR_dg / _sg 18 / 18 | | NO TRAIN | | | | Boot 195 s, the fallback signature (tRFC 395, tCL 29, TX 1.100 V). Reverted. Floor stays 19 |
| tWRRD_sg 60 | quick | PASS | 70.1 | 127.3 | 33.2 / 34.5 | So the pair above failed on tRFC 640, by elimination |
| tRFC / tRFC2 640 | quick, two y-cruncher runs | PASS | 70.0 / 69.5 | 127.1 / 114.1 | 33.8 / 34.8 | The last keep before the collapse, see below |

Latency is our own meter, single runs; spread is about 0.5 ns, so the latency column does not rank the steps. DIMM peaks are the hottest reading during the y-cruncher part, cooler / hotter stick.

**tRAS is not a result here.** tRAS 56, 52, 48 and 44 did not break anything. But on this platform tRAS is not binding below tRCD + tRTP (49 + 12 = 61 here): after a read the controller cannot precharge earlier than that anyway. So the effective value is bounded by tRCD + tRTP, and tRAS 44 is not a working timing for anyone to copy.

### What tCL 36 bought

Measured before it was kept, on the same evening, separate boots, tREFI 131071 in both:

| | tCL 38, DIMM 1.50 / 1.48 V | tCL 36, DIMM 1.55 / 1.50 V |
|---|---|---|
| Latency, median of 10 (range) | 70.90 ns (70.6 to 71.2) | 70.30 ns (69.8 to 70.4) |
| Read bandwidth, median of 10 | 129.2 GB/s | 128.8 GB/s |
| y-cruncher 2.5b, 3 runs | 118.1, 119.4, 117.9 s | 116.8, 116.9, 116.8 s |
| DIMMs at the time | 29.25 / 29.75 C | 29.75 / 30.25 C |

-0.6 ns with ranges that do not overlap, and about 1.4% off y-cruncher 2.5b. The cost: 50 mV of DIMM VDD over the old cap, 20 mV of VDDQ, and the sticks about 1.5 C warmer under test.

### Where it ended

None of the provisional values above survived as they were except tCL 36 and the voltages. The daily set at the top of this page is what came out of the long checkpoints below.

## 23 to 29 November: long checkpoints, and what they overturned

All Measured. "Warm" means the GPU heating the shared loop to 35 C water or more, or the hotter stick at 40 C or more. A fail below that temperature is still a fail; a pass below it does not count as a warm pass.

### 23 November: the quick keeps collapse

- Pinning VDD2 at the 1.450 V the BIOS showed on Auto failed a quick test (y-cruncher error after 4 sections). The control, VDD2 back on Auto, failed too (after 6 sections), and then Windows froze three times in five minutes.
- Windows repaired C: at the next boot. `chkdsk /scan` then found 8 corrupt file records and 41 cluster-bitmap entries (clusters of 37 files marked free): logs, caches, temp files. An offline repair, DISM and `sfc` fixed it; `sfc` found and repaired corrupt system files.
- Reading: the keeps of the previous evening, nearly all on y-cruncher alone, plus tRFC 640, were not stable together. The VDD2 pin was not the cause.
- **This is the cost of quick tests: real file-system damage, not just a failed run.**
- Fallback to the base: the 15 November set plus tCL 36 at VDD 1.55 / VDDQ 1.50 V, tREFI 131071 and VDD2 pinned at 1.45 V. Its checkpoint: at-rest test and TestMem5 together for 60 minutes clean, y-cruncher clean for 49 minutes until a power cut ended it. The warm phase never got warm (the GPU heat did not start, a tooling fault), so the base counted as validated cool only.

### 23 to 24 November: the 1.55 V push, with TestMem5 in every step

Each step: TestMem5 30 minutes, then y-cruncher 7 minutes. Sticks 32 to 36 C.

| Step | Outcome | Notes |
|---|---|---|
| tRP 42 + tRAS 61 | PASS | |
| tCWL 28 + tWR 10 | FAIL | TestMem5 at 14:40. tWR 10 alone and tCWL 30 alone passed, so tCWL 28 failed (it had passed y-cruncher the day before) |
| tWRRD_sg 60 | PASS | |
| tRCDW 28 + tRTP 11 | FAIL | TestMem5 at 5:40. tRTP 11 alone and tRCDW 30 alone passed |
| tRRD_S 6 / tFAW 24, then 4 / 16 | PASS | A/B against 8 / 32: 69.85 against 69.70 ns, 126.8 against 126.7 GB/s, y-cruncher the same. No gain, so later back to 8 / 32 |
| tRCD 48 | FAIL | TestMem5 error 4 s in |
| tRRD_L 10 | FAIL | 8 s in |
| tWRWR_sg 14, then 12 | PASS | 10: no boot |
| tWRRD_sg 58 | NO TRAIN | Fallback timings |
| tRDRD_sg 14 | NO POST | The sixth time. 15 is final |
| tWRRD_dg 44 | PASS | Did not train on 13 November. 42: no boot |
| VDDQ 1.55 + tRP 41 | FAIL | TestMem5 at 4:12 |
| SA 1.20 V | FAIL | TestMem5 clean 30 minutes, y-cruncher error after 5 sections |
| TX 1.30 V | PASS | Later back to 1.35 V (no gain) |
| tCL 34 | FREEZE | Windows hung within minutes; with VDDQ 1.55 and SA 1.30 added: NO TRAIN |
| tRDRD_dg / tWRWR_dg 8 (were Auto) | PASS | |
| tRTP 10 (entered 11), tRAS 59; tRTP 9 / tRAS 58; tRTP 8 / tRAS 57 | PASS | tRTP 7 / tRAS 56: NO TRAIN |
| tRFC 650 | FAIL | TestMem5 at 0:39 |

Then the checkpoint on the combination: TestMem5 "Error in test 4" at 12:01, and again at 8:42 with TX and tRRD_S / tFAW given back.
The step test had run TestMem5 alone over 73% of memory. The checkpoint runs it beside the at-rest test, on a smaller share that it cycles through about three times faster, and that load had never been applied to a single step.
From here every step ran the at-rest test and TestMem5 together for 25 minutes.

### 24 November: a warm rebuild, and freezes that were not the timings

- The checkpoint errors came right after the owner woke the screens. On wake our tray app switched the RAM lighting over the SMBus, while our DIMM temperature logger read the same bus. With the lighting sync off and the RAM lighting module removed, the full set still failed (10:31). So it was margin, not only the bus.
- Control: the base, under warm load with the owner using the PC: PASS (hotter stick 42.0 C, water 37.8 C). The gains went back on in groups: write latency (tCWL 30, tWR 10, tRCDW 30) PASS; of the write turnarounds tWRWR_sg 12 and tWRRD_dg 44 passed, tWRRD_sg 60 froze Windows (voided later with the other freezes, below) and 61 failed TestMem5, a real error, so 62.
- Then the row and read group froze Windows again and again, and so did most of its single values. The owner had switched on the tray app's GPU heat-soak mode for these tests. It metered GPU power by switching the load on and off, and the GPU driver logged resets (nvlddmkm 153) all afternoon, one right before a freeze. **Every freeze verdict of that evening was voided.**
- Retests with a plain full-power GPU load: tRTP 8 / tRAS 57 froze again; tRP 42 failed TestMem5 at 3:46; tRDRD_dg / tWRWR_dg 8 at 0:33 and 9 at 2:46. tRP stays 43, the dg pair on Auto.

### 25 to 26 November: SMBus polling, then the refresh interval again

- The overnight checkpoint of the rebuilt set froze Windows after 32 minutes, with no memory error (the GPU was not excluded). The rerun, with the GPU on a milder profile, failed TestMem5 test 9 at 16:31. One step back (tWRRD_sg 63, tRTP 10 / tRAS 59), and that failed in 4:42 with the sticks at 28 C. Since the last pass the evening before, every run had failed within minutes.
- One thing was new since the evening before: the tray app read the DIMM temperatures over the SMBus. It paused during tests, but raced at their start, and our own logger used the same bus. With its SMBus driver module disabled, the same set passed the at-rest test with TestMem5 for 60 minutes twice and y-cruncher for 60 minutes. One change and then passes; not proven as the cause. SMBus polling has stayed off since, for testing and daily use.
- Warm: tWRRD_sg 62 failed again (hotter stick 41.75 C), so 63. tRTP 9 / tRAS 58 froze once (unattributed), passed a cool retest, then failed TestMem5 at 9:36 in a warm checkpoint with the graphics memory at stock, so 10 / 59.
- tRTP 10 / tRAS 59 then failed the warm checkpoint at 12:11 (41.25 C, water 37.0 C) after passing it twice at 38 C without GPU heat. **tREFI 131071 to 65535 fixed it**: the full warm checkpoint passed, 152 minutes (at-rest test and TestMem5 60 minutes at up to 41.5 C on 37.4 C water, y-cruncher 60 minutes, warm 30 minutes). Measured 71.15 ns, 127.5 GB/s, y-cruncher 2.5b 116.5 to 116.6 s.

### 26 November: 1.60 V

Each step 25 minutes of the at-rest test with TestMem5, warm.

| Step at VDD 1.60 V | Outcome |
|---|---|
| VDD 1.60, then tREFI 131071 | PASS |
| tCL 34 | FREEZE right after boot, twice (one bugcheck 0x50); the BIOS fell back to 36 by itself |
| tRTP 9 / tRAS 58, tRP 42, tRDRD_dg / tWRWR_dg 9, tRFC 650 | PASS |
| tWRRD_sg 62 | FAIL, 7:47 |
| tRCD 48, tRRD_L 10 | FAIL within 12 s |
| tCWL 28, tWR 8 | FAIL within 2 minutes |

The combination failed its warm checkpoint at 12:35, and again at 14:12 with tREFI 65535. Without tRP 42 and the dg pair it passed 60 minutes of the at-rest test with TestMem5 and 60 minutes of y-cruncher; the last phase did not get warm (34.2 C water).
Measured 70.35 ns, 126.9 GB/s, y-cruncher 116.5 to 116.7 s: no measurable gain over 1.55 V. **The 1.55 V set was kept.** tCL 34, tRCD 48 and tRRD_L 10 fail at 1.60 V too.

### 27 to 28 November: after the move

The PC was moved to a new house on 27 November (a power cut during the move ended one test). Nothing was knowingly changed inside it.

#### The hot limit of 8400

Hot test: case fans at 20%, the GPU heating the loop, aiming for about 43 C water. The GPU ran its +3000 MHz graphics memory offset in all of these, and the tuned set had tREFI 65535; both later turned out to cost margin (see below).

| Set | TestMem5 error at | Hotter stick | Water |
|---|---|---|---|
| 1.55 V set, tREFI 65535 | 8:29 | 41.5 C | 38.3 C |
| Same, VDD 1.60 V | 5:58 | 43.0 C | 38.4 C |
| Same at 1.55 V, the kit vendor's lighting service (it polls the DIMMs over the SMBus) stopped | 11:52 | 44.75 C | 40.2 C |
| tWRRD_sg 64, tRTP 11 / tRAS 60 | 11:17 | 45.0 C | 40.6 C |
| **XMP, every RAM setting on Auto** | 13:27 | 44.75 C | 40.9 C |
| SA 1.30 V | 2:08 | 32.75 C | 28.9 C (did not get hot) |
| TX 1.40 V | 9:07 | 44.25 C | 39.6 C |
| VDDQ 1.55 V | 8:06 | 44.25 C | 39.8 C |

- Every hot run failed once the sticks passed about 43 to 44 C, whatever the timings, and XMP (tREFI 32767) failed the same way.
- More voltage did not help: VDD 1.60 V failed sooner, TX 1.40 V and VDDQ 1.55 V changed nothing, and SA 1.30 V failed in two minutes before the sticks were warm (SA 1.20 V had failed too: SA has a window here).
- Lower voltage was the research lead for heat. VDD 1.50 / VDDQ 1.45 V on the daily timings failed in 42 seconds with the sticks at 30 C: these timings need the voltage.
- 8400 was not re-run hot after the two fixes below. DDR5-8000 with the same timings passed at up to 47.25 C (see [Summer set](#summer-set-ddr5-8000-validated-29-november)).

#### The set lost margin, and tREFI 32767 gave it back

| Test, normal fans | Result |
|---|---|
| 1.55 V set (tREFI 65535), GPU heat, graphics memory +3000 | FAIL at 4:56, hotter stick only 36.25 C. It had passed 2.5 hours at 41.5 C on 26 November |
| XMP, same test | Memory clean for 60 minutes |
| Rebuild from XMP in four groups (voltages, primaries, secondaries, tertiaries), 25 minutes each, no GPU heat | All passed; the last step was the full set, clean at 31.5 C |
| Full set, 60 minutes, no GPU heat | Clean (31.5 C) |
| Full set, GPU heat, graphics memory +3000 | FAIL at 6:26 (38.5 C) |
| Full set, GPU heat, graphics memory at stock (the first 3 minutes still at +3000) | FAIL at 30:39 (39.75 C) |
| **Full set with tREFI 32767**, GPU heat, graphics memory at stock | **PASS**, full 152-minute checkpoint (40.75 C, water 36.6 C) |

What changed in the move is not known; reseating and block contact are suspects that were not checked. The daily set has run tREFI 32767 since.

### The GPU memory offset made the system RAM fail

Same checkpoint (normal fans, the RTX 5090 at full load with the same +400 MHz core curve in every run); only the graphics memory offset changed:

| RAM set | Graphics memory | Result | Hotter stick | Water |
|---|---|---|---|---|
| tREFI 65535 | +3000 MHz | FAIL at 6:26 | 38.5 C | 34.3 C |
| tREFI 65535 | stock | FAIL at 30:39 | 39.75 C | 35.6 C |
| Daily (tREFI 32767) | stock | PASS, 152 minutes | 40.75 C | 36.6 C |
| Daily | +3000 MHz | FAIL at 24:40 | 40.5 C | 36.5 C |
| Daily | +2000 MHz | PASS, 152 minutes | 40.75 C | 36.5 C |
| Daily | +3000 MHz, repeat | FAIL at 17:03 | 40.5 C | 36.6 C |

Three of three runs at +3000 failed TestMem5 on the system RAM, while stock and +2000 passed the full checkpoint on the same set. The temperatures matched within half a degree, so it is not heat.
The mechanism is not proven. Power delivery or electrical noise from the graphics card are the suspects (Estimate). The lesson does not depend on it: **validate the RAM with the GPU loaded at the GPU settings you will actually use.** The GPU side is in blackwell-field-notes (see the [Suite](../README.md#suite)).

### 28 to 29 November: a winter set that did not hold

Cold sticks should allow more. Each value on top of the daily set, 25 minutes of the at-rest test with TestMem5, no GPU heat:

| Step | Outcome | Hotter stick |
|---|---|---|
| tRP 42 | PASS | 33.75 C |
| tRTP 8 (entered 9) / tRAS 57 | PASS | 34.25 C |
| tWRRD_sg 60 | PASS | 33.75 C |
| tRDRD_dg / tWRWR_dg 8 | FAIL at 25:08 | 33.25 C |
| tRRD_S 4 / tFAW 16 | PASS | 33.0 C |

The one-hour checkpoints on the combination:

| Winter combination | Result | Hotter stick |
|---|---|---|
| All four passes | FAIL at 35:56 | 32.75 C |
| tRRD_S / tFAW back to 8 / 32 | FAIL at 14:40 | 32.75 C |
| And tWRRD_sg 62 | PASS: 60 minutes clean, y-cruncher 60 minutes clean | 33.75 C |
| Same, case fans at 20% | FAIL at 29:59 | 35.75 C |
| And tRTP / tRAS back to 10 / 59 (only tRP 42 and tWRRD_sg 62 left) | FAIL at 49:34 | 36.5 C |

Every step had passed its 25 minutes, and every combination but one failed within an hour, with the sticks at only 32 to 36 C. The winter set was dropped: winter uses the daily set.
**A 25-minute step pass overstates margin. Validate the combination for an hour before you keep it.**

## DIMM temperature

| Condition | Steady peak, cooler / hotter stick |
|---|---|
| No DIMM fan, DIMM 1.45 V (steps 3 to 14) | 60.8 to 63.5 / 62.5 to 65.8 C |
| DIMM fan, DIMM 1.45 V (steps 17 to 55) | 49.5 to 52.5 / 54 to 57.8 C |
| DIMM fan, DIMM 1.50 V, y-cruncher | 50 to 54 / 55 to 59 C |
| DIMM fan, DIMM 1.50 V, TestMem5 | 54 to 55 / 58 to 62 C |
| DIMM fan, DIMM 1.50 V, at-rest test with y-cruncher in 8 GB | 45 to 48 / 49 to 53 C |

| DIMM water block, idle, water 25.5 C | 26.00 / 26.25 C |
| DIMM water block, DIMM 1.50 to 1.55 V, TestMem5 and y-cruncher | 32 to 36 C, about 4 C over the water |
| DIMM water block, checkpoint with GPU heat, normal fans (water 36 to 37 C), at-rest test and TestMem5 | 39 to 40 / 40.5 to 41.5 C |
| Same, y-cruncher phase | 43.8 / 45.2 C |
| DIMM water block, case fans at 20% and GPU heat (water 40 to 43 C), at-rest test and TestMem5 | up to 45.75 / 47.25 C |

The fan is worth 11 to 12 C on the cooler stick and 8 to 9 C on the hotter one. The two sticks run 6 to 9 C apart. On the block they run about 1 to 1.5 C apart under load.
With the fan, TestMem5 heated the sticks about 3 C more than y-cruncher; in the checkpoints on the block, the y-cruncher phase read hotter (45.2 against 40.75 C). Raising DIMM VDD/VDDQ from 1.45 to 1.50/1.48 V cost about 1 to 1.5 C.

Public guidance puts the comfort zone for 24 Gb M-die under about 45 to 50 C, and says tREFI 65535 errors from about 47 C.
Ours passed tREFI 65535 in every short run at up to 59 C, and failed TestMem5 at about 60 C. In the end the public guidance was closer to the truth than our short runs.

## Old failures, re-read

| Old result | What we thought | What we know now |
|---|---|---|
| tCL 38 PASS (step 15) | tCL 38 works | Marginal at 1.45 V. Needs DIMM 1.50/1.48 V (steps 56, 57) |
| tRAS 64 FAIL | the tRAS floor | The marginal base. tRAS 68 and 64 passed later, below tRCD + tRTP |
| tREFI 65535 PASS (step 55 on) | heat is fine at 57.5 C | Fine for 7 minutes. Fails TestMem5 near 60 C in 16 to 50 minutes |
| tRCD/tRP 48 CRASH, tRRD_L 10 CRASH | maybe heat, maybe the two-clock jump | Both crash-looped again on the single-step retry. tRP 48 alone passes, so tRCD is the weak one |
| tWTR 36/12 NOT APPLIED | "the BIOS will not go below 42/18" | Wrong. tWTR follows tWRRD and tCWL |
| Slow boots of 323 to 353 s | slow memory training when hot | Windows shutdown hangs (bugcheck 0x9F) in the graphics driver. See [quirks.md](quirks.md) |
| tREFI 65535 and 131071 FAIL / CRASH (14 Nov) | refresh limits | Heat-bound, as thought. Both passed short tests on the block at 35 C; 131071 then failed warm checkpoints at about 41 C, 65535 passed one and lost it after the move. Daily is back at 32767 |
| tCL 36 UNSTABLE BOOT at 1.50 V | needs cooling and voltage | It passed the full test at 1.55 V. The 13 Nov failure came at boot, before any heat soak, so voltage is the likelier factor (Estimate) |
| tWRRD_sg 62 FAIL (13 Nov, cool sticks) | the floor | Passed quick tests at the new voltages, then failed TestMem5 warm as a single step at 1.55 V and at 1.60 V. Daily 63 |
| tRFC 650 FAIL (14 Nov, 52 / 58 C) | the floor | Passed two y-cruncher runs on the block, failed TestMem5 in 39 s at 1.55 V, passed a step at 1.60 V. Daily 660 |
| tWRRD_dg 44 NO TRAIN (13 Nov) | the floor | Trains at DIMM 1.55 V and holds in the daily set. 42 does not boot |

## Still to come

- 8400 hot again, with the two later fixes in place (tREFI 32767, graphics memory at +2000), to see whether the 43 to 44 C limit was partly the GPU offset.
- DDR5-8600 was asked for and never run. 8000 against 8400 cost nothing in y-cruncher, so we do not expect much from it (Estimate).
- Positive controls for the at-rest test (run it on a tREFI known to fail, to see whether it catches the fault) were planned and not yet run.
- A true cold start (power off for minutes) has not been tested.
- BIOS "SPD Write Disable" is recommended by the research (it stops writes to the DIMM's SPD hub over the SMBus); not yet set or tested here.
