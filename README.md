### Welcome

I've been a professional computer programmer since the late '70s.
I read about UNIX and the C programming language and looked for a way to use them.
After purchasing a micro computer in the early '80s that included them, I was hooked.
And, now, so is most of the computing world.

C is: mature, stable and ubiquitous.
Often described as a portable assembly language,
C translates directly to processor instructions and is: fast, small and efficient.
Why program a computer in any other language?
Is C too close to the processor?

Below are collections of code.
Most I wrote, and published to allow me to use at companies I've worked with/for without losing my intellectual property.
The newest were written with assistance from Claude Code, and say so.

You will find a few repositories that take full advantage of the closeness (the callback parsers).
They have no dependencies (not even on the standard C library).
They are pure C functions that get down and dirty to rip through CSV, XML and JSON.

There is a repository that significantly simplifies multi-thread programming in C.
Exploiting POSIX threads, channels enable a style of programming that is common in newer programming languages.
And uncommon features, like lazy evaluation.
The Channel operations are modeled and checked with SPIN.

And, as C operations map to instructions, C structures organize memory for efficient access.
Processing rich information is possible but tedious, at best.
There is a much better language for handling data.
The [SQLite](https://sqlite.org) library is an indispensable tool for the C programmer.
Declarative programming for data rich C!
A couple more repositories marry the XML and JSON callback parsers with SQLite to provide DOM capabilities.

C is an imperative language.
Implementing dynamic execution is possible but tedious, at best.
There is a much better language for handling dynamic execution.
The [CLIPS](https://clipsrules.net) library is another indispensable tool for the C programmer.
Declarative programming for dynamic C!
There is a repository that marries data rich SQLite with dynamic CLIPS.

C's `if` is imperative, too.
The first one written orders all that follow, and a small change in requirements can reorder them all.
There is a much better language for decisions: a table, in a spreadsheet.
The [decisionTableCompiler](https://github.com/gdavidbutler/decisionTableCompiler) works out the order of the tests, minimizing the worse case depth.
Declarative programming for decisive C!

There are repositories of cryptographic pieces: hashes (RIPEMD, SHA-2 and SHA-3), signatures (Merkle Lamport), secret sharing (Shamir), erasure coding (Reed-Solomon) and compression (Huffman).
Most were written to fit a memory constrained 32 bit microcontroller.

Lastly, computers fail.
Memory goes bad, disks return the wrong bytes, networks lose things and someone may be trying to break in.
So run a program as several components, and meet a harder problem: a slow one can not be told from a dead one.
[asynchronousByzantineAgreementProtocols](https://github.com/gdavidbutler/asynchronousByzantineAgreementProtocols) implements, from the papers, a way for components to agree anyway.
[agreementChain](https://github.com/gdavidbutler/agreementChain) builds on it, and on the small pieces above.
Embed it in each of n components and the correct ones see the same messages in the same order, while up to t of them (n > 3t) are crashed, cut off or hostile, over a network that may be hostile, too.
No leader and no server in the middle.
A bad network can cost time, but it can not make two correct components disagree.
SQLite is here, too: an example VFS keeps a copy of a database on each of several hosts, with SQLite itself unchanged.

Enjoy!
