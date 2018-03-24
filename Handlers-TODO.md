This is all the stuff I can think of that possibly could be written into a handler, but for whatever reason I haven't and I don't know how I'm going to make this work nicely or if it's really in scope or if I could even write a stub handler 

Cartridge based which I swear on me mum contain metadata but I cannot find enough documentation to know what I'm doing:
- Atari Lynx (there is a .lnx format which contains additional metadata that apparently emulators need, but I can't really find much documentation other than a command line tool that adds the header)
- Leapster Learning Game System (looking at the ROMs in a hex editor, there's definitely some stuff in there, but it's not at the same offset with different ROMs and so I don't know what's going on there)
- Tiger Game.com (a bit dubious... half the ROMs have what appears to be a magic string and an internal name near the start, some of them don't and have quite a lot of 0s instead; the BIOS doesn't show anything when you insert the cartridge before launching the game or anything like that)
- E-Reader (not quite cartridges, but yeah, there's stuff in there and the format confuses the absolute tiddies out of me, it's all interleaved and shit and then there's .bin as well as .raw)
- ColecoVision (the BIOS displays title/copyright on startup, so that's in there, and I think there's some other things? I'll have to check homebrew documentation)

Floppy/tape based:
- Acorn various 8-bit
- Acorn Electron
- Amiga
- Amstrad CPC
- Apple I/II/IIgs/III
- Atari 800/XE/etc (or other 8-bit)
- Atari Falcon
- BBC Micro
- Commodore 16/128 (is this just the same format as C64? I don't actually know anything about these systems aaaa)
- Commodore PET
- Commodore Plus/4 (might be related to the C16? I have no idea, I haven't seen demoscene stuff and that's where my only knowledge of anything Commodore related comes from)
- MSX/MSX2
- Oric
- Radio 86-RK ☭☭☭☭☭☭
- Sam Coupe
- Sharp X68000 (apparently it had cartridges? Maybe-Intro has a datfile but not No-Intro and that's weird)
- Sharp MZ
- Thomson
- TRS-80
- ZX81
- Speccy (lots of tape formats and raw program formats, also No-Intro uses .ipf for the +3 datfile (I think it's some kind of floppy drive addon but I secretly don't know what I'm talking about oh no))

Cartridge based obscure abandoned systems, but there aren't any dumps for me to get my hands on that I know of (if they were popular systems that were just sold and I could just buy them then I would just eventually do that instead):
  - Konami Picno
  - Gamate
  - Pixter
  - GameKing I/II
  - GameKing III
  - digiBlast
  - Leapfrog Didj / Explorer
  - Epoch Game Pocket Computer
  - Nichibutsu My Vision
  - BBC Bridge Companion

Optical disc based (this will be a thing soon): 
  - CD (which are usually all over the place and can be bin/cue or iso or who even knows what):
    - 3DO
    - Jaguar CD
    - Bandai Playdia
    - FM Towns (and I guess FM Towns Marty)
    - CD-i
    - Mega CD (at least I know there's a standard Megadrive header at 0x100 for ISO and 0x110 for bin/cue (because of the extra sector data stuff), I just need to standardize it)
    - Super CD-ROM System, or Turbografx-CD if you prefer
    - Neo Geo CD
    - PlayStation
    - Pippin (which might as well just be Mac OS Classic discs)
    - Sega Saturn
    - SNES CD (given that some cheeky buggers have made homebrew for it)
    - Mattel Hyperscan (as for the NFC cards… that's another story I guess)
    - VTech V.Flash
    - Tomy Kiss-Site (whatever the fuck that is)
    - There are PalmOS games on CDs... somehow... just Bomberman and Puzzle Bobble, but a CD? For a PDA? Wut
  - Custom format sorta, these should be doable since they'd only have the one file format as long as I can find example files to poke into (luckily these two are popular homebrew targets):
    - Dreamcast (this won't be easy... the proper way to store them is .gdi + .bin and I'm overthinking enough with how I'll deal with multiple files representing one thing)
    - PSP (there is definitely some cool stuff here! I'd have to read the ISO9660 filesystem, though, but I'm sure that's documented at least)
  - DVD (this should be doable because they're always just .iso so I don't need any special handling depending on format, if you use any weird format for DVD that's your problem):
    - PS2 (although some are CDs it seems - I'll just have to treat it as a console with a CD addon, that normally uses .iso ROMs)
    - Xbox
    - I don't even know about Xbox 360, but it should be DVD-based... I've dumped stuff from my 360's hard drive for experimentation but I probably did it wrong
    - Nuon
    - Zapit Game Wave Family Entertainment whatever thingy
  - I suppose PS3 although I'm a bit ehhhh about modern systems, if not simply because I don't have any PS3 games (insert ancient joke here)

OS files/digital stuff (maybe? would this even make sense? Am I just getting carried away?):
- PSX, Gamecube, Xbox etc executables
- Windows
- Acorn RISC OS
- Android .apk
- J2ME
- N-Gage (Symbian OS, the cartridges are just MMC cards with the files)
- PC-98
- Spose Mac OS Classic and Mac OS X too
- And then I guess all the BSDs yeah whatevs
- TI-83 and whatnot
- Cybiko Classic https://web.archive.org/web/20010701031957/http://groups.yahoo.com:80/group/CybikoDev/files/Pazera/app.txt (Cybiko Extreme looks like it uses the same format) (well, there is a stub handler, but like... I dunno, it's just kinda there)
- Gizmondo (games are on SD cards with just a bunch of files)
- Tapwave Zodiac (Palm OS with SD cards to distribute games I think?)

Vita I guess, but that's too new for me to worry about

Other:
- MAME romsets