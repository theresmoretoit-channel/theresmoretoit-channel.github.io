## Popis

```
You try to delete a file. Windows says it is open in another program. It does not say which one.

That message is the visible end of a much stranger question: what does it actually mean to open a file? Because on another computer the same file, open in exactly the same way, deletes without complaining.

First, the useful part. Windows has known which program it is since 2009, and it will tell you — Resource Monitor, CPU tab, Associated Handles, type the filename. Nothing to install. People kept downloading a separate tool anyway, and they had a reason.

Then the mechanism. On Windows, opening a file means filling in two things, and the second one is a contract with everybody else: what may they do while I have this open? Microsoft's own documentation adds one line under the delete flag — delete access covers renaming too. Which is why the error is not called "file busy". It is called a sharing violation.

On Linux the same command just works, and the reason is stranger than it sounds. I made a five hundred megabyte log file, left one process holding it open, and deleted it. The directory listing shows nothing. The tool that measures the folder says zero. The tool that measures the disk says five hundred megabytes are still gone.

And then the turn I did not expect: Windows can do exactly the same thing. On NTFS it can ask for a POSIX-style delete, and Microsoft documents the result in the same words a Unix manual would use. Both systems can do both things. What differs is the default.

That difference is part of why Windows used to ask you to restart so often — Microsoft says so in the documentation for the tool built to avoid it. But it is not the whole reason, and Linux is not free of the problem either.

Full transcript, sources and translations: https://theresmoretoit-channel.github.io/videos/why-cant-windows-delete-a-file-in-use/

Chapters
0:00 The message everybody knows
0:29 Which program?
1:02 Windows already tells you
1:30 What you fill in when you open a file
2:16 FILE_SHARE_DELETE
2:41 A sharing violation
2:53 On Linux it just works
3:16 A name is not the file
3:48 Five hundred megabytes that vanish
4:34 Renaming, and one limit
5:36 Windows can do the same thing
6:31 Please restart your computer
7:03 The Restart Manager
7:38 But that is not the whole reason
8:16 What each choice costs
9:11 So what does it mean to open a file?

Subtitles are written for this video, not auto-generated. An American English audio track is available as a second audio track.

Music is generated procedurally for this channel.
```
