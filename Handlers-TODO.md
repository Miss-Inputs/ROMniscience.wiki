This is all the stuff I can think of that possibly could be written into a handler, but for whatever reason I haven't and I don't know how I'm going to make this work nicely or if it's really in scope or if I could even write a stub handler 

Stuff that's in ROMniscience as a stub handler, but I think can be much more than that:
- Intellivision: Most definitely has a thing for the BIOS to read and display a title and copyright and whatnot, although some games skip this and display their own copyright screen because they're smartarses; just need to find the right documentation
- Atari Lynx (there is a .lnx format which contains additional metadata that apparently emulators need, but I can't really find much documentation other than a command line tool that adds the header); recognized by file(1) but nothing except the RAM start
- Leapster Learning Game System (looking at the ROMs in a hex editor, there's definitely some stuff in there, but it's not at the same offset with different ROMs and so I don't know what's going on there; anyway, since nobody cares about children's edutainment consoles except me, there's not much info out there)
- Tiger Game.com (a bit dubious... half the ROMs have what appears to be a magic string and an internal name near the start, some of them don't and have quite a lot of 0s instead; the BIOS doesn't show anything when you insert the cartridge before launching the game or anything like that)
- Cybiko Classic https://web.archive.org/web/20010701031957/http://groups.yahoo.com:80/group/CybikoDev/files/Pazera/app.txt 
- ZX Spectrum: See TODO comments  
- MSX, MSX2: Konami carts at least have a product code in the header, seemingly (file can read it)  
- PSX executables (recognized by file(1))  
- Gamecube .dol files, not that they'd have much info by themselves
- Wii WBFS, CISO, WIA, WDF (all readable with file(1), but I want to look more into them)
- Mega Duck is that much similar to Game Boy that it's in the same MAME source file. Maybe it has a similar header too? At the very least, maybe it checks the logo and whatnot; there's no internal title in there that I can see

### Filesystems that can be read once I do filesystems
- Gamecube (custom FS)
- Wii (same sort of filesystem as Gamecube, or is it?)
- 3DS (custom FS, but is it well-known and documented?)
- 3DO (custom FS)
- Bandai Pippin (HFS+)
- CD-i (custom FS, known to be similar to ISO9660)
- ZAPiT GameWave (UDF I think)
- PS1 (ISO9660, need this to get at the executable which has all the juicy info)
- PS2 (UDF? Something that normal PCs can read)
- Commodore 64 (tapes and disks should have a nice flat filesystem with no subdirectories, could be an easy starting point)
- Dreamcast (something)
- e-Reader (well, sort of; could get the compressed VDF whatsitcalled files and call that a filesystem)
- Mega/Sega CD (ISO9660)
- PSP (ISO9660 I guess, need this to get EBOOT inside non-homebrew stuff)
- Saturn (ISO9660?)
- Xbox (custom FS, though it should be documented I think, and then we can see the executable)
- Xbox 360 (custom FS which would be slightly different, though I think game discs would have that other session that says "haha don't put this in a PC you goose")

And then I'll make a generic CD handler that just looks for any filesystems it can find (particularly ISO9660/Joliet/HFS/HFS+/UDF), and that'll take care of all the PC discs I have lying around (is autodetection a better way to do things in general? Should I screw extensions entirely unless I have to use them?). If I do make a Windows or DOS or Mac etc handler it'll be for the executable formats instead, and.... hmm.... gonna go back to contemplating if I want to do that or not

### Stuff I do have lying around and maybe could add

Mostly floppy disk-based systems and stuff... I'm not sure if I should read those in a uniform way like what's being done with CDs now, or is that not really a thing that can be done and I'm saying words too much; and also I'm gonna need to think about where I want to go with this. What's considered a ROM? I guess I'm already reading floppies and tapes which aren't ROMs, so how far does ROMniscience go in what it can do? Should I do things because I can?

Bold: In No-Intro or Redump  

Italic: Popular enough to be listed on Retropie's wiki, which I don't care about directly, but it means that most people think the system is interesting enough

- Acorn various 8-bit (not even sure where this folder comes from... is the Electron not an 8-bit Acorn system? Well, there would be Atom too I guess; anyway, it has .rom files which is interesting I suppose)
- Acorn RISC OS (weirdly named executables - questionable if this is in scope)
- Android (.apk which SharpCompress probably won't open automatically but perhaps we don't want it to, just leverage its capabilities to poke inside), may be out of scope
- _MAME romsets_ (would need to process this specially, since we don't want to look inside the zips, we just want to get the filenames without extensions of things that are there, and we'd also need to give the user a way to give a path to the MAME executable; however, it is possible we could detect if a ROM is a certain arcade system that has a specific ROM format we can read from - I suspect Naomi stuff will be readable if we get Dreamcast working)
- BBC Bridge Companion: MAME software list has split files, and yet the -cart slot takes a single .bin image, so I'll have to figure out what's going on here and perhaps how to handle this
- C64DTV: Look more into C64 .prg and .d64 files first, and then we can figure out if these work the same way, or they're a weird different thing (probably the former, but I'll need to know in what way they're different etc)
- **Commodore 16, Plus/4** Could be same as C64 effectively? I just gotta remember that C16, C116, and Plus/4 are all the same software family
- Commodore 128 ^ 
- Commodore VIC-10 / MAX: Cartridge-only RAM-reduced version of C64, although uses the convention of putting the load address in the file extension and doesn't seem to use the CCS64 header at any point
- _Doom_ (.wad, out of scope? But these days it's like a ROM and PrBoom/GZDoom/etc are like emulators, or maybe that's the weird way that I see things)
- _**DOS/Windows**_ (.exe but also floppy and CD images. Windows would probably be a separate handler if these two would be added at all, might be out of scope, maybe not... anyway, isn't that only a problem I have to worry about? I could just decide that yeah let's do that if I wanted anyway I dunno)
- Dragon 64: There are .pak files, but those don't seem to be supported by MAME at the moment so I have no idea what they are...
- Adobe Flash (okay now I'm just getting carried away, please stop me)
- FM Towns Marty: Well.... hmm. I guess I would really just be adding an FM Towns Not-Marty handler? But then it's just a computer and so if I added that I'd be adding Windows and Mac too, and I'm still undecided if I want to do that or not. Anyway, the main problem I've noticed is that I'd need to specify that a handler can have both CD files but also other files (floppies in this case)
- J2ME (well, they're jar files, and would be similar to Android .apks in whether or not they belong here... questionable for inclusion)
- _**Mac**_ (CD images and perhaps raw floppy images, applications wouldn't really work being by themselves unless the user runs this on Mac OS X. Maybe out of scope, but not much different from a technical perspective than Bandai Pippin if you think about it)
- **PC-98** (well... all I have is a whole entire hard disk image, and some executable files intended to be used in a PC-98 environment, so I'm not sure)
- PS3 (just have .pkg homebrew at the moment, dumping the one PS3 disc I have (the PlayTV disc) would require a real PS3 from what I can gather, so I won't do this yet)
- _Quake_ (see Doom for thoughts)
- _ScummVM_ (bit ehhhh about including this, since it's really files from other systems)
- SNES CD (No use worrying about TOSEC/Redump/etc here, since it never made it to retail and only homebrew exists; don't think it uses a particular filesystem)
- TI-83/TI-84+/whatever things: Need to figure out which has what kind of software and which is compatible with what; TOSEC lists TI-73, TI-80, TI-81, TI-82, TI-83, TI-85, TI-86, TI-89, and TI-92
- Nichibutsu My Vision (cartridges) - It's a console so definitely in scope and whatnot, it's just that to implement it I would need to redo the way in which I use file extensions, because it doesn't have any, and in fact MAME's software list just has it as kinda... romsets? Oof, that could be tricky, actually...
- **FM Towns** (CD but also disks, FM Towns Marty has the same software library as I understand it)
- **Wii U** (haven't dumped any discs yet because I keep forgetting to buy a sizable SD card, but digital games have interesting stuff inside, I'll leave it until I have some disc dumps and then I'll start playing around with some shit because I know there are headers in there and DAMN are there headers there's so much for me to play around with)
- APF Imagination Machine: Should be same sorta deal as APF-MP1000 in theory? But it has more media formats available than just cartridges
- Apogey BK01: Need to separate this from 86-RK
- Mikrosha: Need to separate this from 86-RK
- Partner 01.01: Need to separate this from 86-RK
- Sega SC-3000 (might just add to SG-1000 stub), which would also include Othello Multivision I guess

### Stuff I don't have

Due to obscurity or recency/unwillingness or whatever other reason, I don't actually have any dumps from these systems, which impacts my ability to put them in because I can't be sure that they work. I need to find homebrew for these or something like that

Cartridge based:
  - Pixter
  - digiBlast
  - Leapfrog Didj / Explorer
  - Acorn Atom (computer, in MAME with the carts in the software list)
  - Commodore CBM II/B128/B500 stuff (not sure _exactly_ what stuff is called)
  - Neo Geo AES (although maybe I just care about the MVS arcade version with MAME romsets)
  - VTech Genius Leader stuff, which is apparently compatible with some kind of Cars 2 laptop which is in MAME with software
  - _Tandy Colour Computer_ (or CoCo, if you prefer), of course had disks too; both softwares in MAME
  - _Dragon 32/64_ (also had floppies and tapes; might actually be compatible with CoCo carts too but still had its own? all that stuff in MAME)
  - Atari Falcon (MAME driver has a cartridge slot but no cartridge-based software list?)
  - Goldstar FC-100 (not a MSX1 computer but shows up on MSX sites anyway, more similar to the PC-6001 but not that either)
  - Fidelity Elite Avant Garde / Elite AS Challenger / Elegance Chess Challenger (in MAME with software); chess-oriented
  - VTech Junior Movie (in MAME with Software)
  - Itautec I-7000 (in MAME with software)
  - VTech Genius 128 (in MAME with software)
  - Speak & Spell (in MAME with... software)
  - TI Language Tutor (in MAME with software)
  - Thomson MO5 (computer with carts, in MAME)
  - Thomson Prodest PC 128 (computer with carts in MAME)
  - Benesse Pocket Challenge W
  - Atari Portfolio
  - Tomy Prin-C
  - Hanimex Pencil II
  - Rowtron Television Computer System
  - Mephisto Super Mondial 2
  - Bandai Super Note Club
  - Bandai SV 8000

Disk based:
  - Apple I
  - Apple III
  - ACT Apricot PC-Xi
  - Applied Technology MicroBee
  - MSX Turbo-R

I mean, there are a whole ton of computers listed in TOSEC or emulated in MAME that I don't even know are computers or what their deal is, so that list could be infinite

Optical:
  - **Mattel HyperScan** (DVD or are they CDs actually? Uses UDF either way; not sure how the cards are dumped if they are; only the optical discs are in Redump)
  - **VTech V.Flash & V.Smile Pro** (Redump)
  - **Tomy Kiss-Site** (whatever the fuck that is; in Redump)
  - **PalmOS** has 2 discs in Redump somehow? But it's like.... PalmOS
  - Nuon (pretty sure they'd just be DVD videos with weird things added)
  - **PlayStation Gameshark Pro** (it's a separate system in Redump and I don't even know)
  - **TAB-Austria Quizard** (Redump, this is... a uhh... clone of the CD-i?? uhhhhhhh)
  - American Laser Games CD-ROM System (some kinda thing that had Mad Dog II on it)
  - Memorex Video Information System
  - Pioneer LaserActive

Uhhh
  - Gizmondo (I think it's just a collection of files on removable media similar to N-Gage? Unofficial text format No-Intro datfile)
  - Tapwave Zodiac (ditto, based on Palm OS)
  - Spose I should list N-Gage here too (based on Symbian), in No-Intro sort of unofficially
  - I don't even know what the PS Vita does and I don't want to know
  - _Z-Machine_ (why don't I have freeware Z-Machine games lying around? I used to play them all the time when I was a kid, anyway this is questionable for inclusion)
  - _ResidualVM_ (see ScummVM)
  - Chip-8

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
- Seta Aleck64 (N64 based, and yes the ROM in there has all the normal N64 metadata although it's byteswapped. Is it consistently named? Or can we otherwise programmatically figure out which ROM in the MAME romset is the N64 ROM? Hmm)

Just to look more into this Aleck64 thing, since I know it has a ROM format we can look at, here's all the Aleck64 games:
```
11beat           Eleven Beat
aleck64          Aleck64 PIF BIOS
doncdoon         Hanabi de Doon! - Don-Chan Puzzle
hipai            Hi Pai Paradise
kurufev          Kurukuru Fever
mayjin3          Mayjinsen 3
mtetrisc         Magical Tetris Challenge (981009 Japan)
srmvs            Super Real Mahjong VS
starsldr         Star Soldier: Vanishing Earth
twrshaft         Tower & Shaft
vivdolls         Vivid Dolls
```

Anyway, that should be it. Redump also keeps track of some audio CDs and video DVDs but I definitely draw the line there.... or do I? I could see a generic optical disc image handler happening so I can finally put IsoBuster to rest (well, not for dumping discs, but there'll be a better thing for that one day)

PS4 and Xbox One I'm just gonna not, maybe 5 years later when they're forgotten; same with Switch (like I don't even have a Switch yet)