# Fault campaign report (`faults` job; 02_dv/dv/cocotb/faults/)

Faults injected into the flops of the cocotb builds through the model's VPI (--public-flat-rw), each run classified against the fault-free run of the same driver: **detected** (a sticky cause or the watchdog; the latency is the first cycle the cause was seen after the injection), **masked** (results bit-exact, no cause), **dangerous** (results wrong, no cause), **hang** (the run did not end; hang_detected when the watchdog or the fetch timeout fired). DC = detected / (detected + dangerous), masked faults (safe in this workload) excluded; the interval is the 95 % Wilson interval of that fraction. The FTTI budget (10 ms, 20,000,000 cycles at 2 GHz) exceeds every run, so every cause seen is within it.

## The core build (16 x 8 neo_core, NCHK = 4, workload C1)

Seed 298, 22578 of 25000 faults (20000 sampled over the flops, 5000 over the memory arrays) run by 4 workers in 4507.7 s (796.7 ms per fault); the fault-free run 1698 cycles (0.369 s); population 3403 flop elements, 47581 bits.

| Outcome | Faults |
| --- | --- |
| detected | 7880 |
| masked | 13940 |
| dangerous | 741 |
| hang_detected | 17 |
| hang | 0 |

The whole flop population, each fault weighted by its block's bits / its block's sample: DC 92.6 %, dangerous 3.1 % of all faults, masked 58.6 %.

**Flops**

| Block | Bits | Faults | Det. | Masked | Dang. | Hang det. / undet. | DC (95 % CI) | Dangerous of all (95 % CI) | Latency median / max (cycles) | First causes |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- | --- |
| neo_mac_core | 35240 | 13189 | 6136 | 6576 | 477 | 0 / 0 | 92.8 % (92.1 % .. 93.4 %) | 3.6 % (3.3 % .. 3.9 %) | 27 / 529 | array_abft 6136 |
| neo_core | 6331 | 2376 | 1 | 2374 | 1 | 0 / 0 | 50.0 % (9.5 % .. 90.5 %) | 0.0 % (0.0 % .. 0.2 %) | 2 / 2 | seq_err 1 |
| requant | 3368 | 1282 | 373 | 909 | 0 | 0 / 0 | 100.0 % (99.0 % .. 100.0 %) | 0.0 % (0.0 % .. 0.3 %) | 748 / 1665 | rq_err 299, rq_tbl_perr 74 |
| neo_core.macro | 617 | 251 | 0 | 251 | 0 | 0 / 0 | n/a (none dangerous or detected) | 0.0 % (0.0 % .. 1.5 %) | - |  |
| acc_bank | 601 | 252 | 96 | 155 | 1 | 0 / 0 | 99.0 % (94.4 % .. 99.8 %) | 0.4 % (0.1 % .. 2.2 %) | 927 / 1615 | acc_abft 89, seq_err 7 |
| core_seq | 412 | 175 | 67 | 95 | 0 | 13 / 0 | 100.0 % (95.4 % .. 100.0 %) | 0.0 % (0.0 % .. 2.1 %) | 2 / 1655 | seq_err 80 |
| act_feeder | 380 | 163 | 73 | 86 | 0 | 4 / 0 | 100.0 % (95.2 % .. 100.0 %) | 0.0 % (0.0 % .. 2.3 %) | 5 / 409 | ctrl_err 77 |
| neo_mac_core_v02 | 280 | 121 | 0 | 40 | 81 | 0 / 0 | 0.0 % (0.0 % .. 4.5 %) | 66.9 % (58.2 % .. 74.7 %) | - |  |
| neo_mac_core.abft_checker | 164 | 86 | 56 | 30 | 0 | 0 / 0 | 100.0 % (93.6 % .. 100.0 %) | 0.0 % (0.0 % .. 4.3 %) | 4 / 67 | array_abft 56 |
| acc_bank.abft_checker | 164 | 87 | 52 | 35 | 0 | 0 / 0 | 100.0 % (93.1 % .. 100.0 %) | 0.0 % (0.0 % .. 4.2 %) | 636 / 1563 | acc_abft 52 |
| wbuf_mem.macro | 8 | 26 | 12 | 14 | 0 | 0 / 0 | 100.0 % (75.7 % .. 100.0 %) | 0.0 % (0.0 % .. 12.9 %) | 20 / 361 | seq_err 12 |
| act_feeder.macro | 7 | 28 | 20 | 8 | 0 | 0 / 0 | 100.0 % (83.9 % .. 100.0 %) | 0.0 % (0.0 % .. 12.1 %) | 2 / 461 | ctrl_err 20 |
| acc_bank.macro | 6 | 23 | 19 | 4 | 0 | 0 / 0 | 100.0 % (83.2 % .. 100.0 %) | 0.0 % (0.0 % .. 14.3 %) | 2 / 19 | seq_err 19 |
| wbuf_mem | 3 | 24 | 16 | 8 | 0 | 0 / 0 | 100.0 % (80.6 % .. 100.0 %) | 0.0 % (0.0 % .. 13.8 %) | 1 / 39 | wbuf_ce 7, seq_err 6, wbuf_ue 3 |

