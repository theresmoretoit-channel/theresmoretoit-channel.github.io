## Popis

```
On the 19th of July 2024, a security company called CrowdStrike sent out a routine update. Not a new program, just a small configuration file. Within hours, eight and a half million Windows computers had stopped on a blue screen. Airlines grounded flights and hospitals cancelled operations. And the mistake behind it was an ordinary one: the program expected twenty pieces of data, and the update gave it twenty-one. Your games make mistakes like that all the time, and they simply close. So why can't one program take over your computer, and why could this one?

This video goes through protection rings, the four privilege levels Intel introduced with the 80286 in 1982, why the numbering runs backwards, how the processor checks instructions and memory on every access, what a system call is and how many of them a browser makes, what happened to rings one and two, how Meltdown found a way through the wall, what the fix cost, why security software and game anti-cheat sit in ring zero anyway, and who gets to decide what goes in.

Sources: CrowdStrike, Channel File 291 Incident Root Cause Analysis (2024); Microsoft, Helping our customers through the CrowdStrike outage (2024); Microsoft Security, Windows security best practices for integrating and managing security tools (2024); Intel, 64 and IA-32 Architectures Software Developer's Manual, Volume 3; Schroeder and Saltzer, A Hardware Architecture for Implementing Protection Rings (Communications of the ACM, 1972); Google Project Zero, Reading privileged memory with a side-channel (2018); Red Hat, Speculative Execution Exploit Performance Impacts (2018); Riot Games, /dev/null: Anti-Cheat Kernel Driver (2020). System call counts are our own measurements with strace.

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/why-cant-one-program-take-over-your-computer/

CHAPTERS
00:00 Eight and a half million blue screens
01:01 When nothing stopped a program
01:36 Four rings, numbered backwards
02:29 The processor checks
03:28 Back to CrowdStrike
03:58 How does a browser save a file?
04:48 We counted the system calls
05:09 What happened to rings one and two?
06:58 Meltdown: a way through the wall
08:34 The fix and what it cost
09:12 Why was it in ring zero?
09:54 Anti-cheat in the kernel
10:26 So why can't one program take over?

IMAGE CREDITS
CrowdStrike BSOD at LGA — Smishra1, CC BY-SA 4.0
IBM PC 5150 — Ruben de Rijcke, CC BY-SA 3.0
80286 10MHz — Atsushi Nunome (Computer System Laboratory, Kyoto Institute of Technology), CC BY 4.0
Meltdown logo without text — Natascha Eibl, CC0
via Wikimedia Commons
Licences: creativecommons.org/licenses/by-sa/4.0, creativecommons.org/licenses/by-sa/3.0, creativecommons.org/licenses/by/4.0
```
