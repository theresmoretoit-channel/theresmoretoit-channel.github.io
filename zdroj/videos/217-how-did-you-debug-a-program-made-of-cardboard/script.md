<!-- S01 -->
Around 1973, an engineer at IBM
wrote a computer program.
It was a first attempt.

<!-- S02 -->
The computer rejected it.
One comma was missing.

<!-- S03 -->
So the engineer, Dale Fisk,
took a sheet of paper,
wrote out that one line again,
this time with the comma,
and carried it down the hall.

<!-- S04 -->
There, a woman called Maria
typed the line into a machine
that cut holes in a piece of card.

<!-- S05 -->
The old card went in the wastebasket.
The new one went into the stack,
in exactly the same place.
And the stack went back
to the computer room, to wait.

<!-- S06 -->
All of that, for one comma.

<!-- S07 -->
Then the computer found
the next mistake.

<!-- S08 -->
In those first days,
Fisk got through two or three
corrections a day.

<!-- S09 -->
So how did you debug a program
made of cardboard?
And how much of that world
is still sitting on your screen?

<!-- S10 -->
Here is one line of code.
Eighty columns wide, twelve rows high.

<!-- S11 -->
Each column is one character.
One hole, or a few, in the right places,
and that's an A. Or a seven.
Or a comma.

<!-- S11b -->
The printed numbers name the rows.
For a seven, you punched the seven.

<!-- S11c -->
A letter took two holes.
One near the top chose a group.
The other chose a letter in that group.
First group, first letter: A.

<!-- S11d -->
And a comma took three.
Luckily, nobody had to remember that.
The machine did.

<!-- S12 -->
One card, one line.
A hundred lines, a hundred cards.
A full box held about two thousand,
and it was heavy.

<!-- S13 -->
One famous photograph shows
the control program
for an American air defence system.
Sixty-two thousand, five hundred cards.
About five megabytes.

<!-- S14 -->
And in FORTRAN, the big language
for science and engineering,
it mattered where on the card you were.

<!-- S15 -->
The first five columns
were for an optional label.
The sixth said, this continues
the card before.
Your actual code
started in column seven.

<!-- S16 -->
And it had to stop at seventy-two.
The last eight columns
were ignored completely.
Remember those eight.
They're about to save somebody's week.

<!-- S17 -->
But most programmers
didn't start with a card at all.
They started with a pencil.

<!-- S18 -->
You wrote your program on a paper form,
one character per box.
Then you handed it to somebody else.

<!-- S19 -->
Usually, that somebody was a woman.
Punching cards was seen
as clerical work,
so that's who was hired to do it.

<!-- S20 -->
Very often,
a second operator typed
the whole thing again,
on a machine that made no holes.
It only checked.

<!-- S21 -->
If the two versions matched,
the card got a small notch in its edge.
A test had passed,
and you could feel it with your thumb.

<!-- S22 -->
But that only proved
the card matched the paper.
A mistake on the paper
went straight through.

<!-- S23 -->
Unless you had Elaine Denniston.

<!-- S24 -->
From 1966, she punched cards
at the lab at MIT that wrote
the software for the Apollo missions.
She had no programming experience.

<!-- S25 -->
But she did notice things.
If there was a left parenthesis,
she thought, there should be
a right one somewhere.

<!-- S26 -->
So she went back to the engineers
and told them.

<!-- S27 -->
Those cards usually ran overnight,
and one mistake
could ruin the whole run.

<!-- S28 -->
Today, your editor
marks a missing bracket in red.
At MIT, the red line
was a person walking over to your desk.

<!-- S29 -->
And some mistakes
were much harder to see.
Take this line.

<!-- S30 -->
It tells the computer
to repeat something a hundred times.
Now change the comma to a full stop.

<!-- S31 -->
FORTRAN ignored spaces.
So this is no longer a loop.
The computer sees a new variable,
called DO10I,
and sets it to one point one.

<!-- S32 -->
No error message. No warning.
The program just runs,
and the answer is wrong.

<!-- S33 -->
There's a famous story
that this exact typo
destroyed a spacecraft, Mariner 1.

<!-- S34 -->
It didn't.
NASA's account has a different slip:
a small bar, missing
from above a letter in an equation.
Which isn't much more comforting.

<!-- S34b -->
But Fred Webb worked at NASA in 1963,
and remembered that very typo,
in a program that calculated orbits.

<!-- S34c -->
Its answers were close.
Just not close enough.
It took a colleague a couple of weeks
to find one dot.
And the program had already been used
for real space flights.

