# Fault campaign report (`faults` job; 02_dv/dv/cocotb/faults/)

Faults injected into the flops of the cocotb builds through the model's VPI (--public-flat-rw), each run classified against the fault-free run of the same driver: **detected** (a sticky cause or the watchdog; the latency is the first cycle the cause was seen after the injection), **masked** (results bit-exact, no cause), **dangerous** (results wrong, no cause), **hang** (the run did not end; hang_detected when the watchdog or the fetch timeout fired). DC = detected / (detected + dangerous), masked faults (safe in this workload) excluded; the interval is the 95 % Wilson interval of that fraction. The FTTI budget (10 ms, 20,000,000 cycles at 2 GHz) exceeds every run, so every cause seen is within it.

## The core build (16 x 8 neo_core, NCHK = 4, workload C1)

Seed 314, 25000 of 25000 faults (20000 sampled over the flops, 5000 over the memory arrays) run by 4 workers in 2173.5 s (345.5 ms per fault); the fault-free run 1698 cycles (0.2 s); population 3403 flop elements, 47581 bits.

| Outcome | Faults |
| --- | --- |
| detected | 8712 |
| masked | 15431 |
| dangerous | 842 |
| hang_detected | 15 |
| hang | 0 |

The whole flop population, each fault weighted by its block's bits / its block's sample: DC 92.4 %, dangerous 3.1 % of all faults, masked 58.8 %.

**Flops**

| Block | Bits | Faults | Det. | Masked | Dang. | Hang det. / undet. | DC (95 % CI) | Dangerous of all (95 % CI) | Latency median / max (cycles) | First causes |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- | --- |
| neo_mac_core | 35240 | 14578 | 6747 | 7288 | 543 | 0 / 0 | 92.6 % (91.9 % .. 93.1 %) | 3.7 % (3.4 % .. 4.0 %) | 27 / 543 | array_abft 6747 |
| neo_core | 6331 | 2640 | 3 | 2636 | 1 | 0 / 0 | 75.0 % (30.1 % .. 95.4 %) | 0.0 % (0.0 % .. 0.2 %) | 3 / 9 | seq_err 3 |
| requant | 3368 | 1416 | 414 | 1002 | 0 | 0 / 0 | 100.0 % (99.1 % .. 100.0 %) | 0.0 % (0.0 % .. 0.3 %) | 781 / 1663 | rq_err 353, rq_tbl_perr 61 |
| neo_core.macro | 617 | 280 | 0 | 280 | 0 | 0 / 0 | n/a (none dangerous or detected) | 0.0 % (0.0 % .. 1.4 %) | - |  |
| acc_bank | 601 | 273 | 113 | 160 | 0 | 0 / 0 | 100.0 % (96.7 % .. 100.0 %) | 0.0 % (0.0 % .. 1.4 %) | 826 / 1629 | acc_abft 103, seq_err 10 |
| core_seq | 412 | 195 | 62 | 125 | 0 | 8 / 0 | 100.0 % (94.8 % .. 100.0 %) | 0.0 % (0.0 % .. 1.9 %) | 2 / 1153 | seq_err 70 |
| act_feeder | 380 | 182 | 91 | 84 | 0 | 7 / 0 | 100.0 % (96.2 % .. 100.0 %) | 0.0 % (0.0 % .. 2.1 %) | 8 / 716 | ctrl_err 98 |
| neo_mac_core_v02 | 280 | 141 | 0 | 49 | 92 | 0 / 0 | 0.0 % (0.0 % .. 4.0 %) | 65.2 % (57.1 % .. 72.6 %) | - |  |
| neo_mac_core.abft_checker | 164 | 93 | 69 | 24 | 0 | 0 / 0 | 100.0 % (94.7 % .. 100.0 %) | 0.0 % (0.0 % .. 4.0 %) | 3 / 48 | array_abft 69 |
| acc_bank.abft_checker | 164 | 93 | 45 | 48 | 0 | 0 / 0 | 100.0 % (92.1 % .. 100.0 %) | 0.0 % (0.0 % .. 4.0 %) | 1007 / 1663 | acc_abft 45 |
| wbuf_mem.macro | 8 | 28 | 15 | 13 | 0 | 0 / 0 | 100.0 % (79.6 % .. 100.0 %) | 0.0 % (0.0 % .. 12.1 %) | 20 / 145 | seq_err 15 |
| act_feeder.macro | 7 | 28 | 22 | 6 | 0 | 0 / 0 | 100.0 % (85.1 % .. 100.0 %) | 0.0 % (0.0 % .. 12.1 %) | 2 / 456 | ctrl_err 22 |
| acc_bank.macro | 6 | 27 | 21 | 6 | 0 | 0 / 0 | 100.0 % (84.5 % .. 100.0 %) | 0.0 % (0.0 % .. 12.5 %) | 3 / 35 | seq_err 21 |
| wbuf_mem | 3 | 26 | 22 | 4 | 0 | 0 / 0 | 100.0 % (85.1 % .. 100.0 %) | 0.0 % (0.0 % .. 12.9 %) | 1 / 46 | seq_err 10, wbuf_ue 6, wbuf_ce 6 |

