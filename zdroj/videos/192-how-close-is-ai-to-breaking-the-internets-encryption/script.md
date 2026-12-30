<!-- S01 -->
In November 2026, a rumour spread online.
One of the big AI labs, it said,
had quietly broken RSA,
one of the oldest locks
the internet still uses.

<!-- S02 -->
Elon Musk replied:
"I've heard this from a few people."
A well-known computer scientist wrote
that he was "virtually certain"
the labs were sitting on bombshells
for cryptography.

<!-- S03 -->
Then, on December 2nd,
the White House, the NSA and CISA
issued a joint statement.
American AI companies, it said,
had disclosed discoveries
that impact some cryptography
currently in use.

<!-- S04 -->
Which cryptography?
They didn't say.

<!-- S05 -->
So how close is AI
to breaking the internet's encryption?
Let's start with the part
we can actually measure.

<!-- S06 -->
In September 2026,
a public record fell.
A researcher using Claude,
Anthropic's AI model,
on Anthropic's computers,
cracked the biggest RSA number
ever cracked in public.

<!-- S08 -->
To see what that record means,
we need to see what RSA actually is.

<!-- S09 -->
Take two prime numbers
and multiply them together.
That's easy.
A phone does it for huge numbers
in a fraction of a second.

<!-- S10 -->
Now do it backwards.
Here's the product.
Find the two primes.

<!-- S11 -->
For 15, it's 3 times 5.
For a number with 617 digits,
nobody knows a fast way to do it.

<!-- S11b -->
Why does it have to be primes?
A prime can't be broken down
into smaller numbers multiplied together.
So the product of two big primes
comes apart in only one way:
back into those same two.
There's no small factor to find first.

<!-- S11c -->
And you can't just try them all.
The number of primes that size
is roughly a 1 followed by 305 zeros.
That's far more than there are atoms
in the whole universe.

<!-- S12 -->
That's the whole trick.
The big number is public.
The two primes stay secret.
Whoever knows them can sign as you
and read what was sent to you.

<!-- S13 -->
A 617-digit number like that
is called RSA-2048.
Keys this size are still in everyday use,
for example in many of the certificates
websites use to prove who they are.

<!-- S14 -->
So the most direct way to break RSA
is to split that public number
back into its two primes.
That's what the records are about.

<!-- S15 -->
People have been trying
for nearly fifty years.
And there's a running scoreboard:
a list of public challenge numbers,
each one bigger than the last.

<!-- S16 -->
In February 2020,
a team of six researchers
split a number 829 bits long.
It took the equivalent
of one computer core
running for 2,700 years,
spread across many machines.

<!-- S17 -->
Then nothing.
For six years,
that record stood.

<!-- S18 -->
On September 3rd, 2026,
it fell.
Eric Lu,
working with an AI agent called Devin,
split a number 862 bits long.

<!-- S19 -->
Sixteen days later,
it fell again.
Steve Weis, working with Claude,
split one 896 bits long.

<!-- S20 -->
Six years of nothing,
then two records in sixteen days,
both with AI.

<!-- S21 -->
If you just look at that,
it seems obvious where this is going.

<!-- S22 -->
But look at what the AI actually did.

<!-- S23 -->
Both records used the same method:
the general number field sieve.
It's the best way anyone knows
to split a big number,
and it has been since the 1990s.

<!-- S24 -->
Neither AI found a new one.
Lu wrote that there were
essentially no algorithmic advances.
Weis wrote that the work did not
meaningfully improve the method itself.

<!-- S25 -->
What the AI did was engineering.
It rewrote the software
to run on graphics chips
instead of ordinary processors.

<!-- S26 -->
Then it ran the job
in the gaps between other work,
on machines that would otherwise
have been sitting idle.

<!-- S27 -->
Weis used up to 2,048 chips,
for about ten days.
Lu's run would have cost
roughly $400,000 at market prices.

<!-- S28 -->
That's real progress.
In both cases, a researcher and an AI
adapted specialist software
for new hardware,
and broke a six-year-old record.

<!-- S29 -->
But it's the same old method,
running faster.
And faster runs into a wall.

<!-- S30 -->
Each extra bit
doesn't add a fixed amount of work.
The work grows much faster
than the number does.

<!-- S31 -->
Going from 896 bits to 1,024
makes the job roughly 30 times harder.
Lu estimated that splitting
a 1,024-bit number today
would cost about $30 million.

<!-- S32 -->
And going from 1,024 to 2,048,
the size that actually protects the web,
makes it roughly
a billion times harder again.

<!-- S33 -->
A billion times $30 million.
That's hundreds of times
the entire world economy.

