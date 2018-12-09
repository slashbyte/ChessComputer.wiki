# Hardware Design
Ok, I have an idea, but... whats it suppose to look like.
## Inspiration
**If "imitation is the sincerest form of flattery", then I'm totally fine.** What dose a chess computer look like? well it could look like anything! that's the problem! so I searched the web and found an old (out of copyright) chess computer of yesteryear. The _sexy_ [Fidelity Chess Challenger 7 Electronic Chess Computer](http://www.spacious-mind.com/html/chess_challenger_7.html)

![](http://spacious-mind.com/assets/images/fidelity_cc7_pic.gif)

Now we know what its going to look like (Too bad it wasn't open source).

## Design Criteria
* At-least 16 buttons
* on/off switch
* 4, 14 segment displays
* 2 LED's
* LIPO charger
* Boost converter
* USB port for charger

That's pretty much it, not too bad right? it gets complicated don't worry.

## Display
Ok, how do we drive 4, 14 segment displays? _A bunch of shift registers?_ **Wrong!**, too many chips and resistors! I like simple things. _How about a dedicated AVR to multiplex the segments._ **Wrong!**, but your getting warmer. _How about some obscure chip, that can't be found, that dose up to 128 PWMed LED's and key scanning._ BAM! thats it! I'm talking about the [HT16K33](http://www.holtekusa.com/displaydriver2.html). This is actually a great solution, if somebody other than the manufacturer sold the chip. [Adafruit dose](https://www.adafruit.com/product/1427), but you have to buy it on a board.

So there we have it, a chip to do both key scanning and display management, over i2c. I think that's the best part, two pins for 58 LED's and 16 tactile switches. My hats off to adafruit, its a very fine chip, and the dev board its paired with is open source.

## Powering The PI
The power management circuit, Now I had a heck of a time with this.
