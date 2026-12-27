[README.txt](https://github.com/user-attachments/files/36896049/README.txt)
mod workshop
by a6ysswalker

a windows app for making and managing marvel rivals mods. it does skin recolors,
vfx recolors, a crash finder, a crosshair maker and a mod manager with backups and
on/off sets. everything runs on your own pc, nothing gets uploaded anywhere.

heads up first: game mods CAN break rivals rules and CAN get your account
banned. use this at your own risk and only with content youre allowed to use. im
not responsible for what happens to your account. so far mods have been in the grey zone
but that could change at any time.

if you need any help join the discord: https://discord.gg/fUPqUCVKwx

unsigned open source tool, may trigger false positives: https://www.virustotal.com/gui/file/ab27ffe1b187fc762f0d15a7ab867f7de85d949df770bedfeb5930472b4fe878?nocache=1


what you need
-------------
- windows 10 or 11, 64 bit
- marvel rivals installed
- retoc.exe (the tool that unpacks and repacks the game files). google "retoc",
  grab the release and unzip it somewhere
- the marvel rivals aes key (the key retoc uses to read the game). this one is
  already filled in for you in the app, so you normally dont have to touch it. if
  it ever stops working see "if the key stops working" down below
- the oodle dll (oo2core_*.dll). you already have this inside your game, the app
  can copy it over for you, you dont need to download it
- webview2, basically every updated windows already has it. if the window opens
  blank just install "microsoft edge webview2 runtime" and reopen

you dont install anything, its just one exe.


setting it up
-------------
1. put ModWorkshop.exe in its own folder. first run it makes a "ModWorkshop data"
   folder next to it for your settings, backups and a log, dont delete that
2. open it. the setup screen pops up the first time
3. hit "detect paths", it tries to find your game and retoc by itself. if it
   doesnt find them just paste the paths in:
   - game folder (Paks): ...\MarvelRivals\MarvelGame\Marvel\Content\Paks
   - retoc.exe: wherever you unzipped it
4. for oodle, click "copy it from my game" and it grabs the dll from your game and
   drops it next to retoc. if that button isnt there, copy oo2core_*.dll from your
   game's ...\Binaries\Win64 folder next to retoc.exe yourself
5. the game key is already filled in, just leave it. only change it if the app
   says the key is wrong after a game update (see below)
6. tick the "i understand" box and hit finish

when all four dots are green youre good.


the tools
---------
- my mods: your mod list and the patch checker together. turn mods on/off, save
  on/off sets, see what clashes and pick which one wins, install a mod by dropping
  its zip on the window, restore anything from backups
- skin colours: recolor a skins textures with a live 3d preview then make it a mod
- effects: recolor a heros vfx colors
- crash finder: turns mods off in rounds and asks if the game crashed so you can
  find the one breaking it
- crosshair maker: turn any image or a built in shape into a custom crosshair
- experiments (turn it on in settings): mix skins, use one skins weapon with
  another skins body. its experimental so some combos look weird


if the key stops working
------------------------
marvel rivals sometimes changes its aes key on bigger updates. if that happens the
app will stop reading the game (recolors/checks fail and the key dot goes red).
to fix it you just paste the new key:

1. get the new key. the rivals modding community posts it after each patch, so
   check wherever you got retoc, the rivals modding discord, or the fmodel/ue
   modding resources. you can also pull it yourself with an aes key finder tool
   run against the game exe
2. in the app open settings, clear the game key field and paste the new one, save

thats it, no new version of the app needed.


stuff to know
-------------
- close rivals before you switch mods or install anything. changes only show after
  a restart and the app wont touch files while the games open
- after a rivals update the app can rebuild your mods for the new patch by itself
  (option in settings), the old versions go to backups
- anything you replace or remove is kept in ModWorkshop data\backup, you can
  restore it from the my mods tab
- if something breaks the details are in ModWorkshop data\log.txt, look there first


licences
--------
this app uses retoc, go-webview2, go-winloader and golang.org/x/sys. their
licences are in THIRD-PARTY.txt and under the "licences" button in the app. oodle
is not included, the app only copies it from your own game files.


support
-------
its free. if you wanna throw me a tip its appreciated but never required:
https://ko-fi.com/a6ysswalker