**Memory arrays (the SRAM leaves' cells; a quota per block)**

| Block | Bits | Faults | Det. | Masked | Dang. | Hang det. / undet. | DC (95 % CI) | Dangerous of all (95 % CI) | Latency median / max (cycles) | First causes |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- | --- |
| wbuf_mem.sram | 99840 | 1250 | 432 | 818 | 0 | 0 / 0 | 100.0 % (99.1 % .. 100.0 %) | 0.0 % (0.0 % .. 0.3 %) | 510 / 1484 | wbuf_ce 432 |
| neo_core.sram | 88320 | 1250 | 0 | 1250 | 0 | 0 / 0 | n/a (none dangerous or detected) | 0.0 % (0.0 % .. 0.3 %) | - |  |
| act_feeder.sram | 32768 | 1250 | 0 | 1044 | 206 | 0 / 0 | 0.0 % (0.0 % .. 1.8 %) | 16.5 % (14.5 % .. 18.6 %) | - |  |
| acc_bank.sram | 18432 | 1250 | 656 | 594 | 0 | 0 / 0 | 100.0 % (99.4 % .. 100.0 %) | 0.0 % (0.0 % .. 0.3 %) | 779 / 1689 | acc_abft 656 |

Left out of the population: 2-D array (not reachable through cocotb on Verilator 5.020): neo_core 1072 bits; array not reachable through cocotb 1.9's VPI layer in this build (common.py): neo_core 84 bits, requant 64 bits.

## The tile build (2 x 2 mesh of 16 x 8 tiles, workload M1)

Seed 315, 24998 of 24998 faults (20000 sampled over the flops, 4998 over the memory arrays) run by 4 workers in 8889.0 s (1417.7 ms per fault); the fault-free run 3864 cycles (0.711 s), watchdog window 7728 cycles; population 4289 flop elements, 64144 bits.

| Outcome | Faults |
| --- | --- |
| detected | 5221 |
| masked | 19054 |
| dangerous | 672 |
| hang_detected | 51 |
| hang | 0 |

The whole flop population, each fault weighted by its block's bits / its block's sample: DC 91.2 %, dangerous 2.3 % of all faults, masked 74.0 %.

**Flops**

| Block | Bits | Faults | Det. | Masked | Dang. | Hang det. / undet. | DC (95 % CI) | Dangerous of all (95 % CI) | Latency median / max (cycles) | First causes |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- | --- |
| neo_mac_core | 21848 | 6607 | 3072 | 3204 | 331 | 0 / 0 | 90.3 % (89.2 % .. 91.2 %) | 5.0 % (4.5 % .. 5.6 %) | 46 / 1992 | array_abft 3072 |
| tile_nic | 14192 | 4301 | 204 | 4067 | 27 | 3 / 0 | 88.5 % (83.7 % .. 91.9 %) | 0.6 % (0.4 % .. 0.9 %) | 916 / 6440 | crc_err 154, array_abft 42, lost_err 16 |
| neo_core | 6331 | 1932 | 14 | 1917 | 0 | 1 / 0 | 100.0 % (79.6 % .. 100.0 %) | 0.0 % (0.0 % .. 0.2 %) | 3 / 5281 | seq_err 14, watchdog 1 |
| host_if | 3756 | 1157 | 579 | 566 | 3 | 9 / 0 | 99.5 % (98.5 % .. 99.8 %) | 0.3 % (0.1 % .. 0.8 %) | 3 / 349 | ctrl_path_err 586, iso_err 1, watchdog 1 |
| requant | 3368 | 1040 | 249 | 791 | 0 | 0 / 0 | 100.0 % (98.5 % .. 100.0 %) | 0.0 % (0.0 % .. 0.4 %) | 1635 / 3535 | rq_err 249 |
| neo_tile | 3080 | 953 | 1 | 952 | 0 | 0 / 0 | 100.0 % (20.7 % .. 100.0 %) | 0.0 % (0.0 % .. 0.4 %) | 2 / 2 | ctrl_path_err 1 |
| sram_bank.macro | 2496 | 777 | 48 | 729 | 0 | 0 / 0 | 100.0 % (92.6 % .. 100.0 %) | 0.0 % (0.0 % .. 0.5 %) | 19 / 166 | ecc_ce 48 |
| neo_core.macro | 2468 | 769 | 0 | 769 | 0 | 0 / 0 | n/a (none dangerous or detected) | 0.0 % (0.0 % .. 0.5 %) | - |  |
| noc_router | 1904 | 599 | 37 | 549 | 0 | 13 / 0 | 100.0 % (92.9 % .. 100.0 %) | 0.0 % (0.0 % .. 0.6 %) | 63 / 6392 | parity_err 37, crc_err 10, lost_err 3 |
| tile_nic.macro | 1180 | 381 | 1 | 342 | 38 | 0 / 0 | 2.6 % (0.5 % .. 13.2 %) | 10.0 % (7.4 % .. 13.4 %) | 36 / 36 | crc_err 1 |
| tile_dma | 848 | 280 | 169 | 108 | 0 | 3 / 0 | 100.0 % (97.8 % .. 100.0 %) | 0.0 % (0.0 % .. 1.4 %) | 3 / 1038 | ctrl_path_err 172 |
| acc_bank | 601 | 206 | 65 | 141 | 0 | 0 / 0 | 100.0 % (94.4 % .. 100.0 %) | 0.0 % (0.0 % .. 1.8 %) | 1314 / 3477 | acc_abft 56, seq_err 9 |
| core_seq | 412 | 149 | 56 | 81 | 0 | 12 / 0 | 100.0 % (94.7 % .. 100.0 %) | 0.0 % (0.0 % .. 2.5 %) | 3 / 2392 | seq_err 68 |
| act_feeder | 380 | 139 | 55 | 81 | 0 | 3 / 0 | 100.0 % (93.8 % .. 100.0 %) | 0.0 % (0.0 % .. 2.7 %) | 48 / 1994 | ctrl_err 58 |
| neo_mac_core_v02 | 280 | 109 | 0 | 49 | 60 | 0 / 0 | 0.0 % (0.0 % .. 6.0 %) | 55.0 % (45.7 % .. 64.1 %) | - |  |
| prog_mem | 264 | 105 | 1 | 101 | 0 | 3 / 0 | 100.0 % (51.0 % .. 100.0 %) | 0.0 % (0.0 % .. 3.5 %) | 6470 / 7615 | watchdog 3, ctrl_path_err 1 |
| esm | 176 | 78 | 25 | 53 | 0 | 0 / 0 | 100.0 % (86.7 % .. 100.0 %) | 0.0 % (0.0 % .. 4.7 %) | 1 / 2 | seq_err 3, bist_fail 3, watchdog 3 |
| mbist | 168 | 76 | 2 | 73 | 1 | 0 / 0 | 66.7 % (20.8 % .. 93.9 %) | 1.3 % (0.2 % .. 7.1 %) | 3 / 5 | bist_fail 2 |
| acc_bank.abft_checker | 164 | 74 | 35 | 39 | 0 | 0 / 0 | 100.0 % (90.1 % .. 100.0 %) | 0.0 % (0.0 % .. 4.9 %) | 1426 / 3409 | acc_abft 35 |
| neo_mac_core.abft_checker | 164 | 74 | 34 | 40 | 0 | 0 / 0 | 100.0 % (89.8 % .. 100.0 %) | 0.0 % (0.0 % .. 4.9 %) | 4 / 1635 | array_abft 34 |
| link_packer | 20 | 31 | 1 | 22 | 4 | 4 / 0 | 55.6 % (26.7 % .. 81.1 %) | 12.9 % (5.1 % .. 28.9 %) | 6710 / 7027 | watchdog 4, crc_err 1, lost_err 1 |
| sram_bank | 12 | 29 | 10 | 19 | 0 | 0 / 0 | 100.0 % (72.2 % .. 100.0 %) | 0.0 % (0.0 % .. 11.7 %) | 2 / 2 | ecc_ce 5, ecc_ue 5 |
| wbuf_mem.macro | 8 | 27 | 12 | 15 | 0 | 0 / 0 | 100.0 % (75.7 % .. 100.0 %) | 0.0 % (0.0 % .. 12.5 %) | 194 / 1020 | seq_err 12 |
| link_unpacker | 8 | 27 | 0 | 27 | 0 | 0 / 0 | n/a (none dangerous or detected) | 0.0 % (0.0 % .. 12.5 %) | - |  |
| act_feeder.macro | 7 | 27 | 18 | 9 | 0 | 0 / 0 | 100.0 % (82.4 % .. 100.0 %) | 0.0 % (0.0 % .. 12.5 %) | 3 / 1708 | ctrl_err 18 |
| acc_bank.macro | 6 | 27 | 14 | 13 | 0 | 0 / 0 | 100.0 % (78.5 % .. 100.0 %) | 0.0 % (0.0 % .. 12.5 %) | 3 / 329 | seq_err 14 |
| wbuf_mem | 3 | 26 | 18 | 8 | 0 | 0 / 0 | 100.0 % (82.4 % .. 100.0 %) | 0.0 % (0.0 % .. 12.9 %) | 2 / 1777 | wbuf_ce 8, wbuf_ue 6, seq_err 4 |

**Memory arrays (the SRAM leaves' cells; a quota per block)**

| Block | Bits | Faults | Det. | Masked | Dang. | Hang det. / undet. | DC (95 % CI) | Dangerous of all (95 % CI) | Latency median / max (cycles) | First causes |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- | --- |
| sram_bank.sram | 638976 | 833 | 12 | 821 | 0 | 0 / 0 | 100.0 % (75.7 % .. 100.0 %) | 0.0 % (0.0 % .. 0.5 %) | 477 / 1075 | ecc_ce 12 |
| neo_core.sram | 88320 | 833 | 0 | 833 | 0 | 0 / 0 | n/a (none dangerous or detected) | 0.0 % (0.0 % .. 0.5 %) | - |  |
| tile_nic.sram | 79616 | 833 | 0 | 817 | 16 | 0 / 0 | 0.0 % (0.0 % .. 19.4 %) | 1.9 % (1.2 % .. 3.1 %) | - |  |
| wbuf_mem.sram | 59904 | 833 | 268 | 565 | 0 | 0 / 0 | 100.0 % (98.6 % .. 100.0 %) | 0.0 % (0.0 % .. 0.5 %) | 881 / 3248 | wbuf_ce 268 |
| act_feeder.sram | 32768 | 833 | 0 | 641 | 192 | 0 / 0 | 0.0 % (0.0 % .. 2.0 %) | 23.0 % (20.3 % .. 26.0 %) | - |  |
| acc_bank.sram | 18432 | 833 | 221 | 612 | 0 | 0 / 0 | 100.0 % (98.3 % .. 100.0 %) | 0.0 % (0.0 % .. 0.5 %) | 1057 / 3548 | acc_abft 221 |

Left out of the population: 2-D array (not reachable through cocotb on Verilator 5.020): prog_mem 9984 bits, neo_core 4288 bits, tile_nic 4096 bits, noc_router 3360 bits; idle core (tiles other than the computing one): neo_core.sram 264960 bits, wbuf_mem.sram 179712 bits, act_feeder.sram 98304 bits, neo_mac_core 65544 bits, acc_bank.sram 55296 bits, neo_core 19245 bits, requant 10296 bits, acc_bank 1803 bits, core_seq 1236 bits, act_feeder 1140 bits, neo_mac_core_v02 840 bits, acc_bank.abft_checker 492 bits, neo_mac_core.abft_checker 492 bits, wbuf_mem.macro 24 bits, act_feeder.macro 21 bits, acc_bank.macro 18 bits, wbuf_mem 9 bits; array not reachable through cocotb 1.9's VPI layer in this build (common.py): neo_core 84 bits, requant 64 bits, noc_router 60 bits, tile_nic 8 bits.

## The comparator storage of drop 0.41 (item 2) in the sample

| Register | Faults | Detected | Masked | Dangerous | Hang | Latency max |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| feeder inb_dq (copy) | 1 | 1 | 0 | 0 | 0 | 14 |
| feeder a0_dq (copy) | 2 | 1 | 1 | 0 | 0 | 2 |
| feeder first_q | 1 | 1 | 0 | 0 | 0 | 3 |
| feeder first_dq (copy) | 2 | 2 | 0 | 0 | 0 | 4 |
| feeder first_doq (copy) | 3 | 3 | 0 | 0 | 0 | 51 |
| feeder addr_dq (copy) | 6 | 5 | 1 | 0 | 0 | 507 |
| activation buffer port-B latch | 55 | 40 | 15 | 0 | 0 | 1708 |
| core d_w_raddr_q (copy) | 9 | 5 | 4 | 0 | 0 | 881 |
| weight buffer port-B latch | 55 | 27 | 28 | 0 | 0 | 1020 |
| weight buffer ra0_q | 18 | 14 | 4 | 0 | 0 | 1777 |
| acc v1 | 1 | 1 | 0 | 0 | 0 | 2 |
| acc idx1 | 5 | 5 | 0 | 0 | 0 | 3 |
| acc fwd1 | 1 | 1 | 0 | 0 | 0 | 2 |
| acc v1_n (copy) | 2 | 2 | 0 | 0 | 0 | 2 |
| acc idx1_n (copy) | 5 | 5 | 0 | 0 | 0 | 1749 |
| acc fwd1_n (copy) | 2 | 1 | 1 | 0 | 0 | 2 |
| acc rbq_n (copy) | 6 | 4 | 2 | 0 | 0 | 737 |
| accumulator port-B latch | 54 | 35 | 19 | 0 | 0 | 329 |

The undetected faults' flops, grouped by block: `undetected.md` (1514 faults).
