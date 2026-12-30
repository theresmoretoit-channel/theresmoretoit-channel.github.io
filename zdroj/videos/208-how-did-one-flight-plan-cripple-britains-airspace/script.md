<!-- S01 -->
Just after half past eight
on a public holiday,
one flight plan arrived at a computer
in the south of England.

<!-- S02 -->
There was nothing wrong with it.
It was an ordinary airliner,
flying from Los Angeles to Paris.

<!-- S03 -->
Less than twenty seconds later,
the computer had stopped.
And so had its backup.

<!-- S04 -->
Those two machines processed
the flight plans
for the whole of British airspace.

<!-- S05 -->
An estimated seven hundred thousand
passengers were caught up
in what followed.

<!-- S06 -->
It wasn't a cyberattack.
And the airline had filed
everything correctly.

<!-- S07 -->
So how did one ordinary flight plan
cripple a whole country's airspace?

<!-- S08 -->
The answer starts with three letters.

<!-- S09 -->
When an airline plans a flight,
it writes the route
as a list of waypoints.
Points on the map,
each with a short code.

<!-- S10 -->
This route included DVL.
That's Devils Lake, in North Dakota.

<!-- S11 -->
But there's another DVL.
Deauville, on the coast of France,
more than three and a half thousand
nautical miles away.

<!-- S12 -->
That isn't as careless as it sounds.
Around the world,
more than three thousand waypoints
are thought to share a code
with another one.

<!-- S13 -->
The usual answer
is to keep them far apart.
If two points are on different continents,
nobody should confuse them.

<!-- S14 -->
But this flight was long enough
to go past both.

<!-- S15 -->
Now, the British system
had one job to do.
Take that long route,
and cut out the part
that crosses British airspace.

<!-- S16 -->
For that, it needed two points.
Where the plane comes in,
and where it goes out.

<!-- S17 -->
It had two lists to work with.
A short one,
the route as the airline had filed it.
And a long one,
the same route with extra points
filled in by a European system.

<!-- S18 -->
The way in was easy.
That point was on both lists.

<!-- S19 -->
The way out wasn't.
The exit point was only
on the long list.
That's allowed,
and the software knew what to do.

<!-- S20 -->
It tried the next point along.
That wasn't on the short list either.

<!-- S21 -->
So it tried the one after that.
DVL.
And there it was.

<!-- S22 -->
Except the one it was looking for
was in France.
And the one it had found
was in North Dakota.

<!-- S23 -->
According to the computer,
this plane was leaving Britain
hours before it got there.

<!-- S24 -->
And here, the software
did something sensible.
It didn't believe it.

<!-- S25 -->
Put yourself in its position.
You're holding a route
that can't be true,
and the next person to see it
is an air traffic controller.

<!-- S26 -->
You could guess.
But a wrong route on that screen
could be worse than no route at all.

<!-- S27 -->
You could skip it.
But there's a real plane
on its way,
and somebody has to know about it.

<!-- S28 -->
And there's a bigger worry.
What if the problem isn't this plan?
What if it's you,
and you're about to misread
every plan after it?

<!-- S29 -->
So it did what safety systems
are often built to do.
It stopped, and raised the alarm.

<!-- S30 -->
That's called failing safe.
And as far as safety goes, it worked.
No safety incidents were reported
as a direct result.

<!-- S31 -->
Then the backup took over.

<!-- S32 -->
It was a proper backup.
A separate machine,
in a separate room,
with its own power supply.

<!-- S33 -->
If the first one had caught fire,
this one was there to carry on.

<!-- S34 -->
But nothing had caught fire.
The backup was handed
the same flight plan.
It was running the same software.
And it came to the same conclusion.

<!-- S35 -->
So it stopped too.

<!-- S36 -->
And the plane that started all this?
According to its plan,
it was still somewhere over Canada,
about four hours from British airspace.

<!-- S37 -->
So, was there a gap in the software?
Yes. But it wasn't that nobody
had seen this coming.

<!-- S38 -->
The design documents
described this very case.
But in a long and complicated
piece of work,
that one step never made it
into the code.

<!-- S39 -->
There had also been a safety net.
Earlier versions had a separate check,
one that would have passed
this plan to a human.

<!-- S40 -->
In 2021, part of the code was rewritten,
and that check wasn't carried over.

<!-- S41 -->
And nothing seemed to be missing.
The new version got through
more than four hundred thousand
test flight plans.
Some of them even had duplicate codes.

<!-- S42 -->
In almost five years of real traffic,
the system handled
around fifteen million plans.

<!-- S43 -->
To fall into the gap,
a plan needed six things
to be true at once.

<!-- S44 -->
You've already seen them at work.
The same code twice,
once on each side of Britain.
The wrong one on the short list.
The right one missing from it.

<!-- S45 -->
Take away any one of the six,
and the plan goes straight through.
The same flight had flown before
without any trouble.

<!-- S46 -->
You can't test every route
a plane might ever fly.

<!-- S47 -->
But all of that only explains
the first twenty seconds.
The system was down
for almost six hours.

<!-- S48 -->
At first, controllers still had
what they needed.
The next four hours of flights
are always kept in store.

<!-- S49 -->
But flights change all the time.
So from the first minute,
that store was going out of date.

<!-- S50 -->
The engineers tried the obvious thing.
They restarted it.

<!-- S51 -->
But the same flight plan
was still waiting to be delivered.
Every time the system came back,
it was handed that plan again.
And it stopped again.

<!-- S52 -->
They had even paused the queue
of incoming plans.
But this one was sitting
in a different queue,
and nobody had spotted it there.

<!-- S53 -->
The specialist on call
tried to help from a distance.
When that didn't work,
it took an hour and a half
to get to the building.

<!-- S54 -->
Meanwhile, people were typing in
flight plans by hand.
They could manage
about sixty an hour.
The computer could do eight hundred.

<!-- S55 -->
So the only safe choice left
was fewer planes.
By one o'clock, the limit
for the whole of British airspace
was down to thirty flights an hour.

<!-- S56 -->
After about four hours,
they called the company
that had built the system.

<!-- S57 -->
It knew how those two queues
fitted together.
By its own estimate,
it had a solution
within half an hour.

<!-- S58 -->
They still didn't know
why this plan caused trouble.
They only knew
which message to move.

<!-- S59 -->
So they set it aside.
One flight plan.
And the rest began to flow.

<!-- S60 -->
Just before half past two,
the system was running again.

<!-- S61 -->
For passengers, it took longer.
The last rerouted journeys
weren't finished
until the following weekend.

<!-- S62 -->
Afterwards, an independent review said
the system should have been
better protected
against a plan like this one.
For example, by putting it to one side
and carrying on with the rest.

<!-- S63 -->
It also pointed at the backup.
With the same software
on both machines,
one gap could stop them both.

<!-- S64 -->
But that backup had been built
mainly for broken hardware.
And for that, it made sense.

<!-- S65 -->
Because there are two ways
for a machine to let you down.

<!-- S66 -->
It can break.

<!-- S66b -->
Then an exact copy saves you.

<!-- S67 -->
Or it can meet something
it doesn't understand.
And then an exact copy
won't understand it either.

<!-- S68 -->
That day, Britain didn't need
a second computer
that thought the same way.
What might have helped
was one that thought differently.

<!-- S69 -->
So here's a question for you.
When a system meets something
it doesn't understand,
should it stop,
or set it aside and carry on?
Let me know in the comments.
