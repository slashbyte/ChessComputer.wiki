# The Idea
At first the task seemed like a piece of cake, build hardware, write code and bam! chess master!, but after I started doing preliminary research I soon realized, oh shit, this is complicated.

## Making it Simple
At the heart of any good chess machine there lays an engine, this engine dose most of the leg work, so I started there. online many great chess engines are available, So... should I make my own? no... for this project I picked [StockFish](https://stockfishchess.org/) as the brain of chess challenger. why? because its still in active development, its open source, there is support and depending on who you ask, its the highest rated chess engine available. Great, I found a chess engine, but how do I use it?

### Engine Trouble
StockFish is a UCI compatible chess engine, ok, whats that mean. It means you need a GUI or some other program to use it. Dramatic pause, or create a UCI adapter of your own. Honestly that's too much work, even for me, so I took the easy way out, I used this program called [polyglot](http://wbec-ridderkerk.nl/html/details1/PolyGlot.html). Now that dosn't mean I'm free and clear, polyglot is a UCI to win-board adapter, ok, what dose that mean?. It means I'm trading one engine communications protocol for another. But there are perks to polyglot. Polyglot keeps track of the game state, the board, the clock, and all of the other stuff I didn't want to program. Polyglot also offers opening books, I'm not sure if StockFish has that ability on its own, so that's another Win.

### Polyglot Issues
What polyglot doesn't do, It will not display the board state. It will not alert the user of a "check" state. If polyglot dose do this, I over looked it, documentation for polyglot is hard to come by. So... I "added" those features to polyglot. To clarify, polyglot **dose** keep track of the board state, you just can't retrieve it. Like wise, polyglot **dose** know if a side is in check, but it never alerts the user. Thankfully the code for polyglot was written very well and it was easy to plop a few lines in that would display this much needed information. Be warned, I'm pretty sure this broke "official" win-board protocol compatibility, but that's ok, we wont tell.

## Moving On
So thus far, we have.
- A working chess engine
- A way to use the engine efficiently

At this point in time, conceptually, this could actually work! I don't have to spend months learning about game theory  or alpha-beta pruning, or create an elaborate UCI wrapper that handles all of the "game stuff".