<!-- S34 -->
Both researchers said it plainly.
Their records do not put
today's standard 2,048-bit keys at risk.

<!-- S35 -->
So by this measure,
AI isn't close at all.

<!-- S36 -->
But there are two catches.

<!-- S37 -->
The first is the old keys.
Weis wrote that his run shows
1,024-bit keys are now within reach
of many organisations
with data-centre-sized fleets
of graphics chips.

<!-- S38 -->
Those keys were retired years ago.
But retired isn't the same as gone.
Some old devices and systems
still use them,
and they can't always be updated.

<!-- S38b -->
If you still use a 1,024-bit key yourself,
say, an old SSH login key,
now is a good time to replace it.

<!-- S39 -->
In November 2026,
Google DeepMind reported
that AI agents had found new ways
to attack exactly those keys.

<!-- S40 -->
One went after how RSA signs things,
without splitting the number at all.
On paper, it made forging a signature
roughly 1,600 times cheaper,
in one particular setting.
Actually run, on a known test,
it cut the work
by about three and a half times.

<!-- S41 -->
The other did go after the numbers.
Once you're already splitting
many keys this size,
each extra one would be
about 30 times cheaper.
Again, only on paper.

<!-- S42 -->
Neither touches 2,048-bit keys.
But notice what changed.
This time, the AI didn't just
run an old method faster.
It came up with better maths.
On paper, at least.

<!-- S43 -->
And that's the second catch.

<!-- S44 -->
Everything we've measured so far
assumes the method stays the same.
Only the hardware improves.

<!-- S45 -->
Nobody has ever proved
that splitting big numbers is hard.
We only know that nobody
has found a fast way yet.

<!-- S46 -->
And we've been surprised before.

<!-- S47 -->
In 1977, the three inventors of RSA
set a challenge in Scientific American:
a message locked with a number
129 digits long.

<!-- S48 -->
One of them, Ron Rivest,
estimated that splitting
a number about that size would take
40 quadrillion years.

<!-- S49 -->
Seventeen years later,
it was done.

<!-- S50 -->
In 1994,
about 600 volunteers worked together.
The computing itself took eight months.
The hidden message read:
"The magic words are squeamish ossifrage."

<!-- S51 -->
Computers had got faster, yes.
But mostly, the method had changed.
The estimate didn't fail by a few bits.
It failed
because someone had a better idea.

<!-- S52 -->
So "how close"
can't really be measured in bits.
A better method
isn't a bit closer, or a bit further.
It either exists,
or it doesn't.

<!-- S53 -->
And this is where the rumour comes back.

<!-- S54 -->
The scientist who said
"virtually certain"
later added that the parts he was sure of
fell well short of a fast way
to factor large numbers.
A rumour, he wrote,
is a rumour is a rumour.

<!-- S55 -->
But on December 5th,
Anthropic and OpenAI
issued a joint statement.

<!-- S56 -->
Researchers at both companies,
working separately,
had found weaknesses
"in some of the cryptography
that protects the internet",
while testing models
that aren't public yet.

<!-- S56b -->
They had reported them
to the US government.
These were the discoveries
behind the December 2nd statement.

<!-- S57 -->
The weaknesses, they wrote,
"are in the underlying mathematics
and have always existed."

<!-- S58 -->
They said the findings
aren't an immediate threat to the public,
and that they don't affect
the new post-quantum standards,
which "rely on different math principles
that do not share the same weaknesses".

<!-- S58b -->
They didn't say
which cryptography is affected.
And they won't publish how they did it.

<!-- S59 -->
They did say one more thing.
Both companies are bringing forward
the move of their own systems
to post-quantum cryptography,
built to survive future quantum computers,
from several years away
to the first half of 2027.

<!-- S59b -->
Where do quantum computers come in?
In 1994, a mathematician called Peter Shor
found a fast way to split big numbers.
But it needs a large quantum computer,
and nobody has built one big enough yet.

<!-- S59c -->
Post-quantum cryptography means new locks,
built on different maths,
that no known method can pick quickly,
on any kind of computer.

<!-- S60 -->
None of that says RSA is broken.
It only tells us what the two companies
are doing with their own systems.

<!-- S63 -->
So, how close is AI
to breaking the internet's encryption?

<!-- S64 -->
By brute force,
impossibly far.
By a new idea,
nobody outside the labs knows.

<!-- S65 -->
So the real question isn't
how hard the lock is to pick today.
It's how fast we can change the locks,
once someone finds the idea.

<!-- S66 -->
So here's a question for you.
If a lab found a way
to break the encryption everyone uses,
should it publish the method,
or keep it secret?
Let me know in the comments.
