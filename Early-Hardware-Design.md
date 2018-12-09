# Hardware
During the super early stages of R&D I had a vision of an arduino based chess computer that was super streamlined with fancy RGB LED's everywhere. This is not what I ended up with at all, here's why.

### Exploring Development Platforms 
The [Arduino Mega](https://store.arduino.cc/usa/arduino-mega-2560-rev3) is a based on the **ATmega2560**, with a clock speed of 16Mhz, super fast right? and 256k bytes of flash, with 8k bytes of SRAM. How am I going to fit StockFish on that? The answer is you can't, you just can't.... If you can, awesome!, but I can't. So the Mega is crossed off the list

After kicking around things in my head for a few days I hopped on google again. Guess what, they have a chess engine that runs on an 8 bit micro controller, its called [Micro-Max](http://home.hccnet.nl/h.g.muller/max-src2.html). Now H.G Muller did not write this to run on an AVR, but if you hack away at it, it dose, [AVR chess](https://hackaday.io/project/8705-chess-mate).

### New Direction
Well I guess Ill base the hardware on an arduino compatible chip and call it a day, **WRONG!** This is an avenue I pursued for a good week. What I ended up with was the following. The [Adafruit Feather M4](https://www.adafruit.com/product/3857), this rocks a **ATSAMD51 Cortex M4**, with a clock speed of 120Mhz, 512 KB flash, and 192 KB RAM. This was exactly the thing to run Micro-Max. Guess what, it did. but not the version mentioned above. I ported the original Mico-Max source to the M4 and included the hash tables, and it ran!, in fact it ran well. So then what happened? The bloated user interface code happened. After tinkering more, I pinned the M4 running Micro-Max against [Chess.com](https://www.chess.com/), I was disappointed, with the game play. The pore M4 just didn't have the "stuff". Porting StockFish to the Arduino seemed like a waste, and impossible. So I did the only thing I could, I gave up, this was no longer feasible.

### Un-Gives Up
After my week or two of giving up, I explored more hardware options. I was looking for the fastest most best-est development platform I could.
* [Nucleo](https://www.st.com/en/evaluation-tools/stm32-mcu-nucleo.html?querycriteria=productId=LN1847)
* [Raspberry Pi](https://www.raspberrypi.org/)
* [Maple](https://www.leaflabs.com/maple/)
* [Tinker Board](https://www.asus.com/us/Single-Board-Computer/Tinker-Board/) (Still have my eye on this one)

Since the "single board computers" were looking more attractive than a micro controller type development board. I went that direction. The single board computers had the speed and the space, but came with a big form factor. Not to mention they are pretty complicated little guys. If I was to design my own board, I needed to make sure I had access to the all the necessary information to do so.

## Final Decision
The Raspberry Pi, The cost was low, the schematic was available, great support base, pretty good specs, familiar operating system, all signs pointed to "YES". I still had one problem, the Raspberry Pi is kinda big, too big for a handheld device. After another afternoon of research I decided the [Raspberry Pi Zero](https://www.raspberrypi.org/products/raspberry-pi-zero/) was the best candidate. With its small form factor I decided it would be best to use it as a _module_ rather than cloning the design onto a custom PCB. This not only saves me time and headaches, but cost and mistakes down the road, its a very plug and play solution, one I'm glad I found.

### Thoughts and Concerns
* Designing user hardware for the Pi, I can mange this
* Power management for the pi, at a loss for the moment
* Software?... yeah.. software...