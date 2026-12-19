<!-- S01 -->
In 2005, a Boeing 777
was climbing out of Perth,
in Western Australia.

<!-- S02 -->
About eighteen minutes after take-off,
the screen in front of the pilots
showed them something impossible.

<!-- S03 -->
They were almost flying too fast.
And almost too slow to stay in the air.
At the same moment.

<!-- S04 -->
Then the nose came up,
and the plane began to climb.
The pilots hadn't asked for that.

<!-- S05 -->
By the top of that climb,
it had lost more than a hundred knots.

<!-- S06 -->
The wings were fine.
The engines were fine.
But one of its computers
was feeling movements
that weren't there.

<!-- S07 -->
So what does a plane do
when its computers disagree?

<!-- S08 -->
On a 777, the short answer is simple.
It asks three of them,
and takes the one in the middle.

<!-- S09 -->
Say you want to know
how high you are above the ground.
Two instruments say two hundred feet.
The third says five hundred.

<!-- S10 -->
Take the average,
and you get three hundred.
Nobody measured that,
and it's wrong.

<!-- S11 -->
Take the middle one,
and you get two hundred.
The broken instrument
could say five thousand,
and it still wouldn't matter.

<!-- S12 -->
The 777 does this
with the height above the ground.
And its three main flight computers
do it with each other.

<!-- S13 -->
Each one works out
how to move the controls.
Then they compare,
and the middle answer wins.

<!-- S14 -->
But a vote has a weak spot.
What if all three
make the same mistake?

<!-- S15 -->
So inside each of those computers,
there are three more.
They all do the same calculations,
but on three different kinds of processor.

<!-- S16 -->
That doesn't mean
three different sets of rules.
It means that a hidden flaw in one chip
shouldn't fool all three.

<!-- S17 -->
And what if one instrument has failed,
and the last two disagree?
Then there's no middle any more.

<!-- S18 -->
With the height above the ground,
the 777 throws both of them away.
It would rather have no number
than guess which one is right.

<!-- S19 -->
So that's the plan.
Ask three, take the middle,
and drop the one that's wrong.

<!-- S20 -->
It's a very good plan.
And these are two flights
where it wasn't enough.

<!-- S21 -->
Back to that 777.

<!-- S22 -->
Deep inside it was a unit
that measures how the plane is moving.
It had six sensors for acceleration,
so it could lose one and carry on.

<!-- S23 -->
In June 2001, it did lose one.
Sensor number five failed.
And it failed in an unusual way.
Most of them go silent.
This one kept shouting.

<!-- S24 -->
The unit noticed,
and stopped listening to it.
The fault was written down
in the plane's maintenance computer.

<!-- S25 -->
And the plane kept flying.
That was allowed.
It's what the spare sensors were for.

<!-- S26 -->
But every time the plane
was shut down and started again,
the unit started fresh.

<!-- S27 -->
And its software had a hidden flaw.
When it started up,
it never checked that note.

<!-- S28 -->
For four years,
nobody noticed that flaw.

<!-- S29 -->
Then, on that climb out of Perth,
sensor number six failed.

<!-- S30 -->
The unit did the right thing.
It dropped number six at once.

<!-- S31 -->
And it let number five back in.

<!-- S32 -->
It had caught the new fault,
and forgotten the old one.

<!-- S33 -->
The captain switched off the autopilot
and pushed the nose down.
Air traffic control helped the crew
check their height,
and their speed over the ground.

<!-- S34 -->
They flew back to Perth by hand,
and landed safely.

<!-- S35 -->
But it could have been worse.
And the reason it wasn't
is easy to miss.

<!-- S36 -->
Years earlier, the designers had added
one more check
to the main flight computers.

<!-- S37 -->
Before they used those movements,
they compared them
with a second, independent unit,
and took a middle value.

<!-- S38 -->
It was there in case the first unit
ever sent out nonsense.

<!-- S39 -->
Then came the analysis and the tests.
They showed that this kind of nonsense
could never happen.
The check wasn't needed any more.

<!-- S40 -->
The manufacturer left it in anyway.

<!-- S41 -->
It couldn't stop the plane climbing.
But the investigators said
it prevented something more severe.

<!-- S42 -->
The second flight was in 2008.
An Airbus A330, cruising
at thirty-seven thousand feet
over the Indian Ocean.

<!-- S43 -->
This one starts with a small vane
near the nose.
It measures the angle
at which the air meets the plane.

<!-- S44 -->
That angle matters a lot.
If it gets too steep,
the wings stop lifting.
That's called a stall.

<!-- S45 -->
So the A330 watches it all the time.
If the angle gets too high,
the flight computers
push the nose down by themselves.

