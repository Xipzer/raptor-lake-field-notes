# RAM quirks

## The 14th-gen "SA bug"

- Some 14th-gen chips hard-freeze (no blue screen) once VCCSA goes above a chip-specific point, typically about 1.12 to 1.30 V.
  VT3 and TM5 can then crash instantly. It caps memory frequency, because higher speeds need more SA.
- Reports: "1.28v SA max before freezing" on a 14900KS (OCN-INTEL page 1307); "anything above 1.232V freezes during TM5" (page 1319);
  some say microcode 0x129 or later eased it (pages 1482, 1637). See the [SA freeze thread](https://www.overclock.net/threads/14900k-14900k-cpu-sa-voltage-issue-freezing-problem-and-solved.1808469/).
- Not documented by Intel.
- How to check: at a known stable profile, raise SA in 10 to 20 mV steps with a short VT3 pass each. A freeze that appears at one step and goes away a step lower is the signature.
- **Status here:** SA stays a manual 1.250 V. Both neighbours failed on the water block: 1.20 V a y-cruncher run (after 30 clean minutes of TestMem5), 1.30 V TestMem5 in about 2 minutes with cool sticks. Neither was a hard freeze, so this is a window, not the freeze bug as reported (Estimate).

## tWTR is set through tWRRD, and it moves when you are not looking

- On Intel, tWTR_S and tWTR_L follow tWRRD_dg and tWRRD_sg (Arni90, OCN-INTEL post 1; integralfx).
- **Measured on this board: tWTR = tWRRD - tCWL - 6.** tWTR_S uses tWRRD_dg and tWTR_L uses tWRRD_sg.

| State | tWRRD_dg / sg | tCWL | tWTR_S / tWTR_L shown |
|---|---|---|---|
| XMP | 62 / 94 | 40 | 16 / 48 |
| 13 Nov kept set | 48 / 70 | 36 | 6 / 28 |
| Final set (15 Nov) | 46 / 64 | 34 | 6 / 24 (Estimate, from the formula; not read back) |

- So tWTR is **not** at its XMP value in our tuned sets. It dropped when we lowered tWRRD, and it rose again a little when we lowered tCWL.
  For a while our notes said "tWTR stays 48 / 16, the BIOS will not go lower". That was wrong. See [../fafo-log.md](../fafo-log.md).
- Our direct write of tWTR 36 / 12 came back as 42 / 18 after boot, with no retrain. Both came back 6 higher than entered.
  ASRock owners report the same 6-cycle offset between typed and shown values (OCN-INTEL post 32688; OCN-LIGHT post 3789).
- The public formula has a different constant (tWTR = tWRRD - tCWL - 10 in [Pakhtunov's guide](https://pakt.cc/en/ddr5/formulas/)). Use the one your own board shows.
- Tune tWRRD_sg/dg, leave tWTR on Auto, and read tWTR back after any change to tWRRD or tCWL.

## tWR does not move tRTP. tRTP is its own setting

- We first wrote that this BIOS derives tRTP from tWR. **It does not.**
- The evidence we misread: one step set tWR 40 and tRTP 20 together, and tRTP read back 19. We took the 19 as "derived from tWR 40".
- The read-backs that settle it: with tWR 24 set alone, tRTP read 23. With tWR at 20 it still reads 23. 23 is the XMP value.
- The 19 came from setting tRTP 20. An explicit tRTP reads back one clock lower than entered: 20 gave 19, and later 19 gave 18.
  Our sweep first counted a read-back that differs from the entry as NOT APPLIED and did not test it. Once the checker expected "entered minus 1",
  entered 20, 16 and 13 read 19, 15 and 12 and all passed. tRTP is now 12, the DRAM minimum.
- Consequence: there is no tWR floor for tRTP's sake. We skipped tWR 22 for hours for a reason that did not exist.

## The tRAS "floor" is not a hard limit

- Rule (integralfx; Pakhtunov): tRAS below tRCD + tRTP does not shorten the read path. It gains nothing.
- We first computed the floor with a wrong tRTP (50 + 11 = 61), then with the read-back one (49 + 23 = 72), and expected anything below it to fail.
- **tRAS 68 passed twice with tRCD 49 and tRTP 23,** four clocks below that floor. tRAS 64 passed too.
- So on this board the sum is where tRAS stops being the binding limit, not a point where it breaks. Below it: no gain, and in our runs no harm.
- With the tRTP of 12 of 15 November, tRCD + tRTP was 61, and tRAS 64 sat just above it.
- On the water block tRTP went to 10 (entered 11), so the bound moved to 59, and the daily set runs tRAS 59. tRTP 9 / tRAS 58 and 8 / 57 passed step tests but failed warm checkpoints or froze Windows.
- Read tRTP back before you compute anything from it.

## ASRock BIOS behaviours we hit

- **A pending value can be reverted by the BIOS.** After the tRRD_L 10 crash, the BIOS showed tRRD_L back on Auto before anyone touched it.
- **Boot Failure Guard does not always load defaults.** The manual says it restores defaults after a number of failed boots (ours: 4; configurable 2 to 250).
  After our no-POST and five manual power cycles it showed its message and went on, but NVRAM still held every setting, including the one that caused the no-POST.
  Only the memory came up differently: DDR5-3600, tCL/tRCD 29, tRFC 395, TX 1.100 V, VDD2 1.120 V. After any rough boot, export and look. Do not assume either way.
- **Some kept settings have no live value in the BIOS.** DIMM VDD and VDDQ and the E-core ratio show only what is stored.
  We verified them elsewhere: PMIC read-outs in HWiNFO, and the measured E-core clock.
- **VDD_IMC is VDDQ_TX and VDD_CPU is VDD2.** Other owners said so; we confirmed it under load in HWiNFO (1.350 V set and read on TX, 1.450 V set and 1.448 V read on VDD2).
- **Runtime variables are password-protected.** SCEWIN import works only with a BIOS administrator password and `/cpwd`. See [method.md](method.md).
- **SCEWIN matches the full prompt, including the live value.** Stale scripts are silently skipped.
- **A harmless warning on every import**: "Error in writing variable TcgStorageDynamicSetupVar to NVRAM". The settings we wrote still applied.
- **VDD_CPU and VDD_IMC follow XMP voltage on Auto.** On our kit that put TX and VDD2 at 1.45 V.
- **"Realtime Memory Timing"** exists and can be enabled from SCEWIN. Whether live timing changes work on this board under VBS: untested. Live changes cannot retrain, so primaries need a reboot anyway.
- **A failed training leaves a WHEA "fatal hardware error" record (id 1) on the next boot.** We had eight, and every one sat on a boot where training fell back.
  None came from a test crash. If you see id 1 with no core named after a memory change, look for the fallback signature below.
- **A startup failsafe that imports a prepared SCEWIN script does nothing on fallback timings.** SCEWIN matches the prompt text, which holds the live value.
  On fail-safe timings the live values differ from the prepared script, so the import reports "System configuration not modified".
  Our fixed failsafe takes a fresh export at that moment and writes the wanted numbers into it.
- **"ASRock Timing Optimization"** is on by default. It may rewrite timings left on Auto when you change one. Set every timing you care about explicitly.

## The tRFC 395 fallback signature

When training fails, this board falls back to safe timings and boots anyway. You will see:

- tRFC and tRFC2 at **395**,
- tWR 54, tCL / tRCD / tRP 29,
- a slow boot: about 100 to 600 s instead of about 45 s.

We saw it at tRFC 630, tCL 36 (first try), tWRRD_sg 64 (first try), tWRRD_dg 44, tRDWR 18, Command Rate 1N and tRFCpb 400. The last one also showed tRAS 57, TX 1.100 V and tWRRD 42 / 54.
A plain "the BIOS changed my value" (tWTR, tRTP) changes only the value you set and boots at normal speed.
A slow boot with no fallback values is not a training problem. Ours were Windows shutdown hangs (see 0x9F below).
That is how our script tells NO TRAIN from NOT APPLIED: did values we did not touch change?

The same fail-safe values showed up after the no-POST, at DDR5-3600. The difference is how you get there.
A NO TRAIN boots by itself after a few minutes. A NO POST sits there until someone cycles the power.

## A no-POST from one tertiary: tRDRD_sg 14

- tRDRD_sg 15 passed twice. tRDRD_sg 14 gave no picture at all, six times in all, the last at DIMM 1.55 V on the water block. Trained is 16. 15 is in the final set, and so is tWRWR_sg 15.
- tRDRD_sg tracks the DRAM's tCCD_L, about 5 ns, which is 21 clocks at 8400. The trained 16 is already far below that ([Pakhtunov](https://pakt.cc/en/ddr5/timings/)).
- The _sg timings give little performance next to the _dg ones (Arni90, OCN-INTEL post 1), and they are reported as heat-sensitive on M-die.
- So we went back to the trained value at the time and dropped tWRWR_sg from the plan. Both came back on 14 and 15 November, one clock each, and passed. The gain is too small to measure.
- First suspects for no-POST and training loops in the same guide are VDD2, TX and SA. We had just lowered TX to 1.30 V, so we put it back to 1.35 V. We did not prove that was the cause.

## tRFCpb is worth a look

- The board's Auto was 796 clocks, which is 189.5 ns: the JEDEC value for this die size. Research was not sure this BIOS uses the timing at all.
- 560, 460, 440 and 420 (100 ns) all passed. Latency dropped by about 1.5 ns at the first step, more than any other single step.
- 400 trained, then Windows blue-screened (MEMORY_MANAGEMENT) under a minute into startup. 420 is the floor here.
- One owner of three 24 Gb M-die kits runs 100 ns for tRFCpb and 155 ns for tRFC2 (OCN-INTEL post 32731). Our 420 and 660 are close to that.

## DIMM temperature limits for 24 Gb M-die

| Source | Limit |
|---|---|
| [OCN temperature thread](https://www.overclock.net/threads/ddr5-most-temperature-sensitive-timings.1808660/) | tREFI 65k when under 45 to 50 C; 32767 good to 70 C |
| [r/overclocking](https://www.reddit.com/r/overclocking/comments/1odgz3l/investigating_ddr5_trefi_scaling_with_high/) | errors from about 47 C at tREFI 65535, 8600 |
| OCN-LIGHT page 6 | keep 2x24 kits below 49 C at full load |
| OCN-LIGHT page 54 | "don't like going over 42c if i want tight timings" |

Ours: 63.5 / 65.8 C steady peak without airflow, about 52 / 57.5 C with a 120 mm fan at DIMM 1.45 V, about 53 / 59 C at 1.50 V in y-cruncher, up to 62 C in TestMem5.
The fan is worth 11 to 12 C on the cooler stick and 8 to 9 C on the hotter one. The two sticks run 6 to 9 C apart.

What we measured against those limits:

- tREFI 65535 passed about 60 short y-cruncher runs at up to 59 C, and two 60-minute y-cruncher runs. **It failed TestMem5 three times with the hotter stick at 59 to 61.5 C.**
  tREFI 49151 failed too. 32767 passed four 60-minute TestMem5 runs at the same heat. See [results.md](results.md).
- Looser tRFC and tRFCpb did not fix it. Only the refresh interval did. That fits the public advice: tREFI is the heat-sensitive timing.
- tCL 38 at DIMM 1.50 / 1.48 V passed every test, up to 62 C.
- The kit had a history of instability around 55 to 60 C in summer, at XMP. Our numbers say the same thing: about 60 C is where this kit's margins run out.

A water block was planned, with an expected result of about 40 to 45 C under heat soak (Estimate). Measured on the block since 22 November: 26 C at idle and 33 to 36 C under TestMem5 and y-cruncher, about 4 C over the water. On it, tREFI 131071 passed short tests at about 35 C and 262143 failed TestMem5. In warm checkpoints (hotter stick about 41 C) 131071 failed and 65535 passed; after the PC was moved, only 32767 held under GPU load. See [results.md](results.md#23-to-29-november-long-checkpoints-and-what-they-overturned).
At 8400 every hot run failed once the hotter stick passed about 43 to 44 C, which sits right at the 42 C remark above.
Gaming barely loads the RAM. Running a large AI model from system RAM is the realistic hot case.

## Short runs and y-cruncher miss heat-bound refresh faults

- y-cruncher (VT3, FFTv4, N63) found every access-timing fault within minutes. It did not find the tREFI fault in 60 minutes.
- TestMem5 0.13.1 with the anta777 config found it in 16 to 50 minutes. It also runs the sticks about 3 C hotter than y-cruncher.
- Our at-rest test (fill memory, leave it, check it) saw no flips at 65535 with the sticks around 50 C. It was never run at 60 C.
- Run both kinds, long, at the temperature the sticks really reach.

## tCL 36: it trained, and then it corrupted data

- At DIMM 1.50 / 1.48 V, tCL 36 trained and booted. Then Windows failed to load: boot files failed their checksum (0xc0000221, then 0xc0000098), Windows Recovery twice, a firmware fallback to an old boot loader, and a blue screen at the desktop.
- Afterwards the same files on disk checked clean, with valid signatures. They had been corrupted in RAM while loading.
- The startup failsafe never ran, because Windows never got far enough. The owner set every timing to Auto in the BIOS.
- At 1.45 V, tCL 36 had fallen back softly. "It fell back softly last time" did not predict the next attempt at a different voltage.
- **On the water block, at DIMM VDD 1.55 / VDDQ 1.50 V, tCL 36 passed the full search test** (at-rest test 14 minutes, TestMem5 15 minutes, two y-cruncher runs; sticks up to 36.2 C). It bought 0.6 ns of latency and about 1.4% in y-cruncher 2.5b, and it is in the daily set. See [results.md](results.md#what-tcl-36-bought).
- tCL 34 froze Windows at 1.55 V, did not train with VDDQ 1.55 and SA 1.30 V added, and froze right after boot twice at VDD 1.60 V.

## DDR5 on-die ECC is invisible to WHEA

- DDR5 chips correct single-bit errors internally and say nothing ([ATP](https://www.atpinc.com/tw/blog/ddr5-what-is-on-die-ecc-how-is-it-different-to-traditional-ecc)).
- On a non-ECC desktop, DRAM-side errors never become WHEA records. They show up only as test failures, crashes or corrupt files.
- Every RAM failure in our sweep had **WHEA 0**. A clean WHEA log proves nothing about the DIMMs.
- WHEA records on this platform point at the CPU side: cores, ring or the memory controller.

## 0x9F shutdown hangs, not slow training

- During the sweep many reboots took 323 to 353 s instead of about 45. We read them as "slow memory training when hot", built a rule on it, and dropped or flagged values for it. **That was wrong.**
- With crash dumps back on, a slow reboot left bugcheck 0x9F DRIVER_POWER_STATE_FAILURE, parameter 1 = 3: a device held a power request too long while Windows shut down. Windows hung until its watchdog rebooted it.
  That is why every slow boot had the same length: a fixed timeout, not a retry of training.
- All three 0x9F dumps carry the same device stack: the NVIDIA driver on the RTX 5090.
- Every hang lined up with a large local model server (about 31 GB of GPU memory) being torn down mid-shutdown. Since the model server is closed before scripted restarts, no restart has hung.
- How to tell them apart: a real training failure shows the fallback values above. A shutdown hang shows the values you set, a bugcheck 0x9F record, and an unusually long gap between shutdown and the next start.
- For a sweep: close GPU-heavy programs before a scripted restart, and keep small crash dumps on, so a slow boot has a stop code you can read.

## DIMM sensors read 0 after a cold boot

The SPD hub thermal sensors read 0 until a tool initialises them. HWiNFO does. Our own reader did not, so step 1 has no temperatures.
If your logger shows 0 C, it is not a cold DIMM.

## Errors reported on a core are not always the core

The control B failure was an FFTv4 checksum mismatch reported on an E-core. An in-cache y-cruncher run with no memory traffic passed for 8 minutes on the same settings.
The error needed memory traffic, so it was RAM or IMC, not that core. y-cruncher names the thread that found the bad result, not the part that caused it.

## 8400 has a heat limit near 43 C, and voltage does not move it

- Hot test (Measured, 27 to 28 November): case fans at 20%, the GPU heating the loop to about 40 C water. Every run at 8400 failed TestMem5 once the hotter stick passed about 43 to 44 C, whatever we changed: looser tWRRD_sg, tRTP and tRAS, and **XMP with every RAM setting on Auto**.
- Voltage did not help. VDD 1.60 V failed sooner (5:58 against 8:29). TX 1.40 V and VDDQ 1.55 V failed at the same point. SA 1.30 V failed before the sticks were warm.
- The research lead for heat was lower voltage. VDD 1.50 / VDDQ 1.45 V on the daily timings failed in 42 seconds at 30 C: those timings need 1.55 / 1.50 V.
- What worked was frequency: **DDR5-8000 with the same timings and voltages passed the full checkpoint hot**, hotter stick up to 47.25 C on 43.2 C water. It costs about 1.2 ns of latency and 2% of read bandwidth, and nothing in y-cruncher.
- Caveat: these hot runs had the GPU at a +3000 MHz memory offset and, except XMP, the tuned set at tREFI 65535. Both were later found to cost margin (next section and [results.md](results.md#27-to-28-november-after-the-move)). 8400 was not re-run hot after those fixes.

## A GPU memory overclock can fail the system RAM

- Measured, 28 to 29 November, on a shared loop with the RTX 5090 at full load and the same core curve every time: with a +3000 MHz graphics memory offset the system RAM failed TestMem5 three times out of three (at 6:26, 24:40 and 17:03).
  With the graphics memory at stock, and at +2000 MHz, the same RAM set passed the full 2.5-hour checkpoint. The DIMM and water temperatures matched within half a degree.
- So it is not heat. The mechanism is not proven: power delivery or electrical noise from the card are our suspects (Estimate). The GPU's own 3-hour warm test at +3000 on the same core curve ran clean, so a GPU stability test does not catch it either.
- Rule: **validate the RAM with the GPU loaded at the GPU settings you will actually use**, not at stock and not with the GPU idle.

## Keep the SMBus quiet

- The SPD hub on each DIMM sits on the board's SMBus, shared with the DIMM temperature sensors, the RAM lighting controller and the PMIC.
- Measured, 25 November: our tray app had started reading the DIMM temperatures over the SMBus the evening before. It paused while tests ran, but raced at their start, and our own logger read the same bus. A set that had failed in minutes, even cold, passed 60 minutes of the at-rest test with TestMem5 twice once the tray app's SMBus driver module was disabled. One change followed by passes; not proven as the cause.
- On 24 November checkpoint errors had also come right after screen wakes, when the tray app switched the RAM lighting over the same bus. Removing that path did not stop them, so that one was margin.
- On 27 November the kit vendor's own lighting service was found running since October, polling the DIMMs at every boot. It was stopped and disabled; the next hot run failed later than before, but still failed.
- What we do now: nothing reads or writes the DIMM SMBus during tests or daily use except our own read-only temperature logger, which also ran through every pass. The research recommends the BIOS option "SPD Write Disable", which blocks writes to the SPD hub; not yet set here. A lighting controller error is not a memory fault, but a stray write to the hub or PMIC could be (Estimate).

## The dg turnarounds stay on Auto

- tRDRD_dg and tWRWR_dg were on Auto (the live value is not shown in the export). 8 passed a 30-minute TestMem5 step on 24 November.
- Under the checkpoint load (the at-rest test beside TestMem5, GPU heat on), both 8 and 9 failed within 3 minutes, and 8 failed again in the winter steps on cold sticks (at 25:08). They stay on Auto.
