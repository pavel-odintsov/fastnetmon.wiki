Both used with -O2 flags.

clang:
```bash
  1  [|||||||||||||||||||||||||||||||||||||||||||||          74.0%]     Tasks: 25, 11 thr, 47 kthr; 2 running
  2  [|||||||||||||||||||||||||||||||||||||||||||||          73.3%]     Load average: 2.37 1.41 1.26 
  3  [||||||||||||||||||||||||||||||||||||||||||||||         74.2%]     Uptime: 3 days, 01:41:54
  4  [||||||||||||||||||||||||||                             43.3%]
  Mem[|||||||                                         2457/32207MB]
  Swp[                                                    0/8190MB]

%Cpu(s): 65.6 us,  0.3 sy,  0.0 ni, 34.1 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
KiB Mem:  32980328 total,  2974452 used, 30005876 free,   142812 buffers
KiB Swap:  8387580 total,        0 used,  8387580 free,   316196 cached

  PID USER      PR  NI  VIRT  RES  SHR S  %CPU %MEM    TIME+  COMMAND                                                                        
21035 root      20   0  314m 5256 3340 S 261.1  0.0   3:20.86 fastnetmon  
```

gcc:
```bash
 1  [|||||||||||||||||||||||||||||||||||||||||||||||||||||||94.1%]     Tasks: 25, 11 thr, 47 kthr; 2 running
  2  [|||||||||||||||||||||||||||||||||||||||||||||||||||||||94.1%]     Load average: 2.41 1.64 1.36 
  3  [|||||||||||||||||||||||||||||||||||||||||||||||||||||||91.9%]     Uptime: 3 days, 01:43:29
  4  [||||||||||||||||||||||||||||                           44.7%]
  Mem[|||||||                                         2457/32207MB]
  Swp[                                                    0/8190MB]

top - 17:43:35 up 3 days,  1:43,  2 users,  load average: 2.54, 1.68, 1.37
Tasks:  72 total,   1 running,  71 sleeping,   0 stopped,   0 zombie
%Cpu(s): 81.0 us,  0.3 sy,  0.0 ni, 18.8 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
KiB Mem:  32980328 total,  2971848 used, 30008480 free,   142904 buffers
KiB Swap:  8387580 total,        0 used,  8387580 free,   313240 cached

  PID USER      PR  NI  VIRT  RES  SHR S  %CPU %MEM    TIME+  COMMAND                                                                        
21256 root      20   0  314m 5288 3376 S 323.7  0.0   1:37.27 fastnetmon    
```

- os: Debian 7 Wheezy
- gcc version 4.7.2
- clang version 3.0-6.2 