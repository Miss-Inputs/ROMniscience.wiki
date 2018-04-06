This is all the stuff I can think of that possibly could be written into a handler, but for whatever reason I haven't and I don't know how I'm going to make this work nicely or if it's really in scope or if I could even write a stub handler 

Stuff that's in ROMniscience as a stub handler, but I think can be much more than that:
- Atari Lynx (there is a .lnx format which contains additional metadata that apparently emulators need, but I can't really find much documentation other than a command line tool that adds the header)
- Leapster Learning Game System (looking at the ROMs in a hex editor, there's definitely some stuff in there, but it's not at the same offset with different ROMs and so I don't know what's going on there; anyway, since nobody cares about children's edutainment consoles except me, there's not much info out there)
- Tiger Game.com (a bit dubious... half the ROMs have what appears to be a magic string and an internal name near the start, some of them don't and have quite a lot of 0s instead; the BIOS doesn't show anything when you insert the cartridge before launching the game or anything like that)
- E-Reader (not quite cartridges, but yeah, there's stuff in there and the format confuses the absolute tiddies out of me, it's all interleaved and shit and then there's .bin as well as .raw)
- ColecoVision (the BIOS displays title/copyright on startup, so that's in there, and I think there's some other things? I'll have to check homebrew documentation)
- 3DS (way too complicated so I'd need to dedicate a bit of time to figuring out how it all works, and all I have is homebrew really until I can CFW my 3DS or something like that to dump stuff)

### Stuff I do have lying around and maybe could add

Mostly floppy disk-based systems and stuff... I'm not sure if I should read those in a uniform way like what's being done with CDs now

- Acorn various 8-bit (not even sure where this folder comes from... is the Electron not an 8-bit Acorn system? Well, there would be Atom too I guess; anyway, it has .rom files which is interesting I suppose)
- Acorn Electron (ssd, uef floppy images)
- Acorn RISC OS (weirdly named executables - questionable if this is in scope)
- **Amiga** (adf, dms, etc floppy images, also CD images for CD32 or whatsitcalled, lha is automatically treated as an archive by SharpCompress and we shouldn't worry about that. Anyway if C64 can have a handler this definitely should too)
- Amstrad CPC (dsk images; not sure entirely what a .cdt is but it's definitely either a cartridge or floppy or tape? Also .sna maybe (emulator snapshot, some homebrew is distributed in this format))
- Android (.apk which SharpCompress probably won't open automatically but perhaps we don't want it to, just leverage its capabilities to poke inside), may be out of scope
- Apple II/IIgs (dsk images, something called .shk as well which IIRC is some kind of archive? IIgs seems to have a .2mg format)
- MAME romsets (would need to process this specially, since we don't want to look inside the zips, we just want to get the filenames without extensions of things that are there, and we'd also need to give the user a way to give a path to the MAME executable; however, it is possible we could detect if a ROM is a certain arcade system that has a specific ROM format we can read from - I suspect Naomi stuff will be readable if we get Dreamcast working)
- Atari 8-bit (800, XE, etc; primarily XEGS); uses .xex executables and some .rom carts and something called .atr? Are these definitely the same across all Atari 8-bit computers?
- Atari Falcon (seems to have executable files... the homebrew stuff I have seems to be assorted files which would directly be copied to a real Atari Falcon, rather than being an image of any particular disk/cartridge/etc)
- BBC Micro (ssd, dsd disks)
- CD-i (CD images, uses a custom file system that doesn't seem to be commonly documented but apparently it's similar to ISO9660, would that be in any kind of official standard thing since they tried to make it a thing?)
- Commodore 16/128 (is this just the same format as C64? I don't actually know anything about these systems aaaa)
- Commodore PET (only one lonely file and it is a .prg)
- Doom (.wad, out of scope? But these days it's like a ROM and PrBoom/GZDoom/etc are like emulators, or maybe that's the weird way that I see things)
- DOS/Windows (.exe but also floppy and CD images. Windows would probably be a separate handler if these two would be added at all, might be out of scope, maybe not... anyway, isn't that only a problem I have to worry about? I could just decide that yeah let's do that if I wanted anyway I dunno)
- Dreamcast (Oof, weird .gdi stuff according to Redump which seems to be similar to bin/cue, but .cdi has also been seen... this is complicated)
- Supercard DSTwo plugins (would be added to the DS handler as a new file type... I don't know if there's any metadata in the plg files themselves or if would really just consist of reading the .ini and .bmp files)
- Adobe Flash (okay now I'm just getting carried away, please stop me)
- J2ME (well, they're jar files, and would be treated the same way as Android .apks... questionable for inclusion)
- Mac (CD images and perhaps raw floppy images, applications wouldn't really work being by themselves unless the user runs this on Mac OS X. Maybe out of scope, but not much different from a technical perspective than Bandai Pippin if you think about it)
- Oric (tap, dsk)
- PC-98 (well... all I have is a whole entire hard disk image, and some executable files intended to be used in a PC-98 environment, so I'm not sure)
- PC Engine CD (I have PC Engine as a stub, just need to add the CD (unsure of filesystem))
- PS3 (just have .pkg homebrew at the moment, dumping the one PS3 disc I have (the PlayTV disc) would require a real PS3 from what I can gather, so I won't do this yet)
- Quake (see Doom for thoughts)
- Radio 86-RK ☭☭☭☭☭☭ (.rkm files? Might be programs and not disk images I forgot)
- Sam Coupe (.sad, .dsk)
- ScummVM (bit ehhhh about including this, since it's really files from other systems)
- Sharp MZ (.mzf, which I think are disk images)
- SNES CD (No use worrying about TOSEC/Redump/etc here, since it never made it to retail and only homebrew exists; don't think it uses a particular filesystem)
- Thomson (.sap, which is even recognized in Thunar as "SAP Thomson floppy disk image" so it's possible file(1) knows something; there's also some demo which is distributed as .k5 + .bin)
- TRS-80 (.dsk, .cas, also a .bin)
- Wii Homebrew (cf that issue I raised as part of my evil plan)
- Xbox 360 (DVD-ish images with custom filesystem), and also .xbe executables which are probably similar to .exe or Xbox .xex; the .iso images I have were all from messing around with my 360's hard drive and aren't recognized by Redump so whatever I did probably doesn't produce a 1:1 copy)
- ZAPit GameWave (DVD images, should have UDF filesystem pretty sure)
- ZX81 (.a22, .81, not sure what's going on here but .tap would of course be a tape image)
- Speccy (lots of tape formats and raw program formats, also No-Intro uses .ipf for the +3 datfile (I think it's some kind of floppy drive addon but I secretly don't know what I'm talking about oh no))

Optical disc based (this will be a thing soon): 
  - CD (which are usually all over the place and can be bin/cue or iso or who even knows what):
    - FM Towns (and I guess FM Towns Marty)
    - Super CD-ROM System, or Turbografx-CD if you prefer
    - Neo Geo CD
    - SNES CD (given that some cheeky buggers have made homebrew for it)
    - Mattel Hyperscan (as for the NFC cards… that's another story I guess)
    - VTech V.Flash
    - Tomy Kiss-Site (whatever the fuck that is)
    - There are PalmOS games on CDs... somehow... just Bomberman and Puzzle Bobble, but a CD? For a PDA? Wut
  - Custom format sorta, these should be doable since they'd only have the one file format as long as I can find example files to poke into (luckily these two are popular homebrew targets):
    - Dreamcast (this won't be easy... the proper way to store them is .gdi + .bin and I'm overthinking enough with how I'll deal with multiple files representing one thing)
  - DVD (this should be doable because they're always just .iso so I don't need any special handling depending on format, if you use any weird format for DVD that's your problem):
    - PS2 (although some are CDs it seems - I'll just have to treat it as a console with a CD addon, that normally uses .iso ROMs)
    - I don't even know about Xbox 360, but it should be DVD-based... I've dumped stuff from my 360's hard drive for experimentation but I probably did it wrong
    - Nuon
    - Zapit Game Wave Family Entertainment whatever thingy
  - I suppose PS3 although I'm a bit ehhhh about modern systems, if not simply because I don't have any PS3 games (insert ancient joke here), or rather I don't have any way of dumping that PlayTV disc

OS files/digital stuff (maybe? would this even make sense? Am I just getting carried away?):
- PSX, Gamecube, etc executables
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

### Stuff I don't have

Due to obscurity or recency/unwillingness or whatever other reason, I don't actually have any dumps from these systems, which impacts my ability to put them in because I can't be sure that they work. I need to find homebrew for these or something like that


Cartridge based:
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

Disk based:
  - Apple I
  - Apple III
  - Commodore Plus/4 (might be related to the C16? I have no idea, I haven't seen demoscene stuff and that's where my only knowledge of anything Commodore related comes from)
  - Sharp X68000 (apparently it had cartridges? Maybe-Intro has a datfile but not No-Intro and that's weird)

Uhhh
  - Gizmondo (I think it's just a collection of files on removable media similar to N-Gage?)