<!-- S46 -->
There were three of those vanes,
feeding three separate units.
So you'd expect it
to take the middle value.

<!-- S47 -->
For most things, it did.
But not for this one.
And there was a good reason.

<!-- S48 -->
One vane is on the left.
The other two sit together on the right.
If the plane slips sideways,
those two can be wrong together.

<!-- S49 -->
It had happened in 1991, on a test flight
of the A330's sister plane.
The two on one side were wrong.
The one on its own was right.
And the computers rejected
the one that was right.

<!-- S50 -->
Here, the majority
couldn't always be trusted.

<!-- S51 -->
So the engineers wrote a different rule.
Use the average of one left
and one right.
And compare all three,
to see if any of them strays.

<!-- S52 -->
If one suddenly jumps,
don't believe it.
Hold on to the last good value
for one point two seconds.

<!-- S53 -->
If it's still wrong after a full second,
drop that unit
for the rest of the flight.

<!-- S54 -->
If it was only a blip,
it's gone by the time you look again.
So take the new values, and carry on.

<!-- S55 -->
That rule worked for almost sixteen years.
And on that day in 2008,
it worked again and again.

<!-- S56 -->
One of the three units
had started sending out spikes.
Short bursts of wrong numbers.
The other two were fine.

<!-- S57 -->
A spike came,
and the computers ignored it.
Another came,
and they ignored that too.

<!-- S58 -->
The flight recorder was too slow
to catch every reading.
So this next part comes from simulations
that matched what the plane did.

<!-- S59 -->
Then came a spike
that lasted less than a second.
Too short to get the unit dropped.
The computers held the old value,
and waited.

<!-- S60 -->
One point two seconds later,
they looked again.

<!-- S61 -->
And at exactly that moment,
there was another spike.

<!-- S62 -->
The real angle was about two degrees.
The spike said fifty.
But this time, nothing held it back.
The computers took the average,
and got twenty-six.

<!-- S63 -->
To them, the plane
was about to stall.
So they did what they were built to do.
They pushed the nose down.

<!-- S64 -->
The captain pulled back at once.
But for about two seconds,
nothing happened.

<!-- S65 -->
On this plane, the stick
only tells the computers what you want.
And for those two seconds,
they still thought a stall was coming.
So they overruled the captain.

<!-- S66 -->
Then that wrong number faded away,
and the plane listened again.
In all, it dropped
less than seven hundred feet.

<!-- S67 -->
But it was so sudden
that people without a seat belt on
were thrown against the ceiling.
At least a hundred and nineteen
were injured, twelve of them seriously.

<!-- S68 -->
Less than three minutes later,
it happened again, more gently.

<!-- S69 -->
And then the computers
did one more thing.

<!-- S70 -->
Each of them checks itself.
It does the same sums twice,
in two separate halves.
And during those dives,
the halves stopped matching.

<!-- S71 -->
So the system stepped down a level.
It kept flying,
but it switched off
some of its own protections.

<!-- S72 -->
Because that's the last part
of the answer.
When a plane can't be sure
of its own numbers,
it does less by itself,
and leaves more to the pilots.

<!-- S73 -->
The captain flew the rest by hand,
and landed at the nearest
suitable airport.

<!-- S74 -->
In more than twenty-eight million hours
of flying, on all the planes
that used that rule,
it's the only known case.

<!-- S75 -->
And look at those two halves again.
Different teams had written
their software.
But from the same specification.

<!-- S76 -->
Writing it twice can catch
a mistake in the code.
It can't catch
a gap in the rule itself.

<!-- S77 -->
So these two flights
went wrong in different ways.

<!-- S78 -->
The first computer forgot
a sensor it had already caught.

<!-- S79 -->
The second one caught the bad numbers,
again and again.
Then it gave its trust back
at the worst possible moment.

<!-- S80 -->
Both were fixed.
On the A330, that wait is gone.
Now, if a unit keeps jumping around,
it's dropped for the rest of the flight.

<!-- S81 -->
So, what does a plane do
when its computers disagree?
It compares them,
works out what it can trust,
and when it can't be sure,
it leaves more to the pilots.

<!-- S82 -->
Noticing that they disagree
is the easy part.
The hard part is deciding
who to stop trusting,
and when to trust them again.

<!-- S82b -->
Now imagine hunting for a bug
that shows up once
in millions of flying hours.

<!-- S82c -->
And you can't just try out a fix
in production,
because production is a plane in the air,
with people on board.

<!-- S83 -->
So here's a question for you.
When the pilot and the computer disagree,
who should have the last word?
Let me know in the comments.
