# [NMRiH2: Unchained] Hatsune Miku Responder

A No More Room in Hell 2 mod that turns your responder into Hatsune Miku. Only you can see her.


## Installing

1. Get [Unchained](https://github.com/dysphie/nmrih2_unchained) if you don't have it
2. Download `hatsune-miku.zip` from the [latest release](https://github.com/dysphie/nmr2u_hatsune-miku/releases/latest) and leave it zipped
3. In the game, go to **MODS > ADD MOD**, pick `hatsune-miku.zip`, press **INSTALL**
4. Tick **Hatsune Miku Responder**

To update, do the same with the newer zip. Your settings stay. To remove it, select it in **MODS** and press **REMOVE**.


## Playing

There's nothing to set up, she's in the menu right away. On someone else's server she only shows up if the host ticked **Allow client mods**.


## Using another model

Any MikuMikuDance `.pmd` with the standard bones works. `.pmx` doesn't.

1. Go to `game\Unchained\mods\hatsune-miku\models\Hatsune Miku` and take out `miku_v2.pmd`
2. Put your `.pmd` and its textures there
3. Turn the mod off and on again


## For modders

This mod only runs on your own PC. To do the same in yours, set `Side=client` in `mod.ini` and put a script in `client`.


## Credits

- Model: Hatsune Miku ver.2.3 by Animasa, included with permission
- Hatsune Miku is a character of Crypton Future Media, INC.


## License

Do whatever you want with it as long as you don't make money from it. The long version is in [LICENSE](LICENSE). That covers the mod. The model is non-commercial only, under [Crypton's guidelines](https://piapro.net/intl/en_for_creators.html).
