# 7/Jul/21: Initial impressions and assessment

[Velldeselba opening titles](https://youtu.be/oni9sFQXuos)

DuckStation is a wonder. It lets us relive old PlayStation games where our nostalgic memories come to life with modern graphics.

Modern 3D gaming started on the PlayStation and its peers. It set the tropes that we've come to love. Recently, I've been playing Star Citizen a lot, and I kept thinking about this oddity of my childhood, Velldeselba. The combat in the current iteration of Star Citizen is a lot like Velldeselba: it is realistic to a point, then pulls back to where it is fun. Like Star Citizen, you can stall your plane in the middle of the air, and consider your surroundings. Like Star Citizen, you can play Velldeselba with a friend: one takes the sticks, the other the turret. 

I "purchased" this game in 1997 from a hole-in-the-wall video game shop called GameMap in Chatswood Sydney [based on the artwork alone](https://www.mobygames.com/game/velldeselba-senki-tsubasa-no-kunsh/cover-art/gameCoverId,257683/). I found in it a confusing and frustrating experience of wandering about drab 2D screens with gibberish text, trying to navigate my flight-suited character from one airship battle to the next. It was worth it because those airship battles were intense, and the airship designs and modification capabilities were glorious. I didn't even know until I started this project to hold L2+R2 to dip your nose down, or L1+R1 to raise your nose up, I played the entire game at a single altitude!

Velldeselba was understandably easy to miss in a year that saw the release of Final Fantasy VII, Ace Combat 2 and Breath of Fire III. Famitsu at the time criticised Velldeselba for its 16-bit era-like 2D RPG sections, which today enables the rich designs of the characters to still be enjoyed. At one point I got stuck in the game, unable to work out how to progress the story further. I don't think I ever finished it. I'd waited over 20 years for someone to translate this, but no more. It's time to let people know this game exists.

Progress
--------
Current goal: Translate the title menu.

* Installed Windows 11 and WSL. Hardest part was working how to turn on secure boot without CSM. Development will continue in Ubuntu because it's easy for me.
* Extracted the files with isodump. There are 2 engines each with their directories: 2D and 3D. These have .EXE and .MPS files. Nothing turns up on Google on .MPS. The only .TIM file is the "SCEI Presents" opening card.
* Grepping for ベルデセルバ didn't give any results, but I half-expected that, because contemporary operating systems use UTF-8 for encoding text, but in this error, they would've used Shift-JIS.
* Using iconv to convert that to Shift-JIS did yield results. The text is within the executables.
* I need to check whether it supports half-width Latin characters. For a first iteration, this isn't necessary though.
* A first attempt at switching some text and rebuilding the image didn't yield any results.