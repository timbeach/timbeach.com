# Installing Aegix Linux on a Dead Possum

![Worn paperback cover: Installing Aegix Linux on a Dead Possum, a woodcut possum with a screwdriver to the circuit board on its back](pix/dead-possum.jpeg)

In 2013, Google built a laptop that made no sense. Chromebooks were the $249 machines you bought for a kid or a kiosk, little plastic things that ran a browser and nothing else. Then Google announced the Chromebook Pixel: aluminum body, a touchscreen sharper than anything Apple was shipping, a glowing lightbar on the lid for no reason except joy, and a price of $1,299. The whole internet said the same thing: who is this for?

Me. It was for me. Around 2014 I found one on eBay for $600 and could not click Buy It Now fast enough. That screen was the whole argument: 2560 by 1700 pixels packed into 12.85 inches, 239 pixels per inch, at a time when most laptops were shipping grainy 1366 by 768 panels. You could not find a screen like that on a laptop at any price, and here it was on a weird one nobody wanted.

There was one catch, and it was a big one. The Pixel was built to run ChromeOS and only ChromeOS, and Google put an expiration date on that arrangement. Updates for this machine ended in 2020. The hardware was built like a bank vault and the software had a "best by" sticker. After that date it would still power on, still glow, still have the best screen in the room, and be useless for the modern web.

So, like many of these machines, mine went on to a second life running Linux, and lived it quietly for years. Until one night, an update went sideways, and the possum rolled over and played dead.

## An old joke about a badger

In April 2004, the speculative fiction magazine Strange Horizons published a piece by Lucy A. Snyder called "Installing Linux on a Dead Badger: User's Notes." It was written deadpan, in the exact voice of a geek how-to guide, except the hardware was roadkill. It made the rounds on Slashdot the next day and became a whole genre: fake O'Reilly book covers about installing Linux on anything sufficiently cursed. I loved that meme with my whole heart.

Here's the thing about the joke that makes it immortal: it is barely a joke. Linux people really are like this. Show us any object with a processor in it, no matter how dead, hostile, or weird, and somewhere a volunteer is already writing the installation notes.

Which brings me back to my Pixel. A badger that is dead is dead. But a possum that looks dead is running a very convincing program called thanatosis: eyes glazed, body limp, faint smell of decay, all of it theater, all of it reversible. As I learned over one long evening, my Pixel was not a dead badger. It was a possum.

## The scary screen

A normal computer, when you turn it on, goes looking for an operating system and runs whatever it finds. The Pixel does not trust you like that. Google designed it to verify every piece of software in the boot chain, and if anything looks nonstandard, it stops at a big warning: "OS verification is OFF." Below that, in smaller type, it offers to helpfully "restore" your computer. Helpfully, here, means erase.

Living with Linux on this machine always meant living with that screen. Every boot, you press a secret key combination within a window of about one second, or nothing happens. Press the wrong key, the one the screen actually suggests, and it wipes your disk. It is a doorman who only lets you in if you ignore everything he says.

After the failed update, even the secret knock stopped working. Power on: warning screen. Press the magic keys: nothing. Wait: nothing. Remove the USB stick: black screen, one thin white line at the top, like a flatline on a heart monitor. By every outward sign, dead.

Eyes glazed. Body limp. Faint smell of decay.

## Poking the possum

The revival ran in stages, and the first one was humbling: to move forward, I had to go backward. Google still hosts the final recovery image for this machine, a complete copy of ChromeOS as it shipped in late 2018. Write it to a USB stick, hold down the recovery keys, and the Pixel reinstalls its original factory brain. Twenty minutes later I was staring at a ChromeOS welcome screen that had not been touched since before the pandemic, like opening a time capsule and finding the air still inside.

For about ninety seconds I wondered whether to just keep it. Could this still be a Chromebook? Then I remembered: no security updates since 2020, a browser frozen in amber, and the modern web slowly closing its doors to it, one certificate at a time. A museum piece. Lovely, and a dead end.

The real fix was deeper. All of the Pixel's suspicion, the warning screen, the verification, the booby-trapped keys, lives in its firmware, the tiny program that wakes the machine up before any operating system exists. And here is where the story turns from a repair into something better: a man who goes by MrChromebox has spent years building and maintaining free replacement firmware for old Chromebooks. Not a company. A person, with a website and a shell script, keeping hundreds of models of abandoned hardware alive because somebody should.

His firmware does not patch Google's rules. It removes them, and the machine wakes up like any other laptop: no warning screen, no secret knock, no doorman. Boot whatever you want.

## The screw

One obstacle stood between me and that firmware, and I need you to appreciate it, because it is my favorite detail in this whole saga.

Google, a company that secures its machines with cryptographic verification chains, protected the Pixel's firmware with a screw. A physical screw, on the circuit board, between the USB port and the battery. While it is installed, the firmware chip is electrically locked and no software on earth can rewrite it. Remove it, and the lock is open. The most sophisticated laptop of 2013, and the last line of defense is a Phillips head.

I flipped the laptop over to go get it, and this is where past me reached across a decade to lend a hand: the screw was already gone. I had taken it out years ago, for reasons neither of us remembers, and the machine had been sitting there unlocked the entire time, waiting.

So: one script in a terminal, one firmware backup to a spare USB stick, two minutes of watching a progress bar while holding very still, and the Pixel rebooted as a free computer for the first time in its life.

## The possum wakes up

[Aegix Linux](https://aegixlinux.org) is the distribution I build: a lean, fast system in the suckless tradition, the kind where the whole interface gets out of the way and the machine feels like it did the day it was new. The installer ran clean, detected the new firmware, and twenty minutes later the Pixel booted straight to a login prompt. No warning screen. No ritual. Press power, get computer.

Then I logged in and laughed out loud, because that gorgeous 239-pixels-per-inch screen was rendering text small enough to read with a jeweler's loupe. Linux assumed it was a normal screen. It is not a normal screen. It has never been a normal screen.

That evening the fix was a few config files. But the better fix landed the next day, upstream: Aegix now ships a small tool that reads the screen's physical dimensions, does the arithmetic, and scales everything automatically at login. Every future Aegix install on packed-pixel hardware gets this for free, and it exists because one stubborn laptop refused to be ordinary. Good hardware does that: it does not just get repaired, it improves the thing that repaired it.

## Twelve years old and the best screen in the house

So here it sits: a laptop from 2013 that cost $1,299 new, that I bought used for $600, that Google declared finished in 2020, running a current operating system with current security patches, on a screen that still embarrasses machines sold last month. Total cost of the resurrection: zero dollars, one evening, and a screw I had already lost.

Lucy Snyder's badger needed necromancy. Mine needed less, because the Pixel was never actually dead. Underneath the warning screens and the expiration date, the hardware was fine the entire time, lying very still, waiting for someone to notice the difference between a corpse and a performance.

That is the real ending of the old joke, and I mean it completely. The industry calls these machines dead because the software stopped. The machines themselves did not get the memo. There are millions of possums out there on shelves and in closets, eyes glazed, bodies limp, playing dead so convincingly that even their owners believe it.

Go poke yours.

Timothy