**Memory arrays (the SRAM leaves' cells; a quota per block)**

| Block | Bits | Faults | Det. | Masked | Dang. | Hang det. / undet. | DC (95 % CI) | Dangerous of all (95 % CI) | Latency median / max (cycles) | First causes |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- | --- |
| wbuf_mem.sram | 99840 | 1120 | 378 | 742 | 0 | 0 / 0 | 100.0 % (99.0 % .. 100.0 %) | 0.0 % (0.0 % .. 0.3 %) | 469 / 1493 | wbuf_ce 378 |
| neo_core.sram | 88320 | 1130 | 0 | 1130 | 0 | 0 / 0 | n/a (none dangerous or detected) | 0.0 % (0.0 % .. 0.3 %) | - |  |
| act_feeder.sram | 32768 | 1122 | 0 | 941 | 181 | 0 / 0 | 0.0 % (0.0 % .. 2.1 %) | 16.1 % (14.1 % .. 18.4 %) | - |  |
| acc_bank.sram | 18432 | 1123 | 581 | 542 | 0 | 0 / 0 | 100.0 % (99.3 % .. 100.0 %) | 0.0 % (0.0 % .. 0.3 %) | 799 / 1678 | acc_abft 581 |

Left out of the population: 2-D array (not reachable through cocotb on Verilator 5.020): neo_core 1072 bits; array not reachable through cocotb 1.9's VPI layer in this build (common.py): neo_core 84 bits, requant 64 bits.

## The tile build (2 x 2 mesh of 16 x 8 tiles, workload M1)

Seed 299, 18394 of 24998 faults (20000 sampled over the flops, 4998 over the memory arrays) run by 4 workers in 13393.3 s (2909.7 ms per fault); the fault-free run 3864 cycles (1.391 s), watchdog window 7728 cycles; population 4289 flop elements, 64144 bits.

| Outcome | Faults |
| --- | --- |
| detected | 3885 |
| masked | 13988 |
| dangerous | 489 |
| hang_detected | 32 |
| hang | 0 |

The whole flop population, each fault weighted by its block's bits / its block's sample: DC 91.0 %, dangerous 2.3 % of all faults, masked 73.9 %.

**Flops**

| Block | Bits | Faults | Det. | Masked | Dang. | Hang det. / undet. | DC (95 % CI) | Dangerous of all (95 % CI) | Latency median / max (cycles) | First causes |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- | --- |
| neo_mac_core | 21848 | 4844 | 2250 | 2346 | 248 | 0 / 0 | 90.1 % (88.8 % .. 91.2 %) | 5.1 % (4.5 % .. 5.8 %) | 48 / 1986 | array_abft 2250 |
| tile_nic | 14192 | 3171 | 147 | 3003 | 17 | 4 / 0 | 89.9 % (84.4 % .. 93.6 %) | 0.5 % (0.3 % .. 0.9 %) | 883 / 7580 | crc_err 105, array_abft 31, lost_err 13 |
| neo_core | 6331 | 1462 | 14 | 1448 | 0 | 0 / 0 | 100.0 % (78.5 % .. 100.0 %) | 0.0 % (0.0 % .. 0.3 %) | 3 / 990 | seq_err 13, rq_err 1 |
| host_if | 3756 | 877 | 448 | 423 | 1 | 5 / 0 | 99.8 % (98.8 % .. 100.0 %) | 0.1 % (0.0 % .. 0.6 %) | 3 / 4 | ctrl_path_err 452, iso_err 1 |
| requant | 3368 | 747 | 191 | 556 | 0 | 0 / 0 | 100.0 % (98.0 % .. 100.0 %) | 0.0 % (0.0 % .. 0.5 %) | 1626 / 3536 | rq_err 191 |
| neo_tile | 3080 | 692 | 0 | 692 | 0 | 0 / 0 | n/a (none dangerous or detected) | 0.0 % (0.0 % .. 0.6 %) | - |  |
| sram_bank.macro | 2496 | 549 | 28 | 521 | 0 | 0 / 0 | 100.0 % (87.9 % .. 100.0 %) | 0.0 % (0.0 % .. 0.7 %) | 20 / 172 | ecc_ce 28 |
| neo_core.macro | 2468 | 585 | 0 | 585 | 0 | 0 / 0 | n/a (none dangerous or detected) | 0.0 % (0.0 % .. 0.7 %) | - |  |
| noc_router | 1904 | 449 | 30 | 405 | 1 | 13 / 0 | 97.7 % (88.2 % .. 99.6 %) | 0.2 % (0.0 % .. 1.3 %) | 191 / 6950 | parity_err 29, crc_err 10, lost_err 2 |
| tile_nic.macro | 1180 | 269 | 1 | 233 | 35 | 0 / 0 | 2.8 % (0.5 % .. 14.2 %) | 13.0 % (9.5 % .. 17.6 %) | 325 / 325 | crc_err 1 |
| tile_dma | 848 | 198 | 103 | 94 | 0 | 1 / 0 | 100.0 % (96.4 % .. 100.0 %) | 0.0 % (0.0 % .. 1.9 %) | 3 / 733 | ctrl_path_err 104 |
| acc_bank | 601 | 159 | 45 | 114 | 0 | 0 / 0 | 100.0 % (92.1 % .. 100.0 %) | 0.0 % (0.0 % .. 2.4 %) | 1250 / 3498 | acc_abft 38, seq_err 7 |
| core_seq | 412 | 111 | 40 | 69 | 0 | 2 / 0 | 100.0 % (91.6 % .. 100.0 %) | 0.0 % (0.0 % .. 3.3 %) | 3 / 3507 | seq_err 42 |
| act_feeder | 380 | 102 | 45 | 54 | 0 | 3 / 0 | 100.0 % (92.6 % .. 100.0 %) | 0.0 % (0.0 % .. 3.6 %) | 52 / 1829 | ctrl_err 48 |
| neo_mac_core_v02 | 280 | 78 | 0 | 35 | 43 | 0 / 0 | 0.0 % (0.0 % .. 8.2 %) | 55.1 % (44.1 % .. 65.7 %) | - |  |
| prog_mem | 264 | 72 | 3 | 68 | 1 | 0 / 0 | 75.0 % (30.1 % .. 95.4 %) | 1.4 % (0.2 % .. 7.5 %) | 1582 / 1740 | array_abft 2, prog_ce 1 |
| esm | 176 | 52 | 20 | 32 | 0 | 0 / 0 | 100.0 % (83.9 % .. 100.0 %) | 0.0 % (0.0 % .. 6.9 %) | 1 / 1 | iso_err 4, rq_err 3, crc_err 3 |
| mbist | 168 | 54 | 2 | 50 | 2 | 0 / 0 | 50.0 % (15.0 % .. 85.0 %) | 3.7 % (1.0 % .. 12.5 %) | 762 / 1523 | bist_fail 1, array_abft 1 |
| acc_bank.abft_checker | 164 | 52 | 25 | 27 | 0 | 0 / 0 | 100.0 % (86.7 % .. 100.0 %) | 0.0 % (0.0 % .. 6.9 %) | 1390 / 3344 | acc_abft 25 |
| neo_mac_core.abft_checker | 164 | 57 | 38 | 19 | 0 | 0 / 0 | 100.0 % (90.8 % .. 100.0 %) | 0.0 % (0.0 % .. 6.3 %) | 4 / 1729 | array_abft 38 |
| link_packer | 20 | 21 | 2 | 14 | 1 | 4 / 0 | 85.7 % (48.7 % .. 97.4 %) | 4.8 % (0.8 % .. 22.7 %) | 4773 / 6991 | watchdog 4, crc_err 2, lost_err 2 |
| sram_bank | 12 | 19 | 16 | 3 | 0 | 0 / 0 | 100.0 % (80.6 % .. 100.0 %) | 0.0 % (0.0 % .. 16.8 %) | 2 / 1778 | ecc_ue 8, ecc_ce 7, array_abft 1 |
| link_unpacker | 8 | 18 | 0 | 18 | 0 | 0 / 0 | n/a (none dangerous or detected) | 0.0 % (0.0 % .. 17.6 %) | - |  |
| wbuf_mem.macro | 8 | 17 | 6 | 11 | 0 | 0 / 0 | 100.0 % (61.0 % .. 100.0 %) | 0.0 % (0.0 % .. 18.4 %) | 300 / 1245 | seq_err 6 |
| act_feeder.macro | 7 | 18 | 11 | 7 | 0 | 0 / 0 | 100.0 % (74.1 % .. 100.0 %) | 0.0 % (0.0 % .. 17.6 %) | 7 / 1120 | ctrl_err 11 |
| acc_bank.macro | 6 | 22 | 12 | 10 | 0 | 0 / 0 | 100.0 % (75.7 % .. 100.0 %) | 0.0 % (0.0 % .. 14.9 %) | 4 / 1713 | seq_err 12 |
| wbuf_mem | 3 | 22 | 19 | 3 | 0 | 0 / 0 | 100.0 % (83.2 % .. 100.0 %) | 0.0 % (0.0 % .. 14.9 %) | 2 / 1030 | wbuf_ue 10, wbuf_ce 7, seq_err 2 |

**Memory arrays (the SRAM leaves' cells; a quota per block)**

| Block | Bits | Faults | Det. | Masked | Dang. | Hang det. / undet. | DC (95 % CI) | Dangerous of all (95 % CI) | Latency median / max (cycles) | First causes |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- | --- |
| sram_bank.sram | 638976 | 615 | 10 | 605 | 0 | 0 / 0 | 100.0 % (72.2 % .. 100.0 %) | 0.0 % (0.0 % .. 0.6 %) | 534 / 1420 | ecc_ce 10 |
| neo_core.sram | 88320 | 604 | 0 | 604 | 0 | 0 / 0 | n/a (none dangerous or detected) | 0.0 % (0.0 % .. 0.6 %) | - |  |
| tile_nic.sram | 79616 | 616 | 0 | 610 | 6 | 0 / 0 | 0.0 % (0.0 % .. 39.0 %) | 1.0 % (0.4 % .. 2.1 %) | - |  |
| wbuf_mem.sram | 59904 | 618 | 202 | 416 | 0 | 0 / 0 | 100.0 % (98.1 % .. 100.0 %) | 0.0 % (0.0 % .. 0.6 %) | 792 / 2594 | wbuf_ce 202 |
| act_feeder.sram | 32768 | 602 | 0 | 468 | 134 | 0 / 0 | 0.0 % (0.0 % .. 2.8 %) | 22.3 % (19.1 % .. 25.8 %) | - |  |
| acc_bank.sram | 18432 | 622 | 177 | 445 | 0 | 0 / 0 | 100.0 % (97.9 % .. 100.0 %) | 0.0 % (0.0 % .. 0.6 %) | 990 / 3491 | acc_abft 177 |

Left out of the population: 2-D array (not reachable through cocotb on Verilator 5.020): prog_mem 9984 bits, neo_core 4288 bits, tile_nic 4096 bits, noc_router 3360 bits; idle core (tiles other than the computing one): neo_core.sram 264960 bits, wbuf_mem.sram 179712 bits, act_feeder.sram 98304 bits, neo_mac_core 65544 bits, acc_bank.sram 55296 bits, neo_core 19245 bits, requant 10296 bits, acc_bank 1803 bits, core_seq 1236 bits, act_feeder 1140 bits, neo_mac_core_v02 840 bits, acc_bank.abft_checker 492 bits, neo_mac_core.abft_checker 492 bits, wbuf_mem.macro 24 bits, act_feeder.macro 21 bits, acc_bank.macro 18 bits, wbuf_mem 9 bits; array not reachable through cocotb 1.9's VPI layer in this build (common.py): neo_core 84 bits, requant 64 bits, noc_router 60 bits, tile_nic 8 bits.

## The comparator storage of drop 0.41 (item 2) in the sample

| Register | Faults | Detected | Masked | Dangerous | Hang | Latency max |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| feeder inb_q | 3 | 3 | 0 | 0 | 0 | 32 |
| feeder a0_q | 1 | 0 | 1 | 0 | 0 | - |
| feeder first_q | 1 | 1 | 0 | 0 | 0 | 3 |
| feeder first_oq | 2 | 1 | 1 | 0 | 0 | 3 |
| feeder addr_dq (copy) | 4 | 3 | 1 | 0 | 0 | 18 |
| activation buffer port-B latch | 46 | 31 | 15 | 0 | 0 | 1120 |
| core w_load_q | 1 | 1 | 0 | 0 | 0 | 990 |
| core d_w_load_q (copy) | 1 | 1 | 0 | 0 | 0 | 2 |
| core d_w_raddr_q (copy) | 2 | 0 | 2 | 0 | 0 | - |
| weight buffer port-B latch | 43 | 18 | 25 | 0 | 0 | 1245 |
| weight buffer ra0_q | 12 | 8 | 4 | 0 | 0 | 1030 |
| acc idx1 | 7 | 6 | 1 | 0 | 0 | 958 |
| acc fwd1 | 1 | 1 | 0 | 0 | 0 | 2 |
| acc idx1_n (copy) | 3 | 3 | 0 | 0 | 0 | 5 |
| acc rbq_n (copy) | 4 | 4 | 0 | 0 | 0 | 3 |
| accumulator port-B latch | 45 | 31 | 14 | 0 | 0 | 1713 |

The undetected faults' flops, grouped by block: `undetected.md` (1230 faults).
