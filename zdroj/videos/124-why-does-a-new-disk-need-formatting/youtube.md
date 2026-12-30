## Popis

```
You buy a brand-new one terabyte drive and format it with ext4, the standard filesystem on many Linux computers. Before you've saved a single file, about seventeen gigabytes are gone. Nothing has been stored yet. So what's taking up all that space? And why does a drive need formatting in the first place?

This video builds the answer from the bottom up: what a drive actually offers a computer, what formatting adds on top of it, and what happens on the disk when you save one tiny file called hello.txt, when you delete it, and when the power cuts out halfway through saving.

Along the way: a notebook with a thousand pages, why a five-byte file takes up 4,096 bytes, why moving a huge file can be instant, why a deleted file can sometimes be recovered (and why that's less likely on an SSD), what a journal is for, and how ext4, NTFS and Btrfs make different choices about the same job.

The numbers come from formatting a 1 TB disk image with ext4 at its default settings (mke2fs 1.47.3). Other Linux distributions can use different defaults and get a slightly different figure.

Sources: Linux kernel documentation, ext4 Data Structures and Algorithms and the ext4 admin guide; e2fsprogs (mke2fs, dumpe2fs, debugfs); btrfs-progs documentation; Bairavasundaram et al. (2008), An Analysis of Data Corruption in the Storage Stack, USENIX FAST.

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/why-does-a-new-disk-need-formatting/

CHAPTERS
00:00 An empty disk that isn't
00:48 A pile of paper and a notebook
02:14 What's actually on the drive
03:10 Where did 17 GB go?
04:25 Saving hello.txt
05:01 Where the name lives
06:14 Deleting a file
07:09 Cut the power
07:51 Damage nobody reports
08:22 Same job, different choices
09:17 What's next
```
