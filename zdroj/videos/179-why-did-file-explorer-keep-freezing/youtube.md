## Popis

```
In November 2026, Microsoft announced that File Explorer in Windows 11 had become substantially faster. It had finally found out why the program kept freezing, and the fix was surprising: work that might need the network or the disk was moved off the thread that runs the user interface. That is one of the first rules programmers learn.

This video explains what the UI thread is, why a window says "Not Responding" while the processor sits almost idle, why moving slow work to another thread is only the easy part, what Microsoft's Ian LeGrow said at Ignite about how that work got there in the first place, and where integrating with a cloud service turns into depending on it.

Sources: I. LeGrow and R. Seiler, Raising the Bar for Windows Quality, Microsoft Ignite 2026 (session BRK396 and its transcript); Windows Latest (2026); Windows Insider Blog (2025, 2026); Microsoft Learn, Preventing Hangs in Windows Applications; Microsoft Learn, Keep the UI thread responsive; Android Developers, ANRs; Microsoft Support, KB5095093 (2026); Microsoft Tech Community (2021).

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/why-did-file-explorer-keep-freezing/

CHAPTERS
00:00 Microsoft's good news
00:59 One thread for the interface
01:38 Not Responding
02:49 Why not just use another thread?
03:38 "Is that OneDrive file available?"
04:22 Loading, loading, loading
04:56 80% of the hangs
05:42 How did it get there?
07:03 Looking faster vs. being fixed
07:49 Integration or dependency
08:41 A rule, not a feature
09:40 The hundredth feature
```