<!-- S35 -->
So, your cards are punched,
and you've checked them twice.
Now you can run your program.

<!-- S36 -->
Well... no.
Now you can put it on a counter.

<!-- S37 -->
In many places, you weren't allowed
anywhere near the computer.
There was a window,
with a tray marked in,
and a tray marked out.

<!-- S38 -->
An operator took the decks one by one,
fed them to the machine,
and put a pile of paper
in the other tray.

<!-- S39 -->
The first time, Fisk waited a while,
gave up, and went home.
The answer was there in the morning.
It was the missing comma.

<!-- S40 -->
And that was normal.
In 1963, a manual written at MIT
described how it worked
on most large computers.

<!-- S41 -->
Each bug, it said,
usually took several hours to remove,
if not a complete day.

<!-- S42 -->
Not because the bug was hard.
The machine might need seconds.
Most of the rest was waiting.

<!-- S43 -->
You may have heard
that this is where the software patch
comes from.
Paper glued over a wrong hole.

<!-- S44 -->
That really happened,
on the Harvard Mark I, in the 1940s.
The full story is in our video
about cookies and zombies.
But those programs were on paper tape.

<!-- S45 -->
With cards, it was easier
to make a new one.
A few people did plug a wrong hole.
But one person who used cards
for nineteen years
never saw it done.

<!-- S46 -->
Cards had one great advantage.
You could change a single line
without touching the others.
And one terrible weakness.

<!-- S47 -->
Nothing was holding them together.

<!-- S48 -->
Drop the box,
and every line of your program
is still there.
Just not in that order.

<!-- S49 -->
There were two defences.
The cheap one was a felt-tip pen.

<!-- S50 -->
You drew one diagonal line
across the top of the whole deck.
Any card in the wrong place
broke the line.

<!-- S51 -->
The proper one
was those eight empty columns.
The computer ignored them,
so you could number your cards there.

<!-- S52 -->
Then a sorting machine
could put them back in order,
one digit at a time.
A fast one did
a thousand cards a minute.

<!-- S53 -->
Fisk decided that numbering them
was too much work.
So a colleague told a story.

<!-- S54 -->
There was a programmer
who never numbered his cards,
and always left them in the machine
for other people to deal with.

<!-- S55 -->
So one day they put his real deck
safely on the floor.
And they waited for him
with a stack of blank ones.

<!-- S56 -->
As he walked in, somebody waved an arm,
and knocked the blank cards
all over the room.

<!-- S57 -->
He looked at the mess.
And then, in frustration,
he took a big kick
at the neat stack on the floor.

<!-- S58 -->
From then on,
Fisk numbered the cards.

<!-- S59 -->
So what finally killed
the cardboard program?
At that IBM lab,
it started with the secretaries.

<!-- S60 -->
The lab had a second computer,
which the programmers never used.
It was connected to typewriters,
and the secretaries
wrote documents on it.

<!-- S61 -->
They could change one word
in a long report
without typing it all again.
The programmers, down the hall,
were still throwing cards away.

<!-- S62 -->
Then that program moved
to the programmers' computer,
and somebody had an idea.
What if it pretended
to be the card reader?

<!-- S63 -->
It worked.
As far as the computer could tell,
the cards were still coming.
There just weren't any cards.

<!-- S64 -->
Fisk could change a line,
type a command, and run it.
No form, no cards,
no tray marked in.

<!-- S65 -->
And soon, no Maria.
Her job had been
to turn paper into holes.
Nobody needed holes any more.

<!-- S66 -->
So what really changed?
Not the mistakes.
We still forget the comma.

<!-- S67 -->
What changed is the price of one.
When every attempt costs half a day,
you check everything
before you let go of it.
When it costs a second,
you just try it and see.

<!-- S68 -->
And the cardboard never quite left.

<!-- S69 -->
IBM built screens
eighty characters wide,
so one line could hold one card.
Other manufacturers followed.

<!-- S70 -->
Open a terminal today,
and there's a good chance
it will still be eighty columns wide.

<!-- S71 -->
That's a piece of cardboard
from 1928.
You've just never seen the edges.

<!-- S72 -->
Fisk's deck sat on a shelf for a while.
Then it was carried
to the recycling bin.
Fisk wrote about feeling
"like a pallbearer at my own funeral."

<!-- S73 -->
So here's a question for you.
If every run of your program
cost you a day,
would you write better code?
Or just less of it?
Let me know in the comments.
