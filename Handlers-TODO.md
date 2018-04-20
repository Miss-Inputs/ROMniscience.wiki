This is all the stuff I can think of that possibly could be written into a handler, but for whatever reason I haven't and I don't know how I'm going to make this work nicely or if it's really in scope or if I could even write a stub handler 

Stuff that's in ROMniscience as a stub handler, but I think can be much more than that:
- Atari Lynx (there is a .lnx format which contains additional metadata that apparently emulators need, but I can't really find much documentation other than a command line tool that adds the header); recognized by file(1) but nothing except the RAM start
- Leapster Learning Game System (looking at the ROMs in a hex editor, there's definitely some stuff in there, but it's not at the same offset with different ROMs and so I don't know what's going on there; anyway, since nobody cares about children's edutainment consoles except me, there's not much info out there)
- Tiger Game.com (a bit dubious... half the ROMs have what appears to be a magic string and an internal name near the start, some of them don't and have quite a lot of 0s instead; the BIOS doesn't show anything when you insert the cartridge before launching the game or anything like that)
- E-Reader (not quite cartridges, but yeah, there's stuff in there and the format confuses the absolute tiddies out of me, it's all interleaved and shit and then there's .bin as well as .raw)
- ColecoVision (the BIOS displays title/copyright on startup, so that's in there, and I think there's some other things? I'll have to check homebrew documentation)
- 3DS (way too complicated so I'd need to dedicate a bit of time to figuring out how it all works, and all I have is homebrew really until I can CFW my 3DS or something like that to dump stuff), anyway see also https://www.3dbrew.org/wiki/NCSD
- Cybiko Classic https://web.archive.org/web/20010701031957/http://groups.yahoo.com:80/group/CybikoDev/files/Pazera/app.txt 
- Saturn: file(1) knows about this, and being a Sega console I suspect there's a lot of technical information out there. I need to get a good disc dump, though
- Dreamcast: http://mc.pp.se/dc/ip0000.bin.html


### Stuff I do have lying around and maybe could add

Mostly floppy disk-based systems and stuff... I'm not sure if I should read those in a uniform way like what's being done with CDs now, or is that not really a thing that can be done and I'm saying words too much

Bold: In No-Intro or Redump  

Italic: Popular enough to be listed on Retropie's wiki, which I don't care about directly, but it means that most people think the system is interesting enough

- Acorn various 8-bit (not even sure where this folder comes from... is the Electron not an 8-bit Acorn system? Well, there would be Atom too I guess; anyway, it has .rom files which is interesting I suppose)
- Acorn Electron (ssd, uef floppy images)
- Acorn RISC OS (weirdly named executables - questionable if this is in scope)
- _**Amiga**_ (adf, dms, etc floppy images, also CD images for CD32 or whatsitcalled, lha is automatically treated as an archive by SharpCompress and we shouldn't worry about that. Anyway if C64 can have a handler this definitely should too)
- _Amstrad CPC_ (dsk images; not sure entirely what a .cdt is but it's definitely either a cartridge or floppy or tape? Also .sna maybe (emulator snapshot, some homebrew is distributed in this format))
- Android (.apk which SharpCompress probably won't open automatically but perhaps we don't want it to, just leverage its capabilities to poke inside), may be out of scope
- _Apple II/IIgs_ (dsk images, something called .shk as well which IIRC is some kind of archive? IIgs seems to have a .2mg format)
- _MAME romsets_ (would need to process this specially, since we don't want to look inside the zips, we just want to get the filenames without extensions of things that are there, and we'd also need to give the user a way to give a path to the MAME executable; however, it is possible we could detect if a ROM is a certain arcade system that has a specific ROM format we can read from - I suspect Naomi stuff will be readable if we get Dreamcast working)
- _Atari 8-bit_ (800, XE, etc; primarily XEGS); uses .xex executables and some .rom carts and something called .atr? Are these definitely the same across all Atari 8-bit computers?
- _Atari Falcon_ (seems to have executable files... the homebrew stuff I have seems to be assorted files which would directly be copied to a real Atari Falcon, rather than being an image of any particular disk/cartridge/etc); should this just be grouped in with ST?
- _BBC Micro_ (ssd, dsd disks)
- **CD-i** (CD images, uses a custom file system that doesn't seem to be commonly documented but apparently it's similar to ISO9660, would that be in any kind of official standard thing since they tried to make it a thing?)
- Commodore 16/128 (is this just the same format as C64? I don't actually know anything about these systems aaaa)
- _Commodore PET_ (only one lonely file and it is a .prg)
- _Doom_ (.wad, out of scope? But these days it's like a ROM and PrBoom/GZDoom/etc are like emulators, or maybe that's the weird way that I see things)
- _**DOS/Windows**_ (.exe but also floppy and CD images. Windows would probably be a separate handler if these two would be added at all, might be out of scope, maybe not... anyway, isn't that only a problem I have to worry about? I could just decide that yeah let's do that if I wanted anyway I dunno)
- _**Dreamcast**_ (Oof, weird .gdi stuff according to Redump which seems to be similar to bin/cue, but .cdi has also been seen... this is complicated)
- Adobe Flash (okay now I'm just getting carried away, please stop me)
- J2ME (well, they're jar files, and would be similar to Android .apks in whether or not they belong here... questionable for inclusion)
- _**Mac**_ (CD images and perhaps raw floppy images, applications wouldn't really work being by themselves unless the user runs this on Mac OS X. Maybe out of scope, but not much different from a technical perspective than Bandai Pippin if you think about it)
- _Oric-1/Atmos_ (tap, dsk)
- **PC-98** (well... all I have is a whole entire hard disk image, and some executable files intended to be used in a PC-98 environment, so I'm not sure)
- _**PC Engine CD**_ (I have PC Engine as a stub, just need to add the CD (unsure of filesystem))
- PS3 (just have .pkg homebrew at the moment, dumping the one PS3 disc I have (the PlayTV disc) would require a real PS3 from what I can gather, so I won't do this yet)
- _Quake_ (see Doom for thoughts)
- Radio 86-RK ☭☭☭☭☭☭ (.rkm files? Might be programs and not disk images I forgot)
- _Sam Coupe_ (.sad, .dsk)
- _ScummVM_ (bit ehhhh about including this, since it's really files from other systems)
- Sharp MZ (.mzf, which I think are disk images)
- SNES CD (No use worrying about TOSEC/Redump/etc here, since it never made it to retail and only homebrew exists; don't think it uses a particular filesystem)
- Thomson (.sap, which is even recognized in Thunar as "SAP Thomson floppy disk image" so it's possible file(1) knows something; there's also some demo which is distributed as .k5 + .bin)
- _TRS-80_ (.dsk, .cas, also a .bin)
- **Xbox 360** (DVD-ish images with custom filesystem), and also .xbe executables which are probably similar to .exe or Xbox .xex; the .iso images I have were all from messing around with my 360's hard drive and aren't recognized by Redump so whatever I did probably doesn't produce a 1:1 copy)
- **ZAPit GameWave** (DVD images, should have UDF filesystem pretty sure)
- ZX81 (.a22, .81, not sure what's going on here but .tap would of course be a tape image)
- _**Speccy**_ (lots of tape formats and raw program formats, also No-Intro uses .ipf for the +3 datfile (I think it's some kind of floppy drive addon but I secretly don't know what I'm talking about oh no))
- PSX executables (recognized by file(1))
- Gamecube .dol files, not that they'd have much info by themselves
- TI-83/TI-84+/whatever things
- Gamecube .tgc files extracted from disks: See YAGC or file(1), Dolphin should read these too I think?
- Wii WBFS, CISO, WIA, WDF (all readable with file(1), but I want to look more into them)

### Stuff I don't have

Due to obscurity or recency/unwillingness or whatever other reason, I don't actually have any dumps from these systems, which impacts my ability to put them in because I can't be sure that they work. I need to find homebrew for these or something like that

Cartridge based:
  - Konami Picno (No-Intro)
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
  - **Commodore Plus/4** (might be related to the C16? I have no idea, I haven't seen demoscene stuff and that's where my only knowledge of anything Commodore related comes from, anyway it's in No-Intro)
  - _Sharp X68000_ (apparently it had cartridges? Maybe-Intro has a datfile but not No-Intro and that's weird)
  - _Tandy Colour Computer_ (or CoCo, if you prefer)
  - _Dragon 32/64_
  - _TI-99/4A_ (I have to keep reminding myself this is not a calculator)

Optical:
  - **FM Towns** (CD, FM Towns Marty has the same game library as I understand it; in Redump)
  - **Neo Geo CD** (Redump)
  - **Mattel HyperScan** (DVD or are they CDs actually? Uses UDF either way; not sure how the cards are dumped if they are; only the optical discs are in Redump)
  - **VTech V.Flash & V.Smile Pro** (Redump)
  - **Tomy Kiss-Site** (whatever the fuck that is; in Redump)
  - **PalmOS** has 2 discs in Redump somehow? But it's like.... PalmOS
  - Nuon (pretty sure they'd just be DVD videos with weird things added)
  - _**PC-FX**_/PC-FXGA (in Redump)
  - **Wii U** (only known dumping method produces .wud, but Redump has a secret datfile with .iso? I'm probably missing something here so when I get around to homebrewing my Wii U I'll investigate)
  - **PlayStation Gameshark Pro** (it's a separate system in Redump and I don't even know)
  - **TAB-Austria Quizard** (Redump, I don't even know what that is)

Uhhh
  - Gizmondo (I think it's just a collection of files on removable media similar to N-Gage? Unofficial text format No-Intro datfile)
  - Tapwave Zodiac (ditto, based on Palm OS)
  - Spose I should list N-Gage here too (based on Symbian), in No-Intro sort of unofficially
  - I don't even know what the PS Vita does and I don't want to know
  - PC-88 should be the same as PC-98 I guess? It has a single disc in Redump, and a few floppy images in Maybe-Intro
  - _Z-Machine_ (why don't I have freeware Z-Machine games lying around? I used to play them all the time when I was a kid, anyway this is questionable for inclusion)
  - _ResidualVM_ (see ScummVM)

### Arcade systems which might have their own consistent format (might have to start reading .chd files)

Honestly at this point I'm just getting ahead of myself and looking up shit on Wikipedia please stop me

- Triforce (Redump) Gamecube based system
- Chihiro (Redump) Xbox based system
- Lindbergh (Redump) PC based system
- Naomi (Redump) Naomi based system
- Neo Geo MVS (AES is the home one)
- CPS series
- DECO Cassette System I suppose
- eX-Board (PC based, Arcana Heart 2)
- PolyGame Master 1/2/3
- Konami System 573 (Playstation based, DDR)
- Quantum3D Graphite (PC based, Arctic Thunder)
- Nintendo VS System, PlayChoice-10 (NES based, although by itself the NES has no metadata)
- Nintendo Super System (SNES based, individual .sfc dumps are in No-Intro)
- Namco System 11/12 (Playstation based, albeit uses ROM chips and not discs, used in Tekken I guess)
- Namco System 10 (PlayStation based, some with ROM chips and some with CDs)
- Namco System 246/256/Super 256/147 (PS2 based, has CD and DVD discs but also a hard drive)
- Namco System N2 (PC based, uses hard drive)
- Namco System ES1/ES2+/ES3 (PC based, uses hard drive)
- Namco System 357/359/369 (PS3 based, uses hard drive)
- Sega/Sammy Atomiswave (Naomi and hence Dreamcast based, uses ROM board)
- Sega Mega-Play, Mega-Tech (Megadrive based, should just be straight up Megadrive ROMs?)
- Sega System 14 (aka System C) Megadrive based, might not use normal Megadrive header
- Sega ST-V (Saturn based, uses ROM cartridges or CDs)
- Sega Hikaru (Naomi and hence Dreamcast based, uses ROM board)
- Sega Europa-R (PC based)
- Sega RingWide (PC based, uses little CompactFlash card)
- Sega RingEdge / RingEdge 2 (PC based, uses SSD)
- Sega Nu (PC based, uses SSD + HDD but also Bluray drive? Hmm)
- Seibu SPI system (cartridge based)
- Hyper Neo Geo 64 (seemingly cartridge based?)
- Taito F3 (cartridge based, Puzzle Bobble 2)
- Taito Type X/X+/X2/X Zero/X3/X4 (PC based, seems to use hard drives)
- TIA-MC-1 (ROM board) ☭☭☭☭☭☭☭☭☭☭☭☭☭☭☭☭☭☭☭☭☭☭☭☭☭

Anyway, that should be it. Redump also keeps track of some audio CDs and video DVDs but I definitely draw the line there.... or do I? I could see a generic optical disc image handler happening so I can finally put IsoBuster to rest (well, not for dumping discs, but there'll be a better thing for that one day)

PS4 and Xbox One I'm just gonna not, maybe 5 years later when they're forgotten