# [NMRiH2: Unchained] Hatsune Miku Responder

A No More Room in Hell 2 mod that turns your responder into Hatsune Miku. Nobody else sees it.


## Installing

1. Get [Unchained](https://github.com/dysphie/nmrih2_unchained) if you don't have it
2. Download `hatsune-miku.zip` from the [latest release](https://github.com/dysphie/nmr2u_hatsune-miku/releases/latest). Don't unpack it
3. In the game, go to **MODS > ADD MOD**, pick `hatsune-miku.zip`, press **INSTALL**
4. Tick **Hatsune Miku Responder**

Updating is the same thing with a newer zip, and your settings stay. To get rid of it, select it in **MODS** and press **REMOVE**.


## Playing

Nothing to do, she's in the menu right away. On someone else's server she only shows up if the host ticked **Allow client mods**.


## Using another model

Any MikuMikuDance `.pmd` with the standard bones works. `.pmx` doesn't.

1. Go to `game\Unchained\mods\hatsune-miku\models\Hatsune Miku` and take out `miku_v2.pmd`
2. Put your `.pmd` and its textures there
3. Turn the mod off and on again


## For modders

This one runs only on your own PC. All that takes is `Side=client` in `mod.ini` and a script in `client`.


## Credits

- Model: Hatsune Miku ver.2.3 by Animasa, included with permission
- Hatsune Miku is a character of Crypton Future Media, INC.


## License

Do whatever you want as long as you don't make money from it. Long version in [LICENSE](LICENSE). That covers the mod. The model is non-commercial only, under [Crypton's guidelines](https://piapro.net/intl/en_for_creators.html).
