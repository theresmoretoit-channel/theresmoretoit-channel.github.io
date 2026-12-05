<!-- S01 -->
Open almost any Windows computer
and look at its drives.
There is no drive A.
There is no drive B.
The list simply starts at C.

<!-- S02 -->
It's like that on a brand new laptop.
It's like that on a server
in a data centre.
It's probably like that
on the computer on your desk right now.
So where did A and B go?

<!-- S03 -->
The short answer is floppy disks.
When IBM launched its Personal Computer
in 1981, there was no hard disk at all.
Programs and files lived on floppy disks.

<!-- S04 -->
The machine could take two floppy drives.
The first was A.
The second was B.
One for your program, one for your data,
and you could copy from one to the other.

<!-- S05 -->
Then, in 1983, came the IBM PC XT,
with a ten megabyte hard disk built in.

<!-- S05a -->
And here's a detail most people miss.
The basic XT had just one floppy drive.
But DOS pretended there were two.
A and B pointed to the very same drive,
and to copy between two disks,
DOS simply asked you to swap them.

<!-- S05b -->
So the hard disk got the next letter.
C.

<!-- S06 -->
That's the story most people know.
And it explains 1983 perfectly.

<!-- S07 -->
What it doesn't explain
is why a laptop bought this year,
which has never seen a floppy disk
and never will,
still starts at C.

<!-- S08 -->
Floppy drives started disappearing
from new computers
more than twenty years ago.
So why didn't the letters move up?
Why are there letters at all?

<!-- S09 -->
And here's the strange part.
Windows itself
doesn't really believe in them.

<!-- S10 -->
To see where the letters came from,
we have to go back
before the IBM PC, to 1974.

<!-- S11 -->
That year, a programmer
called Gary Kildall
wrote an operating system
for small computers
built around Intel's 8080 chip.
He called it CP/M.

<!-- S12 -->
CP/M named its disk drives with letters.
The first drive was A, the second B,
and so on.
Type A:, and you were working
on the first drive.

<!-- S13 -->
By the end of the 1970s,
CP/M was the standard system
for business microcomputers,
and a large library of programs
grew up around it.

<!-- S14 -->
In 1980, Tim Paterson
at Seattle Computer Products
needed an operating system for the 8086.
CP/M for that chip was running late.

<!-- S15 -->
So he wrote his own,
and made it work like CP/M on purpose,
so that CP/M programs
could be moved over with little effort.

<!-- S16 -->
He called it QDOS:
the Quick and Dirty Operating System.

<!-- S17 -->
Microsoft bought it
and turned it into MS-DOS.
IBM offered it with its new PC in 1981,
as PC DOS.
Drive letters came along
with everything else.

<!-- S18 -->
So the first thing to know about DOS
is that it was built to be compatible
with something older.
Compatibility wasn't a burden
it picked up later in life.
It was there from day one.

<!-- S19 -->
Meanwhile, a different idea
had already been around for years.
Unix, born at Bell Labs
in 1969,
had no drive letters at all.

<!-- S20 -->
Everything hung from a single tree,
starting at one root.
A second disk didn't get a new name.
It was simply attached
somewhere inside the tree,
as if it were just another folder.

<!-- S21 -->
Linux and macOS still work this way.
Two different answers
to the same question,
and both are still with us.

<!-- S22 -->
So by 1983, the hard disk was C.
But that was only a convention.
Nothing in the hardware said
the hard disk had to be C.

<!-- S23 -->
In Japan, you can see the proof.
NEC's PC-98 computers
dominated the Japanese market
from the 1980s until the mid-1990s.
They ran their own version of MS-DOS,
and later of Windows.

<!-- S24 -->
On a PC-98, A wasn't kept for floppies.
Start the computer from a floppy,
and the floppy was A.
Start it from the hard disk,
and the hard disk was A.
The floppies came after it.

<!-- S25 -->
In the end, Japan switched too.
As the PC-98 gave way
to IBM-compatible PCs
in the late 1990s,
the hard disk became C there as well.

