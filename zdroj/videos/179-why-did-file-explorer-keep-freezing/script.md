<!-- S01 -->
In November 2026,
Microsoft had some good news
for Windows 11 users.
File Explorer, it said,
had become substantially faster.

<!-- S02 -->
The company had finally found out
why it kept freezing,
lagging, and showing
endless loading indicators.

<!-- S03 -->
And the fix?
A lot of the work that might need
the network or the disk
was moved off the thread
that runs the user interface.

<!-- S04 -->
Wait.
They were running those
on the user interface thread?

<!-- S05 -->
Apparently, yes.
Checking whether a file was available
on OneDrive could hold up
the very thread that draws the window
and responds to your clicks.

<!-- S06 -->
For most programmers who build
graphical applications,
this is one of the first rules
they ever learn.

<!-- S07 -->
So how does one of the largest
software companies in the world
end up fixing it in 2026,
in one of its most used programs?
And why isn't the fix as simple as
"just use another thread"?

<!-- S08 -->
Let's start with the basics.
Most graphical applications
have one main thread
for the user interface.

<!-- S09 -->
It handles mouse clicks,
keyboard input and window events,
and it keeps what you see
on the screen up to date.

<!-- S10 -->
You click on a folder.
The application has to notice the click,
open the folder, show its contents,
and stay ready for whatever you do next.

<!-- S11 -->
All of that goes through the UI thread.
And a thread can only do
one thing at a time.

<!-- S12 -->
If it starts waiting for something slow,
it can't respond to your mouse
while it waits.
The window is still there,
but it stops reacting.

<!-- S13 -->
You click.

<!-- S13b -->
Nothing happens.

<!-- S13c -->
You click again.

<!-- S13d -->
Still nothing.

<!-- S14 -->
After about five seconds,
Windows decides
the window isn't responding,
and says so in its title bar.

<!-- S15 -->
Your processor might be almost idle.
Your SSD might be perfectly fine.
It doesn't matter.
The one thread that talks to you
is busy waiting.

<!-- S16 -->
That's why one of the first rules
of building a graphical interface is:
never make the UI thread wait
for anything that might be slow.

<!-- S17 -->
A slow disk. A network drive.
A remote server. A large calculation.
That work belongs somewhere else,
in a background thread,
or behind an asynchronous call.

<!-- S18 -->
Whether you started with C++ Builder,
Qt, or an Android app,
you ran into this rule early.

<!-- S19 -->
Android even watches for it.
If an app's main thread doesn't respond
to input for about five seconds,
the system offers to close the app.

<!-- S20 -->
Because users don't care
how important the work is.
If a click doesn't do anything,
the application feels broken.

<!-- S21 -->
So why not simply move
all the slow work to another thread
and be done with it?

<!-- S22 -->
Because the background thread
can find the answer,
but it can't just reach into the window
and change it.
It has to hand the result back
to the UI thread.

<!-- S23 -->
And by the time the answer arrives,
it may no longer be needed.
You might already be
in a different folder.
The program has to notice that,
and throw the old answer away.

<!-- S24 -->
Meanwhile, the interface
has to show something.
A placeholder. A spinner.
A menu item that says "loading".

<!-- S25 -->
Moving work to another thread
is the easy part.
The hard part is designing
for the moment
when you don't know the answer yet.

<!-- S26 -->
Keep that in mind,
because that's exactly
where File Explorer struggled.

<!-- S27 -->
The explanation came from Ian LeGrow,
Microsoft's corporate vice president
for the core of Windows,
answering questions at Microsoft Ignite.

<!-- S28 -->
One example was a question
Explorer kept asking.
In LeGrow's words:
"Oh, is that OneDrive file
available or not?
I'll do a network check."

<!-- S29 -->
Think about what that means.
You open a folder.
Some of the files in it
may only exist in the cloud.

<!-- S30 -->
Finding out might need the network.
And if that check runs on the UI thread,
the whole window waits for the answer.

<!-- S31 -->
LeGrow also mentioned disk checks
and other operations
that might have to touch
storage or the network.

<!-- S32 -->
The same thing happened
in the right-click menu.
Some of its items
would say "loading, loading,
loading, loading",
because they were fetching things
from the network.

<!-- S33 -->
As the tech site Windows Latest
described it,
the menu grew
and shifted under the cursor
as those items filled in,
so people clicked the wrong item.

<!-- S34 -->
That's the hard part from earlier.
The menu appeared
before it knew what was in it,
and then rearranged itself
under your hand.

<!-- S35 -->
It's not just slow.
It's unpleasant to use.

