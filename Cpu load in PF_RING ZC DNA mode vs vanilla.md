ZC/DNA mode:
```bash
  1  [|||||||||||||||||||||                                    33.1%]     Tasks: 25, 7 thr; 3 running
  2  [|                                                         0.7%]     Load average: 0.05 0.09 0.07 
  3  [                                                          0.0%]     Uptime: 18 days, 03:43:40
  4  [                                                          0.0%]
  Mem[|||||||||||||||                                   2598/32207MB]
  Swp[                                                      0/8190MB]

  PID USER      PRI  NI  VIRT   RES   SHR S CPU% MEM%   TIME+  Command
57623 root       20   0  209M  8892  3624 S 35.0  0.0  0:03.57 ./fastnetmon
57627 root       20   0  209M  8892  3624 R 34.0  0.0  0:03.50 ./fastnetmon
```

top:
```bash
top - 00:08:35 up 18 days,  3:59,  2 users,  load average: 0.28, 0.33, 0.27
Tasks:  72 total,   1 running,  71 sleeping,   0 stopped,   0 zombie
%Cpu(s):  7.0 us,  0.8 sy,  0.0 ni, 92.3 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
KiB Mem:  32980328 total,  6749336 used, 26230992 free,   126896 buffers
KiB Swap:  8387580 total,        0 used,  8387580 free,  3959504 cached
```


```bash
Events: 39K cycles
 19.22%  [kernel]          [k] intel_idle
 12.79%  [ixgbe]           [k] wait_packet_function_ptr
  4.45%  [ixgbe]           [k] wake_up_pfring_zc_socket
  2.29%  [kernel]          [k] irq_entries_start
  2.23%  [kernel]          [k] __schedule
  2.21%  [kernel]          [k] fput
  2.00%  [kernel]          [k] __hrtimer_start_range_ns
  1.68%  [kernel]          [k] add_interrupt_randomness
  1.39%  [kernel]          [k] _raw_spin_lock_irqsave
  1.30%  [kernel]          [k] menu_select
  1.28%  [kernel]          [k] native_read_tsc
  1.22%  [kernel]          [k] __switch_to
  1.09%  [kernel]          [k] do_sys_poll
  1.07%  [kernel]          [k] tick_nohz_stop_sched_tick
  0.98%  [kernel]          [k] select_estimate_accuracy
  0.97%  [kernel]          [k] timerqueue_add
  0.93%  [kernel]          [k] select_task_rq_fair
  0.91%  [kernel]          [k] __pollwait
  0.88%  [kernel]          [k] copy_user_generic_string
```


Non ZC mode:
```bash
  1  [||||||||||||||||||||||||||||||||||||||||                 62.9%]     Tasks: 25, 7 thr; 2 running
  2  [|                                                         0.7%]     Load average: 0.03 0.08 0.07 
  3  [                                                          0.0%]     Uptime: 18 days, 03:44:10
  4  [|                                                         0.7%]
  Mem[|||||||||||||||                                   2669/32207MB]
  Swp[                                                      0/8190MB]

  PID USER      PRI  NI  VIRT   RES   SHR S CPU% MEM%   TIME+  Command
57640 root       20   0  159M  9848  4940 S 54.0  0.0  0:05.27 ./fastnetmon
57644 root       20   0  159M  9848  4940 R 54.0  0.0  0:05.17 ./fastnetmon
```

top:
```bash
top - 00:09:36 up 18 days,  4:00,  2 users,  load average: 0.10, 0.27, 0.25
Tasks:  72 total,   1 running,  71 sleeping,   0 stopped,   0 zombie
%Cpu(s):  5.7 us,  0.0 sy,  0.0 ni, 88.8 id,  0.0 wa,  0.0 hi,  5.5 si,  0.0 st
KiB Mem:  32980328 total,  6818404 used, 26161924 free,   126916 buffers
KiB Swap:  8387580 total,        0 used,  8387580 free,  3959584 cached
```

```bash
Events: 7K cycles
  8.12%  [ixgbe]           [k] ixgbe_poll
  5.81%  [kernel]          [k] intel_idle
  5.14%  [kernel]          [k] __inet_lookup_established
  4.90%  [kernel]          [k] skb_copy_bits
  4.14%  [pf_ring]         [k] copy_data_to_ring
  3.73%  [kernel]          [k] dev_gro_receive
  2.90%  [pf_ring]         [k] skb_ring_handler
  1.86%  [kernel]          [k] __alloc_skb
  1.82%  [kernel]          [k] virt_to_head_page
  1.76%  [pf_ring]         [k] add_skb_to_ring.isra.37
  1.68%  [kernel]          [k] irq_entries_start
  1.66%  [kernel]          [k] __netif_receive_skb
  1.50%  [pf_ring]         [k] parse_raw_pkt.part.18
  1.48%  [ip_tables]       [k] ipt_do_table
  1.18%  [kernel]          [k] ns_to_timespec
  1.16%  [kernel]          [k] add_interrupt_randomness
  1.15%  [kernel]          [k] __ip_append_data.isra.28
  1.15%  [kernel]          [k] ip_route_input_common
  1.14%  [kernel]          [k] ip_rcv
  1.14%  [kernel]          [k] tcp_v4_send_reset
  1.13%  [ixgbe]           [k] ixgbe_alloc_rx_buffers
```

1MPPS with ZC:
```bash
  1  [||||||||||||||||||||||||||||||||||||||||||||||||||||||||99.3%]     Tasks: 25, 7 thr; 2 running
  2  [||                                                       2.0%]     Load average: 0.48 0.14 0.08 
  3  [                                                         0.0%]     Uptime: 18 days, 19:47:05
  4  [                                                         0.0%]
  Mem[||||||||||||||                                   2604/32207MB]
  Swp[                                                     0/8190MB]

  PID USER      PRI  NI  VIRT   RES   SHR S CPU% MEM%   TIME+  Command
58496 root       20   0  210M 17108  3656 S 100.  0.1  0:48.35 ./fastnetmon
58500 root       20   0  210M 17108  3656 R 98.0  0.1  0:47.68 ./fastnetmon
```

1+ MPPS with ZC with disabled connection tracking:
```bash

  1  [|||||||||||||||||||||||||||||||||||||||                     59.2%]     Tasks: 25, 7 thr; 2 running
  2  [                                                             0.0%]     Load average: 0.59 0.35 0.22 
  3  [                                                             0.0%]     Uptime: 18 days, 20:09:20
  4  [                                                             0.0%]
  Mem[|||||||||||||||                                      2593/32207MB]
  Swp[                                                         0/8190MB]

  PID USER      PRI  NI  VIRT   RES   SHR S CPU% MEM%   TIME+  Command
58699 root       20   0  206M  4948  3612 R 58.0  0.0  1:39.98 build/fastnetmon
58695 root       20   0  206M  4948  3612 S 57.0  0.0  1:40.01 build/fastnetmon
```