<!-- S25b -->
So C was never a law of nature.
It was just the next free letter
on one American computer.
The real question is why it stayed there.

<!-- S26 -->
And the answer is everything
that was written afterwards.

<!-- S27 -->
Through the 1980s and 1990s,
countless programs, installers
and scripts were written
by people who knew
that the hard disk was C.
So they wrote C: straight into the code.

<!-- S28 -->
Install yourself here.
Keep your settings there.
Look for this file
in the Windows folder on C.

<!-- S29 -->
Windows actually has a way
to ask where the system lives.
In Windows NT, a setting
called SystemDrive
has been there since the early 1990s.

<!-- S30 -->
But a program that never asks
still works perfectly,
as long as the answer is C.
And for nearly everyone, it was.

<!-- S31 -->
That's how a habit becomes a dependency.
Every program that assumed C
made it a little more expensive
for the system drive to be anything but C.

<!-- S32 -->
And when it wasn't C, things broke.
In the Windows XP years,
people who installed Windows
on a second partition
often ended up with it on D or E.

<!-- S33 -->
Windows itself coped.
Plenty of other software didn't.
Programs installed themselves
in the wrong place,
or couldn't find their own files.

<!-- S34 -->
Since Windows Vista,
when you install from a disc or USB stick,
the installer quietly avoids all that.
Whichever partition Windows goes onto,
Windows will see that partition as C.

<!-- S35 -->
In other words, Microsoft stopped
fighting the convention
and started enforcing it.

<!-- S36 -->
And the letters A and B?
They aren't forbidden.
Windows will let you give them
to almost any disk you like.
Some people quietly use B:
for their backup drive.

<!-- S37 -->
But on its own, Windows
still holds them for floppy drives,
just in case one turns up after all,
and gives every other disk
a letter from C onwards.

<!-- S38 -->
Now for the strange part.
In 1993, Microsoft released
a new operating system,
designed from the ground up.
Windows NT.

<!-- S39 -->
Every version of Windows since XP,
including the one you use today,
is built on it.
And deep inside NT,
disks don't have letters at all.

<!-- S40 -->
To the system itself,
your disk is a device
with a long, dull name,
something like
\Device\HarddiskVolume3.

<!-- S41 -->
And C:?
C: is just a shortcut.
A symbolic link,
kept in an internal list of names,
that points to that device.

<!-- S42 -->
It's there so that programs
expecting DOS-style paths
still find what they're looking for.
The letter isn't the disk.
It's a label stuck on the outside.

<!-- S43 -->
In a sense, C: is a costume.
Windows wears it
for programs written in the 1980s,
and for everything that copied them.

<!-- S44 -->
And because it's only a label,
Windows can do without it.
Since Windows 2000,
you can attach a disk inside a folder,
just like Unix does.
Partly because twenty six letters
simply weren't enough
for some machines.

<!-- S45 -->
It works.
But it never quite fits in.
Some software still assumes
that every disk has a letter.

<!-- S46 -->
Ask such a program how much space is left
in that folder,
and it looks at the start of the path.
It sees C.
So it reports the free space on C,
not on the disk it's actually writing to.

<!-- S47 -->
So why is your hard drive still called C?
Not because of floppy disks.
They only explain
where the letter came from.

<!-- S48 -->
It's still C because forty years
of software was written by people
who assumed it would be.
Keeping that promise
costs Microsoft almost nothing.
Breaking it would cost everyone something.

<!-- S49 -->
That's how old things survive
in computing.
Not because nobody could build
something better,
but because so much was built on top
that the old thing quietly became
part of the foundation.

<!-- S50 -->
Floppy drives are long gone.
But their places, A and B,
are still kept free,
like seats saved for guests
who stopped coming
a generation ago.

<!-- S51 -->
So here's a question for you.
Does any of your drives use A: or B:?
And have you ever had Windows installed
on a drive other than C:?
Let me know in the comments.