<!-- S36 -->
LeGrow described the fix
as a hygiene sweep.
A lot of the things that might need
the network or a disk check
were moved off onto separate threads.

<!-- S37 -->
Microsoft says this got rid of
about eighty per cent
of the hang-causing things in Explorer.

<!-- S38 -->
Notice what that number means.
It doesn't mean Explorer
is eighty per cent faster.
It means eighty per cent
of the causes of hangs
are gone.

<!-- S39 -->
So some hangs remain.
And so far, nobody outside Microsoft
has measured
how much it actually helps.

<!-- S40 -->
Still, look at what the fix is.
Not a new rendering engine.
Not a new file system.
It's moving slow work off the thread
that keeps the window alive.

<!-- S41 -->
So how did that work
end up there in the first place?
We don't have to guess.
LeGrow said it directly:

<!-- S42 -->
"What happened over time
was things got added to the UI thread
that shouldn't have been there."

<!-- S43 -->
Over time.
Nobody sat down and decided
to make the interface
wait for the network.

<!-- S43b -->
A company with this much money
and experience
didn't simply forget a rule
that beginners learn early on.
It drifted away from that rule,
one small addition at a time.

<!-- S44 -->
File Explorer has decades of history.
It isn't just a window
showing the files on your SSD.

<!-- S45 -->
It deals with network locations,
cloud storage, previews,
file details and context menus,
and many other parts of Windows.

<!-- S46 -->
Each of those was added
by someone, at some point,
and each addition
probably looked harmless on its own.

<!-- S47 -->
A shortcut is taken.
A dependency becomes permanent.
A component that started simple
ends up responsible
for ten unrelated things.

<!-- S48 -->
One component calls another.
That one asks something else.
And somewhere down the chain,
an innocent-looking call
waits for the network.

<!-- S49 -->
Everything still works
most of the time,
so nobody wants to risk
touching it.

<!-- S50 -->
And people did notice.
In 2021, before Windows 11 was even out,
a tester on Microsoft's own forums
said OneDrive folders in Explorer
took ages to open,
and sometimes froze.

<!-- S51 -->
Microsoft did try
to make Explorer feel faster.
In 2025, it started testing
loading Explorer in the background,
before you even open it.
And in June 2026,
an update sped up its launch.

<!-- S52 -->
That makes the window appear sooner.
But it doesn't help
when you right-click a file,
and a menu item goes looking
for something on the network.

<!-- S53 -->
There's a difference
between making an application
look faster,
and fixing the reason
it keeps getting stuck.

<!-- S54 -->
And this is where it gets
more interesting than threads.
There's nothing wrong with
File Explorer knowing about OneDrive.

<!-- S55 -->
Showing a little cloud icon
next to a file is integration.
That's what you'd expect
from a modern file manager.

<!-- S56 -->
The problem starts
when whether OneDrive answers
decides whether Explorer
can answer you.
That's not integration any more.
That's dependency.

<!-- S57 -->
A file manager can work
with a cloud service.
It shouldn't need that service
just to open a folder,
or show a menu.

<!-- S58 -->
Ask the cloud, by all means.
But don't wait for it.
Show what you already know,
and fill in the rest
when the answer arrives.

<!-- S59 -->
If the network is slow,
the cloud icon can appear
a moment later.
The window shouldn't.

<!-- S60 -->
So the real problem
wasn't that Microsoft
didn't know how to make
File Explorer fast.

<!-- S61 -->
It makes Windows,
the tools people use
to build Windows applications,
and the documentation
that tells them
not to block the UI thread.

<!-- S62 -->
The problem was that
a basic engineering rule
wasn't consistently enforced
as the software evolved.

<!-- S63 -->
A responsive interface
shouldn't be something you announce
as a performance improvement.
It should be a requirement
that every new feature has to meet.

<!-- S64 -->
Sometimes the best improvement
isn't another feature.
Not another assistant,
another recommendation panel,
or another redesigned menu.

<!-- S65 -->
Sometimes it's simply making sure
that when someone clicks a folder,
the application doesn't spend
the next three seconds
waiting for the network.

<!-- S66 -->
Microsoft says
it has now done much of that for Explorer.
If it holds up, that's good news.
We'll see how it feels
once it reaches everyone.

<!-- S67 -->
But the lesson is bigger
than one file manager.
Software doesn't stay good
just because each feature works.
It stays good when the rules
apply to the hundredth feature
as much as to the first.

<!-- S68 -->
So here's a question for you.
Which program on your computer
still freezes when it shouldn't,
and what do you think
it's waiting for?
Let me know in the comments.
